Export is an interface which responsible for exporting site to some destination 
like file system, ZIP archive, single PHP file or to whatever you want your 
site to export.

You should initiate an implementation of exporter with `Site` instance. 
There's `FileSystemExport` implementation provided with Crystal Edge.

You can also pass a `Logger` implementation to `export` method to get 
logging of the exporting process.