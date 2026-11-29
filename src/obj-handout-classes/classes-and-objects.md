# How classes and objects are built

In OBJ, classes and objects are environments. `class` and `new` build chains
of environments, and those chains give you the scoping you expect from an
object-oriented language: what a class can see, what an object has, and what
its methods can reach.

For each construct below, the order is the same:

1. **How it runs**: a lesson program and its output.
2. **The model**: an environment diagram of what the program built.
3. **The code**: the `eval` that builds it.

Code excerpts are from `../languages/OBJ/python/spec.plcc` and
`../languages/OBJ/grammar.plcc`, with line numbers. Run each lesson from
`src/languages/OBJ/python`; the comment beside each line says what it prints.

## 1. EnvExp: `<e1>e2`

### How it runs

You have already used `<e1>e2`, in Listing 1:

**Listing 1: `<e1>e2` in earlier lessons**

```
<p1>x           % nil                  01_class_new, line 11
.<p>sum()       % 7                    02_methods, line 17
<Counter>count  % 0                    03_static, line 14
```

`<p1>x` reads a field of an object. `<Counter>count` reads a static of a
class. In `.<p>sum()`, the `<p>sum` part finds the method `sum` in `p`, and
the call applies it.

### The model

Evaluate `e1`, take its environment, and evaluate `e2` in that environment.

### The code

`grammar.plcc`, line 97:

```
<Exp:EnvExp>     ::= LANGLE <Exp:vExp> RANGLE <Exp:eExp>
```

`spec.plcc`, lines 903–905:

```python
def eval(self, env):
    v = self.vExp.eval(env)
    return self.eExp.eval(v.env())
```

* Line 904 evaluates `e1`, the expression between `<` and `>`: a class or
  an object.
* Line 905 evaluates `e2` in `v.env()`, the environment that class or object
  carries.

In OBJ, classes and objects are values, and the interpreter has a class for
each. Figure 1 is a class diagram of those classes, not an environment
diagram:

**Figure 1: The interpreter's classes for classes and objects**\
![](images/val-classes.png)

An object is made of `ObjectVal`s. A class is a `ClassVal`: a `StdClass`,
made by a `class` expression, or an `EnvClass`, the stand-in superclass of a
class without `extends` (section 2). In Figure 1, a class's `env()`
returns its `staticEnv`, and an object's returns its `objectEnv`.

So `<Counter>count` looks up `count` in `Counter`'s `staticEnv`, and `<p1>x`
looks up `x` in `p1`'s `objectEnv`. The next two sections show how `class`
builds a `staticEnv` and how `new` builds an `objectEnv`.

## 2. ClassExp

### How it runs

```bash
plcc-rep ../../../obj-lessons/06_classexp
```

**Listing 2: A class sees its own statics and its superclass's**

```
% A class sees its own statics and its superclass's statics.
define A = class
    static x = 3
end
define B = class
    static y = 4
end
define C = class extends B
    static z = 5
end

<C>z            % 5
<C>y            % 4    C sees B's statics
<C>x            % no binding for x    C does not see A's statics
```

`C` sees its own static `z` and `B`'s static `y`, but not `A`'s static `x`.

**Listing 3: Setting a static through a subclass**

```
% Setting y through C changes B's y.
set <C>y = 40   % 40
<B>y            % 40
```

Setting `y` through `C` changes `B`'s `y`.

**Listing 4: A static skips an enclosing `let`**

```
% A static sees top-level definitions, but not an enclosing let.
define x = 1    % after <C>x above, or <C>x would find this x
define D =
    let
        x = 2
    in
        class
            static y = x
        end
<D>y            % 1    the top-level x, not the let's
```

`D`'s static `y` gets the top-level `x`, not the `x` of the `let` around the
class.

### The model

**Figure 2: A class's statics extend its superclass's statics**\
![](images/after-define-C.png)

Each class has a statics environment holding its static bindings. A class's
statics environment extends its superclass's: `C`'s extends `B`'s. A class
without `extends` has a statics environment that extends `init`, the
top-level environment. Each environment points up to the one it extends, so
the arrows form a *chain*.

Looking up a name in a class searches its chain, from the bottom up. In
Listings 2 and 3:

