1. The [] trap. indexOf uses count and at. Say someone changed it to return index_[name];.
What would your program do when a user types a name that is not in the network? Be specific
about what happens to index_.

    If I used index_[name] and a name taht does not exist was entered, the name would automatically be added to
the hash table with value 0. This increases the size of index_ and causes an issue. The program will mistake the 
new name for the person at vertex 0. 


2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network.
   Which one does your program print? Explain why, using what you know about addEdge and
   BFS.

   It prints Kai -> Luz -> Milo -> Nia, with three degrees of seperation. Since addEdge() adds new neighbors
to the front of the adjacency list, Luz is visited before Jade. BFS uses a FIFO queue and records the parent
of each vertex. The luz path is discovered first so thats the path that gets printed. 

3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network
   where DFS would print a longer path.

   It uses BFS since it searches level by level which makes sure the shortest path is found first. An 
example could be a network having the paths A->B->C->D and A->E->D, the first path with three degrees
of separation is found with DFS. 

4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation?
   Your load looks up two names in index for every FRIENDS line. With P people and F friend-
   ships, what is the Big O of load on average? What would it be if every name landed in the
   same bucket?

   The time complexity of degreeOfSeparation is O(v+e). On average, the hash table operations in load()
takes O(p+f) because inserting and looking up names takes O(1). If every name landed in the same bucket,
each lookup could take O(p). 

5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is
   the same about them, and what is different? Why is adj sized to capacity and not to the
   number of friendships?

   Both are double pointers that store array pointers. The difference is that choices points to individual 
scenes, while each pointer in adj_ points to the beginning of the friends linked list. adj is sized to capacity
because each possible vertex needs its own spot, regardless of the friendships. 

6. Your network. Describe your network in two or three sentences. Run all three questions
   on it. What did the program tell you that you did not expect?

   I based my network is based off the TV show glee and it has 15 friendships and characters. 
I separated the characters into two friend groups, the new Directions and the Warblers. The program
found eight degrees of separation between Rachel and Quinn, suggested Mercedes as a friend for Rachel
since they share mutuals.