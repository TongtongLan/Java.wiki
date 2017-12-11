# 1. Java – Constructor in an Interface?

In order to call a method we need object, since the methods in the interface doesn’t have body there is no need for calling the methods in the Interface. Since we cannot call the methods in the interface, there is no need for creating object for the interface and there is no need for having a constructor in it(Constructors will be called during object creation).Constructors belongs to implementations. An interface, on the other hand is a “contract” for a class that implements it.

# 2. What is Marker Interface

A Marker interface is a interface with no variables and methods, in simple words, we can say that empty interface in java is called marker interface. Serializable, Cloneable, Remote Interface are some of the examples of Marker Interface. In this article, we will discuss the uses of Marker interface in Java.

### What is the use of Marker Interface?

When we look closely the marker interface doesn’t have any methods in it, so then comes the question what is the use of it then? If you look closely Serializable, Cloneable, Remote Interface it looks like they will indicate something to compiler or JVM. So if the JVM sees Clonnable it performs some operation to support cloning. Same applies to the Serializable and other marker interfaces as well.

### Why this indication cannot be done using a flag variable?

So now we know the what is the use of a marker interface, now again comes a question that why it cannot be done using a flag variable. Yes, you can do it using a flag variable but by using a Marker Interface you can have a more readable code. Later from java 1.5, the need for the marker interface is eliminated by the introduction of Java Annotation feature. It will be a good option to use the annotation rather than marker interface as annotations will have more advantages than a marker interface.

### Some examples of Java Marker Interface

* java.lang.Cloneable
* java.util.EventListener
* java.io.Serializable
* java.rmi.Remote

# 3. Can we Overload static methods in Java

Yes, you can overload a static method in Java. Java Method Overloading is one of the feature in OOPs concept which allows you to have two or more methods with same method name with difference in the parameters in other words, we can also call this phenomena as Compile time polymorphism.

### Overloading of methods which differs in static keyword

We cannot overload two methods which differs in static keyword but has the same method signature. When we try to do so we will be getting ” Cannot make a static reference to the non-static method “ error.

`CODE example`

    package com.javainterviewpoint;

    public class OverloadExample {

    public void disp()
    {
        System.out.println("Non static disp() method called");
    }
    
    public static void disp()
    {
        System.out.println("static disp() method called121");
    }
    
    public static void main(String args[])
    {
        //Calling the disp() method
        OverloadExample.disp();
        
    }
    }

`Running the above code will lead to the below exception`

    Exception in thread "main" java.lang.Error: Unresolved compilation problem: 

	Cannot make a static reference to the non-static method disp() from the type OverloadExample

	at com.javainterviewpoint.OverloadExample.main(OverloadExample.java:21)

# Can we Override static methods in Java

No, We cannot Override a static method in Java. Unlike Overloading of static method we cannot do overriding. When we declare a method with same signature and static in both Parent and Child class then it is not considered as Method Overriding as there will not be any Run-time Polymorphism happening.

When the Child class also has defined the same static method like Parent class, then the method in the Child class hides the method in the Parent class. In the below code we can see that we are having a static display() method in both Parent and Child class.

`code example`

    package com.javainterviewpoint;

    import java.io.IOException;

    class Parent {

    public static void display()
    {
        System.out.println("Welcome to Parent Class");
    }

    }

    public class Child extends Parent{

    public static void display()
    {
        System.out.println("Welcome to Child class");
    }

    public static void main(String args[]) 
    {
        //Assign Child class object to Parent reference
        Parent pc = new Child();
        pc.display();
     }

     }

`Output :`

     Welcome to Parent Class

As per overriding in Java, the display() method of the Child class should be called, since it is a static method overriding will not happen here and hence the Parent class display() method is called here.

# 1. Abstract Class in Java

The abstract keyword can only be used on classes and methods in Java. An abstract class cannot be instantiated and an abstract method can have no implementation. Let’s dig further.

When a class is declared with abstract keyword then that particular class cannot be instantiated.It can only be extended and the all the methods of the abstract class needs to be implemented by the class which extends our abstract class

An abstract class can have both abstract or non-abstract methods as well

### Abstract Method in Java

When a method has abstract keyword then the class should definitely be an abstract class and when a method is declared abstract then it cannot have implementation.

### Can Abstract Class have constructor?

An abstract class can have constructor, abstract method, non abstract method , data member and even main method as well.

### Important points to remember

* If we have declared a method as abstract then you must declare the class as abstract, abstract method cannot be present in a non-abstract class.

* Abstract Class can have concrete methods(non-abstract) as well.

* Abstract method should not have implementation(no body).

* Abstract method declaration should end with a semicolon (;)

* The class extending the abstract class should implement all the abstract methods.（如果你的抽象类的派生类有任何一个纯虚函数没有实现，那么不管其他做的再多，这个类仍然是一个抽象类。）

### 抽象类能否被实例化

抽象类不能被实例化，匿名内部类可以实例化是因为此匿名内部类实现了抽象类的方法，即是其子类。

#  how System.out.println() method works ?

* ‘out’ is a static final reference of the PrintStream class declared in the System class.

`public final static PrintStream out = null;`

* ‘out’ is initialized through the setOut() method which is called inisde initializeSystemClass() method of the System class.

`code`

    private static native void setOut0(PrintStream out);

    private static void initializeSystemClass() {

        ......

        FileInputStream fdIn = new FileInputStream(FileDescriptor.in);

        FileOutputStream fdOut = new FileOutputStream(FileDescriptor.out);

        FileOutputStream fdErr = new FileOutputStream(FileDescriptor.err);

        setIn0(new BufferedInputStream(fdIn));

        setOut0(newPrintStream(fdOut, props.getProperty("sun.stdout.encoding")));

        setErr0(newPrintStream(fdErr, props.getProperty("sun.stderr.encoding")));   
        
        ......

      } 

* Finally about println(), it is the method which is declared inside the PrintStream class