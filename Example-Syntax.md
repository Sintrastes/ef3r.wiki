Although ef3r is intended to be primarily a novel runtime showcasing various experimental functionality, to make it easier to interact with that runtime, we also define a basic language that compiles to ef3r bytecode.

This has yet to be implemented, but here are some ideas for what a potential syntax for this language could look like:

# Potential Syntax

Basically the syntax is OCaml / Rust / Kotlin inspired:

```
let basic_test = {
    print_ln("Hello, world!")

    let (node, on_update) = new_node(Int, 0)

    assert(node.value == 0)

    on_update(1)

    assert(node.value == 1)
}

let test_2 = {
    let (node, set_node) = new_node(Int, 0)

    assert(node.value == 0)

    let task = launch {
        delay(100)
        on_update(1)
    }

    task.await()

    assert(node.value == 1)
}
```