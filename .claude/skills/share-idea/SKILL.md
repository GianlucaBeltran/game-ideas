---
name: share-idea
description: Send a finished or updated game idea to the shared notebook on GitHub. Use when someone says share, save, send, publish, upload, submit, commit, push or "I'm done".
---

# Share an idea

Sharing means opening a pull request that the notebook's owner accepts. Do the git work
yourself and describe it as "sending your idea".

The notebook is `GianlucaBeltran/game-ideas`, on the remote `origin`.

1. **Check what's going.** Look at `git status` and the diff. Only this idea's folder under
   `ideas/` should be included; leave everything else alone and mention it if it looks like
   other unshared work. Check for private details.
2. **Get a clear yes.** Say which idea you're sending and that it will be public. If they
   already said to share it and know it's public, don't ask again.
3. **Check their setup.**
   - `gh auth status`. If `gh` is missing, help them install it. If they're signed out,
     have them run `gh auth login` and walk them through it, then run `gh auth setup-git`.
   - `git config user.name` and `user.email`. If either is missing, set it for this repo
     only, using their GitHub username and their private address,
     `<id>+<login>@users.noreply.github.com` (from `gh api user`), so their real email
     stays out of the public history.
4. **Get on the right branch.** Run `git fetch origin`.
   - If this idea has an open pull request, use its branch, so the update joins it.
   - Otherwise: `git switch -c idea/<short-name> origin/main`. If the name is taken by
     older, already accepted work, add a number.
   - If git refuses to switch because of the person's changes, copy their idea folder
     somewhere safe first, then sort it out.
5. **Commit** only the idea's folder, with a message like `Add Ghost Lighthouse` or
   `Update Ghost Lighthouse: friendlier ghosts`.
6. **Send it.** Check `gh repo view GianlucaBeltran/game-ideas --json viewerPermission`.
   - `WRITE` or higher: `git push -u origin <branch>`.
   - Otherwise, use their own copy: `gh repo fork --remote --remote-name fork` if there's
     no `fork` remote yet, then `git push -u fork <branch>`.
7. **Open the pull request** if there isn't one:
   `gh pr create --repo GianlucaBeltran/game-ideas --base main --head <branch> --title … --body …`
   With a fork, use `--head <their-login>:<branch>`. The body is the idea's short pitch.
8. **Tell them it worked.** Give them the link, and say the idea appears in the notebook
   once it's accepted. They can keep changing it until then, or after.

If something fails, their idea is still safe on their computer. Say that first, then fix it.
