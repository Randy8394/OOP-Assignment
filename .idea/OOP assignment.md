## Part One

1.  a. An email address.

    b. National ID card

    c. The telephone's IMEI

    d. Employee ID number


2. - [ ] Laptop: The Serial Number.
   - [ ] Employee: ID number.
   - [ ] Air Condition: Position.
   - [ ] Sockets: Position
   - [ ] Lamp: Position.
   - [ ] Dustbin: Position
   - [ ] Monitor: ID number.
   - [ ] Locker: Container Number.
   - [ ] Chair: Position.
   - [ ] Table: Position.
   - [ ] Book: Purpose.


3. - Lamp is composed of a bulb (Composition)
   - Laptop sits on the table (Association)
   - Employees owns lockers (Association)
   - Monitors are connected to laptops (Association)
   - Employees sit on chairs (Association)


4. - Laptop holds custody because it can sit on any of the tables.
   - Employee holds custody because employee can decide which locker to own.
   - Laptops holds custody because, the monitor can't function completetly without the laptop.
   - Employee holds custody because employee decides which chair to sit on.


5. - Employee - Chair: <br>
    Association: Sitting
    In an instance like this, an object association might be useful, attributes like, <br>
        - Sitting Posture
        - Start time 
        - Duration
     



## Part 2

1. - Classes
     - Laptop, Employee, air condition, sockets, lamp, dustbin, monitor, lockers, book, chairs and Tables. <br>


    - Common groupings:
      -  Furniture: Chairs, tables
      -  Containers: Locker, Dustbin, book
      -  Appliance: Laptop, Air Condition, Socket, Lamp, Monitor
      -  People: Employee
      
      
   - Inheritance Hierachy: 
     - Furniture: 
       - Attributes: Material, Dimensions
       - Method: Move(), Clean() <br> <br>
       
     - Containers:
       - Attributes: Capacity
       - Method: open(), close(), store() <br> <br>
     
     - Appliance:
       - Attribute: brand, model
       - Method: on(), off() <br> <br>
       
     - People:
       -  Attribute: Name, ID number
       - Method: move() speak()

2. In the instance of Furniture, Appliance and People, the principle of sustainability is maintained, but in the case of containers, the context store might not work for all containers since the store related to a book is differnt from the store related to a locker or dustbin. <br> <br> 

3. Inheritance Polymorphism: Taking Furniture into instance and the `clean()` method consider the code: 
```
class Furniture {
    public void clean() {
        System.out.println("Cleaning generic furniture...");
    }
}

class Chair extends Furniture {
    @Override
    public void clean() {
        System.out.println("Dusting and polishing the chair...");
    }
}

class Table extends Furniture {
    @Override
    public void clean() {
        System.out.println("Wiping the table surface...");
    }
}
```
here, `clean()` is overridden in subclasses. At runtime the JVM decides which version to call depending on the actual object type that’s inheritance polymorphism.

Parametric Polymorphism: Let's use a generic class(Container) that can hold any type of data:
```
class Room<T extends Furniture> {
    private List<T> items = new ArrayList<>();

    public void addItem(T item) {
        items.add(item);
    }

    public void cleanAll() {
        for (T item : items) {
            item.clean();
        }
    }
```

Here, Room<T> is a generic class. It works with any subtype of furniture that’s parametric polymorphism. <br> <br>

4.

````
interface Equipment {
    void start();
}

interface Laptop extends Equipment {
    
    default void start() {
        System.out.println("Booting Laptop...");
    }
}

interface airCondition extends Equipment {
    
    default void start() {
        System.out.println("Starting Aircondition...");
    }
}

// Class implements both
class MultiFunctionDevice implements Laptop, airCondition {
        
    public void start() {
             Laptop.super.start();
        System.out.println("Multi-function device ready!");
    }
}

public class Main {
    public static void main(String[] args) {
        MultiFunctionDevice mfd = new MultiFunctionDevice();
        mfd.start();
    }
}

````

- Laptop and Air Condition both extend Equipment.

MultiFunctionDevice implements both, so it inherits two conflicting start() methods.

The compiler forces MultiFunctionDevice to override start() and explicitly resolve the conflict. <br> <br>

5. a. Room, House - Composition: A house is made up of rooms so and a room isn't a type of a house. <br> <br> 
    b. Boat, Fleet - Composition: A Fleet is made up of boats and a boat isn't a type of fleet. <br> <br>
    c. Cruiser, boat - Inheritance: A cruiser is a type of boat. <br> <br>
    d. Living room, house - Composition: A house is made up of living rooms and a living room isn't a type of house. <br> <br>
    e. Son, Child - Inheritance: A son is a type of child. <br> <br>
    f. Noun, word - Inheritance: A noun is a type of word. <br> <br>
    g. word, Sentene - Composition: A sentence is made up of words and a word isn't a type of sentence. <br> <br>
    h. child, family - Composition: A family is made up of children and a child isn't a type of family. <br> <br>