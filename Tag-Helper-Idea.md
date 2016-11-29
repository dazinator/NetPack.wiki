NetPack is a file processing engine. 
It will process various files and produce new output files.
This lets you define minification and combination of js or CSS files etc.
However in the case of js / CSS files, what you are left with are files that you must then include on your page somehow (I.e via a script or link tag).

When defining a pipeline, allow it to be given a name.
When adding a pipe to the pipeline, allow it to be given a name.
The pipe will track its inputs and outputs files.

This will then make it possible to create a taghelper that can render either the inputs or outputs of any particular pipe.

```
<JsScriptInclude pipeline="default" pipe="bundlejs" target="output" </JsScriptInclude>

```

By default the outputs of the specified pipe will be used.

However you may wish to target the inputs. For example in development mode, rather than including the processed file of a combination step (I.e the bundled file) you may instead wish to include the input files to that step - I.e the individual scripts before combination has occurred. The taghelper will allow you to specify this

```
target=inputs
```