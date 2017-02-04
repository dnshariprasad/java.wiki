####Serialization -
* The process of saving state of object to file. 
* The process of converting from original form to file/transport supported form.
```
MyClass o=new MyClass();
FileOutputStreen fos=new FileOutputStreen("a.text"); 
ObjectOutputStreen oos=new ObjectOutputStreen(fos); //object to binary data
oos.writeObject();//Writes binary data to file
```
* To mark a class a serializable **implement Serializable** to that class otherwise gives **NotSerializableException** if MyClass not subclass of Serializable  //if 
* Serializable present i java.io package.
* Serializable is interface with no methods that is called as **Marker Interface**.

####Deserialization -
* Reading state of an object file a file.
* The process of converting from file/transport supported form to original form.
```
FileInputStreen fis=new FileInputStreen("a.text"); 
ObjectInputStreen ois=new ObjectInputStreen(fis);
MyClass o=(MyClass)ois.readObject();
```
####Object Graph -

####Customized Serialization -

####Serialization with respect to inheritance -

####Externalization -

####Serial Version UID -

