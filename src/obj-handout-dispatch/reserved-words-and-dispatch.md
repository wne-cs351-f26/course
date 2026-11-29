# Reserved words and dynamic dispatch

*How classes and objects are built* ended with names that every class and
object has: `this`, `super` and `self` in each part's fields, `myclass` and
`superclass` in each class's statics, and `!@`. This handout explains them,
then uses two of them, `this` and `self`, to explain polymorphism: which
field or method a lookup finds.

OBJ's `self` and `this` are not Java's `this` or Python's `self`. Read them
as this handout defines them. The last section, *OBJ, Java and Python*,
compares them.

For each construct below, the order is the same as before:

1. **How it runs**: a lesson program and its output.
2. **The model**: an environment diagram of what the program built.
3. **The code**: the `eval` that builds it.

Code excerpts are from `../languages/OBJ/python/spec.plcc` and
`../languages/OBJ/grammar.plcc`, with line numbers.

## A question to start

From `src/languages/OBJ/python`:

```bash
plcc-rep ../../../obj-lessons/05_overriding
```

`05_overriding` begins with Listing 1:

**Listing 1: `Bird` overrides `legs`**

```
% A subclass can override a method.
define Animal = class
    method legs = proc() 4
    method describe = proc() +(100, .<self>legs())   % how OBJ calls an overridable method
    method describe2 = proc() +(100, .legs())         % plain call, for contrast below
end

define Bird = class extends Animal
    method legs = proc() 2
end

define a = new Animal
define b = new Bird
```

`Bird` overrides `legs`. `describe` and `describe2` differ only in how they
call it.

It ends with Listing 2:

**Listing 2: A plain call ignores the override**

```
% OBJ surprise: the plain internal call .legs() ignores Bird's override.
.<b>describe2()     % 104
```

`b` is a `Bird`, so `legs` should be 2 and `describe2` should give 102. OBJ
gives 104. Section 3 explains why.

## 1. The reserved words

### How it runs

```bash
plcc-rep ../../../obj-lessons/08_deshadowing
```

**Listing 3: `this` reaches a field shadowed by a formal**

```
% Each reserved word is bound to an environment. Use it with <...>
% to reach a name that a closer binding shadows.

% this: the current part of the object.
% Reaches a field shadowed by a formal.
define P = class
    field x
    method setX = proc(x) set <this>x = x
end
define p = new P
.<p>setX(3)         % 3
<p>x                % 3
```

In `setX`, the formal `x` shadows the field `x`. `<this>x` reaches the field.

**Listing 4: `myclass` reaches a static shadowed by a field**

```
% myclass: the current class's statics.
% Reaches a static shadowed by a field.
define Q = class
    static n = 1
    field n
    method staticN = proc() <myclass>n
end
.<new Q>staticN()   % 1
```

In `staticN`, the field `n` shadows the static `n`. `<myclass>n` reaches the
static.

**Listing 5: `super` reaches a parent's field shadowed by the child's**

```
% super: the parent part of the object.
% Reaches a parent's field shadowed by the child's field.
define R = class
    field n
    method setR = proc() set n = 10
end
define S = class extends R
    field n
    method init = proc() { .setR() ; set n = 20 ; self }
    method parentN = proc() <super>n
end
define s = .<new S>init()
<s>n                % 20
.<s>parentN()       % 10
```

`s` has two fields named `n`: `R`'s, set to 10, and `S`'s, set to 20. In
`S`'s methods, `S`'s `n` shadows `R`'s. `<super>n` reaches `R`'s.

**Listing 6: `superclass` reaches a parent's static shadowed by the child's**

```
% superclass: the parent class's statics.
% Reaches a parent's static shadowed by the child's static.
define T = class
    static n = 1
end
define U = class extends T
    static n = 2
    static parentN = proc() <superclass>n
end
<U>n                % 2
.<U>parentN()       % 1
```

In `U`, its own static `n` shadows `T`'s. `<superclass>n` reaches `T`'s.

**Listing 7: `!@` reaches the `let` around a class**

```
% !@: the environment where the class is written.
% Reaches a let's x, which the class's statics skip.
define x = 1
define V =
    let
        x = 2
    in
        class
            static y = x
            static z = <!@>x
        end
<V>y                % 1
<V>z                % 2
```

