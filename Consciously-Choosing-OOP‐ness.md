This might just be a "me thing", but as we were discussing this morning, we might want to be deliberate in choose whether to go with a pure functional programming approach or a more object-oriented approach in our implementation. Rather than simply use techniques that appeal to us as software engineers, we might want to forego some software engineering constructs in the interest of making the codebase more accessible to more people.

But it isn't simply a matter of choosing to go "OO" or not, or to use classes or not. Here's 9 Levels of OOP-ness I got from ChatGPT that I rather like.

## 1. Pure Functions

    Description: Functions that return the same output given the same input without side effects.
    Example (Python):

```
    def add(a, b):
        return a + b
```

## 2. Encapsulation Using Structs (C-style)

    Description: Grouping related data together in a single structure, but without methods.
    Example (C):

```
    struct Point {
        int x;
        int y;
    };
```

   Note that a python module (file) can function in many ways as a C struct. Also note that there all members are public. There are no private or protected members.

## 3. Encapsulation with Methods (Basic Classes)

    Description: Bundling data (attributes) and behavior (methods) together in a class.
    Example (Python):

```
    class Point:
        def __init__(self, x, y):
            self.x = x
            self.y = y
        
        def move(self, dx, dy):
            self.x += dx
            self.y += dy
```

## 4. Encapsulation and Inheritance

    Description: Creating a new class from an existing class (base class), inheriting its attributes and methods.
    Example (Python):

```
    class Animal:
        def __init__(self, name):
            self.name = name
        
        def speak(self):
            pass

    class Dog(Animal):
        def speak(self):
            return f"{self.name} says Woof!"
```

## 5. Polymorphism

    Description: The ability to call the same method on different objects and have each of them respond in their own way.
    Example (Python):

```
    class Cat(Animal):
        def speak(self):
            return f"{self.name} says Meow!"

    animals = [Dog("Rex"), Cat("Whiskers")]
    for animal in animals:
        print(animal.speak())
```

## 6. Abstract Base Classes

    Description: Classes that cannot be instantiated on their own and require subclasses to provide implementations for abstract methods.
    Example (Python):

```
    from abc import ABC, abstractmethod

    class Shape(ABC):
        @abstractmethod
        def area(self):
            pass

    class Rectangle(Shape):
        def __init__(self, width, height):
            self.width = width
            self.height = height
        
        def area(self):
            return self.width * self.height
```

7. Interfaces

    Description: A contract that defines a set of methods that implementing classes must provide, without providing any implementation.
    Example (Java):

```
    interface Shape {
        double area();
    }

    class Circle implements Shape {
        private double radius;
        
        public Circle(double radius) {
            this.radius = radius;
        }

        public double area() {
            return Math.PI * radius * radius;
        }
    }
```

## 8. Templates (C++) / Generics (Java)

    Description: Allowing classes and methods to operate on objects of various types while providing compile-time type safety.
    Example (C++):

```
    template <typename T>
    class Box {
    private:
        T content;
    public:
        void setContent(T content) {
            this->content = content;
        }
        
        T getContent() {
            return content;
        }
    };
```

## 9. Templated Abstract Base Classes

    Description: Combining templates/generics with abstract base classes to create flexible, type-safe base classes that enforce a contract for derived classes.
    Example (C++):

```
    template <typename T>
    class AbstractShape {
    public:
        virtual T area() const = 0;  // Pure virtual function
    };

    class Rectangle : public AbstractShape<double> {
    private:
        double width, height;
    public:
        Rectangle(double w, double h) : width(w), height(h) {}
        double area() const override {
            return width * height;
        }
    };
```

This progression illustrates the gradual incorporation of OOP principles into a functional programming foundation, from simple encapsulation to advanced use of generics and abstract base classes.


I'm going to recommend that we consciously selected "Level 3" for LASER.