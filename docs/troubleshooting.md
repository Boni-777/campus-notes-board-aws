# Break it yourself: troubleshooting notes

## Fault 1: database security group

- **Original configuration:** The `db-sg` inbound rule allowed MySQL/Aurora (Port 3306) with the source set to `app-sg` (Security Group ID).
- **What I changed:** I deleted the MySQL (3306) inbound rule from the `db-sg` security group.
- **Symptom (what I saw, and where):** In the Firefox browser, the app loaded, but displayed a red error banner: "The notes list is unavailable because the database could not be used."
- **Possible causes I considered:** The RDS instance was stopped; the database credentials were wrong; the security group was blocking the connection.
- **How I verified the actual cause:** I checked the RDS console (it showed "Available"), then checked the `db-sg` inbound rules and saw the port 3306 rule was missing.
- **Fix:** I edited the `db-sg` inbound rules, re-added MySQL/Aurora (3306), set the source back to `app-sg`, and saved. The app worked immediately.
- **What I learned:** A timeout (or connection refusal) usually means a firewall/routing issue. Security groups are evaluated instantly, so if the rule is missing, the app cannot reach the database.

## Fault 2: S3 permission

- **Original configuration:** The IAM role `notes-ec2-role` had an inline policy (`campus-notes-s3-policy`) allowing `s3:PutObject` and `s3:GetObject` on `arn:aws:s3:::campus-notes-boni-777/*`.
- **What I changed:** I edited the JSON policy and deleted the `"s3:GetObject"` line.
- **Symptom (what I saw, and where):** In the Firefox browser, I clicked "Download PDF" and got a white error page saying "Storage unavailable - The PDF could not be retrieved."
- **Possible causes I considered:** The S3 bucket was deleted; the file didn't exist; the IAM policy was missing the download permission.
- **How I verified the actual cause:** I checked the S3 console (the file was there), then checked the IAM policy and saw `GetObject` was missing.
- **Fix:** I re-added `"s3:GetObject"` to the IAM policy (with the correct comma syntax) and saved. The download worked again.
- **What I learned:** IAM policies control object-level actions. `GetObject` is required to download a file from S3. If it's missing, the app gets a 403 Forbidden (Access Denied) from AWS.

## Fault 3: route

- **Original configuration:** The `my-public-rt` route table had two routes: `local` (for the VPC) and `0.0.0.0/0` pointing to the Internet Gateway (`igw-007dae...`).
- **What I changed:** I deleted the `0.0.0.0/0` → Internet Gateway route from the public route table.
- **Symptom (what I saw, and where):** The Firefox browser showed a full-page error: "The connection has timed out. The server at 51.20.134.231 is taking too long to respond."
- **Possible causes I considered:** The EC2 instance was stopped; the security group was blocking HTTP; the route table was missing the internet route.
- **How I verified the actual cause:** I checked the EC2 console (instance was running) and the `app-sg` rules (HTTP 80 was open). Then I looked at the route table and saw the `0.0.0.0/0` route was gone.
- **Fix:** I added the route back (`0.0.0.0/0` → Internet Gateway), saved, and waited 30 seconds. The site loaded again.
- **What I learned:** A public subnet is only public if its route table points to an Internet Gateway. Without that route, no inbound or outbound internet traffic can flow, causing a complete connection timeout.

## Optional extra faults

_Wrong database password, stopped service, nginx body limit._
