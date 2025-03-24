# Version Control for Legal AI

## **Version Control System Used: Git**

For this project, we are using Git as our version control system, with GitHub as the remote repository host. Git is a distributed version control system (DVCS) that allows multiple contributors to work on the project while maintaining a complete history of all changes.

## Why Git?

Here are the top three reasons why we chose Git over other version control tools:

1️⃣ Distributed Workflow & Branching Capabilities

Unlike centralized version control systems (like SVN), Git allows each developer to work on their own copy of the repository and create branches for features or bug fixes. This means:

- We can work independently without affecting the main codebase.

- Merging changes is efficient, reducing conflicts when integrating updates.

- We can experiment safely with new features in isolated branches before merging them into the main branch.

2️⃣ Speed & Efficiency

Git is lightweight and fast, which is especially important when handling large codebases. Key benefits include:

- Operations like commits, merges, and history tracking happen locally, making them significantly faster than cloud-based alternatives.

- Since Git works offline, developers can commit changes and review history without an internet connection.

3️⃣ Strong Community & GitHub Integration

Git has a vast global community and integrates seamlessly with GitHub, allowing us to:

- Host our repository in the cloud for easy access.

- Use GitHub Issues, Pull Requests, and Wikis for better project management.

- Leverage CI/CD workflows to automate testing and deployments in the future.

## How We Plan to Use Git in Legal AI

### Branching Strategy

To keep our code organized and maintainable, we plan to use the following branching strategy:

- main branch → Holds stable, production-ready code.

- Feature branches (feature/xyz) → Used for developing new features before merging into main.

- Bug fix branches (fix/xyz) → For resolving specific issues separately before merging.

- Release branches (release/vX.X) → Used for staging a new version before merging into main.

Once a feature or bug fix is merged, we will delete the corresponding branch to keep the repository clean.

### Basic Git Workflow

1️⃣ Clone the repository

```bash
git clone https://github.com/Abdihakim-bit/Legal-AI.git
```

2️⃣ Create a new feature branch

```bash
git checkout -b feature/improve-chat-memory  
```

3️⃣ Make changes, add, and commit

```bash
git add .  
git commit -m "Improve chatbot memory handling"  
```

4️⃣ Push the branch to GitHub and create a Pull Request

```bash
git push origin feature/improve-chat-memory  
```

By following this workflow, we aim to ensure clean, organized, and efficient collaboration on the project.