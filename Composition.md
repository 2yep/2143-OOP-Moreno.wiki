# Composition 
> A class that references one or more objects of other classes in instance variables. Uses a `has-a` relationship between classes involved.

Deciding between composition and inheritance is often determined by the `is-a` and `has-a` relationship. 

Common examples include a Jacuzzi **is a** hot tub. A history class **has a** professor. 

```cpp
// C++ program to implement a
// composition

// A point class
class Point {
private:
	int x;
	int y;
};

// Every location has a point.
// Every point has two coordinates.
// The above class's functionality
// is only to store the coordinates
// in two variables. Any functionality
// using the points is implemented
// here
class Location {
	Private : Point Source;
	Point Destination
};
```
In the classes given here, Location uses objects of class `Point` as its data members.

Source:
1. https://www.geeksforgeeks.org/introduction-to-complex-objects-and-composition/?ref=gcse