`<V>y` is 1, not 2: a static's plain `x` skips the `let`, as `D`'s did in
*How classes and objects are built*. Figure 2 shows why. `<!@>x` reaches the
`let`'s `x`.

### The model

Figure 1 is Figure 8 of *How classes and objects are built*: three empty
classes and one object.

**Figure 1: Where each reserved word points**\
![](images/after-define-c-predefined.png)

Each reserved word is bound to a class or an object, so `<...>` works on it,
as `<p>x` and `<Counter>count` do. Its arrow says where a lookup through it
starts.

In each part's fields:

* `this` points to the part's own `ObjectVal`. In `c::A`, it is `c::A`'s.
* `super` points to the `ObjectVal` of the part above. In `c::A`, it is
  `c::Root`'s.
* `self` points to the bottom `ObjectVal`, `c:ObjectVal`, from every part,
  including `c::Root`.

In the bottom part, `c::C`, `this` and `self` point to the same `ObjectVal`.
They differ only in the parts above it.

In each class's statics:

* `myclass` points to the class's own `StdClass`.
* `superclass` points to its superclass: `B`'s points to `A:StdClass`, and
  `A`'s to the `:EnvClass`.

In Listings 3–6:

* `set <this>x = x` in `setX`: `this` is `p`'s part for `P`, whose
  environment holds the field `x`. The formal `x` is bound below the part, in
  the environment `setX`'s body runs in, so a search from `this` never sees
  it: `<this>x` is the field.
* `<myclass>n` in `staticN`: `myclass` is `Q`, whose environment is its
  statics. The field `n` is not in that chain.
* `<super>n` in `S`'s method `parentN`: `super` is `s`'s part for `R`. The search starts
  there, above `S`'s part, so it finds `R`'s `n`.
* `<superclass>n` in `U`'s static `parentN`: `superclass` is `T`, whose statics have
  `n` = 1.

`!@` is not in Figure 1. Figure 2 draws `V` from Listing 7, to compare it
with `superclass`:

**Figure 2: `superclass` and `!@` lead out of a class to different places**\
![](images/after-define-V-bang.png)

* A class's statics extend its superclass's statics, so a lookup from a
  static goes up through the superclass. `V` has no `extends`, so its
  superclass is the `:EnvClass`, whose environment is `init`, and `V`'s
  statics environment points straight up to `init`. Both `x` and
  `<superclass>x` find the top-level `x`, 1. The `let` is not in that chain.
* `!@` is bound to an `ObjectVal` around the environment the `class`
  expression was evaluated in. For `V`, that is the `let`'s environment,
  where `x` is 2.

`superclass` reaches the class the class extends; `!@` reaches the place
where the class is written. `V` is the same program shape as `D` in *How
classes and objects are built*: there `<D>y` was 1, and `<!@>x` is how a
static reaches the `let`.

### The code

A class is made by a `class` expression. `ClassExp.eval` (`spec.plcc`, lines
753–754) passes the work to `ClassDecl.eval` (lines 767–769), which finds
the superclass and calls the `StdClass` constructor, as in *How classes and
objects are built*:

```python
def eval(self, env):
    return self.classDecl.eval(env)
```

```python
def eval(self, env):
    superClass = self.ext.toClassVal(env)
    return StdClass(env, superClass, self.statics, self.fields, self.methods)
```

`env` on line 769 is the environment the `class` expression is evaluated in;
the constructor calls it `localEnv`.

The statics bindings are made in the `StdClass` constructor (lines 426–449):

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

Lines 441–444 bind three names in the class's statics environment, before
line 449 adds the class's own statics. So a static can use them, as
`parentN` in Listing 6 uses `superclass`.

* Line 441: `!@` is bound to a new `ObjectVal` around `localEnv`, the
  environment the `class` expression is evaluated in. This is the only use
  of `localEnv`.
* Line 443: `myclass` is bound to `self`, which here is Python's `self`: the
  `StdClass` being built.
* Line 444: `superclass` is bound to `superClass`: a `StdClass`, or an
  `EnvClass` for a class without `extends`.

An object is made by `new`. `NewExp.eval` (lines 873–881), as in *How
classes and objects are built*, makes a reference, `objRef`, and asks the
class to make the object:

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

