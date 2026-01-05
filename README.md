## Interface

Exercise 01

1.  Create an interface called  `Speaker`
2.  The interface must have a method speak()
3.  Create a class  `Person`  that implements  `Speaker`
4.  Inside  `speak()`, just print a message

---

Exercise 02

1.  Create an interface called  `Greeter`
2.  The interface must have a method  `greet()`
3.  Create two classes:  `Student`  and  `Teacher`
4.  Both must implement  `Greeter`
5.  Each  `greet()`  prints a different message

---

Exercise 03

1.  Create an interface called Animal
2.  The interface must have a method makeSound()
3.  Create two classes:  `Dog`  and  `Cat`
4.  Both must implement  `Animal`
5.  Create a function  `playSound(animal: Animal)`
6.  Inside the function, call  `animal.makeSound()`

## Abstract

#### Exercise 4 — Abstract class (no constructor)

---

1.  Create one abstract class (`Vehicle`)
2.  Create one implemented method (`move`)
3.  Create one abstract method (`makeNoise`)
4.  Create one class  `Car`  that extends the abstract class  `Vehicle`
5.  Implement the abstract method  `makeNoise`
6.  Call  `move`  and  `makeNoise`  functions

---

#### Exercise 5 — Abstract class with constructor & shared properties

1.  Create one Abstract class with constructor called  `Employee`
2.  Create one shared property called  `name`
3.  Create one implemented method called  `clockIn`. Log the  `name`  property into this method.
4.  Create one abstract method called  `work`
5.  Create one subclass called  `Developer`
6.  Implement the method  `work`. Log the  `name`  property into this method.
7.  Call the methods  `clockIn`  and  `work`.
