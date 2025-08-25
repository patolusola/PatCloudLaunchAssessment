# Assessment Project - CloudLaunch 

## Overview
This repository contains the deliverables for the CloudLaunch assignment.

**What I implemented**
- **Task 1 — S3 static website + IAM user**
  - `pat-cloudlaunch-site-bucket`: S3 static site hosting configured with `index.html`.
  - `pat-cloudlaunch-private-bucket`: private bucket, `cloudlaunch-pat` has `s3:GetObject` & `s3:PutObject`.
  - `pat-cloudlaunch-visible-only-bucket`: private, `cloudlaunch-pat` can list the bucket but cannot get objects.
  - IAM user `cloudlaunch-pat` has a custom S3 policy 'PatCloudLaunchS3Policy.json`.

- **Task 2 — VPC design**
  - VPC: `pat-cloudlaunch-vpc` (CIDR `10.0.0.0/16`)
  - Subnets:
    - `pat-cloudlaunch-public-subnet` — `10.0.1.0/24`
    - `pat-cloudlaunch-app-subnet` — `10.0.2.0/24`
    - `pat-cloudlaunch-db-subnet` — `10.0.3.0/28`
  - Internet Gateway: `pat-cloudlaunch-igw` attached to the VPC
  - Route tables:
    - `pat-cloudlaunch-public-rt` associated with public subnet, route `0.0.0.0/0 → IGW`
    - `pat-cloudlaunch-app-rt`, `cloudlaunch-db-rt` — private (no 0.0.0.0/0)
  - Security groups:
    - `pat-cloudlaunch-app-sg`: allows HTTP (80) from `10.0.0.0/16`
    - `pat-cloudlaunch-db-sg`: allows MySQL (3306) from `10.0.2.0/24`
  - IAM policy for VPC read-only is in `PatCloudLaunchVPCReadOnly.json`

---

## Links

- **S3 static website URL:** `https://pat-cloudlaunch-site-bucket.s3.eu-west-1.amazonaws.com/index.html/`

---

## IAM policy attached to cloudlaunch-pat

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListAllBuckets",
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    },
    {
      "Sid": "ListBuckets",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": [
        "arn:aws:s3:::pat-cloudlaunch-site-bucket",
        "arn:aws:s3:::pat-cloudlaunch-private-bucket",
        "arn:aws:s3:::pat-cloudlaunch-visible-only-bucket"
      ]
    },
    {
      "Sid": "SiteReadOnly",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::pat-cloudlaunch-site-bucket/*"
    },
    {
      "Sid": "PrivateReadWrite",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::pat-cloudlaunch-private-bucket/*"
    }
  ]
}

