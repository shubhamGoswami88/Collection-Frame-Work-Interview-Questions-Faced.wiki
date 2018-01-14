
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

****Set syncSet = Collections.synchronziedSet(ts); ****