# CODESOFT_taskno.2
#include <iostream>
using namespace std;

int main()
{
    int choice;
    float num1, num2, result;

    cout << "===== SIMPLE CALCULATOR =====" << endl;

    cout << "1. Addition (+)" << endl;
    cout << "2. Subtraction (-)" << endl;
    cout << "3. Multiplication (*)" << endl;
    cout << "4. Division (/)" << endl;

    cout << "\nEnter first number: ";
    cin >> num1;

    cout << "Enter second number: ";
    cin >> num2;

    cout << "choose arithmetic operator: ";
    cin >> choice;

    if (choice == 1)
    {
        result = num1 + num2;
        cout << "Result = " << result;
    }
    else if (choice == 2)
    {
        result = num1 - num2;
        cout << "Result = " << result;
    }
    else if (choice == 3)
    {
        result = num1 * num2;
        cout << "Result = " << result;
    }
    else if (choice == 4)
    {
        if (num2 != 0)
        {
            result = num1 / num2;
            cout << "Result = " << result;
        }
        else
        {
            cout << "Error! Division by zero is not allowed.";
        }
    }
    else
    {
        cout << "Invalid choice!";
    }

    return 0;
}
