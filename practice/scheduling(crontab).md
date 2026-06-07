# scheduling(crontab / Cronjobs)

## Cron : Cron is a daemon (background service) that executes scheduled commands at specified times.
The cron daemon:

Runs continuously in the background
- Reads scheduling rules from crontab files
- Executes commands when their schedule matches current time

## Crontab = Cron Table

A file containing scheduling instructions.

Each user can have their own crontab.



# DevOps Cron / Crontab Cheat Sheet

## 1. Essential Crontab Commands

### View cron jobs
```bash
crontab -l
```

### Edit cron jobs
```bash
crontab -e
```

### Remove cron jobs
```bash
crontab -r
```

---

## 2. Cron Service Commands

### Ubuntu / Debian
```bash
systemctl status cron
systemctl restart cron
```

### RHEL / CentOS
```bash
systemctl status crond
systemctl restart crond
```

---

## 3. Cron Syntax

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of Week (0-7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of Month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

---

## 4. Must-Know Cron Expressions

### Every minute
```cron
* * * * *
```

### Every 5 minutes
```cron
*/5 * * * *
```

### Every 15 minutes
```cron
*/15 * * * *
```

### Every hour
```cron
0 * * * *
```

### Every 2 hours
```cron
0 */2 * * *
```

### Daily at midnight
```cron
0 0 * * *
```

### Daily at 2 AM
```cron
0 2 * * *
```

### Weekdays at 9 AM
```cron
0 9 * * 1-5
```

### Every Sunday at 3 AM
```cron
0 3 * * 0
```

---

## 5. Special Keywords

```cron
@reboot
@hourly
@daily
@weekly
@monthly
@yearly
```

Example:
```cron
@reboot /root/startup.sh
```

---

## 6. Production-Grade Cron Job

### With logging
```cron
*/5 * * * * /root/backup.sh >> /var/log/backup.log 2>&1
```

### Why?
- Saves output logs
- Saves error logs
- Helps debugging in production

---

## 7. Prevent Overlapping Jobs (VERY IMPORTANT)

```cron
*/5 * * * * flock -n /tmp/job.lock /root/job.sh
```

---

## 8. Troubleshooting Commands

### Check cron logs (Ubuntu)
```bash
grep CRON /var/log/syslog
```

### Check cron logs (RHEL)
```bash
grep CRON /var/log/cron
```

### Check script permissions
```bash
chmod +x script.sh
ls -l script.sh
```

### Find command path
```bash
which python3
which kubectl
which bash
```

---

## 9. Common DevOps Use Cases

### Backup job
```cron
0 1 * * * /opt/scripts/db-backup.sh
```

### Log cleanup
```cron
0 0 * * * find /logs -type f -mtime +30 -delete
```

### SSL renewal
```cron
0 2 * * * certbot renew
```

### Kubernetes health check
```cron
*/5 * * * * kubectl get nodes
```

### AWS snapshot
```cron
0 3 * * * /opt/scripts/aws-snapshot.sh
```

---

## 10. Interview Must-Know Answers

### Cron vs Crontab
- Cron = daemon/service
- Crontab = configuration file

### Why cron fails but manual works?
- PATH issues
- Missing environment variables
- Permissions
- Relative paths

### How to avoid duplicate execution?
```bash
flock
```

Example:
```cron
*/5 * * * * flock -n /tmp/job.lock /root/job.sh
```

---

## 11. Golden Rule (DevOps Best Practice)

Always:
- Use absolute paths
- Redirect logs
- Test scripts manually first
- Avoid overlapping jobs

### Q . What is the difference between Cron and Crontab? 
Cron is a Linux daemon (background service) responsible for executing scheduled tasks. Crontab, short for cron table, is the configuration file that stores scheduling rules and commands. The cron daemon reads the crontab entries and executes the specified commands at the scheduled times.

### 
