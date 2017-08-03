# Interface NavigableMap

A SortedSet extended with navigation methods reporting closest matches for given search targets. 

This interface is a member of the [TypeScript Collections Framework](https://github.com/larrydiamond/typescriptcollectionsframework).

This interface should be familiar to Java developers who have used the NavigableMap interface in its Collections Framework.

## Interfaces extended:
SortedMap

## Implemented by:
[TreeMap](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/TreeMap)

## Methods:
firstEntry(): MapEntry<K,V)   
Returns a key-value mapping associated with the least key in this map, or null if the map is empty.