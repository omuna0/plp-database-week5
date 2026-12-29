
# Assignment: Database Indexing and Optimization

**Database:** MySQL

## Question 1: Drop an Index

Write an SQL query to drop an index named `IdxPhone` from the `customers` table.

```sql
DROP INDEX IdxPhone ON customers;
```

**Explanation:** The `DROP INDEX` statement removes the index named `IdxPhone` from the customers table.

## Question 2: Create a User Account

Write an SQL query to create a user named `bob` with the specified password, restricted to the localhost hostname.

```sql
CREATE USER 'bob'@'localhost'
IDENTIFIED BY '_S$cu3r3!';
```

**Explanation:** The `CREATE USER` statement creates a MySQL user named bob. The `localhost` restriction allows the user to connect only from the local server.

## Question 3: Grant INSERT Privilege

Write an SQL query to grant the `INSERT` privilege to user bob on the `salesDB` database.

```sql
GRANT INSERT ON salesDB.*
TO 'bob'@'localhost';
```

**Explanation:** The `GRANT INSERT` statement allows bob to insert records into tables within the salesDB database.

## Question 4: Change User Password

Write an SQL query to change the password for user bob.

```sql
ALTER USER 'bob'@'localhost'
IDENTIFIED BY '_P$55!23';
```

**Explanation:** The `ALTER USER` statement changes the password of the existing bob account.

## Conclusion

In this assignment, I practiced database indexing, user account creation, granting database privileges, and changing user passwords. These SQL commands help improve database management, security, and access control.

---

**Submission Information**

- File name: `answers.md`
- Database: MySQL
- Format: Markdown
