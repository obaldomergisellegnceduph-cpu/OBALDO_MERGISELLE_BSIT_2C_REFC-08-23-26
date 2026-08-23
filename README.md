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



using System;
using System.Collections.Generic;

namespace ConsoleStar
{
    class Program
    {
        const int Width = 61;
        const int Height = 31;

        static void Main(string[] args)
        {
            char[,] canvas = new char[Height, Width];
            for (int y = 0; y < Height; y++)
                for (int x = 0; x < Width; x++)
                    canvas[y, x] = ' ';

            double centerX = Width / 2.0;
            double centerY = Height / 2.0;
            double radius = Height / 2.0 - 1; // Single radius for a perfect star outline

            int starPoints = 5;
            var points = new List<(double x, double y)>();
            
            // Calculate 5 vertices around the circle
            for (int i = 0; i < starPoints; i++)
            {
                double angle = -Math.PI / 2 + (2 * Math.PI / starPoints) * i;
                // Multiplied X by 2.2 to counteract terminal font aspect ratio stretching
                double x = centerX + (Math.Cos(angle) * radius * 2.2);
                double y = centerY + (Math.Sin(angle) * radius);
                points.Add((x, y));
            }

            // Connect points to form the star (0 -> 2 -> 4 -> 1 -> 3 -> 0)
            for (int i = 0; i < starPoints; i++)
            {
                var current = points[i];
                var next = points[(i + 2) % starPoints]; 
                DrawLine(canvas, current, next);
            }

            // Print the canvas
            for (int y = 0; y < Height; y++)
            {
                for (int x = 0; x < Width; x++)
                {
                    Console.Write(canvas[y, x]);
                }
                Console.WriteLine();
            }
        }

        static void DrawLine(char[,] canvas, (double x, double y) p1, (double x, double y) p2)
        {
            int precisionSteps = (int)Math.Max(Math.Abs(p2.x - p1.x), Math.Abs(p2.y - p1.y)) * 2 + 1;
            for (int i = 0; i <= precisionSteps; i++)
            {
                double t = (double)i / precisionSteps;
                int x = (int)Math.Round(p1.x + (p2.x - p1.x) * t);
                int y = (int)Math.Round(p1.y + (p2.y - p1.y) * t);

                if (x >= 0 && x < Width && y >= 0 && y < Height)
                {
                    canvas[y, x] = '*';
                }
            }
        }
    }
}


