What is Collection framework in java? 
Answer.java.util.collection is the root interface in the hierarchy of Java Collection framework in java.

 What are subinterfaces of Collection interface in java? Is Map interface also a subinterface of Collection interface in java?
Answer. List and Set are subinterfaces of java.util.Collection in Java.
It’s important to note Map interface is a member of the Java Collections Framework, but it does not implement Collection interface in java.

 How do we override equals and hashcode method in java, write a code to use Employee as key in HashMap in java? (Important)
Answer.  This is one of the most important collection framework interview question in java. Prepare for this question properly. Freshers must know the concept how to override equals and hashcode method but experienced developers must be able to write the java code to override equals and hashcode neatly. We will override equals() and hashCode() like this -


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





