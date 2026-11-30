# CS351 - Assignment a7

## Purpose

`OBJ` adds classes and objects to the languages you have built all term, and it
builds them out of things you already know: environments, bindings, and
procedures. In this assignment you use `OBJ` the way you would use any
object-oriented language, then explain its behavior in terms of how it is
built: which chain a lookup walks, which part of an object it starts in, and
where it stops.

The skill that matters here is reading an `OBJ` program and saying what it
prints **and why**, without running it first. The questions are short
programs, and in several of them, guessing from Python or Java gives the
wrong answer.

### Reading

There is no textbook chapter for `OBJ`. Use the materials from class:

- **`obj-lessons`** (`begin obj-lessons`): the programs we ran in class.
- **How classes and objects are built** (`begin obj-handout-classes`).
- **Reserved words and dynamic dispatch** (`begin obj-handout-dispatch`).

**The `languages` sandbox** (`begin languages`) has `OBJ`, ready to run. If
your copy has no `OBJ` directory, run `begin -f languages` to get a fresh one.

### What you will be able to do

1. **Use `OBJ`.** Predict what a program with statics, fields, methods,
   inheritance, and overriding prints.

2. **Explain a lookup.** Say which chain a name is looked up in, where the
   lookup starts, and where it stops or fails.

3. **Use the reserved words.** Reach a name that a closer binding hides,
   with `this`, `self`, `super`, `myclass`, `superclass`, or `!@`.

4. **Explain dynamic dispatch.** Say which method a call finds, and change a
   call so a subclass's override is used.

### The core concepts

- **A static belongs to the class.** There is one binding, shared by the class
  and every object of it. **A field belongs to an object.** Each object has
  its own.

- **`<e1>e2` evaluates `e2` in the environment of the class or object that
  `e1` gives.** `<p>x` reads `x` in `p`. `.<p>f()` looks up `f` in `p`, then
  calls it.

- **A class's statics extend its superclass's statics**, making a chain. A
  name used in a static is looked up along that chain, then at the top level.
  A class is never in the chain of a class it does not extend, and an
  enclosing `let` is never in the chain.

- **An object has one part per class in its chain**, plus a root. Each part
  has its own fields and methods, and sees its class's statics. A method sees
  its own part and the parts above it, **never the parts below it**.

- **Each reserved word is a binding** to a class or an object, so `<...>`
  works on it. `this` is the method's own part, `super` the part above it,
  and `self` the bottom part, the whole object. `myclass` is the class's
  statics, `superclass` the superclass's statics, and `!@` the environment
  where the class is written.

- **Which method a call finds depends on where the lookup starts.** A plain
  call, `.f()`, starts in the method's own part. A call through `self`,
  `.<self>f()`, starts at the bottom, so it finds the most specific
  override. That is **dynamic dispatch**.

## How to do this assignment

**Your answers go in this file.** Every question has one or more `ANSWER`
blocks that look like this:

````
```
Replace this line with your answer.
```
````

Replace that line with your answer and leave the fences around it alone.

**Predict first, then run.** Write the prediction down before you run
anything. Then run it and say whether you were right. The prediction is where
the learning is. The run is only the check. A wrong prediction followed by an
honest correction is a complete answer.

**Every program is a file in this directory**, `src/a7/`. To run one, go to
`OBJ` and give `plcc-rep` the file:

```bash
cd ../languages/OBJ/python      # from src/a7/
plcc-rep ../../../a7/q1.obj
```

It prints the result of every line, including the name for each `define`.
A line that fails prints a message such as `no binding for x`, and the run
continues with the next line.

**The solutions are released with this assignment.** Get them with
`begin a7-sol`. Work
each question before you open them. The solutions explain the answers in
terms of the core concepts, and they are most useful once you have an answer
of your own to check.

Scoring uses [GRADING.md](../../GRADING.md), three criteria, nine points. This
is the last assignment of the term, so it is graded for completeness: see
*The last assignment of the term* in `GRADING.md`. There are no drawings in
this assignment.

When you are done, run `save` from anywhere in your repository. **Your work is
not submitted until `save` has run.** It is safe to run as often as you like.


## QUESTION 1 — Using OBJ

Read `q1.obj`. It has a class `Account` and a subclass `Savings`.

**(a)** Predict what each of the last seven lines prints, from `.<a>deposit(20)`
to `.<s>report()`. Then run `q1.obj` and check.

**(b)** For each line you got wrong, say in one sentence what you missed. If
you got them all, explain why `<s>opened` and `<Account>opened` print the same
number but `<a>balance` and `<s>balance` do not.

**(c)** `report` calls `.<self>fee()`. Why do `.<a>report()` and
`.<s>report()` subtract different fees, when `report` is written only once?

### ANSWER — Question 1

```
Replace this line with your answer.
```


## QUESTION 2 — How classes and objects are built

Read `q2.obj`. Its last seven lines are lookups whose answers depend on how
`class` and `new` build their chains.

**(a)** Predict what each of the last seven lines prints. Some print
`no binding for ...`. Then run `q2.obj` and check.

**(b)** For each line, say in words which chain the lookup walks and where it
stops. For example: "`<Square>sides` starts in `Square`'s statics and finds
`sides` there, so it never reaches `Shape`'s `sides`."

**(c)** `Triangle` is written inside a `let` that binds `base` to `3`. Why does
`<Triangle>size` not use that `base`?

### ANSWER — Question 2

```
Replace this line with your answer.
```


## QUESTION 3 — The reserved words

Each of `q3a.obj` to `q3f.obj` has one line marked by a comment that tells you
how to change it. Each change uses one reserved word, named at the top of the
file. Do not change anything else.

For **each** file:

1. Run it as it is, and record what it prints.
2. Make the change, then predict what it prints now.
3. Run it again, and say whether you were right.
4. Say in one sentence what the reserved word is bound to, and why the plain
   name finds the wrong binding.

Both `q3c.obj` and `q3d.obj` set a field `x` from a parameter `x`. Say why
the two need different reserved words.

### ANSWER — Question 3

```
Replace this line with your answer.
```


## QUESTION 4 — Dynamic dispatch

Read `q4.obj`. Three classes each define `rate`: `Director` extends
`Manager`, which extends `Employee`. `pay`, `double`, and `doubleUp` each call
`rate` a different way.

**(a)** Predict what each of the last five lines prints. Then run `q4.obj` and
check. For each line, say which part of the object the lookup of `rate`
starts in, and which class's `rate` it finds.

### ANSWER — (a)

```
Replace this line with your answer.
```

**(b)** Change only the body of `pay`, as its comment says, so that `pay`
uses the most specific `rate` of whatever object it is called on: `Director`'s
for `d`, `Manager`'s for `m`. Do not change `Manager` or `Director`. Give the
line you wrote, predict what the last five lines print now, and run it.

`double` is written in `Manager` and calls `rate` through `this`. Why does
`.<d>double()` not use `Director`'s `rate`?

### ANSWER — (b)

```
Replace this line with your answer.
```


## Before you run `save`

- [ ] Every `ANSWER` block has an answer in it. An unanswered block reads as
      skipped work under **Completeness**.
- [ ] Question 3 covers all six files, each with its four pieces.
- [ ] `q3a.obj` to `q3f.obj` and `q4.obj` have your changes in them.
- [ ] You ran `save`. **Nothing is submitted until you have**, and it is safe
      to run as often as you like.

`plcc-ng/` directories are build caches. Leaving them in place costs you
nothing.
