Welcome to the Typescript Collections Framework wiki!

The goal of this project is to provide Java developers now using AngularJS a similar set of Collections that we all had when coding in Java.   The goal is to provide a better set of classes and to integrate in with AngularJS and TypeScript.

We made an awesome simple demo project, and it's available at https://github.com/larrydiamond/typescriptcollectionsframeworktutorial

This generic collection framework supports TypeScript classes and native JavaScript types.   Classes do not need to implement any particular method or methods to fully work with this Framework.

# O notation for each class

| Class | Access | Search | Insert | Delete
| --- | --- | --- | --- | --- |
| ArrayList [TypeDoc](https://larrydiamond.github.io/typescriptcollectionsframework/typedoc/classes/_arraylist_.arraylist.html) [Tutorial](https://github.com/larrydiamond/typescriptcollectionsframeworktutorial/blob/master/arraylist.ts) | O(1) | O(n) | O(1) | O(n) |
| LinkedList [TypeDoc](https://larrydiamond.github.io/typescriptcollectionsframework/typedoc/classes/_linkedlist_.linkedlist.html) [Tutorial](https://github.com/larrydiamond/typescriptcollectionsframeworktutorial/blob/master/linkedlist.ts) | O(n) | O(n) | O(n) | O(n) |
| TreeSet/TreeMap | O(log(n)) | O(log(n)) | O(log(n)) | O(log(n)) |
| SkipListSet/SkipListMap | O(log(n)) | O(log(n)) | O(log(n)) | O(log(n)) |
| HashSet [TypeDoc](https://larrydiamond.github.io/typescriptcollectionsframework/typedoc/classes/_hashset_.hashset.html) [Tutorial](https://github.com/larrydiamond/typescriptcollectionsframeworktutorial/blob/master/hashset.ts) /HashMap | O(1) | O(1) | O(1) | O(1) |
| LinkedHashSet/LinkedHashMap | O(1) | O(1) | O(1) | O(1) |
| NavigableHashSet/NavigableHashMap | O(1) | O(1) | O(1) | O(1) |

