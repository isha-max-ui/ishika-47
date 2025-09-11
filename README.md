#include <iostream>
using namespace std;

int main() {
    double num1, num2;
    char op;

    cout << "=== Basic Calculator ===" << endl;
    
    // Get first number
    cout << "Enter the first number: ";
    cin >> num1;

    // Get operation
    cout << "Enter an operator (+, -, *, /): ";
    cin >> op;

    // Get second number
    cout << "Enter the second number: ";
    cin >> num2;

    // Perform calculation based on the operator
    switch (op) {
        case '+':
            cout << "Result: " << num1 << " + " << num2 << " = " << (num1 + num2) << endl;
            break;
        case '-':
            cout << "Result: " << num1 << " - " << num2 << " = " << (num1 - num2) << endl;
            break;
        case '*':
            cout << "Result: " << num1 << " * " << num2 << " = " << (num1 * num2) << endl;
            break;
        case '/':
            if (num2 != 0)
                cout << "Result: " << num1 << " / " << num2 << " = " << (num1 / num2) << endl;
            else
                cout << "Error: Division by zero is not allowed!" << endl;
            break;
        default:
            cout << "Error: Invalid operator!" << endl;
            break;
    }

    return 0;
}
