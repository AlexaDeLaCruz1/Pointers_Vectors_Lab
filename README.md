/*
Author: Alexa De La Cruz
Date: 2/4/2026
Purpose: Pointers, Vectors Lab
*/

#include <iostream>
#include <vector>
#include <string>
#include <limits>

//book class
class Book {
private:
    std::string title;
    std::string author;
    double price;

public:
    Book(std::string t, std::string a, double p) 
        : title(t), author(a), price(p) {}

    void displayInfo() const {
        std::cout << "Title: " << title << " | Author: " << author 
                  << " | Price: $" << price << std::endl;
    }
};

//inventory class
class Inventory {
private:
    std::vector<Book*> books;

public:
    ~Inventory() {
        for (Book* b : books) {
            delete b;
        }
        books.clear();
        std::cout << "Inventory destroyed" << std::endl;
    }

    void addBook(Book* bookPtr) {
        books.push_back(bookPtr);
    }

    void displayAll() const {
        if (books.empty()) {
            std::cout << "Inventory is currently empty." << std::endl;
            return;
        }
        for (size_t i = 0; i < books.size(); ++i) {
            std::cout << "[" << i << "] ";
            books[i]->displayInfo();
        }
    }

    void removeBook(int index) {
        if (index >= 0 && index < static_cast<int>(books.size())) {
            delete books[index];
            books.erase(books.begin() + index); //removes the pointer from vector
            std::cout << "Book removed successfully." << std::endl;
        } else {
            std::cout << "Invalid index" << std::endl;
        }
    }
};

//Main
int main() {
    Inventory store;
    int choice = 0;

    while (choice != 4) {
        std::cout << "\n--- Book Inventory Menu ---\n";
        std::cout << "1. Add New Book\n2. Display All Books\n3. Remove Book\n4. Quit\n";
        std::cout << "Enter choice: ";
        std::cin >> choice;

        if (choice == 1) {
            std::string t, a;
            double p;
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            std::cout << "Enter Title: "; getline(std::cin, t);
            std::cout << "Enter Author: "; getline(std::cin, a);
            std::cout << "Enter Price: "; std::cin >> p;
            
            store.addBook(new Book(t, a, p));

        } else if (choice == 2) {
            store.displayAll();

        } else if (choice == 3) {
            int idx;
            std::cout << "Enter index to remove: ";
            std::cin >> idx;
            store.removeBook(idx);
        }
    }

    return 0; // store goes out of scope here, ~Inventory() is called automatically.
}
