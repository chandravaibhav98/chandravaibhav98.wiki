repo : https://github.com/chandravaibhav98/Master-the-Coding-Interview---Data-Structures---Algorithms




Data Structures
* Arrays
* Hash Tables 
* Linked Lists : (Singly Linked List, Doubly Linked List)
* Stacks + Queues
* Trees : Binary Trees, AVL Trees + Red Black Trees, Binary Heaps, Trie
> * Graphs
> `// Arrays
>   // lookup - O(1)
>   // insert - O(n)
>   // delete - O(n)

> const strings = ['a', 'b', 'c', 'd', 'e'];

> // push - O(1)
> strings.push('e');

> //pop - O(1)
> strings.pop();

> //unshift - O(n)
> strings.unshift('x');

> //splice - O(n)
> strings.splice(2, 0, 'alien');
> console.log(strings);

> // Static & Dynamic Arrays
> // Static Arrays are fixed in size & Dynamic arrays work under the hood,
> // Dynamic Arrays copy the array and allocate more memory to it and place it back


> // Implementing  Array
> class MyArray {
>   constructor() {
>     this.length = 0;
>     this.data = {};
>   }

>   get(index) {
>     return this.data[index]
>   }

>   push(item) {
>     this.data[this.length] = item;
>     this.length++;
>     return this.length;
>   }

>   pop() {
>     const lastItem = this.data[this.length - 1];
>     delete this.data[this.length - 1];
>     this.length--;
>     return lastItem;
>   }

>   delete(index) {
>     const item = this.data[index];
>     this.shiftItems(index);
>   }

>   shiftItems() {
>     for (let i = index; i < this.length - 1; i++)
>     {
>       this.data[i] = this.data[i + 1];
>     }
>     delete this.data[this.length - 1];
>     this.length--;
>   }
> }

> const newArray = new MyArray();
> newArray.push('hi');
> newArray.push('!');
> newArray.pop();
> console.log(newArray);`
Algorithms
* Recursion
* Sorting
* Searching : BFS, DFS
* Dynamic Programming