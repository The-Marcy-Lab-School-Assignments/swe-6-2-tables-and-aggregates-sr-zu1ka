# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

--- A data type is a classification that defines what kind of value a variable or database column can store, such as numbers, text, dates, or boolean values. It matters because the data type determines how the data is stored, processed, and what operations can be performed on it. For example, if you assign a number column as text, you may not be able to correctly perform calculations like addition or sorting numerically. If the wrong type is used, it can lead to errors or unexpected behavior, such as storing dates as strings and then being unable to properly filter or compare them chronologically.

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

--- A constraint is a rule applied to a database column that restricts the type of data that can be stored in it, helping maintain accuracy and integrity. Constraints ensure that the data entered follows certain conditions, which prevents invalid or inconsistent data from being saved.
One example is the PRIMARY KEY constraint, which enforces that each value in a column must be unique and not null. This ensures that every record in a table can be uniquely identified, such as a user ID in a users table.
Another example is the NOT NULL constraint, which enforces that a column cannot have empty or missing values. This is useful for required fields, like ensuring every user record must include an email address.

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

--- The WHERE clause is used to filter data before anything else happens, meaning it picks which rows you want to work with. On the other hand, the HAVING clause is used after the data has been grouped, so it filters the results of those groups, usually when you’re using things like COUNT or SUM.
Yes, you can definitely use both in the same query. First, WHERE narrows down the rows that match certain conditions, and then GROUP BY organizes those rows into groups. After that, HAVING steps in to filter those groups based on some condition.
For example, you could use WHERE to only look at orders from 2025, and then use HAVING to only show customers who made more than five orders during that time

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

--- A seed file is a script that automatically fills a database with sample or starter data. Instead of manually adding rows every time, you can run the seed file and quickly populate your tables with consistent data.
Seeding is especially important when working on a team because it makes sure everyone is working with the same data. This helps avoid confusion, since bugs or features can be tested under the same conditions. It also saves time, because new team members can set up the project and have a ready-to-use database right away instead of building it from scratch.

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
SELECT customer_name, SUM(total) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;

```
