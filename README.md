Check if you already have an SSH key: ls ~/.ssh/id_rsa.pub

If it doesn’t exist → generate one: ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
You’ll get two files: ~/.ssh/id_rsa (private) and ~/.ssh/id_rsa.pub (public).

Add your SSH key to the ssh-agent:
 eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa

You should see something like: Agent pid 12345


Add the public key to GitHub: cat ~/.ssh/id_rsa.pub
Copy the entire output (starts with ssh-rsa ...).
Go to GitHub → Settings → SSH and GPG keys → New SSH key
Paste the key and give it a name (e.g., MacBook-Pro) → click Add SSH key.

Switch your Git repo to SSH: git remote -v
If it shows https://github.com/..., change it to SSH: git remote set-url origin git@github.com:username/repo.git

Verify: git remote -v
You should now see: 
origin  git@github.com:gowrishankar330/jenkins.git (fetch)
origin  git@github.com:gowrishankar330/jenkins.git (push)


Test SSH connection: ssh -T git@github.com
u should see: Hi gowrishankar330! You've successfully authenticated, but GitHub does not provide shell access.


Push your changes without password
git add readme.txt
git commit -m "Add readme.txt"
git push origin main

single command that stages, commits, and pushes the file over SSH:
git add . && git commit -m "Add all changes" && git push origin main

