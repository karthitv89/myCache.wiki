Welcome to the myCache wiki!

Functionalities:
This application created with the intention of providing basic caching functionalities. We can use String keys, while we can use any type of objects as value in this cache. Using this application we can
Create Cache with given size
Insert values in the cache
Get cached information from the cache
Delete one particular cache entry
Delete all cache entries


Data Structure Used:
I have used Least Recent Used(LRU) cache mechanism to achieve the Caching. To create this cache, I used a HashMap and Doubly Linked List(DLL).
Cache key is stored in the HashMap key. 
Value of a particular HashMap key is node of the DLL. That is, whenever we insert a cache entry, we store the cache key in the HashMap and value will be stored in the Top node of the DLL.
If inserting key is already available in the cache, value node will be removed from that position and moved at first node.
When the given cache size limit reaches in  the cache, the last entry will be deleted while new entry added.

As we are using HashMap to store key and DLL node as value of the HashMap, all the CRUD operations happen at O(1). 

More information provided as comments in the application.

Thanks,
Karthik