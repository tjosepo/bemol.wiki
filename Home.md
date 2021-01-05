# Documentation

## Getting started

Add the dependency:

#### .NET CLI

```
dotnet add package Bemol --version 0.1.3
```

#### .csproj

```xml
<ItemGroup>
    <PackageReference Include="Bemol" Version="0.1.3" />
</ItemGroup>
```

Start coding:

```cs
using Bemol;

class HelloWorld {
    static void Main() {
        App app = new App().Start(7000);
        app.Get("/", (ctx) => ctx.Result("Hello World!"));
    }
}
```

You can run the development server with:

```
dotnet watch run
```

## Handlers

### Before handlers

Before-handlers are matched before every request.

```cs
app.Before(ctx => {
    // runs before all requests
});
app.Before("/path/*", ctx => {
    // runs before request to /path/*
});
```

### Endpoint handlers

Endpoint-handlers are matched in the order they are defined.

```cs
app.Get("/", ctx => {
    // some code
    ctx.Json(object));
});

app.Post("/", ctx => {
    // some code
    ctx.Status(201));
});
```

Handler paths can include path-parameters. These are available via `ctx.PathParam("key")`:

```cs
app.Get("/hello/:name", ctx => {
    ctx.Result("Hello: " + ctx.PathParam("name"));
});
```

Handler-paths can also include wildcard parameters, which are like unnamed path-parameters:

```cs
app.Get("/hello/*", ctx => {
    // capture all request to sub-paths of /hello/
});
```

### After handlers

After-handlers run after every request (even if an exception occurred).

```cs
app.After(ctx => {
    // run after all requests
});

app.After("/path/*", ctx => {
    // runs after request to /path/*
});
```

### Context (ctx)

The ``Context`` object provides you with everything you need to handle a http-request.

```cs
// Request methods
ctx.Body()                              // get body as string
ctx.BodyAsBytes()                       // get body as bytes
ctx.BodyAsClass<T>()                    // get body as class
ctx.UploadedFile(name)                  // get uploaded file by name
ctx.FormParam(key)                      // get form parameter
ctx.FormParam(key, default)             // get form parameter (or default value)
ctx.FormParam()                         // get form parameter collection
ctx.PathParam(key)                      // get path parameter
ctx.ContentLength()                     // get request content length
ctx.ContentType()                       // get request content type
ctx.Cookie(name)                        // get request cookie
ctx.Header(header)                      // get request header
ctx.Header()                            // get request header collection
ctx.Ip()                                // get request ip address
ctx.Method()                            // get request method
ctx.Path()                              // get request path
ctx.QueryString()                       // get query string
ctx.UserAgent()                         // get user agent

// Response methods
ctx.Result(resultString)                // set a string result that will be sent to the client
ctx.ResultString()                      // get the string result that will be sent to the client
ctx.Result(byteArray)                   // set a byte[] result that will be sent to the client
ctx.ResultBytes()                       // get the byte[] result that will be sent to the client
ctx.ResultStream()                      // get the stream that will be sent to the client
ctx.ContentType(contentType)            // set the response content type
ctx.Header(name, value)                 // set a response header
ctx.Status(statusCode)                  // set response status
ctx.Status()                            // get response status
ctx.Cookie(name, value)                 // set cookie by name and value
ctx.Cookie(cookie)                      // set cookie
ctx.RemoveCookie(name)                  // remove cookie
ctx.Html(html)                          // call Result(string).ContentType("text/html")
ctx.Json(obj)                           // call Result(JsonSerializer.Serialize(obj)).ContentType("application/json")
ctx.Render(filePath, model)             // call Html(BemolRenderer.Render(filePath, model))
```

## Error Mapping

All handlers (before, endpoint, after) can throw `HttpException` (and any subclass of `HttpException`). The `app.Error()` method gives you a way to handle those:

```cs
app.Error(404, ctx => {
    ctx.Result("Generic 404 message");
});
```

## Configuration

You can pass a config object when creating a new instance of `App`. The below snippets shows all the available config options:

```cs
App(config => {
    config.PublicFolder = publicFolder              // public folder used to serve static files (default is "/public")
    config.ContextPath = contextPath                // context path for the http server (default is "/")
    condig.DefaultContentType = contentType         // content type to use if no content type is set (default is "text/plain")
    config.IgnoreTrailingSlashes = true/false       // default is true
    condig.EnableCorsForAllOrigins = true/false     // enable cors for all origins

    // DotLiquid
    config.ResourcesFolder = resourcesFolder        // resources folder for DotLiquid (default is "/resources")
    config.PartialsFolder = partialsFolder          // partials folder for DotLiquid (default is "/partials")
})
```

### Static Files

To include static files in your build:

#### .csproj

```xml
<ItemGroup> 
  <Watch Include="public/**" />
  <None Include="public/**"> 
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory> 
  </None> 
</ItemGroup>
````

Static resource handling is done after endpoint matching, meaning your self-defined endpoints have higher priority. The process looks like this:

```
before handlers
endpoint handler
if no endpoint handler found
    static file handler
    if no static file found
        response is 404
after handlers
```

If you do ``config.PublicFolder = "/public"``. Your ``index.html`` file at ``/public/index.html`` will be available at ``http://{host}:{port}/index.html`` and ``http://{host}:{port}/``.