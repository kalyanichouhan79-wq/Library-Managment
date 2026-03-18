# Library Management System (SQL Project)

##  Project Description

The **Library Management System** is a SQL-based project designed to efficiently manage and organize library operations. This system stores structured data related to members, books, authors, and borrowing activities, allowing easy tracking and analysis of library usage.

The project demonstrates how relational databases can be used to handle real-world scenarios such as issuing books, tracking due dates, managing returns, and generating insights through SQL queries.

---

## Objectives

* To design a structured relational database for a library system
* To implement relationships using primary and foreign keys
* To perform data analysis using SQL queries
* To simulate real-world library operations digitally

---

## Database Design

The project uses a database named **`library_management`** which consists of the following tables:

### Members Table

Stores information about registered users of the library.

* `member_id` – Unique identifier for each member
* `name` – Full name of the member
* `email` – Contact email
* `join_date` – Date of registration

---

###  Books Table

Contains details of books available in the library.

* `book_id` – Unique book identifier
* `title` – Name of the book
* `author` – Author name
* `isbn` – Unique ISBN number
* `publication_year` – Year of publication
* `genre` – Category of the book

---

### Authors Table

Maintains records of authors.

* `author_id` – Unique identifier
* `author_name` – Name of the author

---

###  Book_Authors Table

A junction table used to establish a **many-to-many relationship** between books and authors.

* `book_id` – References Books table
* `author_id` – References Authors table

---

###  Loans Table

Tracks all book borrowing transactions.

* `loan_id` – Unique transaction ID
* `member_id` – References Members table
* `book_id` – References Books table
* `loan_date` – Date when book was issued
* `due_date` – Expected return date
* `return_date` – Actual return date (NULL if not returned)

---

## 🔗 Relationships Overview

* A **member** can borrow multiple books
* A **book** can be borrowed multiple times
* A **book** can have multiple authors
* An **author** can write multiple books

These relationships are implemented using **foreign keys**, ensuring data integrity and consistency.

---

##  Key Features & Queries

This project includes several SQL queries to analyze and manage the system:

###  Book Tracking

* Identify books that are currently issued and not yet returned

###  Usage Analysis

* Count how many times each book has been borrowed
* Find the most popular genres among readers

###  Due & Overdue Management

* Detect members with overdue books based on due date

###  Performance Metrics

* Calculate the average number of days books are kept

### Member Insights

* Identify frequent borrowers
* Track monthly active members

###  Author Analysis

* Find authors whose books were never borrowed
* Identify the most prolific author

###  Loan Analysis

* Determine books with the longest borrowing duration

---

##  Technologies Used

* **SQL (MySQL)** for database creation and queries

---

##  How to Run the Project

1. Clone this repository
2. Open MySQL Workbench or any SQL editor
3. Execute the SQL script file
4. Run the queries to view results

---

## Learning Outcomes

* Understanding of relational database design
* Hands-on experience with SQL commands and queries
* Working with JOINs, aggregations, and date functions
* Real-world problem-solving using database systems
