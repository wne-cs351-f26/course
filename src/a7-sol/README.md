# CS351 - Assignment a7: solutions

These are model answers for `a7`. Try each question yourself before you read
its answer here. Every output below was run in `OBJ`.

The `.obj` files in this directory are the programs with the changes from
Questions 3 and 4 made. To run one:

```bash
cd ../languages/OBJ/python      # from src/a7-sol/
plcc-rep ../../../a7-sol/q3a.obj
```


## QUESTION 1 — Using OBJ

**(a)**

```
.<a>deposit(20)     % 120
<a>balance          % 120
<s>balance          % 50
<Account>opened     % 2
<s>opened           % 2
.<a>report()        % 115
.<s>report()        % 50
```

**(b)** `opened` is a **static**: one binding, owned by `Account` and shared by
the class and every object, including objects of `Savings`. Each `init` adds 1
to that one binding, so after two objects it is 2 however you reach it.
`balance` is a **field**: each object has its own, so depositing into `a`
does not change `s`.

**(c)** Through `self`, the lookup of `fee` starts at the bottom of the object.
For `a`, the bottom is `Account`'s part, which finds `Account`'s `fee`, 5. For
`s`, the bottom is `Savings`'s part, which finds `Savings`'s `fee`, 0. The
code is written once in `Account` and works for every subclass. That is what
overriding is for.


## QUESTION 2 — How classes and objects are built

**(a)**

```
<Square>unit              % 7
<Square>radius            % no binding for radius
set <Square>unit = 10     % 10
<Shape>unit               % 10
<Triangle>size            % 7
<new Square>sides         % 4
.<new Square>getColor()   % no binding for color
```

**(b)**

- `<Square>unit` starts in `Square`'s statics, does not find `unit`, and finds
  it one step up, in `Shape`'s statics: 7, the value of the top-level `base`
  when `Shape` was defined.
- `<Square>radius` walks `Square`'s statics, `Shape`'s statics, and the top
  level, and fails. `Circle` has a `radius`, but `Square` does not extend
  `Circle`, so `Circle` is not in the chain.
- `set <Square>unit = 10` finds `unit` the same way, in `Shape`'s statics, and
  changes **that** binding. There is only one `unit`.
- `<Shape>unit` finds the same binding in `Shape`'s statics, now 10.
- `<Triangle>size` reads `size` in `Triangle`'s statics. Its value was
  computed when `Triangle` was defined, by looking up `base` from
  `Triangle`'s statics: up through `Shape`'s statics to the top level, where
  `base` is 7.
- `<new Square>sides` starts in the bottom part of a new `Square` object,
  which sees `Square`'s statics: 4. `Shape`'s `sides` is hidden by it.
- `.<new Square>getColor()` finds `getColor` in `Shape`'s part. A method sees
  its own part and the parts above it. `color` is a field of `Square`'s part,
  which is **below** `Shape`'s, so the lookup goes up from `Shape`'s part and
  fails.

**(c)** A class's statics extend its superclass's statics, and the top of the
chain is the top level. The `let` is where the class expression is written,
but it is not a class, so it is never in the chain. (`!@` is how a class
reaches it: see Question 3.)


## QUESTION 3 — The reserved words

| File | Before | Changed line | After |
| --- | --- | --- | --- |
| `q3a.obj` | `1` | `static y = <superclass>x` | `0` |
| `q3b.obj` | `10` | `method foo = proc(x) +(<myclass>x, x)` | `6` |
| `q3c.obj` | `9`, `nil`, `3` | `method foo = proc(x) set <this>x = x` | `9`, `9`, `3` |
| `q3d.obj` | `9`, `nil`, `3` | `method foo = proc(x) set <self>x = x` | `9`, `nil`, `9` |
| `q3e.obj` | `10` | `method foo = proc() .<super>bar(x)` | `25` |
| `q3f.obj` | `2` | `method foo = proc() +(<!@>x, x)` | `12` |

The `define` lines also print their names. They are left out above.

- **`superclass`** is bound to the superclass's statics, `A`'s. The plain `x`
  finds `B`'s own static first, because a class's statics come before its
  superclass's in the chain.
- **`myclass`** is bound to the class's own statics, `B`'s. Inside `foo`, the
  parameter `x` is the closest binding, so a plain `x` finds the parameter.
- **`this`** is bound to the method's own part of the object, `B`'s, where
  `foo` is written. The plain `x` on the left of `set` finds the parameter, so
  the starter set the parameter to itself and changed no field.
- **`self`** is bound to the bottom part of the object, `C`'s for a `C`
  object. Again the plain `x` finds the parameter.
- **`super`** is bound to the part above the method's own, `A`'s part of the
  object. A plain `.bar(x)` in `B` finds `B`'s `bar`, `+(5, 5)`. Through
  `super`, it finds `A`'s, `*(5, 5)`. The argument `x` is still `B`'s static,
  5.
- **`!@`** is bound to the environment where the class is written: inside the
  `let`, where `x` is 11. A plain `x` finds `B`'s static, 1.

**`this` and `self` in `q3c` and `q3d`.** A `C` object has a `B` part and a
`C` part, each with its own `x`. `foo` is written in `B`, so `this` is the `B`
part and sets the `x` that `getX` reads (9). `self` is the bottom, the `C`
part, and sets the `x` that `<c>x` reads (9), leaving `B`'s `x` `nil`. When
`foo` is called on a `B` object, the two would be the same part.


## QUESTION 4 — Dynamic dispatch

**(a)**

```
.<d>rate()          % 50
.<d>pay(2)          % 20
.<d>double()        % 60
.<d>doubleUp()      % 20
.<m>pay(2)          % 20
```

- `.<d>rate()` starts from the outside, at `d`'s bottom part, `Director`'s,
  and finds `Director`'s `rate`.
- `pay` is written in `Employee`, so its body runs in `Employee`'s part. The
  plain `.rate()` starts there and finds `Employee`'s `rate`, 10. A lookup only
  goes up, so it never reaches `Manager`'s or `Director`'s part.
- `double` is written in `Manager`, and `this` is `Manager`'s part, so the
  lookup finds `Manager`'s `rate`, 30. `Director`'s part is below it.
- `doubleUp` is also written in `Manager`, but `super` is the part above,
  `Employee`'s, so it finds `Employee`'s `rate`, 10.
- `.<m>pay(2)` runs `pay` in `m`'s `Employee` part: `Employee`'s `rate` again.

**(b)**

```
method pay = proc(h) *(h, .<self>rate())
```

```
.<d>rate()          % 50
.<d>pay(2)          % 100
.<d>double()        % 60
.<d>doubleUp()      % 20
.<m>pay(2)          % 60
```

`self` is the bottom part of whatever object `pay` is called on: `Director`'s
part for `d`, `Manager`'s for `m`. The lookup of `rate` starts there and finds
the most specific one. That is dynamic dispatch. To call a method that a
subclass may override, call it through `self`.

`.<d>double()` still uses `this`, which is `Manager`'s part, the part where
`double` is written. A lookup from there goes up, never down, so it finds
`Manager`'s `rate` whatever the object is. `this` is shallow and `self` is
deep.
