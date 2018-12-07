## **ConcurrentHashMap putifAbsent example in Java**

ConcurrentHashMap examples are similar to Hashtable examples, we have seen earlier,  but worth knowing is the use of **putIfAbsent() method**. Many times we need to insert entry into Map if it's not present already, and we wrote following kind of code:
```java
synchronized(map){
  if (map.get(key) == null){
      return map.put(key, value);
  } else{
      return map.get(key);
  }
}

```

Though this code will work fine in HashMap and Hashtable, This won't work in ConcurrentHashMap; because, during put operation whole map is not locked, and while one thread is putting value, other thread's get() call can still return null which result in one thread overriding value inserted by other thread. Ofcourse, you can wrap whole code in synchronized block and make it thread-safe but that will only make your code single threaded. ConcurrentHashMap provides putIfAbsent(key, value) which does same thing but atomically and thus eliminates above race condition. 


