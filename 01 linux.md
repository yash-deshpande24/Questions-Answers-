# 01. Linux Basics: Interview Q&A

## Basic Questions

**Q1. What is Linux?**
Linux is a free, open-source, multi-user, multitasking operating system based on Unix. It is widely used on servers because it is stable, secure, and flexible. Examples: RHEL, Ubuntu, CentOS.

**Q2. Difference between Linux and Unix?**
Unix is the original OS developed at Bell Labs (AIX, Solaris, HP-UX are Unix flavors, usually commercial). Linux is a Unix-like OS that is open source and free. Commands are very similar.

**Q3. What is the kernel?**
The core part of the OS that manages hardware, memory, processes, and devices, and acts as a bridge between hardware and applications.

**Q4. What is a shell?**
A program that takes commands from the user and passes them to the kernel. Examples: bash, sh, zsh.

**Q5. What does `pwd` do?**
Prints the current working directory.

**Q6. Difference between `ls` and `ls -l`?**
`ls` lists file names. `ls -l` gives a long listing with permissions, owner, group, size, and date. `ls -a` shows hidden files. `ls -lh` shows human-readable sizes.

**Q7. How do you create, copy, move, and delete files?**
- Create: `touch file.txt`
- Copy: `cp a.txt b.txt`
- Move/rename: `mv a.txt b.txt`
- Delete: `rm file.txt`
- Create folder: `mkdir dir`; delete folder: `rm -r dir`

**Q8. Difference between `cat`, `less`, `head`, `tail`?**
- `cat`: prints the whole file
- `less`: view page by page (searchable)
- `head -n 10`: first 10 lines
- `tail -n 10`: last 10 lines

**Q9. How do you view live logs?**
`tail -f /var/log/app.log`. To filter errors only: `tail -f app.log | grep -i error`.

**Q10. What is `grep`? Give examples.**
A tool to search text patterns.
- `grep "ERROR" app.log`
- `grep -i "error" app.log` (case-insensitive)
- `grep -r "timeout" /var/log` (recursive)
- `grep -c "ERROR" app.log` (count)
- `grep -v "INFO" app.log` (exclude)

**Q11. How do you check if a process is running?**
`ps -ef | grep processname`, or `pgrep processname`, or `top`.

**Q12. How do you kill a process?**
`kill <PID>` (graceful), `kill -9 <PID>` (force). Find the PID using `ps -ef | grep name`.

**Q13. How do you check disk space?**
`df -h` shows filesystem usage. `du -sh folder` shows the size of a folder.

**Q14. How do you check memory and CPU usage?**
`free -m` for memory, `top` or `htop` for CPU and processes, `uptime` for load average.

**Q15. What are file permissions? Explain `rwx`.**
Each file has permissions for **owner, group, others**: r = read (4), w = write (2), x = execute (1).
Example: `chmod 755 file` gives owner rwx, group r-x, others r-x.

**Q16. Difference between `chmod` and `chown`?**
`chmod` changes permissions. `chown` changes the owner/group (`chown user:group file`).

**Q17. What is `sudo`?**
Runs a command with root (administrator) privileges.

**Q18. How do you find a file?**
`find / -name "file.txt"`, or `find /var/log -name "*.log"`. `locate` is faster but uses an index.

**Q19. How do you check which services are running or restart one?**
`systemctl status httpd`, `systemctl start|stop|restart httpd`. On older systems: `service httpd restart`.

**Q20. What is the difference between a process and a service?**
A process is any running program instance. A service (daemon) is a long-running background process that usually starts at boot (e.g., sshd, httpd).

## Intermediate Questions

**Q21. What is a pipe `|`?**
Sends the output of one command as input to another. Example: `ps -ef | grep java | wc -l`.

**Q22. Difference between `>` and `>>`?**
`>` overwrites a file. `>>` appends to it. `2>` redirects errors.

**Q23. What is `/etc`, `/var/log`, `/home`, `/tmp`?**
- `/etc`: configuration files
- `/var/log`: log files
- `/home`: user home directories
- `/tmp`: temporary files

**Q24. How do you check which port is in use?**
`netstat -tulnp` or `ss -tulnp`, or `lsof -i :8080`.

**Q25. What is a zombie process?**
A finished process whose entry is still in the process table because its parent has not read its exit status.

**Q26. What is a cron job?**
A scheduled task. Edit with `crontab -e`. Format: `minute hour day month weekday command`.

**Q27. How do you check who is logged in?**
`who`, `w`, `last`.

**Q28. How do you compress and extract files?**
`tar -cvf a.tar folder/`, `tar -xvf a.tar`, `tar -czvf a.tar.gz folder/`, `gzip file`, `unzip file.zip`.

**Q29. How do you find the largest files filling the disk?**
`du -ah /var | sort -rh | head -10`.

**Q30. How do you connect to a remote Linux server?**
`ssh user@hostname`. Copy files with `scp file user@host:/path`.

## Quick Revision

```
pwd ls cd mkdir rm cp mv touch
cat less head tail tail -f
grep find
ps -ef top kill kill -9
df -h du -sh free -m uptime
chmod chown sudo
systemctl status/start/stop/restart
netstat/ss  ssh  scp  tar
```