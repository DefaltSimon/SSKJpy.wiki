###Welcome to the SSKJpy wiki!

Here I have documented all features for SSKJpy.

#####Requirements:
- BeautifulSoup4
- requests
  
We can initialize the search by doing:  
  
```search = SskjParser(keyword)```   
  
*keyword* (string) is what we're searching for.  
When initialize it, the keyword will get searched immediately (there is an exception but it will be explained later).  
&nbsp;

#####Things you can do
&nbsp;
######result()
    Returns a definition of a word (with attributes and the keyword itself)
    For example: tést  -a m (ẹ̑) 1. postopek za ugotavljanje določenih lastnosti, sposobnosti
  
######shortsum()
    Returns a short summary of a word.

    Example:
    keyword = "test"
    would return "postopek za ugotavljanje določenih lastnosti, sposobnosti, znanja koga, preizkus"
  
######resultattributes()
    Returns attributes of a word.
    Example for "test": -a m (ẹ̑)
  
######moredefinitions(number)
    Returns <number>-th definition found in dictionary (sorted by relevancy)

    Arguments:
    | number(int) - the consecutive number of a definition that you want

    Example:
    term = "test"; number = 2
    The result would be "testament", because this word is closest to 'test' (after the 'test' itself).
  **This is the only function that will search the website again, so keep in mind that it will be slower!**
  
######keyword()
    Returns the closest keyword.
    Sometimes the exact word can't be found in the dictionary, returning the closest word.
    In that case your initial keyword won't be correct. Use this to get the real keyword.
  
######terminology()
    Returns the terminology part of a definition.
  
######slang()
    Returns the slang part of a definition.