* `<C>z` finds `z` in `C`'s statics.
* `<C>y` doesn't find `y` in `C`'s statics, so it moves up to `B`'s and finds
  it there. `set <C>y = 40` changes that same binding, so `<B>y` is `40`.
* `<C>x` searches `C`'s statics, then `B`'s, then `init`. `A`'s statics are
  not in the chain. (`x` is not in `init` yet: Listing 4 defines the top-level
  `x` later.)

A static's expression is evaluated in its class's statics environment. When
the expression is a `proc`, its `ProcVal` captures that environment:

**Figure 3: A static procedure captures its class's statics environment**\
![](images/after-define-A-static-procvals.png)

Each static's `ProcVal` points to `A`'s statics environment. So static
functions can call themselves and each other, and can use the statics of
superclasses.

### The code

`grammar.plcc`, lines 111, 113–114 and 117–119:

```
<ClassDecl>      ::= CLASS <Ext> <Statics> <Fields> <Methods> END
<Ext:Ext1>       ::= EXTENDS <Exp>
<Ext:Ext0>       ::=
<Statics>        **= STATIC <SYMBOL> EQUALS <Exp>
<Fields>         **= FIELD <SYMBOL>
<Methods>        **= METHOD <SYMBOL> EQUALS <Proc>
```

* Lines 113–114: `extends` and its expression are optional.

`ClassExp.eval` passes the work to `ClassDecl.eval` (`spec.plcc`, line 754).
`ClassDecl.eval`, lines 767–769:

```python
def eval(self, env):
    superClass = self.ext.toClassVal(env)
    return StdClass(env, superClass, self.statics, self.fields, self.methods)
```

* Line 768 gets the superclass from `Ext`.
* Line 769 builds the `StdClass`, passing `env`, the environment the `class`
  expression is evaluated in.

With `extends`, `Ext1` (lines 791–793):

```python
def toClassVal(self, env):
    v = self.exp.eval(env)
    return v.classVal()
```

* Line 792 evaluates the expression after `extends`; line 793 requires a
  class.

Without `extends`, `Ext0` (lines 785–786):

```python
def toClassVal(self, env):
    return EnvClass.envClass()
```

* Line 786 always returns an `EnvClass`, wherever the class is written.

An `EnvClass` is a stand-in superclass (lines 389–397):

```python
    def envClass():
        from Program import Program
        return EnvClass(Program.env)

    def __init__(self, env):
        self.staticEnv = env  # the environment inherited by all subclasses

    def env(self):
        return self.staticEnv
```

* Line 391: its environment is `Program.env`, the top-level environment,
  `init`.
* Line 397: `env()` returns it. So a class without `extends` has `init` as
  `superClass.env()`, and `A` and `B` in Figure 2 point straight up to
  `init`. Figure 2 has no box for `EnvClass`.

The `StdClass` constructor (lines 426–449) builds the statics environment:

```python
    def __init__(self, localEnv, superClass, statics, fields, methods):
        # localEnv    the environment where this class is created
        # superClass  an EnvClass (top-level) or a StdClass, from ClassExp
        # statics     static variable definitions
        # fields      field declarations
        # methods     method definitions
        self.superClass = superClass
        self.fields = fields
        self.methods = methods
        # this class's static environment extends the superclass environment
        staticEnv = superClass.env()
        self.staticBindings = Bindings()  # all statics go here
        staticEnv = staticEnv.extendEnvRef(self.staticBindings)
        self.staticEnv = staticEnv
        # initially create bindings for these static symbols ...
        ref = ValRef(ObjectVal(localEnv))
        staticEnv.add(Binding("!@", ref))  # not a var
        staticEnv.add(Binding("myclass", ValRef(self)))
        staticEnv.add(Binding("superclass", ValRef(superClass)))
        # The static RHS expressions are evaluated in the modified
        # staticEnv that includes the bindings for !@, myclass, superclass.
        # New static bindings are added as they are created, as in
        # top-level defines.
        statics.addStaticBindings(staticEnv)
```

* Lines 436–439 build each statics environment in Figure 2: the
  superclass's environment (line 436), extended with a new, empty set of
  bindings (lines 437–438).
* Lines 433–434 only save the fields and methods; `new` uses them.
* Lines 441–444 bind `!@`, `myclass` and `superclass` in every class's
  statics. Figures 2–7 leave them out.
* Line 449 fills in the statics, with `Statics.addStaticBindings` (lines
  814–817):

