This project provides compile-time support for pure (const) C# functions. A pure function has no side-effects.

Annotating a method with the Const attribute declares it as a pure function. The diagnostics in this project will then report on any side-effects.

* Const1: a pure function may not contain an assignment to a non-local variable::

    class C
    {
    }

* Const2


