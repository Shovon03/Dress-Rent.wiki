

# S.O.L.I.D stands for 

**S** - Single-responsibility principle

**O **- Open-closed principle

**L** - Liskov substitution principle

**I** - Interface segregation principle

**D** - Dependency Inversion Principle

Purpose of SOLID Design Principales 

   1. To make the code more maintainable. 

   2. To make the code easier to read and understand
 
   3. To make it easier to quickly extend the system with new functionalities without breaking the existing ones. 

   4. To make the clean code. 

 **Example For (SRP)**

public class Task 

{

    public void downloadFile(String location)

    public void parse TheFile (File file)

    public void persistTheData(Data data)

}

**Example For (OCP)**

public abstract class Shape

{
   
   public abstract double Area();

}

public class Rectangle :shape

{

      public double Width{get; set;}

      public double height{get; set;}

  public overridde double Area()

  }
	
    return Width*Height;

  }

}

**Example For (LSP)**

This rule simply says that code that works with parent classes (or interfaces) should not break when those classes are replaced with child classes (or interface-implementing classes). 

**Example For (ISP)**

     Animal

	void feed();

    Pet extends Animal

	void groom()

    Dog extends Pet

	void feed()

	void groom()

    Tiger extends Animal

	void feed()
	
**Example For (DIP)**

 not upon concrete classes 