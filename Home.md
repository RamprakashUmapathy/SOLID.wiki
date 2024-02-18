# Single Responsibility Principle (SRP)

The Single Responsibility Principle (SRP) is one of the SOLID principles of object-oriented design. It emphasizes that a class should have only one reason to change, meaning it should have a single responsibility or job.

## Key Points and Guidelines:

1. **Separation of Concerns:** Each class or module should be responsible for one and only one concern or functionality. This helps in isolating changes related to a specific aspect of the system.

2. **Encapsulation:** Encapsulate the functionality related to a single responsibility within a class. This includes both data and behavior.

3. **High Cohesion:** Aim for high cohesion within a class, meaning the members (methods and properties) of a class should be closely related and contribute to a single purpose.

4. **Low Coupling:** Classes should be loosely coupled, depending on abstractions or interfaces rather than concrete implementations. This allows for flexibility and easier substitution of components.

## Example (C#):

```csharp
// Before SRP
public class Report
{
    public string Title { get; set; }
    public string Content { get; set; }

    public void GenerateReport()
    {
        // Generate the report content
    }

    public void SaveToFile()
    {
        // Save the report to a file
    }
}

// After SRP
public class Report
{
    public string Title { get; set; }
    public string Content { get; set; }
}

public class ReportGenerator
{
    public string GenerateReportContent(Report report)
    {
        // Generate the report content
    }
}

public class ReportSaver
{
    public void SaveToFile(Report report)
    {
        // Save the report to a file
    }
}

```
### Open/Closed Principle (O):

**Definition:** Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification.

**Example in C#:**

```csharp
// This is an example of a class that violates the Open/Closed Principle
public class Rectangle
{
    public double Width { get; set; }
    public double Height { get; set; }
}

public class AreaCalculator
{
    public double CalculateArea(Rectangle rectangle)
    {
        return rectangle.Width * rectangle.Height;
    }
}

```

In this example, the AreaCalculator class calculates the area of a rectangle based on its width and height. Now, let's say you want to extend this to calculate the area of a circle. If you follow the Open/Closed Principle, you would create an interface and implement it for both rectangle and circle:

```csharp

// Interface for shapes
public interface IShape
{
    double CalculateArea();
}

// Rectangle class implementing the IShape interface
public class Rectangle : IShape
{
    public double Width { get; set; }
    public double Height { get; set; }

    public double CalculateArea()
    {
        return Width * Height;
    }
}

// Circle class implementing the IShape interface
public class Circle : IShape
{
    public double Radius { get; set; }

    public double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
}

// Updated AreaCalculator class using the IShape interface
public class AreaCalculator
{
    public double CalculateArea(IShape shape)
    {
        return shape.CalculateArea();
    }
}
```

With this approach, you can add new shapes (like Circle) without modifying the existing AreaCalculator or other shape classes. This adheres to the Open/Closed Principle by allowing extension without modification.

### Liskov Substitution Principle (L):

**Definition:** Objects of a superclass should be able to be replaced with objects of a subclass without affecting the correctness of the program.

**Explanation:**
The Liskov Substitution Principle (LSP) is one of the SOLID principles in object-oriented design. It emphasizes that objects of a base class should be replaceable with objects of a derived class without affecting the correctness of the program. In other words, a subclass should be able to substitute its parent class without altering the desirable properties of the program.

**Example in C#:**

Suppose we have a class hierarchy representing shapes:

```csharp
// Base class representing a shape
public class Shape
{
    public virtual double Area()
    {
        return 0;
    }
}

// Derived class representing a rectangle
public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }

    public override double Area()
    {
        return Width * Height;
    }
}

// Derived class representing a square
public class Square : Shape
{
    public double Side { get; set; }

    public override double Area()
    {
        return Side * Side;
    }
}
```

