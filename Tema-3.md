

11marzo

Abstract Data Types:

 -Thinking in ADTs we have:
 *lists
 *Queues
 *Sets
 *Graphs
 
 -ADTs have ops like
 -add 
 -remove 
 -contain

How can we implement ADT in Java?
-Classes can be used to implement ADTs because they allow to hide the implementation details
-Doing ops in the ADTs is just calling methods of the class.

Which ops should be inside an ADT?

*ARRAYS:*
 - They have limited extent.
 - There is no keyword with which

HOW TO DECLARE:
int[] a;
int a[];

int[] a = new int[10];
int[] b = {5, 4, 2, 1};

13marzo - continuacion 

Array limitations:
Changing size of an array is expensive
 -creates a new array
 -copying the data from the old array into the new array of the new size

The data in the array are next to each sequentially in memory
 -inserting an item inside the array requires shifting some other data in this array

*MATRIX*
 It can be thought as a two-dimensional array or an array of arrays.
 
*LINKED-LISTS*
 -A linear data structure where each element(node) is a separate  object and not necessarily adjacent in memory.
 -A dynamic data structure.
  *The number of nodes is not fixed.
  *A list can grow and shrink on demand.
  *Any application which has to deal with an unknown number of objects will need to use a linked list.

 -A node contains a data field that is a reference to another node. This is how the nodes are linked
 -So each node holds is composed if data and a reference to another node in the list.
 -The last node of the list "points" to null in the node reference field

29 abr
se reanuda el curso de manera virtual debido al coronacaos

se explican diferentes medidas a tomar para la reanudacion del curso y de que manera se va a manejar

en resumen la clase tuvo dos actividades y se repasaron conceptos principales del curso.

6 may

Why do we need modeling?
 -It makes easier the communication, control of the system's architecture and to understand the system.
 - class diagram 