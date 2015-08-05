This project provides compile-time support for pure (const) C# functions. A pure function has no side-effects.

Annotating a method with the Const attribute declares it as a pure function. The diagnostics in this project will then report on any side-effects.

* **CConst1**: A pure function may not contain an assignment to a non-local variable.
    ```c#
    using FonsDijkstra.CConst;
    
    class C
    {
        int i;
        
        [Const]
        int f()
        {
            i = 3; // diagnostic CConst1 will be reported
            return i;
        }
    }
    ```
* **CConst2**: a pure function may not call a non-pure function
    ```c#
    using FonsDijkstra.CConst;
    
    class C
    {
        int i;
        
        [Const]
        int f()
        {
            g(); // diagnostic CConst2 will be reported
            return i;
        }

        void g()
        {
            i = 3;
        }
    }
    ```
* **CConst51**: An interface implementation of a pure function must be a pure function itself.
    ```c#
    interface I
    {
        [Const]
        bool f();
    }

    class C : I
    {
        public bool f() // diagnostic CConst51 is reported
        {
            return false;
        }
    }
    ```

