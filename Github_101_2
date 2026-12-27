
# GitHub 101 — Part 2: Synchronisation & Remote Repositories

## 1. Local vs Remote Repositories

Git repositories can exist in two places:

### Local Repository

- A repository stored on your computer.
- Contains project files and Git history.
- Changes can be made using a code editor such as Sublime Text or VS Code.
- Git tracks modifications made to files.

### Remote Repository

- A repository hosted online, such as on GitHub.
- Allows code and documentation to be shared.
- Can be accessed from different computers.
- Can receive changes from local repositories.

**Important:** A local repository and a remote repository are two separate copies of the project. They need to be synchronised to keep their committed versions up to date.

---

## 2. What is Synchronisation?

Synchronisation means bringing the local and remote repositories up to date with each other.

For example:

- You edit a file directly on GitHub.
- Your online repository now contains the latest version.
- Your local repository still has the older version.
- You need to pull the remote changes to update your local repository.

Git provides three important operations for this:

- Fetch
- Pull
- Push

---

## 3. Fetch vs Pull vs Push

### Fetch

Fetch checks for changes in the remote repository and retrieves new Git information.

- Downloads information about remote commits.
- Updates your knowledge of the remote repository.
- Does not integrate those changes into your current local branch.
- Does not normally modify your working files.

**Think of Fetch as checking for updates.**

### Pull

Pull retrieves remote changes and integrates them into your current local branch.

- Fetches remote commits.
- Integrates the changes into the current branch.
- Updates your local repository with remote changes.

**Think of Pull as checking for updates and bringing them into your local repository.**

### Push

Push uploads your locally committed changes to the remote repository.

- Sends local commits to GitHub.
- Updates the remote repository.
- Makes your committed changes available online.

**Think of Push as publishing your local commits to GitHub.**

---

## 4. Understanding the Direction of Changes

| Operation | Direction | Purpose |
|---|---|---|
| Fetch | Remote → Local Git metadata | Check and retrieve remote updates |
| Pull | Remote → Local branch | Retrieve and integrate remote changes |
| Push | Local → Remote | Upload local commits |

### Simple Diagram

```text
       GITHUB (REMOTE)
              |
       Fetch / Pull
              |
              v
       LOCAL REPOSITORY
              |
            Push
              |
              v
       GITHUB (REMOTE)
```

---

## 5. Practical Example: Editing Files in Two Places

Suppose your repository contains:

`github-101.md`

Initially, both your local and remote repositories contain:

```markdown
# GitHub Fundamentals
```

You edit the file directly on the GitHub website:

```markdown
# GitHub and Git Fundamentals
```

Now:

- The remote repository has the updated version.
- The local repository still has the older version.

To update your local repository:

1. Open GitHub Desktop.
2. Select the affected repository.
3. Click Fetch Origin, if available.
4. If remote changes are detected, use Pull Origin.
5. Wait for synchronisation.
6. Open the local file in your editor and verify the changes.

Now the local repository contains the updated version.

---

## 6. What Happens When Both Copies Are Modified?

Suppose:

- You edit a paragraph directly on GitHub.
- You also edit the same paragraph locally.
- You commit your local changes.
- You then attempt to pull the remote changes.

Git may encounter a **Merge Conflict**.

A merge conflict occurs when Git cannot automatically combine changes because different versions have modified overlapping parts of a file.

Git requires you to resolve the conflict manually.

This does not necessarily mean that your work is lost.

The conflicting versions need to be examined and the intended result selected or combined.

---

## 7. What is a Diff?

A Diff is a comparison showing what has changed between versions of a file.

GitHub Desktop uses colour coding to make these changes easier to understand.

- **Green lines:** Added content.
- **Red lines:** Removed content.
- Unchanged lines may also appear as context.

Example:

```diff
- # GitHub Notes
+ # GitHub Fundamentals

- Learning Git.
+ Learning Git and GitHub.
```

Git uses these differences to track modifications.

A Diff is useful when reviewing changes before committing them.

---

## 8. Fetch and Pull in GitHub Desktop

GitHub Desktop provides options for synchronising repositories.

### Fetch Origin

Checks the remote repository for new commits.

It does not automatically integrate them into your current branch.

### Pull Origin

Downloads and integrates remote changes into your local branch.

### Push Origin

Uploads your local commits to GitHub.

The available button may change depending on the repository's current synchronisation state.

---

## 9. Do We Need to Clone Again?

No.

Cloning is generally a one-time operation when setting up a local copy of a repository.

After cloning, use Git operations to synchronise changes.

| Situation | Appropriate Operation |
|---|---|
| First time downloading a repository | Clone |
| Checking for remote updates | Fetch |
| Bringing remote changes locally | Pull |
| Uploading local commits | Push |
| Recording local changes | Commit |

Deleting a cloned repository and cloning it again every time something changes is unnecessary.

---

## 10. Important Distinctions

- Fetch retrieves remote information but does not integrate changes into the current branch.
- Pull fetches and integrates remote changes.
- Push uploads local commits to the remote repository.
- Commit records changes locally.
- Clone creates a local copy of a remote repository.
- Diff displays differences between versions.
- Merge conflicts occur when Git cannot automatically combine certain changes.

---

## 11. Quick Revision

| Term | Remember It As |
|---|---|
| Clone | Download a repository |
| Commit | Record changes |
| Push | Upload commits |
| Fetch | Check for remote updates |
| Pull | Bring remote changes locally |
| Diff | Compare changes |
| Merge Conflict | Changes that need manual resolution |

### The Golden Rule

**Commit records. Push publishes. Fetch checks. Pull integrates. Clone downloads.**

---

## 12. Learning Progress

### Completed

- [x] Git and GitHub fundamentals
- [x] Repository, folder and file structure
- [x] Markdown basics
- [x] GitHub Desktop introduction
- [x] Local vs remote repositories
- [x] Clone
- [x] Commit vs Push
- [x] Fetch vs Pull
- [x] Basic Diff interpretation
- [x] Repository synchronisation

### Next Topics to Explore

- [ ] Branches in detail
- [ ] Forks and upstream repositories
- [ ] Pull Requests
- [ ] Code reviews
- [ ] Merge conflicts in practice
- [ ] GitHub collaboration workflow
- [ ] `.gitignore`

---

*Learning through practice, one concept at a time.*
