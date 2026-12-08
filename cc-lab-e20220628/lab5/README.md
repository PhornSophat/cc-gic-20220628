# Cloud Lab 5 Submission — AWS Database Lab

Copy this template to `cc-lab-YOUR_ID/lab5/README.md` in your student repository. Follow [the lab instructions](https://course.rathpisey.site/itc-i5gic-cc/doc/labs/lab5/lab5-instruction.md) and save your screenshots in `lab5/images/` with the file names below. This report is the single document that holds all your screenshots. Each heading labels the screenshot under it.

- **Student name:** PHORN Sophath
- **Student ID:** `e20220628`
- **Learner Lab user name:** `PHORN_SOPHATH`
- **Date completed:** 8 December 2026

> Make sure resource names, statuses and endpoints are readable in every screenshot. Never show your database passwords or the AWS access key, secret key or session token.

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security Group Rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the Running state with `aws-database-options-security-group` attached.

![EC2 Instance Running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 Bucket](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status Available and its endpoint visible.

![RDS DB Instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status Available and its writer and reader endpoints visible.

![Aurora DB Status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status Active and its partition key `post_id` visible.

![DynamoDB Table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application Start Terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application Running in Browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final Infrastructure Collage](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and Sample Post](images/10-signup-post.png)

---

## Errors and troubleshooting (optional)

No blocking errors were encountered during the final setup; all services (EC2, S3, RDS, Aurora, DynamoDB, and the React/FastAPI application) started and connected as expected.

---

## Questions

### 1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

- **Which instance answers:** The **primary (writer) instance** (`aws-dbo-aurora-instance-1`) answers the reader endpoint.
- **Why it still works:** Every Amazon Aurora DB cluster automatically provisions both a cluster (writer) endpoint and a reader endpoint. When there are **no Aurora Replicas** in the cluster, Aurora's reader endpoint routes read connections directly to the single primary writer instance. Because both endpoints resolve to the same writer instance (and Aurora's underlying shared cluster storage), `SELECT` queries during login succeed normally without requiring a separate replica.

---

### 2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

- **`user_post` table (RDS MySQL):** Stores the relational ownership mapping between users and posts—specifically `username` and `post_id`.
- **`posts` table (DynamoDB):** Stores the actual post content/payload keyed by `post_id` (the partition key), including fields such as the post `title`, `content` (body text), and any associated image/media URL.
- **How `/get_posts` joins them:** Because RDS (SQL) and DynamoDB (NoSQL) are separate database systems, `/get_posts` performs an **application-level join** in the backend:
  1. It queries the RDS `user_post` table to fetch all `(username, post_id)` records.
  2. Using each `post_id`, it retrieves the corresponding post item (`title`, `content`, etc.) from the DynamoDB `posts` table.
  3. It merges the author (`username`) from RDS with the post content from DynamoDB into a unified response returned to the frontend.

---

### 3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

- Because `post_id` only combines `username` and `%H:%M:%S` (hours, minutes, seconds) with **no date** and **no sub-second or unique identifier (e.g., UUID)**, **ID collisions** occur in both scenarios:
  - **Two posts in the same second:** Both posts generate the exact same `post_id`. In DynamoDB, inserting an item with an existing partition key (`post_id`) **overwrites** the first post's content with the second post's data. In RDS `user_post`, if `post_id` has a unique/primary key constraint, the second insert fails with a duplicate key error (or creates duplicate mappings pointing to the single overwritten DynamoDB item).
  - **Two posts on different days at the same time (e.g., `19:23:05` on Day 1 and `19:23:05` on Day 2):** Because the date is omitted, the exact same `post_id` is generated again, causing the newer post to **collide with and overwrite** the previous day's post in DynamoDB (and conflict in RDS).

---

### 4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

- The lab demonstrates **polyglot persistence**—choosing the best database engine for each type of data:
  - **Relational databases (RDS / Aurora)** handle structured, relational entities (`users` and `user_post`) where joins, foreign-key relationships, and fixed schemas are appropriate.
  - **DynamoDB (NoSQL)** handles unstructured/semi-structured post payloads (`title`, `content`, optional media links) accessed directly by `post_id`. Storing post content in DynamoDB keeps large text payloads out of the relational tables, provides **consistent low-latency key-value lookups and writes**, offers a **flexible schema** (new post attributes can be added without SQL schema migrations), and **scales horizontally** as post volume increases.

---

### 5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

- **Storing plaintext passwords in `users`:** If the database is breached (e.g., via SQL injection, leaked credentials, or exposed backups), **all user passwords are immediately exposed in plaintext**, allowing attackers to compromise user accounts directly as well as attempt credential stuffing on other websites where users reused the same password.
- **Public-read S3 bucket (`Principal: "*"`, `s3:GetObject`):** **Anyone on the internet can read and download any object** in the bucket if they know or guess/enumerate its key, risking unauthorized access to private user-uploaded files/images as well as unwanted bandwidth consumption from hotlinking or scraping.
