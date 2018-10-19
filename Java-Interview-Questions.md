**Advantages of copy constructors over Object.clone()**

* Advantages of copy constructors over Object.clone()
* Copy constructors are better than Object.clone() because they
* Don’t force us to implement any interface or throw any exception but we can surely do it if it is required.
* Don’t require any casts.
* Don’t require us to depend on an unknown object creation mechanism.
* Don’t require parent class to follow any contract or implement anything.
* Allow us to modify final fields.
* Allow us to have complete control over object creation, we can write our initialization logic in it.

**References:**
* [https://programmingmitra.blogspot.com/2017/01/Java-cloning-copy-constructor-versus-Object-clone-or-cloning.html](https://programmingmitra.blogspot.com/2017/01/Java-cloning-copy-constructor-versus-Object-clone-or-cloning.html)
* [https://dzone.com/articles/shallow-and-deep-java-cloning](https://dzone.com/articles/shallow-and-deep-java-cloning)