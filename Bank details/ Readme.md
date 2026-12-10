#include <iostream>
using namespace std;

int main()
{
    int choice;

    cout << "1. Division";
    cout << "\n2. Bank Withdrawal";
    cout << "\n3. Check Negative Number";

    cout << "\nEnter your choice: ";
    cin >> choice;

    try
    {
        if(choice == 1)
        {
            int a, b;

            cout << "Enter two numbers: ";
            cin >> a >> b;

            if(b == 0)
                throw 1;

            cout << "Division = " << a / b;
        }

        else if(choice == 2)
        {
            int balance = 5000;
            int amount;

            cout << "Enter withdrawal amount: ";
            cin >> amount;

            if(amount <= 0 || amount > balance)
                throw "Invalid Bank Withdrawal!";

            cout << "Remaining Balance: "
                 << balance - amount;
        }

        else if(choice == 3)
        {
            int n;

            cout << "Enter a number: ";
            cin >> n;

            if(n < 0)
                throw 2.5;

            cout << "Number is positive.";
        }

        else
        {
            cout << "Invalid Choice!";
        }
    }

    catch(int x)
    {
        cout << "Error: Division by Zero!";
    }

    catch(const char* msg)
    {
        cout << "Error: " << msg;
    }

    catch(double x)
    {
        cout << "Error: Negative Number!";
    }

    return 0;
}