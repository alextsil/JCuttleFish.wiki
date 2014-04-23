The more advanced obfuscators take one step further. As you surely know, a Java class may have more than one method with the same name if their signatures are different, Utilizing that fact, an obfuscator can rename setPos(int x, int y) and setColor(int color) to, say, a(int a, int b) and a(int a).


***
You may not obfuscate the names of standard Java API classes that are part of the JRE, so all uses of those classes remain clearly seen in the decompiled code.
Entities accessed via reflection or JNI at run time may not be renamed. Problem is, you cannot say for sure whether this particular class or method may be accessed dynamically, especially if it belongs to a third-party library, component, or framework, or to a part of your application that was written by someone else.

Many frameworks and tools rely heavily on reflection. One notable example is the JavaBeans component architecture and the respective visual programming tools. The EJB specification requires (and the container enforces) specific signatures of the callback methods such as ejbCreate.

Names of serializable classes may not be obfuscated. Most obfuscators would automatically exclude classes that implement the java.io.Serializable interface. Similarly, RMI suffixes _Stub and _Skel, and classes that extend java.rmi.Remote must trigger the name obfuscator's exclude mechanism.

http://www.excelsior-usa.com/articles/java-obfuscators.html