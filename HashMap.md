# Class HashMap

Hash table based implementation of the JMap interface. 

This class makes no guarantees as to the order of the map; in particular, it does not guarantee that the order will remain constant over time.  This implementation provides constant-time performance for the basic operations (get and put), assuming the hash function disperses the elements properly among the buckets.  (memo to self, how do you test for no guarantee of order and no guarantee that order will remain constant over time?)

An instance of HashMap has two parameters that affect its performance: initial capacity and load factor. The capacity is the number of buckets in the hash table, and the initial capacity is simply the capacity at the time the hash table is created. The load factor is a measure of how full the hash table is allowed to get before its capacity is automatically increased. When the number of entries in the hash table exceeds the product of the load factor and the current capacity, the hash table is rehashed (that is, internal data structures are rebuilt) so that the hash table has approximately twice the number of buckets.

As a general rule, the default load factor (.75) offers a good tradeoff between time and space costs. Higher values decrease the space overhead but increase the lookup cost (reflected in most of the operations of the HashMap class, including get and put). The expected number of entries in the map and its load factor should be taken into account when setting its initial capacity, so as to minimize the number of rehash operations. If the initial capacity is greater than the maximum number of entries divided by the load factor, no rehash operations will ever occur.

If many mappings are to be stored in a HashMap instance, creating it with a sufficiently large capacity will allow the mappings to be stored more efficiently than letting it perform automatic rehashing as needed to grow the table. Note that using many keys with the same hashCode() is a sure way to slow down performance of any hash table.

This class is a member of the [TypeScript Collections Framework](https://github.com/larrydiamond/typescriptcollectionsframework).

This class should be familiar to Java developers who have used the HashMap class in its Collections Framework.

# O notation 

| Access | Search | Insert | Delete
| --- | --- | --- | --- |
| O(1) | O(1) | O(1) | O(1) |

## Interfaces implemented:
JMap

## Methods:
get (key:K) : V    
Returns the value to which the specified key is mapped, or null if this map contains no mapping for the key.

put (key:K, value:V) : V    
Associates the specified value with the specified key in this map. If the map previously contained a mapping for the key, the old value is replaced.

size () : number   
Returns the number of key-value mappings in this map.

clear () : void
Removes all of the mappings from this map. The map will be empty after this call returns.
