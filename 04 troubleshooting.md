# 04. Troubleshooting Mindset: Interview Q&A

These are the **most important** questions for an L1 role. Interviewers test your thinking, not memorized facts.

## Universal Framework (use for every scenario)

1. **Understand:** what is the issue, who is affected, since when, any error message?
2. **Check:** basic health (server up, service running, network, disk, memory)
3. **Isolate:** read the logs, find the failing component (app, DB, network)
4. **Fix or escalate:** apply a known fix or escalate to L2 with full details
5. **Document:** update the ticket, KB, and inform the user

---

**Scenario 1. The application is not opening. What will you do?**
1. Ask whether it affects one user or all users, and the exact error.
2. Check server reachability: `ping server`.
3. Check the service: `systemctl status <service>` or `ps -ef | grep <app>`.
4. Check the port: `netstat -tulnp | grep <port>`.
5. Read the logs: `tail -100 app.log | grep -i error`.
6. Check disk and memory: `df -h`, `free -m`.
7. Restart the service if allowed by procedure, else escalate to L2 with logs.
8. Update the ticket and inform the user.

**Scenario 2. The application is running slow.**
Check CPU, memory, and load (`top`, `uptime`), disk space, database slow queries or locks, network latency (`ping`), number of active users, and recent changes or deployments. Share findings and escalate if the cause is beyond L1.

**Scenario 3. A user cannot log in.**
Verify the username and password, whether the account is locked or expired, caps lock, whether the login service or authentication DB is up, and the error in logs. Reset the password per policy or unlock the account; escalate if the authentication service is failing.

**Scenario 4. Disk is 100% full on the server.**
`df -h` to find the full filesystem, `du -sh /var/log/* | sort -rh | head` to find large files, then archive or compress old logs (`gzip`) or remove temp files as per policy. Never delete files you are not sure about. Inform the owner and raise a ticket for permanent cleanup or expansion.

**Scenario 5. The database connection is failing.**
Check that the DB service is up, the listener/port is reachable (`telnet host 1521`), credentials, whether the connection limit is reached, and network or firewall issues. Check the app logs for "connection refused/timeout". Escalate to the DBA if the DB itself is down.

**Scenario 6. A P1 incident is reported (production down).**
Acknowledge immediately, confirm the impact, log a P1 ticket, start basic checks, inform L2/L3 and the manager right away, share regular updates, document the timeline, and join the bridge call if required. Speed and communication matter most.

**Scenario 7. A service stops again and again after restart.**
Do not keep restarting. Check logs for the root cause (memory, config error, port conflict, DB), note timestamps, and raise a problem ticket or escalate to L2.

**Scenario 8. A user gets "500 Internal Server Error."**
It is a server-side error. Check the application logs for the exception at that time, check DB connectivity and recent deployments, then escalate to L2/dev with the stack trace.

**Scenario 9. A website is not loading for one user only.**
Check that user's internet, DNS (`nslookup`), proxy/VPN, browser cache or another browser, and whether the site works for others. Likely a local issue.

**Scenario 10. You don't know the solution.**
"I would check the knowledge base and logs, search for similar past tickets, ask a senior team member, and escalate with all details if needed. I would also document the solution afterwards."

## Tips

- Always **ask clarifying questions first**.
- Speak in steps: "First... then... if still not resolved..."
- Mention **escalation and documentation**.
- Mention commands you know, but don't invent ones you haven't used.