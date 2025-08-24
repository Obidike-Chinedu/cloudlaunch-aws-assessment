# CloudLaunch — AWS Fundamentals Assessment

## Overview
CloudLaunch is a small static website and internal document storage demonstration built with AWS S3, IAM, and VPC.

---

## Task 1 — S3 & IAM (static site + private storage)

### Buckets created
- `cloudlaunch-site-bucket-cod` — static website (S3 static hosting enabled)
- `cloudlaunch-private-bucket-cod` — private documents (GetObject & PutObject for the IAM user)
- `cloudlaunch-visible-only-bucket-cod` — visible in bucket list but no access to objects

### Static site URL
- S3 website endpoint (HTTP): `http://cloudlaunch-site-bucket-cod.s3-website.eu-north-1.amazonaws.com/`

### IAM user
- Username: `cloudlaunch-user`  
- Permissions: See `policies/cloudlaunch-user-policy.json` (attached)  
- **Note:** Temporary password / console credentials provided to grader out-of-band.

### Bucket policies (files included)
- `policies/site-bucket-policy.json` — public-read for site objects.
- `policies/private-bucket-policy.json` — denies non-TLS for private bucket.

---

## Task 2 — VPC Design

- **VPC**: `cloudlaunch-vpc` — `10.0.0.0/16` (ID: `vpc-0f4a20a7e30cfc99f`)
- **Subnets**:
  - `cloudlaunch-public-subnet` — `10.0.1.0/24` (Subnet ID: `subnet-0bfe157a6ec0d38ea`)
  - `cloudlaunch-app-subnet` — `10.0.2.0/24` (Subnet ID: `subnet-00ab64abd1a51f732`)
  - `cloudlaunch-db-subnet` — `10.0.3.0/28` (Subnet ID: `subnet-08b2cb62b9ddba7e9`)
- **Internet Gateway**: `cloudlaunch-igw` (ID: `igw-0c4f1b24f0572c97a`) — attached to `cloudlaunch-vpc`
- **Route tables**:
  - `cloudlaunch-public-rt` (ID: `rtb-069f508ab678529b8`) → 0.0.0.0/0 → IGW
  - `cloudlaunch-app-rt` (ID: `rtb-06f24c9301cde9e70`) — no 0.0.0.0/0
  - `cloudlaunch-db-rt` (ID: `rtb-017c6cc994142b5c3`) — no 0.0.0.0/0
- **Security groups**:
  - `cloudlaunch-app-sg` — allows HTTP 80 from `10.0.0.0/16` (ID: `sg-0230ef09887a7066f`)
  - `cloudlaunch-db-sg` — allows MySQL 3306 from `10.0.2.0/24` (ID: `sg-0485c0bb9411fc535`)

---

## Policies (attached)
- `policies/cloudlaunch-user-policy.json` — IAM policy attached to `cloudlaunch-user`.
- `policies/site-bucket-policy.json` — S3 bucket policy for public website.
- `policies/private-bucket-policy.json` — S3 policy for private bucket.

---

## Console access & Account info
- AWS Account ID: `890742582316`
- Console sign-in URL: `https://890742582316.signin.aws.amazon.com/console`
- IAM username (for grader): `cloudlaunch-user`  
- **Password**: Provided to grader out-of-band (do not publish on GitHub).  
- **Important:** Password must be changed at first sign-in.

---


The formatted JSON policy attached to the IAM user.

1. CloudLaunchUserPolicy

{
"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "ListBucketsAccess",
			"Effect": "Allow",
			"Action": "s3:ListAllMyBuckets",
			"Resource": "arn:aws:s3:::*"
		},
		{
			"Sid": "SiteBucketAccess",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket"
			],
			"Resource": "arn:aws:s3:::cloudlaunch-site-bucket-cod"
		},
		{
			"Sid": "SiteBucketReadOnly",
			"Effect": "Allow",
			"Action": "s3:GetObject",
			"Resource": "arn:aws:s3:::cloudlaunch-site-bucket-cod/*"
		},
		{
			"Sid": "PrivateBucketListAccess",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket"
			],
			"Resource": "arn:aws:s3:::cloudlaunch-private-bucket-cod"
		},
		{
			"Sid": "PrivateBucketReadWrite",
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:PutObject"
			],
			"Resource": "arn:aws:s3:::cloudlaunch-private-bucket-cod/*"
		},
		{
			"Sid": "VisibleOnlyList",
			"Effect": "Allow",
			"Action": "s3:ListBucket",
			"Resource": "arn:aws:s3:::cloudlaunch-visible-only-bucket-cod"
		}
	]
}

2. cloudlaunch-vpc-readonly

{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VpcDescribe",
			"Effect": "Allow",
			"Action": [
				"ec2:DescribeVpcs",
				"ec2:DescribeSubnets",
				"ec2:DescribeRouteTables",
				"ec2:DescribeInternetGateways",
				"ec2:DescribeSecurityGroups",
				"ec2:DescribeNetworkAcls",
				"ec2:DescribeVpcEndpoints",
				"ec2:DescribeNatGateways",
				"ec2:DescribeVpnGateways",
				"ec2:DescribeAvailabilityZones"
			],
			"Resource": "*"
		}
	]
}
## Notes & next steps
- No EC2 / NAT / RDS provisioned (to avoid paid resources).
- CloudFront URL: Not configured

