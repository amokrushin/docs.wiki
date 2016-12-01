```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

start the ssh-agent in the background
eval $(ssh-agent -s)

ssh-add ~/.ssh/<key-file>

# Attempts to ssh to GitHub
ssh -T git@github.com

git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```