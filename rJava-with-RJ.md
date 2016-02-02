## Requirements / Installation

The rJava package must be available at startup of the R (in the regular R search path).

After the installation or update of the rJava package, it is required to restart R.


## Notes on rJava functions

#### `.jinit`

`jinit` returns 1 because the Java VM is already running ("existing"). See docu:
> .. and positive values signify partially successful initilization (i.e. the VM is up, but parameters or class path could not be set due to an _existing_ or incompatible VM)

#### `.jclassPath`

If rJava is not yet fully initialized (before `.jinit`), `.jclassPath` does not return the actual class path entries.