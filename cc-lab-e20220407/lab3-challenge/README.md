# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

Copy this template to `cc-lab-YOUR_ID/lab3-challenge/README.md` in your own repository. Follow [the challenge](lab3-challenge.md). Put your screenshots in `lab3-challenge/images/` and your policy in `lab3-challenge/bucket-policy.json`.

- **Student name:** Yi-Monirom
- **Student ID:** e20220407
- **Learner Lab user name:** `voclabs/user5623389=YI_MONIROM`
- **Bucket name:** `clab-datastore-325103545513`
- **Date completed:** 2026-12-29

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

- The `"Resource"` line limits public read access (`s3:GetObject`) only to objects inside the `public/` prefix:
  `"Resource": "arn:aws:s3:::clab-datastore-325103545513/public/*"`

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?
   - Turning off the two bucket-policy **Block Public Access** settings was needed because S3 blocks saving any bucket policy that grants public access (`"Principal": "*"`) while those settings are enabled. Objects outside `public/` remain safe because S3 is **private by default** and the policy only allows `s3:GetObject` on `arn:aws:s3:::clab-datastore-325103545513/public/*` — so any other prefix or root object like `secret.txt` still returns `AccessDenied`.

2. What is a **noncurrent version**? Give an example from your own test.
   - When **Bucket Versioning** is enabled and you overwrite or delete an object, S3 keeps the previous copy instead of replacing or erasing it. That older, superseded copy is a **noncurrent version**. For example, if I upload a first version of `public/index.html` and then upload an updated `public/index.html` over it, the new file becomes the *current* version and the original file becomes a *noncurrent version*.

3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?
   - **S3 Standard-IA** (Infrequent Access) costs significantly less to store than S3 Standard while still keeping older versions intact for history, rollback, or accidental-overwrite recovery. Moving noncurrent versions to Standard-IA after 30 days cuts storage costs without losing the ability to restore an earlier version if needed.

## AI note (optional)

When saving my bucket policy failed with `Policy has invalid resource`, the AI assistant spotted that I had accidentally duplicated the `arn:aws:s3:::` prefix in the `Resource` line (`arn:aws:s3:::arn:aws:s3:::clab-datastore-325103545513/public/*`). I removed the extra prefix, saved the policy, and confirmed that `public/index.html` loaded in the browser while `secret.txt` at the bucket root returned `AccessDenied`.

## Clean up

- [x] All object versions deleted and the bucket deleted.
