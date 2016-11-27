Redesign based on new InMemoryFileProvider and desire to watch intermediate outputs.


The current Pipeline concept is just a sequence of pipes / Steps where each pipe / step processes some inputs and produces some outputs. The outputs that the pipe passes on are available as inputs to the next pipe.

In VCurrent, a pipe has to be careful not to block certain inputs from passing through, as otherwise they wont be visible to other pipes further on in the sequence. This is a pain if you have pipes that are only interested in a subset of the input files. For example, you might have a pipe that minifies js files, and a pipe that minifies css files, then a pipe that combines the js files. The first pipe only wants to target js files, but it has to also allow other input through like css, because it doesn't know what pipes might need those files further on. This is smelly.

In VCurrent, inputs can be watched() so that when an input changes, the whole pipleine is re-flushed. This can mean a lot of unnecessary processing if only one css file was tweaked, then the whole pipeline re-processes which may mean re-minifying js files, combining js files etc etc.

Limitations include:

1. You can't tell a pipe just to process a subset of inputs (based on a glob pattern for example)
2. The outputs of a pipe cannot be "watched", so cannot trigger any onwards processing based on if they change.


In VNext:

When adding a step, you'll be able to pass a glob pattern which will specify the file dependencies that the step has (i.e the files it will target / process) 

When calling watch() on the pipeline, each step will watch the files it targets (it's input files) via a glob pattern, and these globs can match pre-existing files, or outputs produced from steps. When a filepath being watched is changed in any way, it will trigger the step to re-process based on the latest files, and produce updated outputs. This in turn may trigger other steps that are dependent upon those outputs.

This means rather than each step in the pipepline processing in series, i.e step A --> step B --> step C, instead of that each step will process when its dependencies (the files it targets) are modified due to their change tokens being signalled. This means the concept of a pipeline in the traditional sense is diminished and instead you have more of a dependency tree, where files changing cause only particular steps to re-process.


To achieve this:

The "pipeline" (now using that word lighlty) will sit on a `CompositeFileProvider` which wraps a user provided `FileProvider` (i.e for the environment - like the Hosting Environments ContentRoot provider) and an `InMemoryFileProvider`.

The InMemoryFileProvider will be wrapping an `IDirectory`

```
CompositeFileProvider
   Environment.ContentFileProvider
   InMemoryFileProvider
       IDirectory
```

When a step / pipe is added to the Pipeline, the inputs for the step will be specified in terms of a pattern.
Examples of patterns:

- "*.js"
- "**/*.css"
- "somefolder/somefile.css"


The step / pipe will process the files that match the pattern. It can do this by requesting the files from the `CompositeFileProvider`. 

When the step outputs a new file (i.e the processed file) - it will add the file to the `IDirectory`, which means the file becomes visible to the `InMemoryFileProvider` (which will also fire appropriate change tokens) as that wraps the IDirectory, this means the new file is now also obtainable for all other processing steps, as they can get the new file by querying the CompositeFileProvider.

When `Watch()` is called, a step will watch the input pattern (via the composite file provider) and re-process when the change token is trig-erred. It will also re-watch using the same pattern, as change tokens expire once signalled so need to be re-obtained.

This will allow processing steps to fire based on a dependency chain, rather than sequence in which you add the step to a pipeline.

Therefore the word / concept of a pipeline should probably be retired from netpack. Not sure what a suitable replacement word would be.

Lastly, NetPack will expose the `InMemoryFileProvider` (this is the file provider that just wraps the processed output files),so that this FileProvider can be added to the Environments WebRoot FileProvider. This is what will allow asp.net static files middleware to serve the output files.


## API

```

 var contentPipeline = app.UseFileProcessing(processorBuilder =>
             {
                 processorBuilder
                        .AddTypeScriptPipe(
                            input=>
                            {
                               input.Include("wwwroot/*.ts");
                            },
                            tsConfig =>
                            {
                               tsConfig.Target = TypeScriptPipeOptions.ScriptTarget.Es5;
                               tsConfig.Module = TypeScriptPipeOptions.ModuleKind.CommonJs;
                               tsConfig.NoImplicitAny = true;
                               tsConfig.RemoveComments = false;
                               tsConfig.SourceMap = true;
                            })                        
                     
             })
             .ConfigureWebRootProvider(netPackFileProvider => { return new RequestPathFileProvider(netPackFileProvider, "netpackfiles") }); // Sets the IHostingEnvironment.WebRootFileProvider to one that wraps the NetPack FileProvider but prepends file subpaths with "netpackfiles". So the requests for processed files should start with /netpackfiles/

```


