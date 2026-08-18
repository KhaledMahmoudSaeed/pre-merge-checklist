# Contributing Guidelines

Thank you for contributing to this project! To keep our codebase clean and our release process smooth, please follow these branching and pull request guidelines.

---

## 🌿 Branching Strategy & PR Routing

We follow a tiered branching model. Always verify the **base branch** before opening a Pull Request:

| Branch Type | Branch Name Format | Created From | PR Must Target (Base Branch) |
| :--- | :--- | :--- | :--- |
| **Sub-task** | `feat/<task-name>` or `fix/<task-name>` | `feature/<milestone>` | `feature/<milestone>` |
| **Milestone / Epic** | `feature/<milestone-name>` | `test` | `test` |
| **Testing / Staging** | `test` | `master` | `master` |
| **Hotfix (Production)**| `hotfix/<bug-name>` | `master` | `master` & `test` |

> ⚠️ **Important:** Do NOT open a PR from a `feat/*` branch directly into `test` or `master`. It must first merge into its designated `feature/<milestone>` branch.

---

## 🛠️ Step-by-Step Development Flow

1. **Pick or create your milestone branch:**
   ```bash
   git checkout test
   git pull origin test
   git checkout -b feature/auth-system
   git push origin feature/auth-system