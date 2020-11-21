# Documentation

## Getting started
Start coding:
```cs
using Bemol;

public class HelloWorld {
    public static void Main() {
        App app = new Bemol.App().Start(7000);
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
    ctx.Json(object));
});

app.Post("/", (ctx) => {
    // some code
    ctx.Status(201));
});
```

Handler-paths can also include wildcard parameters, which are like unnamed path-parameters:

```cs
app.Get("/hello/*", (ctx) => {
    // capture all request to sub-paths of /hello/
});
```

### Context (ctx)

The ``Context`` object provides you with everything you need to handle a http-request.

```cs
// Request methods
ctx.Body()                              // get body as string
ctx.BodyAsClass<T>()                    // get body as class
ctx.Cookie(name)                        // get request cookie

// Response methods
ctx.Result(resultString)                // set a string result that will be sent to the client
ctx.ResultString()                      // get the string result that will be sent to the client
ctx.ContentType(contentType)            // set the response content type
ctx.Status(statusCode)                  // set response status
ctx.Status()                            // get response status
ctx.Cookie(name, value)                 // set cookie by name and value
ctx.Cookie(cookie)                      // set cookie
ctx.Html(html)                          // call Result(string).ContentType("text/html")
ctx.Json(obj)                           // call Result(JsonSerializer.Serialize(obj)).ContentType("application/json")
```

## Configuration

You can pass a config object when creating a new instance of Bemol.App. The below snippets shows all the available config options:
```cs
Bemol.App((config) => {
    contextPath = contextPath                // context path for the http server (default is "/")
    ignoreTrailingSlashes = true/false       // default is true
    enableCorsForAllOrigins = true/false     // enable cors for all origins
})
```