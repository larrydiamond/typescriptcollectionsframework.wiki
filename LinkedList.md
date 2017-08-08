# Class LinkedList<T>

Doubly-linked list implementation of the [List](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/List) interface. 

Many of the methods of this class accept number values for integer offsets into this list.   Only integer offsets are valid, the behavior of using non-integer values with this class is not currently defined.

This class is a member of the [TypeScript Collections Framework](https://github.com/larrydiamond/typescriptcollectionsframework).

This class should be familiar to Java developers who have used the LinkedList class in its Collections Framework.

# O notation 

| Access | Search | Insert | Delete
| --- | --- | --- | --- |
| O(n) or O(1) | O(n) | O(n) or O(1) | O(n) or O(1) |


## Interfaces implemented:
[List](https://github.com/larrydiamond/typescriptcollectionsframework/wiki/List), Iterable<T>

## Methods:
add (t:T) : boolean  
Appends the specified element to the end of this list

addElement (index:number, t:T) : void  
Inserts the specified element at the specified position in this list. Shifts the element currently at that position (if any) and any subsequent elements to the right (adds one to their indices).

addAll (c:Collection<T>, index?:number) : boolean  
Inserts all of the elements in the specified collection into this list, starting at the specified position. Shifts the element currently at that position (if any) and any subsequent elements to the right (increases their indices). The new elements will appear in the list in the order that they are returned by the specified collection's iterator.

remove (index:number) : T  
Removes the element at the specified position in this list. Shifts any subsequent elements to the left (subtracts one from their indices).

clear () : void  
Removes all of the elements from this list. The list will be empty after this call returns.

get(index:number) : T  
Returns the element at the specified position in this list.

indexOf (t:T) : number  
Returns the index of the first occurrence of the specified element in this list, or -1 if this list does not contain the element.

contains (t:T) : boolean  
Returns true if this list contains the specified element.

removeElement (t:T) : boolean  
Removes the first occurrence of the specified element from this list, if it is present. If the list does not contain the element, it is unchanged. More formally, removes the element with the lowest index i such that (o==null ? get(i)==null : o.equals(get(i))) (if such an element exists). Returns true if this list contained the specified element (or equivalently, if this list changed as a result of the call).

removeAll (c:Collection<T>) : boolean  
Removes from this list all of its elements that are contained in the specified collection.

isEmpty () : boolean  
Returns true if this list contains no elements.

set(index:number, element:T) : T  
Replaces the element at the specified position in this list with the specified element.

equals (t:any) : boolean   

size () : number  
Returns the number of elements in this list.