The fields bindings are made in `StdClass.makeObject` (lines 454–483), called
on line 879. It builds one part of an object:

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

Lines 476–482 bind three names in the part's fields, after the part's
`ObjectVal` exists (line 474):

* Line 477: `super` is bound to `parent`, the `ObjectVal` of the part above,
  built on line 456.
* Line 480: `self` is bound to `objRef`, made on line 877. Section 2
  explains it.
* Line 482: `this` is bound to `objectVal`, this part's own `ObjectVal`.

The root part comes from `EnvClass.makeObject` (lines 402–409), which binds
only `self` (line 408):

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

A program cannot declare a static, field, method, formal or `let` variable
named `myclass`, `superclass`, `this`, `super` or `self`: `field self` gives `reserved ID: self`. The check
is `Reserved`, `spec.plcc` lines 513–537.

`!@` is not a `SYMBOL`, so a `VarExp` cannot look it up. `BangAtExp`
(`spec.plcc`, lines 934–937) does, in the current environment, just as a
`VarExp` would.

## 2. Polymorphism: deep `self` and shallow `this`

### How it runs

```bash
plcc-rep ../../../obj-lessons/09_this_vs_self
```

**Listing 8: `this` and `self` find different fields**

```
% this: the part of the object where the method is written (shallow).
% self: the whole object (deep).
define A = class
    field x
    method setX = proc(v) set x = v
    method thisX = proc() <this>x
    method selfX = proc() <self>x
    method getThis = proc() this
    method getSelf = proc() self
end
define B = class extends A
    field x
    method init = proc() { .setX(1) ; set x = 2 ; self }
    method onlyB = proc() 99
end

define b = .<new B>init()
.<b>thisX()         % 1    A's x
.<b>selfX()         % 2    B's x
```

`b` has two fields named `x`: `A`'s, set to 1, and `B`'s, set to 2.
`thisX` and `selfX` are both written in `A`. Through `this`, `thisX` finds
`A`'s `x`; through `self`, `selfX` finds `B`'s.

**Listing 9: Returning `this` returns only one part**

```
% Why init returns self: a method written in A that returns this
% returns only A's part, which has no onlyB.
define bThis = .<b>getThis()
define bSelf = .<b>getSelf()
.<bSelf>onlyB()     % 99
.<bThis>onlyB()     % no binding for onlyB
```

`getSelf` returns all of `b`. `getThis` returns only `A`'s part of `b`,
which cannot see `B`'s method `onlyB`.

### The model

In Figure 1, every `this` arrow ends in its own part, and every `self` arrow
ends at the bottom, `c:ObjectVal`. A lookup through `this` starts at the
bottom of the part where the method is written; a lookup through `self`
starts at the bottom of the whole object.

Listing 8's `b` is built like Figure 1's `c`, with two class parts instead of
three: `b`'s part for `B` at the bottom, with `B`'s `x` in its fields, and
`b`'s part for `A` above it, with `A`'s `x`. (Figure 1's classes have no
methods, so each part ends at its fields.)

`self` is bound *deep*: in every part, it is the whole object. `this` is
bound *shallow*: it is only the part where the method is written. Listing 8's
first two comments use the same words, and so does the code (lines 480 and
482).

* Through deep `self`, a lookup starts at the class the object was made from,
  so it finds that class's binding. Choosing by the class of the object, at
  run time, is *dynamic dispatch*.
* Through shallow `this`, a lookup starts at the class where the method is
  written, so it finds the same binding whatever the object's class: no
  dynamic dispatch.

Dynamic dispatch is what makes *polymorphism* work: code written once, in a
superclass, acts according to the class of each object it runs on.

In Java, dynamic dispatch applies only to methods. In a method written in
`A`, `this.x` is `A`'s `x`, even on an object of a subclass that declares its
own `x`. Python has nothing to choose: an object has only one attribute named
`x`. OBJ dispatches fields too: through `self`, `selfX` in Listing 8 finds
`B`'s `x`.

In Listing 8, `b` is an object of `B`:

* `thisX` is written in `A`, so its shallow `this` is `b`'s part for `A`. The
  search starts there and finds `A`'s `x`, 1: no dynamic dispatch.
