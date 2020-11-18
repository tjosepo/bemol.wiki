# Documentation

## Getting started
Start coding:
```cs
using Bemol;

public class HelloWorld {
    public static void Main() {
        App app = new Bemol.App().Start();
        app.Get("/", (ctx) => ctx.Result("Hello World!"));
    }
}
```

## Handlers

### Endpoint handlers

Endpoint-handlers are matched in the order they are defined.

```cs
app.Get("/", (ctx) => {
    // some code
    ctx.Result(string));
});

```

### Context (ctx)

The ``Context`` object provides you with everything you need to handle a http-request.

```cs
// Response methods
ctx.Result(resultString)                // set a string result that will be sent to the client
```