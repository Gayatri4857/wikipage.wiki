# **String Builder**:

## **What is String Builder** :
1. StringBuilder in Java is a class used to create a mutable, or in other words, a modifiable succession of characters. 
2. Like String Buffer, the StringBuilder class is an alternative to the Java Strings Class, as the Strings class provides an immutable succession of characters.
3. A StringBuilder is a class commonly used in programming to efficiently concatenate (join together) strings. 
4. This concept is particularly important in languages where strings are immutable, meaning once a string is created, it cannot be modified. 
5. Examples of such languages include Java and C#. The use of StringBuilder helps to optimize memory usage and execution speed when working with a large number of string concatenations.

## **When to use String Builder** :
1. StringBuilder class can be used when you want to modify a string without creating a new object. 
2. For example, using the StringBuilder class can boost performance when concatenating many strings together in a loop.

## **Example** :
<img width="359" alt="image" src="https://github.com/Gayatri4857/wikipage/assets/146978849/3627fd08-bb4f-4134-a4d7-41affe971b73">


# **String Buffer** :

## **What is String Buffer** :
1. A string buffer is like a String , but can be modified. 
2. At any point in time it contains some particular sequence of characters, but the length and content of the sequence can be changed through certain method calls. String buffers are safe for use by multiple threads.
3. A String Buffer is a similar concept to StringBuilder and is used for string manipulation in Java. 
4. Like StringBuilder, String Buffer provides a mutable sequence of characters. 
5. The key difference is that String Buffer is synchronized, making it thread-safe, whereas StringBuilder is not synchronized.

## **Example** :
<img width="350" alt="image" src="https://github.com/Gayatri4857/wikipage/assets/146978849/2dd265ed-c51b-448f-8e27-eabae3ed0c70">
