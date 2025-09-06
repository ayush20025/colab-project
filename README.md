# Collaborative Project 
# Assignment 2: Git Collaboration

This project demonstrates the use of **Git for team collaboration**. It focuses on branching, pull requests (PRs), and resolving merge conflicts while working in a shared repository with multiple collaborators.

---

## 🎯 Objective
To become proficient in using Git for team collaboration, including handling merge conflicts and applying the Pull Request (PR) workflow.

---

## 📌 Scenario
A group project was simulated where multiple collaborators contributed to the same repository. Each member created a feature branch, made changes, and submitted pull requests. At least one merge conflict was created and resolved, showcasing real-world team collaboration practices.

---

## 🛠 Required Tools
- Git  
- GitHub account with a shared repository  
- Code editor (e.g., VS Code, Sublime, PyCharm)  

---

## 📂 Project Structure
---

## 🚀 Steps to Reproduce

### 1. Repository Setup (Leader)
- Group leader creates a repository on GitHub and adds collaborators.  
- Add initial files (`README.md`, `.gitignore`) and push to `main`.  

# Assignment 2: Git Collaboration

This project demonstrates the use of **Git for team collaboration**. It focuses on branching, pull requests (PRs), and resolving merge conflicts while working in a shared repository with multiple collaborators.

---

## 🎯 Objective
To become proficient in using Git for team collaboration, including handling merge conflicts and applying the Pull Request (PR) workflow.

---

## 📌 Scenario
A group project was simulated where multiple collaborators contributed to the same repository. Each member created a feature branch, made changes, and submitted pull requests. At least one merge conflict was created and resolved, showcasing real-world team collaboration practices.

---

## 🛠 Required Tools
- Git  
- GitHub account with a shared repository  
- Code editor (e.g., VS Code, Sublime, PyCharm)  

---

## 📂 Project Structure

colab-project/ │-- shared_file.md   # Edited by multiple collaborators │-- .gitignore │-- README.md

---

## 🚀 Steps to Reproduce

### 1. Repository Setup (Leader)
- Group leader creates a repository on GitHub and adds collaborators.  
- Add initial files (`README.md`, `.gitignore`) and push to `main`.  

```bash
git init
git branch -M main
git add .
git commit -m "feat: Initial setup with README and .gitignore"
git remote add origin https://github.com/ayush20025/colab-project.git
git push -u origin main

2. Clone & Branch (All Members)

Each member clones the repository and creates a feature branch:

git clone https://github.com/ayush20025/colab-project.git
cd colab-project
git checkout -b feature/<name>

3. Feature Development

Each member edits files, commits, and pushes their branch:

echo "Contributors: Alice" >> README.md
git add README.md
git commit -m "feat(alice): Add Alice to contributors"
git push -u origin feature/alice

➡ Create a Pull Request (PR) from feature/alice → main.

4. Creating a Merge Conflict

Another member edits the same file:

echo "Contributors: Bob" >> README.md
git add README.md
git commit -m "feat(bob): Add Bob to contributors"
git push -u origin feature/bob

➡ PR shows a merge conflict with Alice’s changes.

5. Resolving Merge Conflict

git checkout feature/bob
git fetch origin
git merge origin/main

Fix the conflict in README.md, then:

git add README.md
git commit -m "fix: Merge conflict resolution (combine contributors)"
git push origin feature/bob

➡ Update PR → conflict resolved → merge allowed.


---

📦 Deliverables

GitHub Repository: https://github.com/ayush20025/colab-project.git

Commit History:

feat: Initial setup with README and .gitignore

feat(alice): Add Alice to contributors

feat(bob): Add Bob to contributors

fix: Merge conflict resolution (combine contributors)


Pull Requests: Multiple feature branches merged into main.
