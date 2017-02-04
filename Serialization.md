####Serialization -  in 1.1v of java
* The process of saving state of object to file. 
* The process of converting from original form to file/transport supported form.
```
MyClass o=new MyClass();
FileOutputStreen fos=new FileOutputStreen("a.text"); 
ObjectOutputStreen oos=new ObjectOutputStreen(fos); //object to binary data
oos.writeObject(o);//Writes binary data to file
```
* To mark a class a serializable **implement Serializable** to that class otherwise gives **NotSerializableException** if MyClass not subclass of Serializable  //if 
* Serializable present i java.io package.
* Serializable is interface with no methods that is called as **Marker Interface**.
* **transient** is a modifier applicable for only variables.
* Used to stop any variable from Serialization.
* JVM ignores original value of transient variable and saves default value.
* **static transient** - static variables are class level variable so they are not going to participate in Serialization by default so NO USE. 
* **final transient** -  if final variable is transient it participate in by value because they replaced by valued at compile time only so NO USE. 

####Deserialization -
* Reading state of an object file a file.
* The process of converting from file/transport supported form to original form.
```
FileInputStreen fis=new FileInputStreen("a.text"); 
ObjectInputStreen ois=new ObjectInputStreen(fis);
MyClass o=(MyClass)ois.readObject();
```

* **Is it possible to store multiple objects into same file?** - Yes,  **Then how to Deserialization?** -With rule is insertion and extraction order should be same. 

```
A o1=new A();
B o2=new B();
FileOutputStreen fos=new FileOutputStreen("a.text"); 
ObjectOutputStreen oos=new ObjectOutputStreen(fos); 
oos.writeObject(o1);
oos.writeObject(o2);

FileInputStreen fis=new FileInputStreen("a.text"); 
ObjectInputStreen ois=new ObjectInputStreen(fis);
A o1=(MyClass)ois.readObject();
b o2=(MyClass)ois.readObject();

```
* If there no clue regarding order of insertion go with if(o instanceOf A) 

* **Object Graph** - When ever we are serializing aa object it automatically serialize all objects which are reachable from it but every which is part of that object graph should implements Serializable. If any object not Serializable it gives NotSerializableException.
```
class A implements Serializable{
int a=10;
}
classB implements Serializable{
A c=new A();
}
class C implements Serializable{
B b=new B();
}
```
####Customized Serialization -
* Because of transient data not prevented so to overcome this go for Customized Serialization.
* if you want to do anything before execution do in writeObject(); 
private void writeObject() throws Exception - Expects before Serialization
* if you want to do anything after execution do in readObject(); 
private void readObject() throws Exception - Expects before Deserialization
* For example we can use this for encryption password before  Serialization
```
class Account implements Serialization{
String userName="hari";
transient String pwd="123";
private void writeObject(ObjectOutputStreem oos) throws Exception{
oos.defaultWripteObject(); //for default Serialization
oos.wripteObject(123+pwd);//encryption
}
private void readObject(ObjectInputStreem ois) throws Exception{
ois.defaultObjectRead(); //for default deserialization
this.pwd=ois.readObjct().subString(3);//decryption
}
}
```

####Serialization with respect to inheritance -
* Case 1 - Parent implements Serializable Not child.
```
class A implements Serializable{
int i=10;
}
class B extends B{
int j=20;
}
```
* A is Serializable so B also Serializable so i and j both participate in Serialization because if parent Serializable its all Childs are Serializable.

* Case 2 - Child implements Serializable Not Parent.
```
class A{
int i=10;
}
class B extends B implements Serializable{
int j=20;
}
```
* To serialize child class object parent class need not be Serializable.
* At the time of sterilization JVM checks is there any variable inherited from non serializable object and JVM ignores original values of it and saves default value and JVM executes instance ctrl flow and shares its instant values to the current object.
* instance ctrl flow - 
 1. Identification of instance members.
 2. execution of instance variable assignment and instance blocks.
 3. execution of constructor.
 4. JVM is responsible for execution of instance ctrl flow. every not serializable should contain constroctor otherwise it gives InvalidClassException.
Ref - [By Durga](https://www.youtube.com/watch?v=0WFRFEfq6nE&list=PLd3UqWTnYXOl0LRB42B9uTIT3NEDhjhF2&index=11)

####Externalization - in 1.1v of java
* It is not possible to serialize part of object even there may be transient but default value going to store.
to overcome this go for Externalization.
* Problem of Serialization over Serialization it causes performance issue.
* in Externalization everything is taken care by JVM but in case of Externalization everything taken care by programmer.
* Performance is good in Externalization and low in Serialization.
* To provide Externalizable ability to a class **implement Externalizable**. 
* There is no methods in Serializable it is marker interface but Externalizable have two methods.
 1. writeExternal() // at the time serialization
 2. readExternal() // at the time of deserialization
* Externalizable is child interface of Serializable.

####Serial Version UID -


####Ref : 
[YouTube - By Durga](https://www.youtube.com/watch?v=bIzfrvdt7qM&index=1&list=PLd3UqWTnYXOl0LRB42B9uTIT3NEDhjhF2)