Redesign based on new InMemoryFileProvider and desire to watch intermediate outputs.


The Pipeline is a chain of Steps where each step processes some inputs and produces some outputs.

In VCurrent, all outputs of previous steps are available as inputs to the current step, and the current step can filter for particular input files, like just ".js" or just ".css" if it wants to.

The inputs can be watched() so that when an input changes, the whole pipleine is re-flushed.

However current limitations are:

1. You can't pass a step just a subset of inputs (based on a glob pattern for example)
2. Outputs of a step cannot be "watched", so cannot trigger just dependent steps.


In VNext:

When adding a step to the pipeline, you'll be able to pass a glob pattern which will specify the file dependencies that the step has (i.e the files it will target / process) 

When calling watch() on the pipeline, each step will watch the files it targets (it's input files), and these files can be existing files, or the outputs from a step. When a watch event is triggered, the step will process the latest files, and produce updated outputs. This in turn may trigger other steps that are dependent upon those outputs.

This means rather than each step in the pipepline processing in series, i.e step A --> step B --> step C, instead of that each step will process when its dependencies (the files it targets) are modified due to their change token being signalled. This means the concept of a pipeline in the traditional sense is diminished.


To achieve this:

The pipeline will sit on a CompositeFileProvider which wraps a user specified FileProvider (i.e for the environment - like the Hosting Environments ContentRoot provider) and an InMemoryFileProvider.

The InMemoryFileProvider will be wrapping an `IDirectory`

When a step / pipe is added to the Pipeline, the inputs for the step will be specified in terms of a pattern.
Examples of patterns:

- "*.js"
- "**/*.css"
- "somefolder/somefile.css"


The step / pipe will process the files that match the pattern. It can do this by requesting the files from the CompositeFileProvider. 

When the step outputs a new file (i.e the processed file) - it will add the file to the `IDirectory`. Because the `InMemoryFileProvider` wraps the IDirectory, this means the new file is also obtainable by querying the CompositeFileProvider - which means the outputs are also visible to all other steps.

When `Watch()` is called, a step will watch the input pattern (via the composite file provider) and re0trigger processing when the change token is trigerred.

This will allow steps to fire based on a dependency chain, rather than the order in which you add a step to a pipeline.

Therefore the word / concept of a pipeline should probably be retired from netpack. Not sure what a suitable replacement would be.

Lastly, NetPack will expose the InMemoryFileProvider (this is the file provider that just wraps the processed output files),so that this FileProvider can be added to the Environments WebRoot FileProvider. This will allow asp.net static files middleware to server the output files from memory.

