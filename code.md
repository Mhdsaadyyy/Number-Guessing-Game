#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    int bestScore = 0;
    srand(time(0));

    char playAgain = 'y';
    while (playAgain == 'y' || playAgain == 'Y') {
        int minvalue, maxvalue, maxAttempts;
        cout << "Welcome to the Number Guessing Game" << endl;
        cout << "Enter minimum value: ";
        cin >> minvalue;
        cout << "Enter maximum value: ";
        cin >> maxvalue;

        if (minvalue >= maxvalue) {
            cout << "Invalid range! Maximum must be greater than minimum." << endl;
            continue;
        }

        cout << "Enter the maximum number of guesses allowed: ";
        cin >> maxAttempts;

        int secret = rand() % (maxvalue - minvalue + 1) + minvalue;

        cout << "\nI have selected a number between " << minvalue 
             << " and " << maxvalue << "." << endl;
        cout << "You have " << maxAttempts << " attempts to guess it!" << endl;

        int attempts = 0;
        bool guessed = false;

        while (attempts < maxAttempts) {
            int guess;
            cout << "Attempt " << (attempts + 1) << ": Enter your guess: ";
            cin >> guess;
            attempts++;

            if (guess < secret) {
                cout << "Too low!" << endl;
            } else if (guess > secret) {
                cout << "Too high!" << endl;
            } else {
                cout << "Congratulations! You guessed the number in " 
                     << attempts << " attempts!" << endl;
                guessed = true;
                if (bestScore == 0 || attempts < bestScore) {
                    bestScore = attempts;
                }
                break;
            }
        }

        if (!guessed) {
            cout << "Out of attempts! The number was " << secret << endl;
        }

        if (bestScore > 0) {
            cout << "Best score so far: " << bestScore << " attempts" << endl;
        }

        cout << "Do you want to play again? (y/n): ";
        cin >> playAgain;
    }

    cout << "Thanks for playing! Goodbye!" << endl;
    return 0;
}
