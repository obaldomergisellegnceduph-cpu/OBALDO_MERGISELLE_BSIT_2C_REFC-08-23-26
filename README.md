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
