# Midterm Practical Exam — Variant 10 (Warm-Standby Failover with an Elastic IP and EBS)

- **Student name:* YI MONIROM*
- **Student ID:*e20220407*
- **Learner Lab user name:*YI-MONIROM*
- **Elastic IP address:*10.84.0.0/16*
- **Date completed:**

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
EBS volumes can only attach to EC2 instances in the same Availability Zone, so web-standby had to be in us-east-1a. If us-east-1a were completely lost, you would recover the data by creating a new EBS volume from an EBS Snapshot in another Availability Zone like us-east-1b.

## Clean-Up Confirmation
- [ ] `site-eip` released, `web-standby`, `web-primary`, `site-data`, `site-sg`, `ha-igw`, and `ha-vpc` deleted.