In Git, `.git/refs` is a directory tree of human-readable pointers (mostly 40- or 64-character object hashes) that map names like branches and tags to specific commits or other objects in `.git/objects`.
  
Without refs, you would have to remember or look up full object hashes to refer to commits, tags, or remote tracking positions.
  

### What `.git/refs` Looks Like

A typical repository layout under `.git/refs` looks like this:


```
.git/refs/
├── heads/
│   ├── main
│   └── feature/login
├── remotes/
│   └── origin/
│       ├── main
│       └── feature/login
└── tags/
    ├── v1.0.0
    └── v1.1.0-annotated
```

- **Directories mirror ref namespaces:** Branch names with slashes (such as `feature/login`) create nested subdirectories (`refs/heads/feature/login`).
    
- **Loose ref files:** Each leaf file is a plain text file containing a single commit hash (for a branch or lightweight tag) or tag-object hash (for an annotated tag) followed by a newline—for example:
    
    
    ```
    9f8c2a1b7d4e6f0123456789abcdef0123456789
    ```
    
- **Symbolic refs (rare inside `refs/`, common for `HEAD`):** A ref file can also start with `ref:` to point to another ref instead of a raw hash.
    

### What Each Subdirectory Does

| **Path under .git/refs** | **Purpose**                                                                                                         | **Updated when**                                      |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `refs/heads/`            | Stores local branches. Moving a branch updates its file to the new commit hash.                                     | `git commit`, `git merge`, `git rebase`, `git branch` |
| `refs/remotes/<remote>/` | Tracks the last-known state of branches on a remote repository (local read-only cache of remote refs).              | `git fetch`, `git pull`, `git push`                   |
| `refs/tags/`             | Stores tags. Lightweight tags point directly to a commit; annotated tags point to a `tag` object in `.git/objects`. | `git tag`                                             |

### What It Actually Does Under the Hood

1. **Gives human names to commit graphs:** Commits in `.git/objects` are immutable and addressed by content hash. Refs give mutable names (`main`, `origin/main`) or fixed release names (`v1.0.0`) to positions in that graph.
    
2. **Moves branches cheaply:** Creating or advancing a branch does not copy files or rewrite commits; Git simply writes the target commit hash into the branch's ref file.
    
3. **Connects to `HEAD`:** `.git/HEAD` normally holds a symbolic reference such as `ref: refs/heads/main`. Committing updates `refs/heads/main` to the new commit hash while `HEAD` stays pointing at that branch.
    
4. **Works alongside `packed-refs`:** For performance, Git can pack loose refs from `refs/heads`, `refs/tags`, and elsewhere into a single `.git/packed-refs` file (for instance during `git gc` or `git pack-refs`), deleting redundant loose files. When resolving a ref, Git checks loose files under `.git/refs` and `.git/packed-refs` according to standard ref lookup rules.

  

### Two Details Worth Keeping in Mind

- **Not every ref points directly to a commit:** A branch or lightweight tag holds a commit hash, whereas an annotated tag holds the hash of a `tag` object (which itself points to a commit).
    
- **Not every ref is a raw hash:** A symbolic ref contains `ref: <path>` instead of a hash—for example, `.git/HEAD` normally holds `ref: refs/heads/main`.
    

### How Git Looks Up a Name Like `main`

When you run a command like `git checkout main` or `git log main`, Git resolves `main` through standard lookup rules (checking `refs/heads/main`, `refs/main`, `refs/tags/main`, `refs/remotes/main`, etc., across loose files in `.git/refs` and packed entries in `.git/packed-refs`) until it finds the target object ID.