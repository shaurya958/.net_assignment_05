//Q1.Handling Division by Zero 
//Read two numbers and perform division. Use try-catch-finally. Catch 
//DivideByZeroException and display “Division by zero is not allowed.” In the finally block 
//display “Execution completed.” Ensure finally executes regardless of exceptions. 


//solution:

using System;

class DivisionExample
{
    static int Main()
    {
        try
        {
            Console.Write("Enter the first number (numerator): ");
            int num1 = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter the second number (denominator): ");
            int num2 = Convert.ToInt32(Console.ReadLine());

            int result = num1 / num2;
            Console.WriteLine("Result of division: " + result);
            return 0;
        }
        catch (DivideByZeroException)
        {
            Console.WriteLine("Division by zero is not allowed.");
            return 0;
        }

        finally
        {
            Console.WriteLine("Execution completed.");

        }
    }
}


//Q2.Multiple Catch Blocks 
//Read console input and convert to int. Handle FormatException, OverflowException, and a 
//generic Exception, with distinct messages. 


using System;

class MultipleCatchExample
{
    static void Main()
    {
        try
        {
            Console.Write("Enter a number: ");
            string input = Console.ReadLine();
            int number = Convert.ToInt32(input);
            Console.WriteLine("You entered: " + number);
        }
        catch (FormatException)
        {
            Console.WriteLine("Input format is incorrect. Please enter a valid integer.");
        }
        catch (OverflowException)
        {
            Console.WriteLine("The number entered is too large or too small for an Int32.");
        }
        catch (Exception ex)
        {
            Console.WriteLine("An unexpected error occurred: " + ex.Message);
        }
        finally
        {
            Console.WriteLine("Execution completed.");
        }
    }
}


//Q3.Custom Exception — NegativeSalaryException 
//Define NegativeSalaryException : Exception.If entered salary < 0, throw it and handle with a 
//clear error message. 


using System;

// Step 1: Define a custom exception class
class NegativeSalaryException : Exception
{
    public NegativeSalaryException(string message) : base(message)
    {
    }
}

class CustomExceptionExample
{
    static void Main()
    {
        try
        {
            Console.Write("Enter employee salary: ");
            double salary = Convert.ToDouble(Console.ReadLine());


            if (salary < 0)
            {
                throw new NegativeSalaryException("Salary cannot be negative.");
            }

            Console.WriteLine("Salary accepted: " + salary);
        }
        catch (NegativeSalaryException ex)
        {
            Console.WriteLine("Error: " + ex.Message);
        }
        catch (FormatException)
        {
            Console.WriteLine("Error: Please enter a valid numeric salary.");
        }
        finally
        {
            Console.WriteLine("Execution completed.");
        }
    }
}


//Q4.Banking Scenario — InsufficientBalanceException 
//Simulate withdrawal: if withdrawal > balance, throw custom InsufficientBalanceException;
//otherwise print remaining balance.  




using System;


class InsufficientBalanceException : Exception
{
    public InsufficientBalanceException(string message) : base(message)
    {
    }
}

class BankingScenario
{
    static void Main()
    {
        double balance = 5000;

        try
        {
            Console.WriteLine("Current Balance: " + balance);
            Console.Write("Enter withdrawal amount: ");
            double withdraw = Convert.ToDouble(Console.ReadLine());


            if (withdraw > balance)
            {
                throw new InsufficientBalanceException("Error: Insufficient balance for this withdrawal.");
            }

            balance -= withdraw;
            Console.WriteLine("Withdrawal successful!");
            Console.WriteLine("Remaining Balance: " + balance);
        }
        catch (InsufficientBalanceException ex)
        {
            Console.WriteLine(ex.Message);
        }
        catch (FormatException)
        {
            Console.WriteLine("Error: Please enter a valid numeric amount.");
        }
        finally
        {
            Console.WriteLine("Transaction process completed.");
        }
    }
}




//Q5.Student Marks Validation 
//Student class stores marks(0–100).If input outside range, throw InvalidMarksException. 
//Demonstrate validation and handling in Main().



using System;


class InvalidMarksException : Exception
{
    public InvalidMarksException(string message) : base(message)
    {
    }
}


class Student
{
    public int Marks { get; set; }

    public void SetMarks(int marks)
    {

        if (marks < 0 || marks > 100)
        {
            throw new InvalidMarksException("Marks must be between 0 and 100.");
        }

        Marks = marks;
    }
}


class StudentMarksValidation
{
    static void Main()
    {
        Student s1 = new Student();

        try
        {
            Console.Write("Enter student marks (0–100): ");
            int marks = Convert.ToInt32(Console.ReadLine());

            s1.SetMarks(marks);
            Console.WriteLine("Marks accepted: " + s1.Marks);
        }
        catch (InvalidMarksException ex)
        {
            Console.WriteLine("Error: " + ex.Message);
        }
        catch (FormatException)
        {
            Console.WriteLine("Error: Please enter numeric marks only.");
        }
        finally
        {
            Console.WriteLine("Validation process completed.");
        }
    }
}

