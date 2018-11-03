# Arrays
**`sort(int[] a)`** - `static void` -  _O(nlogn)_ Sorts the specified array into ascending numerical order  `Arrays.sort(data);`

**`binarySearch(int[] a, int fromIndex, int toIndex, int key)`** - `static int` -_O(logn)_ returns the index of the element searched for, index<0 if not found. `fromIndex` and `toIndex` are optional 

**`copyOf(int[] original, int newLength)`** - `int[]` -  returns new array with length `newLength` 

**`copyOfRange(int[] original, int from, int to)`** - `int[]` - returns new array with range `from` (inclusive) until `to` (exclusive) 

**`fill(int[] a, int val)`** - `static void` -  Assigns the specified value to each element of the specified array

**`toString(int[] a)`** - `static String` - returns a string representation of array contents 

# `HashMap<K,V>`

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