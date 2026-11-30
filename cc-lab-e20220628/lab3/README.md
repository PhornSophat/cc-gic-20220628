# Cloud Lab 3 Submission — AWS Storage Options

Copy this template to `cc-lab-YOUR_ID/lab3/README.md` in your own repository. Follow [the instructions](https://course.rathpisey.site/itc-i5gic-cc/doc/labs/lab3/lab3-instruction.md). Put your screenshots in `lab3/images/` with the file names below.

- **Student name:** PHORN Sophath
- **Student ID:** `e20220628`
- **Learner Lab user name:** `PHORN_SOPHATH`
- **Date completed:** 1 December 2026

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

**Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?**
`nvme1n1` (EC2 Nitro-based instances expose attached EBS volumes as NVMe block devices).

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

### 1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?

- **Why it answered 403 Forbidden initially:**
  By default, all Amazon S3 buckets and their objects are private. Even though **Block Public Access** was turned off and static website hosting was enabled, turning off Block Public Access only permits public policies to be attached—it does not by itself grant public permissions. Because there was no Access Control List (ACL) or bucket policy granting `s3:GetObject` permission to anonymous internet users (principal `*`), S3 denied access by default, resulting in HTTP `403 Forbidden`.
- **What changed after adding the bucket policy:**
  Adding a bucket policy with an explicit `"Effect": "Allow"`, `"Principal": "*"`, `"Action": "s3:GetObject"`, and `"Resource": "arn:aws:s3:::static-web-bucket-121314/*"` granted universal public read permissions to all objects in the bucket. When web browsers request `index.html` via the S3 website hosting endpoint, S3 evaluates this policy, permits anonymous retrieval, and returns HTTP `200 OK`.

---

### 2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?

- **Outcome:** The file saved on `instance-1`'s root volume would be **permanently deleted (lost)**.
- **Explanation:** In Amazon EC2, root EBS volumes have the `DeleteOnTermination` attribute set to `true` by default. When `instance-1` is terminated, AWS automatically deletes its attached root volume along with all files stored on it. In contrast, additional EBS volumes (like `Backup Volume`) are created independently of the instance lifecycle and have `DeleteOnTermination` set to `false` by default, allowing the volume and its data to persist across detachment, instance termination, and reattachment to another instance.

---

### 3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

- `mkfs` (*make file system*, e.g., `sudo mkfs -t ext4 /dev/nvme1n1`) formats a raw block storage device by initializing file system structures such as partition metadata, superblocks, and inode tables.
- When `Backup Volume` was first created and attached to `instance-1`, it was a brand-new, raw block device with no file system. Therefore, `mkfs` had to be executed on `instance-1` to create the `ext4` file system before any files or directories could be stored on it.
- Formatting permanently writes the file system onto the storage blocks of the EBS volume itself. When the volume was detached from `instance-1` and reattached to `instance-2`, the `ext4` file system and all stored data (including `testfile.txt`) remained intact.
- Running `mkfs` on `instance-2` would have formatted the device again, overwriting the existing file system and destroying all data on the volume. Therefore, `instance-2` only needed to mount the existing file system (`mount`) without running `mkfs`.

---

### 4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

- **Why EFS allows simultaneous use while EBS requires detachment:**
  - **Amazon EBS (Block Storage):** EBS provides raw block-level storage designed to act like a local physical hard drive attached to a single machine. Standard Linux file systems (like `ext4` or `xfs`) lack distributed locking mechanisms to coordinate simultaneous block-level writes from multiple operating systems. Mounting an EBS volume on multiple instances at the same time without clustered file system software would cause severe file system corruption. Therefore, an EBS volume must be detached from one instance before being attached to another.
  - **Amazon EFS (File Storage):** Amazon EFS is a managed distributed network file system based on the **NFSv4** protocol. EFS manages file locking, concurrency control, and POSIX compliance on the server side, allowing hundreds or thousands of EC2 instances to safely read and write to the same file system concurrently over the network.
- **Why instances had to be in the subnets of the mount targets:**
  - EFS file systems are accessed through **mount targets**, which provide Elastic Network Interfaces (ENIs) with private IP addresses in specific subnets (Availability Zones).
  - To communicate with EFS via NFS (TCP port 2049) across the VPC, each EC2 instance connects directly to the mount target in its own Availability Zone (`instance-1` in `us-east-1a` connects to the `us-east-1a` mount target, and `instance-3` in `us-east-1b` connects to the `us-east-1b` mount target). Placing instances and mount targets in the corresponding subnets ensures direct intra-VPC routing, low network latency, and enables security groups (`efs-sg` and `ec2instances-sg`) to properly allow NFS traffic.

---

### 5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.

- **(a) A website's images:**
  - **Choice:** **Amazon S3**
  - **Reason:** S3 is an object storage service designed for internet-accessible static media. It provides virtually unlimited scalability, 99.999999999% (11 9's) durability, low storage costs, and can serve files directly over HTTP/HTTPS or via CloudFront CDN without needing an EC2 instance or file system server.
- **(b) The disk of a database server:**
  - **Choice:** **Amazon EBS**
  - **Reason:** Relational databases (e.g., MySQL, PostgreSQL) require high-performance, single-digit millisecond latency block-level storage with configurable IOPS and throughput (e.g., `gp3` or `io2`) to handle frequent random read/write disk I/O operations and transactional logging.
- **(c) A folder shared by several web servers:**
  - **Choice:** **Amazon EFS**
  - **Reason:** EFS is a managed network file system (NFSv4) that supports concurrent read and write access from multiple EC2 instances simultaneously across different Availability Zones, providing POSIX compliance and automatic elastic scaling as shared files grow.

---

## Problems and how I solved them (optional)

- **Device Name Mapping on Nitro Instances:** When attaching `Backup Volume` as `/dev/sdf` in the AWS console, the instance exposed it as `/dev/nvme1n1` due to the Nitro hypervisor NVMe driver. Running `lsblk` confirmed the correct NVMe device name before formatting and mounting.
- **File Permissions on Mounted EBS Volume:** Attempting to write `testfile.txt` initially resulted in a permission denied error because the mount directory was root-owned. Elevating privileges using `sudo su` resolved the issue and allowed successful creation and reading of the test file.
- **EFS Utilities Build Space:** Compiling `amazon-efs-utils` from source required significant disk space for Rust, Go, and build tools on an 8 GiB instance. Ensuring sufficient disk space and mounting with the specific EFS file system ID (`fs-09bcd26a57856d223`) allowed seamless shared storage between `instance-1` and `instance-3`.

---

## AI note (optional)

Used AI assistance to analyze and articulate the architectural distinctions between block-level storage (EBS) and distributed network file systems (EFS), focusing on why traditional file systems require single-host attachment to prevent data corruption while NFSv4 handles multi-instance concurrency control.

---

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
