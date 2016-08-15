Extract is an interface which responsible for extracting data from a source like 
file system, data base, cache, array or from whatever source your want to extract 
the data.

It's passed to the `Site` upon initiation to get the data, but later on it's no 
use for the `Site`. In theory, Extract interface is useless, it was probably better 
if I just wrote few functions to extract data and pass the output array to the 
`Site` instance directly, but this way the contract is forced, so there's less 
possibilities to get wrong data type.
  
There's `FileSystemExtract` implementation provided with Crystal Edge.