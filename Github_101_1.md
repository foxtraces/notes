
# GitHub & Git Fundamentals — Learning Notes

## 1. What are Git and GitHub?

- **Git:** A version control system that tracks changes made to files over time.
- **GitHub:** An online platform that hosts Git repositories and enables collaboration, code sharing and project management.
- **GitHub Desktop:** A graphical application that allows us to work with Git without having to use terminal commands.
- **Local repository:** A repository stored on our computer.
- **Remote repository:** A repository hosted online, such as on GitHub.

Git and GitHub are not the same thing. Git handles version control; GitHub provides online hosting and collaboration features.

---

## 2. Understanding GitHub Structure

### Repository (Repo)

A repository is a project space containing files, folders and Git history.

A repository does not necessarily need to contain code. It can contain:

- Technical documentation
- Research notes
- Source code
- Scripts
- Images and diagrams
- Project-related files

### Folder

A folder organises files within a repository.

### File

An individual document or piece of code stored inside a repository.

### Markdown (.md)

Markdown is a lightweight formatting language used to create readable documentation.

Common Markdown syntax:

| Syntax | Purpose |
|---|---|
| `#` | Main heading |
| `##` | Subheading |
| `-` | Bullet point |
| `**text**` | Bold |
| `*text*` | Italic |
| `[text](URL)` | Hyperlink |

A `README.md` file generally introduces a repository and explains its contents.

---

## 3. GitHub Features

### Repositories

Store code, notes, documentation and projects.

### Gists

Store and share smaller pieces of code, text or configuration.

### Issues

Track bugs, questions, tasks and discussions associated with repositories.

### Projects

A project-management feature used to organise and track tasks through boards, tables and other views.

### Codespaces

Cloud-based development environments that allow users to edit and run code without setting up a complete development environment locally.

### Stars

Bookmark repositories of interest so they can be found later.

### Star Lists

Organise starred repositories into custom categories.

### Forks

Create a GitHub-hosted copy of another person's repository under your own account.

Forks are useful for experimentation, modifications and contributing to existing projects.

### Cloning

Download a repository, including its Git history, to your computer.

Cloning does not automatically create an independent project on GitHub.

---

## 4. Git Terminology

| Term | Meaning |
|---|---|
| **Commit** | Records a set of changes in Git history. |
| **Push** | Sends local commits to the remote repository. |
| **Pull** | Fetches and integrates remote changes into the current local branch. |
| **Fetch** | Retrieves information about remote changes without integrating them. |
| **Clone** | Downloads a repository to the computer. |
| **Branch** | Creates a separate line of development. |
| **Merge** | Combines changes from different branches. |
| **Pull Request (PR)** | Proposes changes to be merged into another branch. |
| **Diff** | Shows the differences between versions of files. |
| **Review** | Examines proposed changes before they are merged. |

---

## 5. Commit vs Push

These are two different operations.

### Commit

- Records changes in the local Git repository.
- Creates an entry in the local commit history.
- Does not automatically update GitHub online.

### Push

- Uploads committed changes to the remote GitHub repository.
- Makes those commits available online.

### Example Workflow

1. Edit a file.
2. Save the file.
3. Git detects the modification.
4. Commit the changes.
5. Push the commits to GitHub.

**Remember: Commit records. Push publishes.**

Multiple commits can be pushed together later.

---

## 6. GitHub Desktop Workflow

GitHub Desktop allows us to manage repositories graphically.

### Basic Workflow

1. Sign in to GitHub Desktop.
2. Select an existing repository.
3. Clone the repository to a local folder.
4. Open the local repository in a code editor.
5. Create or edit files.
6. Save the changes.
7. GitHub Desktop detects modified or new files.
8. Enter a commit message.
9. Commit the changes.
10. Push origin to upload the commits to GitHub.

### GitHub Desktop Interface

- **Current Repository:** The repository currently being worked on.
- **Current Branch:** The active development branch.
- **Changes:** Files that have been modified, added or deleted.
- **History:** Previous commits.
- **Fetch Origin / Pull Origin / Push Origin:** Operations for synchronising with the remote repository.

---

## 7. Browser vs Local Development

GitHub can be used directly through a browser. Installing Git or GitHub Desktop is not mandatory.

| Activity | Browser | Local Computer |
|---|---|---|
| Create repositories | Yes | Yes, with Git tools |
| Create Markdown files | Yes | Yes |
| Edit documentation | Yes | Yes |
| Upload files | Yes | Yes |
| Track changes | Through GitHub history | Through Git |
| Run and debug code | Limited | Yes |
| Work with larger projects | Less convenient | More convenient |

For simple documentation and notes, browser editing is sufficient.

For programming, testing, debugging and larger projects, local development is generally more convenient.

---

## 8. Understanding the Overall Workflow

A typical development workflow looks like this:

1. Create or find a repository on GitHub.
2. Clone it to your computer.
3. Open the local folder in an editor.
4. Create or modify files.
5. Save your changes.
6. Review changes in GitHub Desktop.
7. Commit your changes.
8. Push your commits to GitHub.

For collaborative projects, branches, forks and pull requests allow multiple people to work together without directly overwriting each other's work.

---

## 9. Important Distinctions

- A repository is not the same as a GitHub Project.
- A folder is not a repository.
- A commit is not the same as a push.
- A fork is not the same as a clone.
- Git is not the same as GitHub.
- A starred repository is not a copied repository.
- A pull request is a proposal for merging changes, not the same as pulling changes.

---

## 10. Learning Status

### Topics Introduced

- Git and GitHub fundamentals
- Repositories, folders and files
- Markdown
- Gists, Issues, Projects and Codespaces
- Stars and forks
- Cloning
- Commit and push
- GitHub Desktop
- Browser-based vs local development

### Next Topics to Explore

- [ ] Branches in greater detail
- [ ] Pull vs Fetch
- [ ] Forking and contributing to open-source projects
- [ ] Pull Requests and code reviews
- [ ] Merge conflicts
- [ ] `.gitignore`
- [ ] GitHub Desktop practical exercises

---

*Learning through practice, one concept at a time.*
