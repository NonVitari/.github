# Contributing Guidelines for NonVitari Projects

Welcome to the team! To maintain a clean repository, ensure high-quality code, and enable automation, all developers must adhere to the following workflow and guidelines.

> [!IMPORTANT]
> Before writing your first line of code or creating any assets, you **must** review our standards in the [Organization Official Wiki](https://github.com/NonVitari/.github/wiki).

There you'll find:

* C# Coding Standards
* File and Image Naming Conventions
* Unity Project Structure


---

## 1. Prerequisites (One-Time Setup)

Before pushing any changes or assets, ensure your local environment is properly configured:

1.  **Git LFS:** Ensure Git LFS is installed globally on your system:
    ```bash
    git lfs install --system
    ```
2.  **VS Code Configuration:** Verify that VS Code is set up as your external script editor in Unity (`Edit > Preferences > External Tools`) and that you have the **Conventional Commits** extension installed.
3.  **Global Merge Tool:** Configure Git to use VS Code for resolving code conflicts:
    ```bash
    git config --global merge.tool code
    git config --global mergetool.code.cmd 'code --wait --merge "$LOCAL" "$REMOTE" "$BASE" "$MERGED"'
    ```

---

## 2. Branching Strategy

We use a standard branching workflow. Direct pushes to `main` are strictly forbidden by repository rules. You must always work on a separate branch.

Branch names must follow the `[category]/[short-description]` format (use lowercase and hyphens):

| Category    | Purpose                                              | Example                    |
| :---------- | :--------------------------------------------------- | :------------------------- |
| `feat/`     | A new gameplay mechanic, tool, or feature            | `feat/double-jump`         |
| `fix/`      | A bug fix or crash resolution                        | `fix/inventory-crash`      |
| `refactor/` | Code optimization or restructuring (no new features) | `refactor/audio-manager`   |
| `docs/`     | Changes to documentation, readmes, or guides         | `docs/update-contributing` |
| `chore/`    | Build configurations, package updates, or meta-files | `chore/update-packages`    |
| `balance/`  | Adjustments to gameplay numbers, tuning, or economy  | `balance/nerf-shotgun`     |

---

## 3. Commit Message Format (Conventional Commits)

We enforce [**Conventional Commits**](https://www.conventionalcommits.org/en/v1.0.0/). Every commit message must be structured as follows:

```<type>(<scope>): <description>```

- Type: Must match one of the categories above (feat, fix, refactor, balance, docs, chore).
- Scope (Optional): The specific subsystem affected (e.g., player, ui, audio, networking).
- Description: A short, imperative-style summary of the change (e.g., "add double jump mechanic").

Examples:
- feat(player): add double jump mechanics
- fix(ui): resolve FPS drop when opening inventory
- refactor(audio): optimize sound clip loading times
- balance(weapons): reduce shotgun damage radius

> [!TIP]
> Use the Conventional Commits extension button in VS Code to generate these messages automatically.

## 4. The Development Workflow Step-by-Step

Follow these 5 steps for every single task you work on:

### Step 1: Sync your Local Environment

Always start by syncing your local environment with the latest updates from the development branch.

```bash
git checkout development
git pull
git lfs pull
```

### Step 2: Create a New Branch

Create your branch always splitting from development:

```git checkout -b feat/your-feature-name```

### Step 3: Work and Commit

Develop your feature in Unity and VS Code. Commit your changes frequently using Conventional Commits.

```bash
git add .
git commit -m "feat(scope): your clear message"
```

### Step 4: Push and Open a Pull Request (PR)

Push your branch to GitHub and open a Pull Request against the ```development``` branch.

```git push -u origin feat/your-feature-name```

### Step 5: Review and Merge

- At least 1 team member must review and approve your Pull Request.
- Once approved, use Squash and Merge on GitHub to keep the ```development``` history clean.
- Delete the feature branch after a successful merge.

## 5. Golden Rules for Unity & Git

1. Never Touch Someone Else's Scene/Prefab Without Asking: Unity scenes are difficult to merge. Coordinate with the team before modifying shared level files.
2. Keep Source Files Outside the Project: Keep raw Photoshop (.psd), Blender (.blend), or high-res audio source files in the shared cloud storage. Only export production-ready formats (.png, .fbx, .wav) into the Unity Assets/ folder.
3. Verify .meta Files: Always commit .meta files alongside their corresponding assets. Missing meta files will break references in Unity.