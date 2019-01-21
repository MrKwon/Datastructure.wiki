## Collections 클래스
* Collection 관련 클래스들의 도우미 클래스
1. ``binarySearch(List<? extends Comparable<? super T>> list, T key)``

Searches the specified list for the specified object using the binary search algorithm

list에서 binarySearch로 key를 찾아줌

2. ``sort(List<T> list)``

Sorts the specified list into ascending order, according to the natural ordering of its elements.

3. ``sort(List<T> list, Comparator<? super T> c)``
Sorts the specified list according to the order induced by the specified comparator.

## Arrays 클래스
1. ``static boolean[]	copyOfRange(boolean[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

2. ``static byte[]	copyOfRange(byte[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

3. ``static char[]	copyOfRange(char[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

4. ``static double[]	copyOfRange(double[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

5. ``static float[]	copyOfRange(float[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

6. ``static int[]	copyOfRange(int[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

7. ``static long[]	copyOfRange(long[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

8. ``static short[]	copyOfRange(short[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

9. ``static <T> T[]	copyOfRange(T[] original, int from, int to)``<br>
Copies the specified range of the specified array into a new array.

10. ``static <T,U> T[]	copyOfRange(U[] original, int from, int to, Class<? extends T[]> newType)``<br>
Copies the specified range of the specified array into a new array.