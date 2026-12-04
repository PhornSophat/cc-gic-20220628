# Midterm Practical Exam — Variant 10 (Warm-Standby Failover with an Elastic IP and EBS)

- **Student name:** PHORN Sophath
- **Student ID:** `e20220628`
- **Learner Lab user name:** `PHORN_SOPHATH`
- **Elastic IP address:** `100.25.161.123`
- **Date completed:** 4 December 2026

## 1. Custom VPC
![ha-vpc subnet and route table](images/01-ha-vpc-subnet.png)

## 2. Data Volume on the Primary
![site-data mounted by UUID on web-primary](images/02-primary-volume-mounted.png)

## 3. Elastic IP on the Primary
![site-eip on web-primary](images/03-eip-on-primary.png)
![Notices served by web-primary](images/04-notices-from-primary.png)

## 4. Failover
![Primary stopped, volume on web-standby](images/05-volume-moved.png)
![site-eip on web-standby](images/06-eip-on-standby.png)
![Same notices served by web-standby](images/07-notices-from-standby.png)

## 5. Reboot Test
![Volume mounted after reboot](images/08-standby-after-reboot.png)

## 6. README Question
**Why us-east-1a, and what if the whole Availability Zone were lost (1–3 sentences):**

Amazon EBS volumes are Availability Zone-scoped resources, so `web-standby` had to be in `us-east-1a` in order to attach and mount `site-data` directly without copying data. If the entire `us-east-1a` Availability Zone were lost, the notices could be recovered using an **EBS Snapshot** (which is backed up regionally in Amazon S3) to create a new EBS volume in another healthy Availability Zone (such as `us-east-1b`) and attach it to a new instance there.

## Clean-Up Confirmation
- [ ] `site-eip` released, `web-standby`, `web-primary`, `site-data`, `site-sg`, `ha-igw`, and `ha-vpc` deleted.
