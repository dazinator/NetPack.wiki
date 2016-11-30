A pipeline in NetPack is a collection of pipes, where each pipe can process some inputs and produce some outputs.

A pipeline has an In Memory directory which each Pipe can output files into.
A pipeline has an InMemoryFileProvider which can be used to request any files from the In Memory directory.

A pipeline has an Input IFileProvider which is used to gather any required input files for each pipe. The InputFileProvider is a composite of a user supplied IFileProvider (i.e for the environment) plus the `InMemoryFileProvider` of the pipeline.
This allows pipes to access / process input files that not only come from the environments IFileProvider, but also might be output from other pipes in the pipeline.

A pipeline can be Watched() and the Watcher will watch all inputs for all Pipes in the pipeline, by calling Watch() on the InputFileProvider. When a change is detected for an input to a pipe, the LastChanged datetime against the inputs of that pipe is incremented. There is a background task that monitors pipes that have updated inputs, and this task will asynchronously re-process those pipes.