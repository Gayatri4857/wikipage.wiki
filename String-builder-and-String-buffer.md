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

public class StringBuilderExample {
    public static void main(String[] args) {
        StringBuilder stringBuilder = new StringBuilder();

        stringBuilder.append("Hello");
        stringBuilder.append(" ");
        stringBuilder.append("World");

        String result = stringBuilder.toString();
        System.out.println(result);
    }
}

# **String Buffer** :