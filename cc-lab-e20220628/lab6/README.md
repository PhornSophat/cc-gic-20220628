# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** PHORN Sophath
- **Student ID:** `e20220628`
- **Learner Lab user name:** `PHORN_SOPHATH`
- **Bucket name:** `my-bucket-431950660559`
- **Date completed:** 11 December 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded `RSA.pdf` to the bucket. The function moved it into the `pdf/` folder. The screenshot shows the organized S3 object as `RSA.pdf` inside the `pdf/` folder.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

The CloudWatch log stream shows Lambda's start and end messages, reported file counts, the request ID, and execution duration.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

   1. **Amazon S3** receives the uploaded object and stores it temporarily at the original object key.
   2. S3 generates a bucket notification for the `PUT`/object-creation event.
   3. The S3 notification event is delivered to **AWS Lambda**, which invokes `educative-lambda-function`.
   4. **AWS Lambda** runs the Python function. The function reads the bucket name and object key from the event record.
   5. The function uses the AWS SDK (**Boto3**) to copy the object to a key beginning with its file-extension folder, such as `pdf/RSA.pdf`, and then deletes the original object.
   6. The function lists the remaining objects, counts objects under each folder, and prints messages such as `We have 2 pdf file(s).`
   7. Lambda's execution environment sends its standard output and runtime events to **Amazon CloudWatch Logs**.
   8. The CloudWatch log stream records the invocation's start, print output, end status, request ID, duration, and memory usage.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   The trigger is limited to `PUT` because the initial object upload is an S3 `PUT` event, while the function later uses `copy_object` to create the organized copy. Listening only for `PUT` prevents the function's copy operation from immediately invoking the function again.

   With **All object create events**, the function would also be invoked by events such as `Copy`/copy-creation events. In this code, an invocation caused by its own copy could try to process an already organized key or copy an object onto a conflicting key. The function could fail, Lambda may retry it, and code that continually creates new keys can loop indefinitely and generate unexpected costs. S3/AWS notifications are therefore restricted to the desired upload event type.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   - Permission to read and manage objects in the S3 bucket, including `s3:GetObject`, `s3:PutObject`/`s3:CopyObject`, `s3:ListBucket`, and `s3:DeleteObject`.
   - Permission to create and write CloudWatch Logs, including creating a log stream and sending log events, such as `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   **AWS Lambda** runs the code on AWS-managed infrastructure. AWS provisions and scales the execution environment; Learner Lab users do not start or stop servers.

   Billing is usage-based. Lambda charges for invocation requests and compute time (GB-seconds), calculated from allocated memory and execution duration. AWS may also charge separately for CloudWatch Logs storage/ingestion and S3 storage according to the account's pricing; the lab environment may reduce or waive the user's direct cost.