```python
def addStaticBindings(self, env):
    for sym, e in zip(self.symbolList, self.expList):
        val = e.eval(env)
        env.add(Binding(sym.lexeme, ValRef(val)))
```

* Line 816 evaluates each static's expression in the statics environment, so
  it sees the statics before it and the superclass's.
* Line 817 adds the binding, in order, like a top-level `define`.

### Why `<D>y` is 1

In Listing 4, `D`'s class has no `extends`, so its superclass is an `EnvClass` and its
statics environment extends `init` (lines 786, 391, 436). The `static y = x`
expression is evaluated in that statics environment (line 816). The chain
goes from `D`'s statics straight to `init`, where `x` is 1.

The `let` is never in the chain: the chain is built only from
`superClass.env()`, and a `let` is not a class.

## 3. NewExp

### How it runs

```bash
plcc-rep ../../../obj-lessons/07_newexp
```

**Listing 5: An object of `B` has `A`'s members and `B`'s**

```
% An object of B has A's members and B's members.
define A = class
    static x = 3
    field y
    method f = proc() v          % a method in A tries to use B's field
end
define B = class extends A
    static u = 5
    field v
    method g = proc() +(u, x)    % a method in B uses B's and A's statics
end

define b = new B
define b2 = new B
```

`b` and `b2` are two objects of `B`.

**Listing 6: Each object has its own fields**

```
% Fields: each object has its own.
set <b>y = 1    % 1
<b2>y           % nil
```

Each object has its own fields, including the ones it gets from `A`.

**Listing 7: A static is shared by every object and the class**

```
% Statics: one binding, shared by every object and the class.
set <b>x = 30   % 30
<b2>x           % 30
<A>x            % 30
```

A static has one binding, shared by the class and all its objects.

**Listing 8: What a method in each class can see**

```
% A method in B sees A's members; a method in A does not see B's.
.<b>g()         % 35
.<b>f()         % no binding for v
```

`g`, from `B`, can use `B`'s static `u` and `A`'s static `x`: 5 + 30 = 35.
`f`, from `A`, cannot use `B`'s field `v`, though `b` has one.

### The model

Start with one class: two objects of an `A` like Listing 5's.

**Figure 4: Each object has its own fields; statics are shared**\
![](images/after-define-a2.png)

Each object has its own chain, so `a` and `a2` each have their own `y`. But
each object's statics environment points to the *same* bindings as `A`'s
statics environment: there is one `x`, shared by `A`, `a` and `a2`.

Now add a subclass. `b` is an object of `B`, as in Listing 5.

**Figure 5: An object has one part for each class**\
![](images/after-define-b.png)

An object has one *part* for each class in its class's chain, plus a root
part: `b::Root`, then `b::A`, then `b::B`, from the top down. Each class's
part is a statics environment, a fields environment, and a methods
environment. The object's parts form its *object chain*, on the left; the
classes keep their own *statics chain*, on the right.

* Each `new B` builds new fields environments, so `b2` has its own `y` and
  `set <b>y = 1` leaves `<b2>y` as `nil` (Listing 6).
* `b::A`'s statics environment shares `A`'s static bindings, as in Figure 4. So
  `set <b>x = 30` changes the one `x` that `b2` and `A` also see (Listing 7).

The same environments again, plus the values that point to them:

**Figure 6: Classes and objects point to environments**\
![](images/after-define-b-values.png)

`b` is bound to `b:ObjectVal`, whose `objectEnv` is the bottom environment of
`b::B`. So `<b>y` searches from there up: `b::B`'s methods, fields and statics,
then `b::A`'s methods and fields, where it finds `y`. Each class is a
`StdClass` whose `staticEnv` is its statics environment; `A`'s `superClass` is
the `EnvClass` from section 2.

The same environments again, plus the methods' `ProcVal`s:

**Figure 7: A method sees its own part and the parts above it**\
![](images/after-define-b-method-procvals.png)

Each method's `ProcVal` captures the methods environment of its own part. For
the calls in Listing 8:

* `g`'s environment is the bottom of `b::B`. Its chain has `u` in `b::B`'s
  statics and `x` in `b::A`'s statics, so `.<b>g()` is 5 + 30 = 35.
