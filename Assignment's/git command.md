### Here’s the simplest and most practical guide to **push a project from VS Code to GitHub** — step by step.

---

# ✅ **Steps to Push a Project from VS Code to GitHub**

## **🔹 1. Install Git on your system**

If not installed:

* Download Git: [https://git-scm.com/downloads](https://git-scm.com/downloads)
* After installation:

```bash
git --version
```

---

# **🔹 2. Open Your Project in VS Code**

Open the folder you want to push:

```
File → Open Folder
```

---

# **🔹 3. Initialize Git Repository**

In VS Code terminal:

```bash
git init
```

This will create a **.git** folder (your project is now a repo).

---

# **🔹 4. Add All Files**

```bash
git add .
```

---

# **🔹 5. Commit the Files**

```bash
git commit -m "Initial commit"
```

---

# **🔹 6. Create a New GitHub Repository**

Go to GitHub → Click **New Repository**

* Give a name
* Keep it **Empty** (no README, .gitignore, license) to avoid conflicts
* Click **Create Repository**

GitHub will show a command like this:

```
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git push -u origin main
```

---

# **🔹 7. Connect Local Repo to GitHub**

Copy-paste the GitHub commands:

```bash
git remote add origin https://github.com/yourusername/reponame.git
```

Set main branch:

```bash
git branch -M main
```

---

# **🔹 8. Push Code to GitHub**

```bash
git push -u origin main
```

You may be asked to log in (browser popup).

---

# 🎉 **Done! Your project is now uploaded to GitHub.**

---

# 🔧 **If Repo Already Exists (Pull First)**

If GitHub repo is not empty → run:

```bash
git pull origin main --allow-unrelated-histories
```

Then push again.

---
