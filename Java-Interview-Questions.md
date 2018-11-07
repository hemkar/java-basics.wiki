## **Advantages of copy constructors over Object.clone()**

 Advantages of copy constructors over Object.clone() Copy constructors are better than Object.clone() because they

* Don’t force us to implement any interface or throw any exception but we can surely do it if it is required.
* Don’t require any casts.
* Don’t require us to depend on an unknown object creation mechanism.
* Don’t require parent class to follow any contract or implement anything.
* Allow us to modify final fields.
* Allow us to have complete control over object creation, we can write our initialization logic in it.

**References:**
* [https://programmingmitra.blogspot.com/2017/01/Java-cloning-copy-constructor-versus-Object-clone-or-cloning.html](https://programmingmitra.blogspot.com/2017/01/Java-cloning-copy-constructor-versus-Object-clone-or-cloning.html)
* [https://dzone.com/articles/shallow-and-deep-java-cloning](https://dzone.com/articles/shallow-and-deep-java-cloning)

## **What are all the different ways to create an object in Java?**

There are four different ways to create objects in Java:

### **1. Using new keyword**
This is the most common way to create an object in java. Almost 99% of objects are created in this way.

`MyObject object = new MyObject();`

### **2. Using Class.forName()**
If we know the name of the class & if it has a public default constructor we can create an object in this way.

`MyObject object = (MyObject) Class.forName("subin.rnd.MyObject").newInstance();`

### **3. Using clone()**
The clone() can be used to create a copy of an existing object.

```java
MyObject anotherObject = new MyObject();
MyObject object = (MyObject) anotherObject.clone();
```

### **4. Using object deserialization**
Object deserialization is nothing but creating an object from its serialized form.

```java
ObjectInputStream inStream = new ObjectInputStream(anInputStream );
MyObject object = (MyObject) inStream.readObject();
```

**References:**
* [https://stackoverflow.com/questions/95419/what-are-all-the-different-ways-to-create-an-object-in-java](https://stackoverflow.com/questions/95419/what-are-all-the-different-ways-to-create-an-object-in-java)

## Diffrent access modifiers

**Nonaccess Member Modifiers**
  * **Final Methods:**
  The final keyword prevents a method from being overridden in a subclass and is often used to enforce the API functionality of a method. It's legal to extend SuperClass if the class isn't marked final, but we can't override the final method of that class.

  * **Final Arguments:** Method arguments are essentially the same as local variables. This means they can also have the modifier final. 
```java
 public Record getRecord(int fileNumber, final int recNumber) {}
```
  * **Abstract Methods:** 
    * An abstract method is a method that's been declared (as abstract) but not implemented. The abstract method ends with a semicolon instead of curly braces.
    * It is illegal to have even a single abstract method in a class that is not explicitly declared abstract. You can, however, have an abstract class with no abstract methods.
    * Any class that extends an abstract class must implement all abstract methods of the superclass unless the subclass is also abstract. The first concrete subclass of an abstract class must implement all abstract methods of the superclass. 
    * A method can never, ever, ever be marked as both abstract and final, or both abstract and private. The abstract modifier can never be combined with the static modifier.
  * **Synchronized Methods** : The synchronized keyword indicates that a method can be accessed by only one thread at a time. **synchronized** modifier can be applied only to methods—not variables, not classes.a synchronized modifier can be matched with any of the four access control levels.
  * **Native Methods:** The native modifier indicates that a method is implemented in platform-dependent
code, often in C.native can be applied only to methods—not classes, not variables, just methods. Note that a native method's body must be a semicolon (;) (like abstract methods), indicating that the implementation is omitted.
  * **Strictfp Methods**: We can apply Strictfp on a class level but if we don't want at class level we can mark method as Strictfp.strictfp forces floating points (and any floating-point operations) to adhere to the IEEE 754 standard. With strictfp, you can predict how your floating points will behave regardless of the underlying platform the JVM is running on. A variable can never be declared strictfp.

## Methods with Variable Argument Lists (var-args)
* **Basic syntax:** To declare a method using a var-arg parameter, you follow the type with an ellipsis (...), a space, and then the name of the array that will hold the parameters received.
* **Other parameters:** It's legal to have other parameters in a method that uses a var-arg.
* **Var-arg limits:** The var-arg must be the last parameter in the method's signature, and you can have only one var-arg in a method.

**Legal:**
```java 
void doStuff(int... x) { } // expects from 0 to many ints as parameters
void doStuff2(char c, int... x) { } // expects first a char, then 0 to many ints
void doStuff3(Animal... animal) { } // 0 to many Animals
```
**Illegal:**
```java 
void doStuff4(int x...) { } // bad syntax
void doStuff5(int... x, char... y) { } // too many var-args
void doStuff6(String... s, byte b) { } // var-arg must be last
```
