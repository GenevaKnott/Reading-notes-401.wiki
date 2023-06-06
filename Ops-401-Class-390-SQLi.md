### Readings: SQLi with Burp Suite, WebGoat


[Understanding SQL Injection, Identification and Prevention](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1)

1. What is SQL injection?

    SQL injection is a type of security vulnerability that occurs when an attacker maliciously inserts or "injects" malicious SQL (Structured Query Language) code into a database query through a vulnerable application. It takes advantage of improper handling of user input, usually in web applications that interact with a database.

2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?

     When a web application uses user input directly in a database query without proper validation or sanitization, an attacker can craft specially crafted input that includes SQL code. When this input is processed by the application and sent to the database, the malicious SQL code is executed along with the legitimate query. Successful SQL injection can be severe. It allows the attacker to manipulate the database in unintended ways, such as extracting, modifying, or deleting data. They can potentially gain unauthorized access to sensitive information, bypass authentication mechanisms, or even take control of the entire database server.

3. What are some ways to prevent SQL injection attacks on a web server?

    
    To prevent SQL injection attacks on a web server:

    + Use parameterized queries or prepared statements.
    + Validate and sanitize user input.
    + Follow the principle of least privilege for database permissions.
    + Minimize the use of dynamic SQL.
    + Keep software up to date with patches and updates.
    + Implement a web application firewall.
    + Train developers on secure coding practices.


## Things I reviewed
