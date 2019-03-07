**Rules for working together:**
- Use branches for your features
- Use pull requests to ask other people to review your code that is included in a branch
- Compile and test your code (for crashes) before you upload.
- Don't push your changes directly into master unless you do a small bugfix.
- We created a master_dev branch, if features are semi stable, we can merge your feature into it.
- Don't rebase your branches if some commits are already uploaded on the server AND if it is likely that someone is working with it. You risk to break their branch and this could lead to loss of their local changes.
- If you think nobody has yet worked with it, correct the server branch with `git push --force origin feature_123`
- You can rebase local changes as much as you like.

**On how to use git:**
- Before coding anything do a `git pull`
- If you coded something but forgot to download changes on server first, do a `git pull -r`
- No you want to create a feature, create your own branch:  `git checkout -b feature_123`
- Code something
- Add the changes to the index: `git add src/*`
- If you want to de-index files: `git reset fileName`
- If a file was changed accidentally, do a local reset: `git checkout -- fileName`
- Commit the changes locally with message: `git commit -m "Added feature_123"`
- optional: do some other changes, and add, commit them.
- Upload the changes to the github server `git push origin feature_123`
- If a upstream error appears, read the warning and do what is instructed there.
- For more details look at [Atlassian](https://www.atlassian.com/git/tutorials/) or stackoverflow or use google "how to -fill in blank-"
- Git Quick Reference app can be very helpful.
