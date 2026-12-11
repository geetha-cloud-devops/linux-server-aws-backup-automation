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

Make the backup script executable:

```bash
chmod +x scripts/backup.sh
```

Run the backup script:

```bash
./scripts/backup.sh
```
## Backup Verification

aws s3 ls s3://geetha-linux-backup-2026/linux-backups/

## Restore Testing

## Restore Testing

### Step 1 – Create Restore Directory

```bash
mkdir -p ~/restore-test
```

### Step 2 – Download Backup from S3

```bash
aws s3 cp s3://geetha-linux-backup-2026/linux-backups/ ~/restore-test/ --recursive
```

### Step 3 – Check Backup File

```bash
cd ~/restore-test
ls -lh
```

### Step 4 – Verify Backup Archive

```bash
tar -tzf linux-backup.tar.gz
```

### Step 5 – Extract Backup

```bash
tar -xzf linux-backup.tar.gz
```

### Step 6 – Verify Restored Files

```bash
ls -R
cat data/file1.txt
cat data/file2.txt
cat data/file3.txt
```

### Restore Result

Successfully downloaded and extracted the backup from Amazon S3. Verified all three restored text files and their contents.

## Author
Geetha V



## Project Status

Completed - Backup upload, download, restore and recovery testing successfully verified.
