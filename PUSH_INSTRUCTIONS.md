# Push instructions for RMI project (Windows PowerShell)

From the project root (where `src` is located):

```powershell
cd C:\Users\pc\IdeaProjects\RMI
git init
git add .
git commit -m "Initial commit - RMI project"

git remote add origin https://github.com/adamo349341/RMI-project.git
# If remote exists: git remote set-url origin https://github.com/adamo349341/RMI-project.git

git branch -M main
git push -u origin main
```

Notes:
- If you want me to create a real RMI example (server/client with remote interface) before pushing, tell me and I will scaffold it and update README with run steps.