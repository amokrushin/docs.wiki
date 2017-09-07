## Backup

```
sudo apt-get install curlftpfs
mkdir ~/ftp
curlftpfs <ftp_server> ~/ftp -o user=<ftp_username>
```