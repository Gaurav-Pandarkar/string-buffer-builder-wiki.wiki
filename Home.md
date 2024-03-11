# What is String Builder
=> A StringBuilder in Java is a mutable sequence of characters. It's used to create and manipulate strings more efficiently than using the traditional 
   String class, especially when dealing with large amounts of string manipulation.

## Key points in String Builder
*  Mutable: Unlike String, which is immutable (its value cannot be changed after creation), StringBuilder allows you to modify the contents of the string without creating a new object each time.

* Efficiency: Since strings are immutable in Java, modifying a string involves creating a new string object each time, which can be inefficient, especially when performing a lot of concatenation operations. StringBuilder alleviates this issue by providing a more efficient way to build and modify strings.

* Methods: StringBuilder provides various methods for appending, inserting, deleting, and replacing characters in the string. These methods allow you to manipulate the contents of the string buffer easily.

* Not Thread-safe: Unlike StringBuffer, StringBuilder is not thread-safe, which means it should not be used in multithreaded environments without proper synchronization. If thread safety is required, you should use StringBuffer instead.

## When we used String Builder ?
=> StringBuilder is typically used when you need to perform a series of string manipulations, such as concatenation, insertion, deletion, or replacement, especially when the number of such operations is large or the strings involved are large. Here are some common scenarios where StringBuilder is used

## Methods for String Builder
* append(String str): Appends the specified string to the end of the character sequence.

* append(int i): Appends the string representation of the specified integer to the end.

* append(boolean b): Appends the string representation of the specified boolean to the end.

* append(char c): Appends the specified character to the end.

* append(Object obj): Appends the string representation of the specified object to the end.

* insert(int offset, String str): Inserts the specified string into the character sequence at the specified offset.

* delete(int start, int end): Removes the characters in a substring of this sequence.

* deleteCharAt(int index): Removes the character at the specified position in this sequence.

* replace(int start, int end, String str): Replaces the characters in a substring of this sequence with characters in the specified string.

* substring(int start): Returns a new string that contains a subsequence of characters currently contained in this character sequence.

* substring(int start, int end): Returns a new string that contains a subsequence of characters currently contained in this sequence.

* reverse(): Causes this character sequence to be replaced by the reverse of the sequence.

* length(): Returns the length (character count) of this character sequence.

* charAt(int index): Returns the char value in this sequence at the specified index.

* setCharAt(int index, char ch): Sets the character at the specified index to the specified character.

* indexOf(String str): Returns the index within this string of the first occurrence of the specified substring.

* lastIndexOf(String str): Returns the index within this string of the last occurrence of the specified substring.

* toString(): Returns a string representing the data in the buffer.

# What is String Buffer?
=> StringBuffer is a class in Java that represents a mutable sequence of characters. It is similar to the StringBuilder class, but StringBuffer is thread-safe, meaning it is synchronized and can be used safely in multithreaded environments where multiple threads may access or modify the same StringBuffer object concurrently.

## Key points in String Buffer:
*  Mutable: Like StringBuilder, StringBuffer allows you to modify the contents of the string it holds.

* Thread-safe: Unlike StringBuilder, StringBuffer is synchronized, meaning its methods are designed to be safe for use by multiple threads simultaneously. This ensures that concurrent modifications to a StringBuffer object do not result in data corruption or inconsistency.

* Methods: StringBuffer provides methods for appending, inserting, deleting, replacing, and manipulating characters and substrings in the buffer. It also supports operations for reverse, substring extraction, and character access.

* Performance: Because StringBuffer is synchronized, its methods may be slightly slower than those of StringBuilder, especially in single-threaded applications where synchronization is not necessary.

* Usage: StringBuffer is typically used in scenarios where thread safety is required, such as in server-side applications or concurrent processing environments. It provides a convenient way to build and manipulate strings in a multithreaded context.

## When we used String Buffer?
=>StringBuffer is typically used in scenarios where thread safety is required, such as in multi-threaded applications or environments where multiple threads may access or modify the same string concurrently. Some common use cases for StringBuffer include

## Methods in String Buffer
* append(String str): Appends the specified string to the end of the StringBuffer.

* append(char c): Appends the specified character to the end of the StringBuffer.

* insert(int offset, String str): Inserts the specified string into the StringBuffer at the specified offset position.

* insert(int offset, char c): Inserts the specified character into the StringBuffer at the specified offset position.

* delete(int start, int end): Deletes the characters from the StringBuffer between the specified start and end positions.

* deleteCharAt(int index): Deletes the character at the specified index position from the StringBuffer.

* replace(int start, int end, String str): Replaces the characters in the StringBuffer between the specified start and end positions with the specified string.

* substring(int start): Returns a new string containing the characters in the StringBuffer from the specified start index to the end of the string.

* substring(int start, int end): Returns a new string containing the characters in the StringBuffer between the specified start and end positions.

* reverse(): Reverses the characters in the StringBuffer.

* charAt(int index): Returns the character at the specified index position in the StringBuffer.

* setCharAt(int index, char ch): Sets the character at the specified index position in the StringBuffer to the specified character.

* indexOf(String str): Returns the index of the first occurrence of the specified string within the StringBuffer.

* lastIndexOf(String str): Returns the index of the last occurrence of the specified string within the StringBuffer.

* length(): Returns the length (number of characters) of the StringBuffer.

* capacity(): Returns the current capacity (size) of the StringBuffer.


