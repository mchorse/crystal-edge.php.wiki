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
Mind that #1 is tending to be way more efficient since you're doing only one 
loop, instead of N loops from your N attached plugins.