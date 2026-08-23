using System;

class Program
{
    static void Main()
	{
	
        int age = 18;
           
        string name = "Mergiselle";
		
        bool isOnline = true;
		
        double price = 16.99;
		
        Console.WriteLine(age);
        Console.WriteLine(name);
        Console.WriteLine(isOnline);
        Console.WriteLine(price);
	}
}



using System;

class Program
{
    static void Main()
	{
	
        int age = 18;
        
        string name = "Mergiselle";
		
        bool isOnline = true;

        double price = 16.99;

		char letter = 'M';

        // Displaying all of them on the screen
        Console.WriteLine($"Hi, Im {name}, I am {age}. Online Status: {isOnline}, and I bought a cake with the value of {price}. at the store named {letter}.");
	}
}



using System;

class Program
{
	static void Main()
	{
		//Input Function
		    Console.Write("Enter Name: ");
		string name = Console.ReadLine();
		
		Console.Write("How old are you? ");
		int age = Convert.ToInt32(Console.ReadLine());
		
		Console.Write("How much money do you have? ");
		double price = double.Parse(Console.ReadLine());
		
		Console.Write("What letter grade did you get? ");
		char grade = Convert.ToChar(Console.ReadLine());
		
		Console.Write("Are you a student? (true/false) ");
		bool isStudent = bool.Parse(Console.ReadLine());
		
		//Display all in one sentence
		Console.WriteLine("\n=== Your Info ===");
		Console.WriteLine($"Name: {name} ");
		Console.WriteLine($"Age: {age} ");
		Console.WriteLine($"Money: ${price} ");
		Console.WriteLine($"Grade: {grade} ");
		Console.WriteLine($"Student: {isStudent} ");
	}
}
