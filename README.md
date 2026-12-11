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
Linux EC2 Instance → Bash Backup Script → Tar/Gzip Compression → AWS CLI → Amazon S3 → Cron Scheduler

## Execution

chmod +x scripts/backup.sh

./scripts/backup.sh

## Backup Verification

aws s3 ls s3://geetha-linux-backup-2026/linux-backups/

## Restore Testing

mkdir -p ~/restore-test

aws s3 cp s3://geetha-linux-backup-2026/linux-backups/ \
~/restore-test/ --recursive
cd ~/restore-test

ls -lh

tar -xzf backup-file.tar.gz

## Author
Geetha V



## Project Status

Completed - Backup upload, download, restore and recovery testing successfully verified.