* `selfX`'s deep `self` is the bottom, `b`'s part for `B`. The search starts
  there and finds `B`'s `x`, 2, before it reaches `A`'s: dynamic dispatch.
* In Listing 9, `getThis` returns `A`'s part. Its chain goes up from `A`'s part, and
  `onlyB` is below it.

That is why an `init` ends with `self`. `self` is the whole object whichever
class's method returns it. `this` is the whole object only in a method of the
bottom class: an `init` written in `B` that returns `this` works for
`new B`, but a subclass of `B` that inherits it gets back only its `B` part.

### The code

`this` and `self` differ in what they are bound to (lines 480 and 482,
quoted in section 1). `this` gets a new `ValRef` holding this part's
`ObjectVal`. `self` gets `objRef`, which `NewExp.eval` makes on line 877,
before any part exists.

`makeObject` passes the same `objRef` up to every part (line 456).
`val.makeObject` returns the bottom part's `ObjectVal`, and line 881 sets
`objRef` to it. So every part's `self` is one reference, and after `new` it
holds the bottom part.

## 3. Polymorphism: which method a call finds

### How it runs

```bash
plcc-rep ../../../obj-lessons/10_dynamic_dispatch
```

**Listing 10: Three ways to call `legs` from inside `Animal`**

```
% Which legs does each call find?
define Animal = class
    method legs = proc() 4
    method plain = proc() .legs()          % found from Animal's part
    method viaThis = proc() .<this>legs()  % same: this is Animal's part
    method viaSelf = proc() .<self>legs()  % found from the bottom part
end
define Bird = class extends Animal
    method legs = proc() 2
end
```

`Bird` overrides `legs`. `plain`, `viaThis` and `viaSelf` are written in
`Animal`, and each calls `legs` a different way.

**Listing 11: Which `legs` each call finds**

```
define b = new Bird
.<b>legs()          % 2    <b> is the bottom part, so outside calls dispatch
.<b>plain()         % 4
.<b>viaThis()       % 4
.<b>viaSelf()       % 2
```

Called from outside, `legs` is `Bird`'s. Called from inside `Animal`, it is
`Animal`'s, unless the call goes through `self`.

### The model

**Figure 3: A method's environment is in its own part; `self` is the bottom**\
![](images/after-define-b-dispatch.png)

Figure 3 draws `b` from Listing 11, made from the classes in Listing 10.

Every method in `b::Animal` has the same `env`: `b::Animal`'s methods
environment. A call looks `legs` up like any other name, and where the
search starts decides which `legs` it finds. For each call in Listing 11:

* `.<b>legs()` starts at `b:ObjectVal`'s environment, the bottom of
  `b::Bird`, and finds `Bird`'s `legs`: 2.
* `plain`'s body runs in an environment that extends `plain`'s `env`. `.legs()`
  searches from `b::Animal`'s methods up and finds `Animal`'s `legs`: 4.
  `Bird`'s `legs` is below, in `b::Bird`, and is never searched.
* `viaThis`'s `this` is `b::Animal`'s `ObjectVal`, whose environment is the
  same methods environment: 4.
* `viaSelf`'s `self` is `b:ObjectVal`, so the search starts at the bottom, as
  for `.<b>legs()`: 2.

This is the dynamic dispatch of section 2, for methods. The object's class is
at the bottom of its chain, so a search from the bottom finds the most
specific method. A call from outside dispatches, because `<b>` starts at the
bottom. A call from inside dispatches only through deep `<self>`. Through
shallow `<this>`, or as a plain call, it does not: a plain call finds the
method by where the call is written, static scoping, the same rule every
`proc` follows.

### The code

`grammar.plcc`, line 90:

```
<Exp:AppExp>     ::= DOT <Exp> LPAREN <Rands> RPAREN
```

`AppExp.eval` (`spec.plcc`, lines 679–682):

```python
def eval(self, env):
    v = self.exp.eval(env)
    args = self.rands.evalRands(env)
    return v.apply(args, env)
```

Line 680 finds the procedure: it evaluates the expression between the dot and
the parentheses. Line 682 applies it. Nothing here knows about classes or
objects. Which `legs` a call gets depends only on that expression and the
environment it is evaluated in.

Inside a method, that environment is in the method's own part. A method is a
`ProcVal` (lines 210–229):

