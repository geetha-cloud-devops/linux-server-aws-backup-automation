# Linux Server Administration & AWS Backup Automation

## Project Overview
This project automates Linux server data backups
to Amazon S3 using Bash scripting and AWS CLI.

## Technologies Used
- Linux Ubuntu
- AWS EC2
- Amazon S3
- AWS IAM
- AWS CLI
- Bash Scripting
- Cron Jobs
- Git and GitHub

## Project Features
- Linux server administration
- Automated file compression
- AWS S3 backup upload
- Daily backup scheduling
- Backup logging
- Restore and recovery testing
- Local backup cleanup

## Architecture
Linux EC2 Server
       |
   Bash Script
       |
   AWS CLI
       |
   Amazon S3

## Execution

chmod +x scripts/backup.sh

./scripts/backup.sh

## Backup Verification

aws s3 ls s3://YOUR_BUCKET_NAME/linux-backups/

## Restore Testing
Download the backup archive from S3
and extract it to verify data recovery.

## Author
Geetha V



## Project Status
Completed - Practical testing required.
