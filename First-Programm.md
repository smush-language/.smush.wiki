# Your First Program

Minimal program:

```smush
fn main(): Void => {
    println("Hello from .smush")
}
```

Run it:

```powershell
smushc hello.smush
```

Add a typed helper:

```smush
fn add(a: Int, b: Int): Int => a + b

fn main(): Void => {
    println(add(2, 3))
}
```

Key points:

- `main` is the normal entrypoint
- explicit return types are supported
- source execution still goes through semantic analysis, IR, optimization, and bytecode
