##SSKJpy Wiki!  

SSKJpy is a web scrapper that gets Slovenian definitions. It uses [sskj.si](http://sskj.si/).  
  
  
***
####1. SSKJParser  
To start, simply instantiate SSKJParser:  
##### `parser = SSKJParser()`  
  
Arguments:
- **max_cache_age** *(optional)* - how old the cache can be in seconds
  
---
  
You're now ready to get definitions:  
#####`definition = parser.get_definition(word)`  

Arguments:  
- **word** - a word you want the definition of  
- **allow_cache** *(optional)* - bool indicating if you want to check in cache before requesting the word again  

**Returns** : `Definition` object or `None` of there is no definition  

---
  
####2. Definition  
Definition is an object with all the information regarding the searched word.  
  
**Attributes:**
- **word** - the word you searched for  
- **keyword** - the closest (or same) word that was found in the dictionary  
- **summary** - the first definition of the word (the first element of **definitions**)  
- **definitions** - a list of all definitions  
- **attributes** - a string of words attributes  
- **terminology** - the words terminology  
- **slang** - the words slang  

*Definition* object also has a `_timestamp` object in float representing the time it was created.  