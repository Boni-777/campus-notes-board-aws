# Campus Notes Board

## 1. Overview and architecture diagram

Campus Notes Board is a three-tier web application deployed on AWS where students can upload, browse, and download lecture notes as PDFs. The architecture consists of a public-facing EC2 instance running Nginx and Gunicorn (behind a systemd service), a private Amazon RDS MySQL database, and a private Amazon S3 bucket for PDF storage. 

![Architecture Diagram](screenshots/architecture.png)

**Traffic Flow:** Browser → Internet Gateway → public-subnet (Nginx :80) → Gunicorn (:5000) → RDS (:3306). The app accesses S3 securely using temporary IAM role credentials.

## 2. Prerequisites

- AWS Account (Region: `eu-north-1` Stockholm).
- IAM user with MFA enabled (Root account is locked away).
- Tools: Git, Python 3, Nginx, MySQL client, and an SSH/Session Manager client.
- A pre-configured AWS Budget (e.g., `campus-notes-board` at $4.00/month) to monitor costs.

## 3. Deployment steps

1. **Network Setup:** Created VPC (`10.1.0.0/16`), public subnet (`10.1.1.0/24`), and three private subnets (`10.1.2.0/24`, `10.1.3.0/24`, `10.1.4.0/24`). Attached an Internet Gateway to the VPC.
2. **Routing:** Associated the public subnet with a route table (`0.0.0.0/0` → IGW). Associated the private subnets with a local-only route table.
3. **Compute:** Launched an Ubuntu `t3.micro` EC2 instance in the public subnet with the `app-sg` security group and the `notes-ec2-role` IAM role.
4. **Linux Setup:** Installed Git, Python3, Nginx, and the MySQL client. Created a non-login `notes` service user and an app directory at `/opt/campus-notes`.
5. **Application:** Cloned the starter repository. Set up a Python virtual environment (`venv`) and installed dependencies. Moved environment variables to `/etc/notes/notes.env` (chmod 600, owned by `notes`).
6. **Service:** Created a `systemd` service file (`/etc/systemd/system/notes.service`) to run Gunicorn as the `notes` user, with `Restart=always` to survive reboots.
7. **Proxy:** Configured Nginx (`/etc/nginx/conf.d/default.conf`) to listen on port 80 and proxy traffic to Gunicorn on port 5000, raising `client_max_body_size` to 20M for PDF uploads.

## 4. Configuration variables

The application reads settings from `/etc/notes/notes.env` (owned by `notes`, permissions `600`). No values are stored in Git.

| Variable | Meaning |
|---|---|
| `DB_HOST` | RDS endpoint (`campus-notes-db...`) |
| `DB_PORT` | Database port (3306) |
| `DB_NAME` | Database name (`notesdb`) |
| `DB_USER` | Application database user (`notesapp`) |
| `DB_PASSWORD` | Password for that user (stored in env file) |
| `S3_BUCKET` | Bucket for the PDFs (`campus-notes-boni-777`) |
| `AWS_REGION` | Region of the bucket (`eu-north-1`) |
| `MAX_UPLOAD_MB` | Largest PDF accepted (10) |

## 5. Database and S3 setup

- **RDS MySQL:** Created a private `db.t4g.micro` instance. Disabled Public Access. Placed it in a custom DB Subnet Group spanning two Availability Zones (`eu-north-1a` and `eu-north-1b`) as required by AWS.
- **Database User:** Created a dedicated `notesapp` user with privileges restricted to `notesdb`. Created the `notes` table (id, title, course_name, description, s3_object_key, created_at).
- **Amazon S3:** Created a globally unique bucket (`campus-notes-boni-777`) with Block Public Access fully enabled and default SSE-S3 encryption. The app generates unique UUIDs for object keys (e.g., `notes/6ab63eb4...pdf`) rather than using user filenames.

## 6. Security

- **Security Groups:** `app-sg` allows inbound HTTP (80) from anywhere. `db-sg` allows inbound MySQL/Aurora (3306) *strictly* from `app-sg` (not an IP range). 
- **RDS Privacy:** The database has no public IP and lives in private subnets with no route to the Internet Gateway. 
- **IAM Least Privilege:** The `notes-ec2-role` is attached to the EC2 instance. No access keys are stored on the server. The inline `campus-notes-s3-policy` grants only `s3:PutObject` and `s3:GetObject` scoped to the specific bucket ARN (`arn:aws:s3:::campus-notes-boni-777/*`). 
- **Why no ListBucket:** The app lists notes from the RDS database, so it does not need to list the S3 bucket. Without `ListBucket`, a missing object returns a `403 Forbidden` instead of a `404 Not Found`, which is acceptable here.

## 7. Evidence

**1. Account Safety & Budget:**
![Budget](screenshots/aws_budget.png)

**2. Working Application:**
![App Working](screenshots/cloud_alarm_recovered.jpg)

**3. Private S3 Bucket (403 Forbidden):**
![S3 403](screenshots/break_s3_app_error.jpg)

**4. CloudWatch Alarm Triggered:**
![CloudWatch Alarm](screenshots/cloudwatch_alarm.jpg)

**5. Troubleshooting (Database Fault):**
![DB Fault](screenshots/break_db_error.jpg)

**6. IAM Least Privilege Policy:**
![IAM Policy](screenshots/iam_policy.jpg)

**7. S3 UUID Object Keys:**
![S3 UUIDs](screenshots/s3_uuid.jpg)

## 8. Known limitations, cost and cleanup

- **Current Limitations:** No user authentication (anyone can upload); EC2 is in a public subnet for cost simplification; single EC2 instance; Single-AZ database; HTTP only (no HTTPS); public IP changes on reboot.
- **Production Improvements:** Move EC2 to private subnets behind an Application Load Balancer; add a NAT Gateway; use Multi-AZ RDS; implement Cognito for authentication; add SSL/TLS via ACM.
- **Cost:** AWS Budgets showed a threshold of $4.00. Actual Cost Explorer spend was under $1.00 (covered by Free Tier). No NAT Gateway was used to keep costs down.
- **Cleanup:** Terminated the EC2 instance (and verified EBS deletion), deleted RDS (no final snapshot), emptied and deleted the S3 bucket, deleted IAM roles, and finally deleted the VPC (subnets, route tables, IGW, SGs). The Budget Alert was kept active.
