##SSKJpy Wiki 

A web scrapper that gets Slovenian definitions. It uses [sskj.si](http://sskj.si/).  
  
  
***
####1. SSKJParser  
To begin, simply instantiate SSKJParser:  
##### `parser = SSKJParser()`  
  
Arguments:
- **max_cache_age** *(optional)* - how old the cache can be in seconds  
- **max_definitions** *(optional)* - how many definitions can be put into a `Definition`  
  
---
  
You're now ready to get definitions:  
#####`definition = parser.get_definition(word)`  

Arguments:  
- **word** - a word you want the definition of  
- **allow_cache** *(optional)* - bool indicating if you want to check in cache before requesting the word again  
- **store_in_cache** *(optional)* - bool indicating if you want to store the definition in the cache  

**Returns** : `Definition` object  
**Raises** : `NotFound` if there is no definition of that word

---
  
####2. Definition  
Definition a class with all the information regarding the searched word.  
  
**Attributes:**
- **base_word** - the word you searched for  
- **keyword** - the closest (or same) word that was found in the dictionary  
- **summary** - the first definition of the word (the first element of **definitions**)  
- **definition** - alias for `summary`  
- **definitions** - a list of all definitions  
- **attributes** - a string of words attributes  
- **terminology** - the words terminology  
- **slang** - the words slang  

*Definition* instance also has a `_timestamp` object of type float representing the time it was created. (used for caching)  