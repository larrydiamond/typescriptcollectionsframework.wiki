# Class TreeMap

A binary tree based [NavigableMap](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/NavigableMap) implementation.   The map is sorted based on the Comparator provided at map creation time.   

At some point the implementation will be changed to a Red Black tree or similar implementation to improve performance.   

This class is a member of the [TypeScript Collections Framework](https://github.com/larrydiamond/typescriptcollectionsframework).

This class should be familiar to Java developers who have used the TreeMap class in its Collections Framework.

# O notation 

| Access | Search | Insert | Delete
| --- | --- | --- | --- |
| O(log(n)) | O(log(n)) | O(log(n)) | O(log(n)) |

## Interfaces implemented:
[NavigableMap](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/NavigableMap)

## Methods:
clear () : void   
Removes all of the mappings from this map. The map will be empty after this call returns.

comparator () : Comparator<K>   
Returns the comparator used to order the keys in this map

size () : number   
Returns the number of key-value mappings in this map.

put (key:K, value:V) : V    
Associates the specified value with the specified key in this map. If the map previously contained a mapping for the key, the old value is replaced.

containsKey (key:K) : boolean    
Returns true if this map contains a mapping for the specified key.   This method uses the comparator for the map to find the specified key

get (key:K) : V    
Returns the value to which the specified key is mapped, or null if this map contains no mapping for the key.

remove (key:K) : V      
Removes the mapping for this key from this TreeMap if present.

ceilingEntry (key:K) : MapEntry<K,V>     
Returns a key-value mapping associated with the least key greater than or equal to the given key, or null if there is no such key.

ceilingKey (key:K) : K      
Returns the least key greater than or equal to the given key, or null if there is no such key.

firstKey () : K     
Returns the first (lowest) key currently in this map.

firstEntry () : MapEntry<K,V>     
Returns a key-value mapping associated with the least key in this map, or null if the map is empty.

lastKey () : K     
Returns the last (highest) key currently in this map.

lastEntry () : MapEntry<K,V>     
Returns a key-value mapping associated with the least key in this map, or null if the map is empty.
