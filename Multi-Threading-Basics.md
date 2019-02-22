* **Class Level lock or Synchronizing Static methods**

static methods can be synchronized. There is only one copy of the static data you're trying to protect, so you only need one lock per class to synchronize static methods—a lock for the whole class. There is such a lock; every class loaded in Java
has a corresponding instance of java.lang.Class representing that class. It's that java.lang.Class instance whose lock is used to protect the static methods of the class (if they're synchronized). There's nothing special you have to do to
synchronize a static method:

```java
public static synchronized int getCount() {
return count;
}
```
Again, this could be replaced with code that uses a synchronized block. If the method is defined in a class called MyClass, the equivalent code is as follows:

```java
public static int getCount() {
synchronized(MyClass.class) {
return count;
}
}
```

**what is MyClass.class :** That's called a class literal. It's a special feature in the Java language that tells the compiler (who tells the JVM): Go and find me the instance of Class that represents the class called MyClass. You can also do this with the following code:

```java
public static void classMethod() throws ClassNotFoundException {
Class cl = Class.forName("MyClass");
synchronized (cl) {
// do stuff
}
}
```
**For volatile variables refer** : [this link](http://tutorials.jenkov.com/java-concurrency/volatile.html)