```python
class ProcVal(Val):

    def __init__(self, formals, body, env):
        self.formals = formals
        self.body = body
        # Named procEnv, not env: Val declares an env() method (OBJ's
        # environment reflection, e.g. <f>x reads a closure's environment),
        # and an instance attribute named env would shadow it in Python.
        self.procEnv = env

    def apply(self, args, env):
        if len(self.formals.symbolList) != len(args):
            raise LanguageError("formals/args number mismatch")
        refList = Ref.valsToRefs(args)
        bindings = Bindings(self.formals.symbolList, refList)
        nenv = self.procEnv.extendEnvRef(bindings)
        return self.body.eval(nenv)

    def env(self):
        return self.procEnv
```

A method's `procEnv` (line 218; the `env` row in Figure 3) is its part's methods environment, set when
`makeObject` builds the part (line 471). `apply` runs the body in an
environment that extends `procEnv` (line 225), not the caller's `env`. So in
`plain`, `viaThis` and `viaSelf`, the current environment is in `b::Animal`,
wherever the call came from.

In `.legs()`, the expression is a `VarExp` (lines 619–620):

```python
def eval(self, env):
    return env.applyEnv(self.symbol.lexeme)
```

It looks `legs` up in the current environment, from `b::Animal` up, and finds
`Animal`'s `legs`: static scoping, as for any `proc`, and no dynamic
dispatch.

In `.<self>legs()`, the expression is an `EnvExp` (lines 903–905):

```python
def eval(self, env):
    v = self.vExp.eval(env)
    return self.eExp.eval(v.env())
```

This is where dynamic dispatch happens, in two steps:

* Line 904 evaluates `vExp`, the expression between `<` and `>`. In
  `viaSelf` (Listing 10), that is OBJ's `self`, a `VarExp`, evaluated in the
  current environment. The current environment is in `b::Animal`, so the
  lookup finds `self` in `b::Animal`'s fields. But `self` is bound deep: its
  value is `b:ObjectVal`, the bottom part of `b`, not `b::Animal`'s part.
* Line 905 evaluates `eExp`, which is `legs`, in `v.env()`: the environment
  of that bottom part, the bottom of `b::Bird` in Figure 3. The search starts
  at the most specific part, so it finds the most specific `legs`: `Bird`'s.

`.<this>legs()` runs the same two lines, but `this` is bound shallow. Line
904 gives `b::Animal`'s `ObjectVal`, line 905 searches from `b::Animal`, and
the call finds `Animal`'s `legs`.

So `<self>` is what makes a call dispatch: it starts the lookup at the bottom
of the object, whatever class the call is written in.

## The answer

`describe2` (Listing 1) is `plain` (Listing 10): its `.legs()` is a plain call, so it finds `Animal`'s
`legs` from `Animal`'s part, and `.<b>describe2()` is 100 + 4 = 104.

`describe` is `viaSelf`: `.<self>legs()` searches from the bottom, so for `b`
it finds `Bird`'s `legs`, and `.<b>describe()` is 102. To call a method that a
subclass may override, call it through `self`.

## OBJ, Java and Python

Each row is a method written in a class `A`, run on an object of a subclass
`B`. `B` overrides `A`'s method `legs`, and both classes declare a field `x`.

| | OBJ | Java | Python |
| --- | --- | --- | --- |
| The whole object | `self` (deep) | `this` | `self` |
| Only `A`'s part of the object | `this` (shallow) | none | none |
| `A`'s superclass's part | `super` | `super` | `super()` |
| `legs` through the whole object | `.<self>legs()`: `B`'s | `this.legs()`: `B`'s | `self.legs()`: `B`'s |
| A plain call, `legs()` | `.legs()`: `A`'s | `legs()`: `B`'s, same as `this.legs()` | error: write `self.legs()` |
| The field `x` | `<this>x`: `A`'s; `<self>x`: `B`'s | `this.x`: `A`'s | `self.x`: the object has one `x` |

In short:

* Java's `this` acts like OBJ's `self` for methods and like OBJ's `this` for
  fields.
* Python's `self` acts like OBJ's `self`, and a Python object has only one
  field of each name.
* Of the three, only OBJ has a plain call that does not dispatch. That is
  `describe2`'s
  surprise.
