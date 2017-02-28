### Terminate dropped SSH sessions

```bash
who
ps aux | egrep "sshd: [a-zA-Z]+@"
kill PID
```