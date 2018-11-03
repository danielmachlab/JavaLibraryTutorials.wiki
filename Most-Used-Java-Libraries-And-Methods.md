# Arrays
**`sort(int[] a)`** - _O(nlogn)_ Sorts the specified array into ascending numerical order  `Arrays.sort(data);`

**`binarySearch(int[] a, int fromIndex, int toIndex, int key)`** - _O(logn)_ returns the index of the element searched for, index<0 if not found. `fromIndex` and `toIndex` are optional `int index = Arrays.binarySearch(data, data.length-5, data.length, 67);`

**`copyOf(int[] original, int newLength)`** - returns new array with length `newLength` - `int[] copy = Arrays.copyOf(data, data.length);`

**`copyOfRange(int[] original, int from, int to)`** - returns new array with range `from` (inclusive) until `to` (exclusive) - `int[] copy2 = Arrays.copyOfRange(data, 5, 10);`

**`fill(int[] a, int val)`** - Assigns the specified value to each element of the specified array

**`toString(int[] a)`** - returns a string representation of array contents `String arrStr = Arrays.toString(data);`