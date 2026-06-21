#include <iostream>
#include <vector>
using namespace std;

struct Book {
    string title;
    string author;
    string isbn;
    bool available;
};

vector<Book> library;

void addBook() {
    Book b;

    cout << "\nEnter Title: ";
    cin.ignore();
    getline(cin, b.title);

    cout << "Enter Author: ";
    getline(cin, b.author);

    cout << "Enter ISBN: ";
    getline(cin, b.isbn);

    b.available = true;

    library.push_back(b);

    cout << "Book Added Successfully!\n";
}

void displayBooks() {
    cout << "\n----- Book List -----\n";

    for(int i = 0; i < library.size(); i++) {
        cout << "\nBook " << i + 1 << endl;
        cout << "Title : " << library[i].title << endl;
        cout << "Author: " << library[i].author << endl;
        cout << "ISBN  : " << library[i].isbn << endl;
        cout << "Status: "
             << (library[i].available ? "Available" : "Checked Out")
             << endl;
    }
}

void searchBook() {
    string key;

    cout << "\nEnter Title/Author/ISBN to Search: ";
    cin.ignore();
    getline(cin, key);

    bool found = false;

    for(Book b : library) {
        if(b.title == key || b.author == key || b.isbn == key) {
            cout << "\nBook Found\n";
            cout << "Title : " << b.title << endl;
            cout << "Author: " << b.author << endl;
            cout << "ISBN  : " << b.isbn << endl;
            cout << "Status: "
                 << (b.available ? "Available" : "Checked Out")
                 << endl;

            found = true;
        }
    }

    if(!found)
        cout << "Book Not Found!\n";
}

void checkoutBook() {
    string isbn;

    cout << "\nEnter ISBN to Checkout: ";
    cin >> isbn;

    for(int i = 0; i < library.size(); i++) {
        if(library[i].isbn == isbn) {

            if(library[i].available) {
                library[i].available = false;
                cout << "Book Checked Out Successfully!\n";
            }
            else {
                cout << "Book Already Issued!\n";
            }

            return;
        }
    }

    cout << "Book Not Found!\n";
}

void returnBook() {
    string isbn;
    int overdueDays;

    cout << "\nEnter ISBN to Return: ";
    cin >> isbn;

    for(int i = 0; i < library.size(); i++) {

        if(library[i].isbn == isbn) {

            if(!library[i].available) {

                library[i].available = true;

                cout << "Enter Overdue Days: ";
                cin >> overdueDays;

                double fine = overdueDays * 5;

                cout << "Book Returned Successfully!\n";
                cout << "Fine Amount = Rs." << fine << endl;
            }
            else {
                cout << "Book is already available in library.\n";
            }

            return;
        }
    }

    cout << "Book Not Found!\n";
}

int main() {

    int choice;

    do {
        cout << "\n====== LIBRARY MANAGEMENT SYSTEM ======\n";
        cout << "1. Add Book\n";
        cout << "2. Display Books\n";
        cout << "3. Search Book\n";
        cout << "4. Checkout Book\n";
        cout << "5. Return Book\n";
        cout << "6. Exit\n";

        cout << "Enter Choice: ";
        cin >> choice;

        switch(choice) {

            case 1:
                addBook();
                break;

            case 2:
                displayBooks();
                break;

            case 3:
                searchBook();
                break;

            case 4:
                checkoutBook();
                break;

            case 5:
                returnBook();
                break;

            case 6:
                cout << "Thank You!\n";
                break;

            default:
                cout << "Invalid Choice!\n";
        }

    } while(choice != 6);

    return 0;
}
