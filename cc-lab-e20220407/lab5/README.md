# Cloud Lab 5 Submission — AWS Database Lab

Copy this template to `cc-lab-YOUR_ID/lab5/README.md` in your student repository. Follow [the lab instructions](lab5-instruction.md) and save your screenshots in `lab5/images/` with the file names below. This report is the single document that holds all your screenshots. Each heading labels the screenshot under it.

- **Student name:** YI MONIROM
- **Student ID:** e20220407
- **Learner Lab user name:** YI MONIROM
- **Date completed:** 26/11/2026

Make sure resource names, statuses and endpoints are readable in every screenshot. Never show your database passwords or the AWS access key, secret key or session token.

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

Optional: the signup or login page and a sample post. Delete the image line below if you did not take this screenshot.

![Signup and sample post](images/10-signup-post.png)


## 8. Final Infrastructure

Six-panel collage of the resources created: the EC2 instance, its security group, the RDS and Aurora databases, the DynamoDB table and the S3 bucket.

![Final infrastructure collage: EC2, security group, RDS, Aurora, DynamoDB and S3](images/09-final-infrastructure.png)

## Errors and troubleshooting (optional)

Screenshots of any error messages you met, and what you did about them.

---

## Questions

1. Signup writes to the Aurora **writer** endpoint and login reads from the **reader** endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?
   - With no Aurora Replica, the cluster reader endpoint resolves to the **single writer (primary) instance**. The reader endpoint is only a DNS alias that spreads read traffic across available reader instances; when there are none, Aurora sends the connection to the writer. Since the writer accepts `SELECT` statements, the login query still succeeds.
2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?
   - **`user_post` (SQL):** the post `id` (username + timestamp) as primary key and the `username`, i.e., the structured mapping of which user owns which post.
   - **`posts` (DynamoDB):** `post_id` as partition key plus `title`, `content` and the optional `media` URL of the object stored in S3.
   - **`/get_posts`:** runs `SELECT id, username FROM user_post`, then for each row calls `get_item(Key={'post_id': id})` on DynamoDB, adds the SQL `username` to the returned item, and returns the combined list. A missing DynamoDB item raises a 404.
3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?
   - Both cases generate the **same ID**, because the date is not part of the key. The second `INSERT` into `user_post` fails on the duplicate primary key and the request returns an error. Even if that insert succeeded, DynamoDB `put_item` would overwrite the existing item with the same partition key, so one post would be lost.
4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?
   - Posts are variable-shaped: some include media and others do not, so their fields differ from post to post. DynamoDB is schema-less, so optional attributes can be stored without fixed columns or empty `NULL` fields, and items are fetched directly by the `post_id` partition key. SQL is kept for the fixed-structure data (`users` and `user_post`).
5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.
   - **Plaintext passwords:** anyone who reads the database (via a breach, a snapshot or an overly privileged account) immediately gets usable credentials, and reused passwords would compromise accounts on other sites too. Passwords should be stored as salted hashes.
   - **Publicly readable bucket:** anyone who knows or guesses an object URL can download the media, including images meant to be private, and can drive up transfer costs. The bucket should stay private and serve objects through signed URLs or CloudFront.

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.
