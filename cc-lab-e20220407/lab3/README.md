# Cloud Lab 3 Submission — AWS Storage Options

Copy this template to `cc-lab-YOUR_ID/lab3/README.md` in your own repository. Follow [the instructions](lab3-instruction.md). Put your screenshots in `lab3/images/` with the file names below.

- **Student name:** YI MONIROM
- **Student ID:** e20220407
- **Learner Lab user name:** YI MONIROM
- **Date completed:** 19/11/2026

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

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

I get this volume ``nvme1n1``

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

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?
   - **Why 403 Forbidden:** By default, Amazon S3 blocks public access, and all buckets and objects are private. Enabling static website hosting only enables the website feature; it does not automatically grant public read permissions to the files.
   - **What changed after adding the bucket policy:** The bucket policy added an explicit public read permission (`s3:GetObject` with `"Principal": "*"`), allowing anonymous users over the internet to access and download the website files (`index.html`, `error.html`).

2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?
   - The file on the root volume would have been **permanently deleted**. By default, EC2 root EBS volumes have the `DeleteOnTermination` attribute enabled (`true`), so the volume and all data on it are automatically deleted when the instance terminates. In contrast, additional EBS volumes like `Backup Volume` persist independently.

3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?
   - **On `instance-1`:** A newly created EBS volume is raw block storage without a filesystem. Running `mkfs` creates the filesystem structure (e.g., ext4) so that the operating system can store files and directories.
   - **Not on `instance-2`:** The filesystem and data (`testfile.txt`) already existed on the volume from `instance-1`. Running `mkfs` on `instance-2` would have formatted the volume, overwriting the filesystem metadata and erasing all existing data. It only needed to be mounted with `mount`.

4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?
   - **Concurrent access vs EBS:** EFS is a managed Network File System (NFSv4) designed natively for shared, multi-attach file storage, allowing multiple EC2 instances to read and write concurrently across multiple AZs. Standard EBS volumes are block-level devices that can only attach to one EC2 instance at a time.
   - **Subnets of mount targets:** EFS provides access points via **mount targets** placed inside specific VPC subnets. Instances must reside in (or route directly to) the subnets where these mount targets exist to access the shared filesystem across the VPC network with low latency and proper security group filtering.

5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.
   - **(a) A website's images: S3** — Highly scalable, highly available, and cost-effective object storage designed for serving static media directly to web users over HTTP/HTTPS.
   - **(b) The disk of a database server: EBS** — High-performance, low-latency block-level storage with dedicated IOPS attached directly to a single compute instance, required for database transactional operations.
   - **(c) A folder shared by several web servers: EFS** — Shared network file system supporting concurrent read and write access simultaneously from multiple web server instances.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

- The AI tool explained that running `mkfs` again on `instance-2` would format the volume and erase `testfile.txt`. I checked this by verifying that the disk already had a filesystem using `lsblk -f` before mounting it directly with `sudo mount /dev/nvme1n1 /mnt/backup`, successfully preserving the file.

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.

