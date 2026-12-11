# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name:** YI MONIROM
- **Student ID:** e20220407
- **Learner Lab user name:** YI MONIROM
- **Bucket name:** my-bucket-325103545513
- **Date completed:** 11/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?
i uploaded the file zip type .gz ,Google Colab .pynb and Image type .png

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).


---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
   - **Amazon S3:** Uploading the file stores it in `my-bucket-325103545513` and emits an `S3:ObjectCreated:Put` (`PUT`) event.
   - **AWS Lambda (with AWS IAM):** The S3 event notification triggers `educative-lambda-function`, passing the bucket name and object key. Lambda runs `lambda_handler` using `LabRole` permissions to copy the file into its extension folder (`gz/`, `ipynb/`, `png/`), delete the original object, count files per folder, and `print()` the summary.
   - **Amazon CloudWatch Logs:** Lambda automatically streams the execution output and `print()` logs to `/aws/lambda/educative-lambda-function` in CloudWatch Logs.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
   - **Why PUT only:** A direct upload triggers a `PUT` event, whereas `s3.copy_object()` inside `lambda_function.py` triggers a `Copy` event.
   - **With All object create events:** Each `s3.copy_object()` call would trigger another `ObjectCreated:Copy` event, causing the Lambda function to invoke itself repeatedly in an **infinite loop**.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
   - **Amazon S3 permissions** (read, write, copy, delete, and list objects in the bucket) so the function can organize the uploaded files.
   - **Amazon CloudWatch Logs permissions** (`CreateLogGroup`, `CreateLogStream`, `PutLogEvents`) so Lambda can write execution logs to CloudWatch.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?
   - **Who runs the code:** **AWS Lambda** (serverless compute) automatically manages the underlying servers and runtime environment.
   - **What you pay for:** Only the **number of invocations (requests)** and **compute duration** (execution time × allocated memory), with zero cost when idle.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
