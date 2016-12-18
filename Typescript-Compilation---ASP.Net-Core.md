# Runtime Typescript Compilation - ASP.Net Core

This following is recommended when using NetPack to handle your typescript compilation at application runtime.

Open your project file, and add:

```
<TypeScriptCompileBlocked>true</TypeScriptCompileBlocked>
```
to the first `<PropertyGroup>` element in the `.csproj` file.

Now, when building or saving typescript files in your project (when not using a `tsconfig`) - you will notice that no `.js` files will be produced. This is what you want when relying on `NetPack` to do the compilation at runtime instead.

## If the above doesn't work

Then try also adding the following `TypeScriptEnabled` property underneath the targets import for `DotNet.Web\Microsoft.DotNet.Web.targets`:

```

 <Import Project="$(VSToolsPath)\DotNet.Web\Microsoft.DotNet.Web.targets" Condition="'$(VSToolsPath)' != ''" />
  <PropertyGroup>
    <TypeScriptEnabled>false</TypeScriptEnabled>
  </PropertyGroup>

```

as ([discussed here](https://github.com/Microsoft/TypeScript/issues/2294)). 


In your `startup` class:

```csharp
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();
            services.AddNetPack();
        }

```

Now, given you have some typescript files in your project - I have put mine under a "ts" folder:

```
wwwroot
  ts
    Another.ts
    Greeter.ts
```

You can then set up the following file processing to compile them, and bundle the resulting js files into a single script.

```csharp

public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
  app.UseStaticFiles();
 
  app.UseFileProcessing(a =>
            {
                // determines the `IFileProvider` that will be used to resolve input files.
                a.WithHostingEnvironmentWebrootProvider() 
                    // Simple processor, that compiles typescript files.
                    .AddTypeScriptPipe(input =>
                    {
                        input.Include("ts/*.ts");
                    }, options =>
                    {
                        // configure various typescript compilation options here..
                        //  options.InlineSourceMap = true;
                        //  options.Module = ModuleKind.Amd;
                    })
                    // Another processor that targets ts/*js files, and combines them into a single bundle file.
                    .AddJsCombinePipe(input =>
                    {
                        input.Include("ts/*.js");
                    }, () => "bundle.js")
                    .ServeOutputAsStaticFiles("netpack") // makes all output files servable under the specified base request path.
                    .Watch(); // Will detect changes to input files, and re-process automatically.
            });

}

```

In the above example, 

When you change or add a file that matches the glob: `ts/*.ts` --> The typescript processor will compile the file/s to '.js` files which are saved in memory.

This then results in a new bundle file being generated, because files that match the glob "ts/*.js" have changed (i.e the generated files), which triggers the `JsCombine` step - producing a new `bundle.js` file (again in memory).

The `.ServeOutputAsStaticFiles("netpack")` line means that all the files that have been output to the InMemory directory will be served to the browser under a base request path of `/netpack`. Therefore if browse to the path `/netpack/bundle.js` in your browser then you will see the latest bundle file.
