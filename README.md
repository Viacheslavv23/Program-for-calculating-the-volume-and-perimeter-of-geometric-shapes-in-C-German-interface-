#include <iostream>
#include <cmath>

using namespace std;

double read_double(string text)
{
    double value;
    cout << text;
    cin >> value;
    return value;
}

void nope()
{
    cout << "nope" << endl;
}

void calculate_Dreieck()
{
    cout << "Sie haben ein Dreieck gewählt" << endl;
    double a = read_double("Seite a: ");
    double b = read_double("Seite b: ");
    double c = read_double("Seite c: ");
    string wahl;
    cout << "1 - Umfang, 2 - Fläche: ";
    cin >> wahl;

    if (wahl == "1")
    {
        double P = a + b + c;
        cout << "Umfang des Dreiecks: " << P << endl;
    }
    else if (wahl == "2")
    {
        double s = (a + b + c) / 2;
        double A = sqrt(s * (s - a) * (s - b) * (s - c));
        cout << "Fläche des Dreiecks: " << A << endl;
    }
    else
    {
        nope();
    }
}

void calculate_Quadrat()
{
    cout << "Sie haben ein Quadrat gewählt" << endl;
    double a = read_double("Seite a: ");
    string wahl;
    cout << "1 - Umfang, 2 - Fläche: ";
    cin >> wahl;

    if (wahl == "1")
    {
        cout << "Umfang des Quadrats: " << a * 4 << endl;
    }
    else if (wahl == "2")
    {
        cout << "Fläche des Quadrats: " << a * a << endl;
    }
    else
    {
        nope();
    }
}

void calculate_Rechteck()
{
    cout << "Sie haben ein Rechteck gewählt" << endl;
    double a = read_double("Seite a: ");
    double b = read_double("Seite b: ");
    string wahl;
    cout << "1 - Umfang, 2 - Fläche: ";
    cin >> wahl;

    if (wahl == "1")
    {
        cout << "Umfang des Rechtecks: " << 2 * (a + b) << endl;
    }
    else if (wahl == "2")
    {
        cout << "Fläche des Rechtecks: " << a * b << endl;
    }
    else
    {
        nope();
    }
}

void calculate_Kreis()
{
    cout << "Sie haben einen Kreis gewählt" << endl;
    double r = read_double("Radius: ");
    string wahl;
    cout << "1 - Umfang, 2 - Fläche: ";
    cin >> wahl;

    if (wahl == "1")
    {
        cout << "Umfang des Kreises: " << 2 * M_PI * r << endl;
    }
    else if (wahl == "2")
    {
        cout << "Fläche des Kreises: " << M_PI * r * r << endl;
    }
    else
    {
        nope();
    }
}

int main()
{
    cout << "=== Geometrie Rechner ===" << endl;
    cout << "1 - Dreieck" << endl;
    cout << "2 - Quadrat" << endl;
    cout << "3 - Rechteck" << endl;
    cout << "4 - Kreis" << endl;

    string first_choice;
    cout << "Wählen Sie eine geometrische Form: ";
    cin >> first_choice;

    if (first_choice == "1")
    {
        calculate_Dreieck();
    }
    else if (first_choice == "2")
    {
        calculate_Quadrat();
    }
    else if (first_choice == "3")
    {
        calculate_Rechteck();
    }
    else if (first_choice == "4")
    {
        calculate_Kreis();
    }
    else
    {
        nope();
    }

    return 0;
}
