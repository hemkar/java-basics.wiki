At its core, the term generics means parameterized types. Parameterized types are important because they enable you to create classes, interfaces, and methods in which the type of data upon which they operate is specified as a parameter. Using generics, it is possible to create a single class, for example, that automatically works with different types of data. 

It is important to understand that Java has always given you the ability to create generalized classes, interfaces, and methods by operating through references of type Object. Because Object is the superclass of all other classes, an Object reference can refe to any type object. Thus, in pre-generics code, generalized classes, interfaces, and methods used Object references to operate on various types of objects. The problem was that they could not do so with type safety.

```java
package com.test.generics;

class GenClass<T> {

	public T obj;

	GenClass(T obj) {
		this.obj = obj;
	}

	T getObj() {
		return obj;
	}

	 void  getType() {
		System.out.println(obj.getClass().getName());

	}
}
```
```java
package com.test.generics;

class Driver {
	public static void main(String[] args) {
		GenClass<String> s = new GenClass<String>("hemkar");
		System.out.println(s.getObj());
		s.getType();
	}
}
```
**Output:**

```java
hemkar
java.lang.String
```

