Welcome to the Crystal Edge wiki, the wiki for a small light-weight static website engine
written in PHP! This wiki is about Crystal Edge.

If you're a pro or experienced programmer, you're probably doesn't need this wiki. Go 
ahead and dive into source code, there's not much of the code, maximum 200 lines of 
code (and that's including the commenta that are probably out weighting the actual 
source code).

### Key concepts

#### Extracter

Extract is an interface which responsible for extracting data from a source like 
file system, data base, cache, array or from whatever source your want to extract 
the data.

It's passed to the `Site` upon initiation to get the data, but later on it's no 
use for the `Site`. In theory, Extract interface is useless, it was probably better 
if I just wrote few functions to extract data and pass the output array to the 
`Site` instance directly, but this way the contract is forced, so there's less 
possibilities to get wrong data type.
  
There's `FileSystemExtract` implementation provided with Crystal Edge.

#### Exporter

Export is an interface which responsible for exporting site to some destination 
like file system, ZIP archive, single PHP file or to whatever you want your 
site to export.

You should initiate an implementation of exporter with `Site` instance. 
There's `FileSystemExport` implementation provided with Crystal Edge.

You can also pass a `Logger` implementation to `export` method to get 
logging of the exporting process.

#### Website container

`Site` is a class which stores extracted data and provide plugin mechanism which 
allows you to manipulate extracted data in any way you want.
  
With plugins you can change your data anyway you want, i.e.: 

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

You can organize your plugins in the following manners:

1. One plugin with lots of processing inside (like a mod pack)
2. Lots of plugins which responsible for doing their own things (more modular)

That's not only ways you can organize your plugins, these are the obvious ones.