
**TreeSet class in Java with Examples**

java.util.TreeSet is implementation class of SortedSet Interface. TreeSet has following important properties.

   1.  TreeSet implements the SortedSet interface so duplicate values are not allowed.
   2.  TreeSet does not preserve the insertion order of elements but elements are sorted by keys.
   3.  TreeSet does not allow to insert Heterogeneous objects. It will throw classCastException at Runtime if trying to add heterogeneous objects.
    TreeSet is basically an implementation of a self-balancing binary search tree like Red-Black Tree. Therefore operations like add, remove and search take O(log n) time. And operations like printing n elements in sorted order takes O(n) time.

Constructors:

Following are the four constructors in TreeSet class.

    TreeSet t = new TreeSet();
    This will create empty TreeSet object in which elements will get stored in default natural sorting order.

    TreeSet t = new TreeSet(Comparator comp);
    This constructor is used when you externally wants to specify sorting order of elements getting stored.

    TreeSet t = new TreeSet(Collection col);
    This constructor is used when we want to convert any Collection object to TreeSet object.

    TreeSet t = new TreeSet(SortedSet s);
    This constructor is used to convert SortedSet object to TreeSet Object.

Synchronized TreeSet:
Implementation of TreeSet class is not synchronized. If there is need of synchronized version of TreeSet, it can be done externally using Collections.synchronize

dSet() method.

**TreeSet ts = new TreeSet();**

**Set syncSet = Collections.synchronziedSet(ts); **


Note: For empty tree-set, when you try to insert null as a first value, you will get NPE from JDK 7.From 1.7 onwards null is not at all accepted by TreeSet. However to JDK 6, null will be accepted as the first value, but any if we insert any more value in TreeSet, it will also throw NullPointerException.
Hence it was considered as a bug and thus removed in JDK 7.

Methods:
TreeSet implements SortedSet so it has availability of all methods in Collection, Set, and SortedSet interfaces. Following are the methods in Treeset interface.

    **void add(Object o): This method will add specified element according to some sorting order in TreeSet. Duplicate entries will not get added.**

   ** boolean addAll(Collection c): This method will add all elements of specified Collection to the set. Elements in Collection should be homogeneous otherwise ClassCastException will be thrown.Duplicate Entries of Collection will not be added to TreeSet.**