Welcome to the Crystal Edge wiki, a wiki for a small light-weight static website engine
written in PHP! This wiki explains how to use Crystal Edge.

### Key concepts

Even though Crystal Edge is a small PHP library, it introduces some key concepts:

#### Extract interface

Extract – an interface which responsible for extracting data from a source like 
file system, data base, cache, array or from whatever source your want to extract 
the data.
  
There's `FileSystemExtract` implementation provided with Crystal Edge.

#### Export interface

Export – an interface which responsible for exporting site to some destination 
like file system, ZIP archive, single PHP file or to whatever you want your 
site to export.
  
There's `FileSystemExport` implementation provided with Crystal Edge.

You can also pass a `Logger` implementation to `export` method to get 
logging of the exporting process.

#### Site class

Site – a class which stores extracted data and provide filter mechanism which 
allows you to manipulate extracted data in any way you want.
  
With filters you can change your data anyway you want, i.e.: 

* Remapping paths
* Creating URL aliases
* Inject additional data from configs
* Passing the content through Markdown (or any document preprocessors)
* Adding Front Matter support
* Creating RSS feed out of posts
* Implementing "published" mechanism
* Adding 404 page
* Process your pages with any template engine (or even with PHP)
* Adding paginated pages, etc.
  
Even though I can go on and on, you probably get the idea that there's countless 
possibilities since your dealing with arrays and raw data that you can manipulate 
in any way you want.