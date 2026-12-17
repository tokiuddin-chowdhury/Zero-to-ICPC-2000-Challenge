# Start here (Windows)

1. Extract the ZIP to your Desktop. The root should be `Zero-to-ICPC-2000-Challenge`, not a duplicate nested folder. This package has no `.git` directory and has not created a GitHub repository.
2. Before deleting your old local folder: open PowerShell in THAT old repository, run `git status -sb`, `git remote -v`, `git log -1 --oneline`, and `git fetch origin`. Check the current branch's upstream status, and confirm the latest commit and needed files on GitHub. Back up any untracked, ignored or unpushed files. Archive the old remote (read-only) or change its visibility if desired. Only delete the old local copy after verifying the backup. Do not run deletion commands in the new folder.
3. Open the new root folder in File Explorer; right-click and open Terminal/PowerShell (or type `powershell` into the address bar).
4. Initialize the new local repository:

```powershell
git init -b main
git status
git add .
git diff --cached --stat
git commit -m "Initialize Zero to ICPC 2000 challenge"
```

If Git requests identity, configure your own name and email (prefer the GitHub-provided noreply email if you want privacy). Do not guess credentials.

5. Create an empty GitHub repository called `Zero-to-ICPC-2000-Challenge` under your account. Choose visibility yourself. Do not initialize a second README, license or .gitignore on the remote. Copy its HTTPS URL. In PowerShell inside the NEW root, replace the example URL with your actual new repository URL:

```powershell
git remote add origin https://github.com/YOUR-USERNAME/Zero-to-ICPC-2000-Challenge.git
git remote -v
git push -u origin main
```

6. Verify the files on GitHub. The initialization commit is setup work, not a problem solve. Never use force push to fix setup errors; ask the mentor with the exact error.
7. Copy `MASTER_PROMPT.md` into a new ChatGPT chat (or upload it and request that it be followed). Upload the textbooks and teacher's materials separately, or let the mentor locate your existing uploads if available. Local PDFs may be kept in `Local_Materials/` but must not be committed.
8. Start Lesson 01, Hello World. Use Code::Blocks if it already works. Save demonstrations in `Teacher_Examples/Demonstrations/`, your own solutions to the 135 university originals in `Teacher_Examples/University_Originals/`, and other independent solutions (including university variants) in the mentor-assigned topic folder. The mentor must give the exact folder, filename and relative save path for every task. See `FILE_ROUTING.md`. Keep all progress at zero until real solutions qualify.

## Daily push (after real work)

```powershell
git status
git add .
git diff --cached --stat
git commit -m "Day 001: Update practice and progress"
git push
```

Change the commit message to reflect the actual work. Check `git status` before staging and review staged paths, especially if you added files. If nothing changed, do not create an empty commit. No passwords, tokens, private notes or copyrighted textbooks should be committed to a public repository.
