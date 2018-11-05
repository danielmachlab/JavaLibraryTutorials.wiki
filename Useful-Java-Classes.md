# Technical questions:

1. listen, as clarification questions
2. do an example
3. state brute force
4. optimize
5. walk through final algorithm
6. code it
7. test it

# Questions to ask interviewer:

1. what brought you to Google? What has been the most challenging for you?

2. what is the environment like working at Google? 

3. what sort of projects do interns get to work on at Google?

4. how do employees decide which projects they work on?

# bigO runtimes
`O(1)` - constant

`O(logx)` - logarithmic

`O(x)` - linear

`O(xlogx)` - linearithmic

`O(x^2)` - quadratic

`O(2^x)` - exponential

`O(x!) `- factorial


# `ArrayList<E>`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html#clone--)

_O(1) to add elements bc amortized time_

**`iterator()`** - `Iterator<E>` - Returns an iterator over the elements in this list in proper sequence.

**`add(E e)`** - boolean - Appends the specified element to the end of this list.

**`clear()`** - `void` -  Removes all of the elements from this list.

**`get(int index)`** - E - Returns the element at the specified position in this list.

**`indexOf(Object o)`** - int - Returns the index of the first occurrence of the specified element in this list, or -1 if this list does not contain the element.

**`remove(int index)`** - E - Removes the element at the specified position in this list.

**`remove(Object o)`** - `E` - Removes the first occurrence of the specified element from this list, if it is present.

**`set(int index, E element)`** - `boolean` - Replaces the element at the specified position in this list with the specified element.

**`size()`** - int - Returns the number of elements in this list.

**`toArray()`** - `Object[] - Returns an array containing all of the elements in this list in proper sequence (from first to last element).

# `String`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

**`charAt(int index)`** - `char` - Returns the char value at the specified index.

**`compareTo(String anotherString)`** - `int` - Compares two strings lexicographically.

**`equals(Object anObject)`** - `boolean` - Compares this string to the specified object.

**`indexOf(String str)`** - `int` - Returns the index within this string of the first occurrence of the specified substring.

**`isEmpty()`** - `boolean` - Returns true if, and only if, length() is 0.

# `StringBuilder`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/lang/StringBuilder.html#insert-int-char-)

**`append(Object obj)`** - `StringBuilder` - Appends the string representation of the Object argument.

**`insert(int offset, anything a)`** - `StringBuilder` - Inserts the string representation of the anything argument into this sequence.

**`length()`** - `int` - Returns the length (character count).

**`reverse()`** - `StringBuilder` - Causes this character sequence to be replaced by the reverse of the sequence.

**`setCharAt(int index, char ch)`** - `void` - The character at the specified index is set to ch.

**`toString()`** - `String` - Returns a string representing the data in this sequence.

**`delete(int start, int end)`** - `StringBuilder` - Removes the characters in a substring of this sequence.

**`deleteCharAt(int index)`** - `StringBuilder` - Removes the char at the specified position in this sequence.


# `HashSet<E>`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html)

_O(1) performance for the basic operations (add, remove, contains and size)_

**`add(E e)`** - `boolean` - Adds the specified element to this set if it is not already present.

**`contains(Object o)`** - `boolean` - Returns true if this set contains the specified element.

**`remove(Object o)`** - `boolean` - Removes the specified element from this set if it is present.

**`size()`** - `int` - Returns the number of elements in this set (its cardinality).

**`iterator()`** - `Iterator<E>` - Returns an iterator over the elements in this set.

# `Arrays`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/Arrays.html)

**`sort(int[] a)`** - `static void` -  _O(nlogn)_ Sorts the specified array into ascending numerical order  `Arrays.sort(data);`

**`binarySearch(int[] a, int fromIndex, int toIndex, int key)`** - `static int` -_O(logn)_ returns the index of the element searched for, index<0 if not found. `fromIndex` and `toIndex` are optional 

**`copyOf(int[] original, int newLength)`** - `int[]` -  returns new array with length `newLength` 

**`copyOfRange(int[] original, int from, int to)`** - `int[]` - returns new array with range `from` (inclusive) until `to` (exclusive) 

**`fill(int[] a, int val)`** - `static void` -  Assigns the specified value to each element of the specified array

**`toString(int[] a)`** - `static String` - returns a string representation of array contents 

# `HashMap<K,V>`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)

_O(1) performance for the basic operations (get and put)_

**`containsKey(Object key)`** - `boolean` - Returns true if this map contains a mapping for the specified key.

**`containsValue(Object value)`** - `boolean` - Returns true if this map maps one or more keys to the specified value

**`get(Object key)`** - `V` - Returns the value to which the specified key is mapped, or null if this map contains no mapping for the key.

**`isEmpty()`** - `boolean` - Returns true if this map contains no key-value mappings.

**`keySet()`** - `Set<K>` - Returns a Set view of the keys contained in this map.

**`put(K key, V value)`** - `V` - Associates the specified value with the specified key in this map.

**`putIfAbsent(K key, V value)`** - `V` - If the specified key is not already associated with a value (or is mapped to null) associates it with the given value and returns null, else returns the current value.

**`remove(Object key)`** - `V` - Removes the mapping for the specified key from this map if present.

**`remove(Object key, Object value)`** - `boolean` - Removes the entry for the specified key only if it is currently mapped to the specified value.

**`replace(K key, V value)`** - `V` - Replaces the entry for the specified key only if it is currently mapped to some value.

**`replace(K key, V oldValue, V newValue)`** - `boolean` - Replaces the entry for the specified key only if currently mapped to the specified value.

**`size()`** -`int` - Returns the number of key-value mappings in this map.

**`values()`** - `Collection<V>` - Returns a Collection view of the values contained in this map.

# `TreeSet<E>`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)

_log(n) time cost for the basic operations (add, remove and contains)._

**`add(E e)`** - `boolean` - Adds the specified element to this set if it is not already present (optional operation).

**`remove(Object o)`** - `boolean` - Removes the specified element from this set if it is present.

**`contains(Object o)`** - `boolean` - Returns true if this set contains the specified element.

**`iterator()`** - `Iterator<E>` - Returns an iterator over the elements in this set in ascending order.

**`descendingIterator()`** - `Iterator<E>` - Returns an iterator over the elements in this set in descending order.

**`ceiling(E e)`** - `E` - Returns the least element in this set greater than or equal to the given element, or null if there is no such element.

**`floor(E e)`** - `E` - Returns the greatest element in this set less than or equal to the given element, or null if there is no such element.

**`higher(E e)`** - `E` - Returns the least element in this set strictly greater than the given element, or null if there is no such element.

**`lower(E e)`** - `E` - Returns the greatest element in this set strictly less than the given element, or null if there is no such element.


**`pollFirst()`** - `E` - Retrieves and removes the first (lowest) element, or returns null if this set is empty.

**`pollLast()`** - `E` - Retrieves and removes the last (highest) element, or returns null if this set is empty.

# `Iterator<E>`

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

**`hasNext()`** - `boolean` - Returns true if the iteration has more elements.

**`next()`** - `E` - Returns the next element in the iteration.

**`remove()`** - `void` - Removes from the underlying collection the last element returned by this iterator (optional operation).

# `Stack<E>` 

[Java Docs](https://docs.oracle.com/javase/8/docs/api/java/util/Stack.html)

_Last in first out_

**`empty()`** - `boolean` - Tests if this stack is empty.

**`peek()`** - `E` - Looks at the object at the top of this stack without removing it from the stack.

**`pop()`** - `E` - Removes the object at the top of this stack and returns that object as the value of this function.

**`push(E item)`** - `E` - Pushes an item onto the top of this stack.
