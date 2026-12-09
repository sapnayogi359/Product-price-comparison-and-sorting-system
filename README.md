Product Price Comparison & Sorting System

Author: Sapna Yogi

Language: Python 3

Project area: Data Structures and Algorithms (DSA)

About the Project

The Product Price Comparison & Sorting System is a menu-driven Python program for managing a small list of products and comparing their prices. It demonstrates basic data-structure and algorithm concepts through product addition, display, sorting, searching, and price comparison.

Features

Add Product – add a product with a unique ID, name, and non-negative price.
Display All Products – show the products currently stored in the program.
Sort Low to High – arrange products by price in ascending order using Quick Sort.
Sort High to Low – arrange products by price in descending order using Insertion Sort.
Search by Product ID – find a product using a case-insensitive Linear Search.
Compare Two Products – compare two product prices and show which product is cheaper, or whether their prices are equal.
The program starts with three sample products so it can be tested immediately.
DSA Concepts Used
Concept / Algorithm
How it is used
List (dynamic array)
Stores product records as dictionaries.
Quick Sort
Sorts products by price from low to high.
Insertion Sort
Sorts products by price from high to low.
Linear Search
Searches for a product by its ID.
Algorithm Complexity
Quick Sort: average time complexity O(n log n); worst case O(n²).
Insertion Sort: worst-case time complexity O(n²).
Linear Search: worst-case time complexity O(n).
Requirements
Python 3. No third-party Python packages are required.
How to Run
Download or clone this repository.
Open the project folder in Visual Studio Code.
Open the VS Code terminal in that folder.
Check that Python 3 is available:
python3 --version
Run the program:
python3 sapna_yogi_product_price_comparison.py

Menu

1. Add Product
2. Display All Products
3. Sort Price: Low to High (Quick Sort)
4. Sort Price: High to Low (Insertion Sort)
5. Search Product by ID
6. Compare Prices of Two Products
7. Exit
Sample Products
Product ID
Product Name
Price (Rs.)
P101
Wireless Mouse
599.00
P102
Keyboard
899.00
P103
USB Drive 32GB
450.00
Important Note
Products are stored in memory while the program is running. Newly added products are not saved permanently; they are lost when the program exits.y
