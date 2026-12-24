---
name: unreal-source-control
description: Sets up version control for Unreal Engine projects with Perforce (Helix Core) or Git with Git LFS, including typemaps, exclusive file locking for binary assets, ignore files, workspace setup and connecting the editor's Revision Control provider. Use when a user asks how to put an Unreal project in Perforce or Git, write a p4 typemap or .p4ignore, set up .gitattributes and .gitignore for uasset and umap files, lock assets so artists do not overwrite each other, or fix bloated repos and merge conflicts on binary files.
---

# Unreal Source Control

Gets an Unreal project into Perforce or Git LFS with binary assets locked, generated folders ignored and the editor connected.

## When to use

- New Unreal project that needs version control for a team.
- Existing repo with conflicts on `.uasset` or `.umap` files, or huge clone sizes.

## Choosing

- **Perforce:** the common choice for larger teams and large binary content. Strong exclusive locking and partial syncs. Server hosting and licensing are on the user; read Perforce's pricing page.
- **Git + LFS:** fine for small teams and code-heavy projects. Locking works only if the host supports the LFS locking API, and everyone must use it.
- Ask the user about team size, artist count, hosting and existing tools before recommending.

## Before you start

- Engine version (launcher build or source build). Source builds add engine folders to manage.
- Where the server or remote lives, and admin access to it (typemap changes need Perforce admin).
- Project root layout: `Config/`, `Content/`, `Source/`, `*.uproject`, plugins.

## What to ignore

Never commit generated folders: `Binaries/`, `DerivedDataCache/`, `Intermediate/`, `Saved/`, `.vs/`, `*.sln` (regenerated), plus the same folders inside each plugin. Exception: some teams commit `Binaries/` so artists do not need to compile; decide that on purpose.

## Workflow: Perforce

1. Set the typemap (admin, `p4 typemap`). Binary assets get `+l` (exclusive lock):
   ```
   TypeMap:
       binary+l //depot/....uasset
       binary+l //depot/....umap
       binary+l //depot/....upk
       binary+l //depot/....udk
       binary+l //depot/....ubulk
       binary+w //depot/....exe
       binary+w //depot/....dll
       binary+w //depot/....pdb
       text //depot/....ini
       text //depot/....uproject
       text //depot/....uplugin
   ```
   Compare against Epic's current "Using Perforce as Source Control" doc for the full list, and adjust the depot path to the user's depot.
2. Add a `.p4ignore` at the project root listing the generated folders, and set `p4 set P4IGNORE=.p4ignore` on each client.
3. Create workspaces with the project as root. Many teams use a stream depot with a mainline stream.
4. In the editor: Revision Control (Source Control in older versions) > Connect, choose Perforce, enter server, user and workspace.
5. In Editor Preferences, consider enabling automatic checkout on asset modification so edits do not stay read-only.

## Workflow: Git + LFS

1. `git lfs install` once per machine.
2. `.gitattributes` at the repo root:
   ```
   *.uasset filter=lfs diff=lfs merge=lfs -text lockable
   *.umap   filter=lfs diff=lfs merge=lfs -text lockable
   *.png    filter=lfs diff=lfs merge=lfs -text
   *.fbx    filter=lfs diff=lfs merge=lfs -text
   *.wav    filter=lfs diff=lfs merge=lfs -text
   ```
   Add other source art formats the team uses. Commit `.gitattributes` before adding assets, or existing files stay in plain Git history.
3. `.gitignore` with the generated folders above.
4. Locking: `git lfs lock Content/Maps/Main.umap`, `git lfs locks`, `git lfs unlock <path>`. With `lockable`, unlocked files are checked out read-only, which reminds people to lock.
5. The editor's built-in Git provider has limited LFS lock support in many versions. Teams often use a community Git LFS plugin; check its repository for engine compatibility before installing.
6. Already committed binaries? `git lfs migrate import --include="*.uasset,*.umap"` rewrites history. Warn the user: everyone must re-clone, and back up first.

## Checks / Common mistakes

- Binary assets cannot be merged. Without locks, two people editing one map means one loses work.
- One Perforce file with a wrong filetype stays wrong; fix with `p4 retype` or `p4 edit -t binary+l` and submit.
- Redirectors after renames or moves: run Fix Up Redirectors in the Content Browser and submit both old and new files.
- Large Git LFS repos can exceed host storage and bandwidth quotas; read the host's docs.
- Check the setup with a test: two users, one locks a map, the other must be blocked from editing.

## Output

The typemap or `.gitattributes`, the ignore file, the editor connection steps, a short team workflow (sync, lock, edit, submit, unlock), and any migration steps with backup warnings.
