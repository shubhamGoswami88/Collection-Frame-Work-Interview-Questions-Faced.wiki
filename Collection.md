What is Collection framework in java? 
Answer.java.util.collection is the root interface in the hierarchy of Java Collection framework in java.

 What are subinterfaces of Collection interface in java? Is Map interface also a subinterface of Collection interface in java?
Answer. List and Set are subinterfaces of java.util.Collection in Java.
It’s important to note Map interface is a member of the Java Collections Framework, but it does not implement Collection interface in java.

 How do we override equals and hashcode method in java, write a code to use Employee as key in HashMap in java? (Important)
Answer.  This is one of the most important collection framework interview question in java. Prepare for this question properly. Freshers must know the concept how to override equals and hashcode method but experienced developers must be able to write the java code to override equals and hashcode neatly. We will override equals() and hashCode() like this -
 Equals() and hashCode() are methods of java.lang.Object

It’s important to override equals equals() and hashCode() method of class if we are want to use class as key in HashMap.
If we don’t override equals() and hashCode() method we will be able to put object, but we won’t be able to retrieve object.


Before understanding the concept of overriding equals() and hashCode() method, we must understand what is bucket, Entry, and Entry.next
Bucket is ArrayList of Entry.
Entry is LinkedList which contains information about key, value and next.
Entry.next points to next Entry in LinkedList.

>Why to override hashcode method?
It helps in finding bucket location, where entry(with key-value pair) will be stored .
Entry (of type LinkedList) is stored in bucket (ArrayList). 

If, hashCode() method is overridden properly, we will find bucket location using hashCode() method, we will obtain Entry on that bucket location, then iterate over each and every Entry (by calling Entry.next) and check whether new and existing keys are equal or not. If keys are equal replace key-value in Entry with new one, else call Entry.next But, now the question comes how to check whether two keys are equal or not. So, it’s time to implement equals() method.

If, hashcode method is not overridden for same key every time hashCode() method is called it might produce different hashcode, there might happen 2 cases i.e. when put and get method are called. 
Case 1 : when put() method is called-
  There might be possibility that same Entry (with key-value pair)  will 
get stored at multiple locations in bucket.
Conclusion> key- value pair may get stored multiple times in HashMap.
Case 2 : when get() method is called-
 As there is possibility that hashCode() method might return different hashcode & rather than searching on bucket location where Entry(with key) exists we might be searching for key on some other bucket location.
 Conclusion>  key existed in HashMap, but still we were not able to locate the bucket location in which it was stored.

>Why to override equals method?
Once we have located bucket location in which our Entry (with key-value pair) will be stored, Equals method helps us in finding whether new and existing keys are equal or not.

If we equals method is not overridden - though we will be able to find out correct bucket location if hashCode() method is overridden correctly, but still if equals method is not overridden, there might happen 2 cases i.e. when put and get method are called. 
Case 1 : when put() method is called-
we might end up storing new Entry (with new key-value pair) multiple times on same bucket location (because of absence of equals method, we don’t have any way of comparing key’s), 
In this case, even if keys are equal, we will keep on calling Entry.next until we reach last Entry on that bucket location and ultimately we will end up storing new Entry (with new key) again in same bucket location. 
Conclusion> key- value pair stored multiple times in HashMap.
Case 2 : when get() method is called-
 we won’t be able to compare two keys (new key with existing Entry.key) and we will call Entry.next and again we won’t be able to compare two keys and ultimately when Entry.next is null - we will return false. 
Conclusion>  key existed in HashMap, but still we were not able to retrieve it.

So, it’s important to override equals method to check equality of two keys.



By overriding equals() and hashCode() method we could use custom object as key in HashMap.


1)  Check whether obj is null or not.


   if(obj==null) //If obj is null, return without comparing obj & Employee class.

 2)  check whether  obj is instance of Employee class or not.


 if(this.getClass()!=obj.getClass()) //identifies whether obj is instance of Employee class or not.


3) Then, type cast obj into employee instance.
  Employee emp=(Employee)obj;  //type cast obj into employee instance.

  
    @Override
    public boolean equals(Object obj){
           
           if(obj==null) 
                  return false;
           
           if(this.getClass()!=obj.getClass()) 
                  return false;
    
           Employee emp=(Employee)obj;
           return (emp.id==this.id || emp.id.equals(this.id))
                               && (emp.name==this.name || emp.name.equals(this.name));        
    }       
    @Override
    public int hashCode(){
           int hash=(this.id==null ? 0: this.id.hashCode() ) + (this.name==null ? 0: this.name.hashCode() );
           
           return hash;
    }

**how to implement fail fast iterator in java?**

If you look at the code for a Collection implementation, lets pick ArrayList; we have a modCount variable declared in AbstractList:
protected transient int modCount = 0;

And then in each and every modifying method (for example remove) for the ArrayList we have
public E remove(int index) {
    rangeCheck(index);

    modCount++;
    //....

So the modCount is only ever incremented; it is never decremented.

In the Iterator we then have:
final void checkForComodification() {
    if (modCount != expectedModCount)
        throw new ConcurrentModificationException();
}

Where expectedModCount is a snapshot of the modCount taken at Iterator creation.

So if there is any modification to the underlying List while the same instance of an Iterator is in use then a ConcurrentModificationException will be thrown.

I suppose there is a corner case where if you carried out enough modifications then the int would overflow and return to it's original value again - this would be a rather large number or modifications however; 232 to be precise.





