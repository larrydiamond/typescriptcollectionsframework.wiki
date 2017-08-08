# Interface List

An ordered collection.  The user of this interface has precise control over where in the list each element is inserted. The user can access elements by their integer index (position in the list), and search for elements in the list.
Unlike sets, lists typically allow duplicate elements.  Lists are zero based.

Many of the methods of this interface accept number values for integer offsets into this list.   Only integer offsets are valid, the behavior of using non-integer values with this interface is not currently defined.

This interface is a member of the [TypeScript Collections Framework](https://github.com/larrydiamond/typescriptcollectionsframework).

This interface should be familiar to Java developers who have used the List interface in its Collections Framework.

## Interfaces extended:
Collection

## Implemented by:
[ArrayList](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/ArrayList)
[LinkedList](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/LinkedList)

## Methods:
get(index:number):T  
Returns the element at the specified position in this list.

set(index:number, element:T):T  
Replaces the element at the specified position in this list with the specified element (optional operation).