* `f`'s environment is the bottom of `b::A`. Its chain goes up from there:
  `b::A`, then `b::Root`, then `init`. `v` is in `b::B`, below, so `.<b>f()`
  has no binding for `v`, even though `f` is part of the same object.

Figures 2–7 leave out some names that every object and class has. Figure 8
draws them, for three empty classes:

**Figure 8: Names every class and object has**\
![](images/after-define-c-predefined.png)

Each part's fields bind `this`, `super` and `self`, and each class's statics
bind `myclass` and `superclass`. *Reserved words and dynamic dispatch* explains them.

### The code

`grammar.plcc`, line 96:

```
<Exp:NewExp>     ::= NEW <Exp>
```

`NewExp.eval` (`spec.plcc`, lines 873–881):

```python
def eval(self, env):
    # get the class from which this object will be created
    val = self.exp.eval(env)
    # create a reference to a dummy value (nil)
    objRef = ValRef(Val.nil())
    # let the class create the object
    objectVal = val.makeObject(objRef)
    # set the reference to the newly created object
    return objRef.setRef(objectVal)
```

* Line 875 evaluates the class.
* Line 877 makes `objRef`, a reference to `nil` for now. It is what `self`
  is bound to.
* Line 879 asks the class to make the object.
* Line 881 sets `objRef` to the new object.

`StdClass.makeObject` (lines 454–483) builds one part and returns its
`ObjectVal`:

```python
    def makeObject(self, objRef):
        # create the parent object first (recursively)
        parent = self.superClass.makeObject(objRef)

        # this object's environment extends the parent object's environment
        env = parent.objectEnv

        # add this class's static bindings (including myclass, etc)
        env = env.extendEnvRef(self.staticBindings)

        # the fields come next
        fieldBindings = Bindings()
        env = env.extendEnvRef(fieldBindings)
        # bind all of this object's instance fields to nil
        self.fields.addFieldBindings(fieldBindings)

        # bind all this object's methods as in letrec
        env = self.methods.addMethodBindings(env)

        # create the object
        objectVal = ObjectVal(env)

        # bind 'super' field to the parent object
        fieldBindings.add(Binding("super", ValRef(parent)))
        # bind 'self' field to the base object being created
        # (to speed up lookups)
        fieldBindings.add(Binding("self", objRef))  # deep
        # bind 'this' field to this object environment
        fieldBindings.add(Binding("this", ValRef(objectVal)))  # shallow
        return objectVal
```

Line by line, against Figure 5:

* Line 456 builds the parts above first. For `new B`, `B`'s superclass `A`
  builds `b::A`, whose superclass, an `EnvClass`, builds `b::Root`.
* Line 459 starts from the bottom of the part above.
* Line 462 is the statics environment. It extends the chain with the class's
  own `staticBindings`, not a copy: that is why a static is shared.
* Lines 465–468 are the fields environment. `Bindings()` is new on every
  `new`: that is why fields are not shared. Line 468 binds each field to
  `nil`.
* Line 471 is the methods environment.
* Line 474 makes the part's `ObjectVal`, pointing to the bottom of the part.

* Lines 476–482 bind `super`, `self` and `this` in the fields.

The root part comes from `EnvClass.makeObject` (lines 402–409):

```python
    def makeObject(self, objRef):
        # start with the static environment of this class
        env = self.staticEnv
        # add the field binding 'self' to refer to the base object (deep)
        fieldBindings = Bindings()
        env = env.extendEnvRef(fieldBindings)  # this object's environment
        fieldBindings.add(Binding("self", objRef))  # deep
        return ObjectVal(env)
```

* Line 404 starts from `init`, the `EnvClass`'s environment.
* Lines 406–408 make one environment, binding only `self`.

`Methods.addMethodBindings` (lines 858–862):

```python
def addMethodBindings(self, env):
    if len(self.symbolList) == 0:
        return env
    expList = [ProcExp(p) for p in self.procList]
    return LetDecls(self.symbolList, expList).addLetrecBindings(env)
```

* Line 862 binds the methods as in `letrec`, so each method's `ProcVal`
  captures the methods environment, and methods can call themselves and each
  other.

This is why `.<b>f()` fails. `A`'s part is built first (line 456), so when
`A`'s methods are bound, the chain ends at `b::A`'s fields. `B`'s part, with
`v`, does not exist yet, and it is added below `b::A`, never above it.
