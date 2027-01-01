# DevOps Journey - History

A running record of what I did, from the first day to the last. Newest entries are at the bottom.

**Program:** JEET Batch 12 (TrainWithShubham), January to April 2027

**Repository:** <https://github.com/krmaryum/devops-journey>

## Thursday, 31 December 2026 - Setting up

**Goal:** Get my computer and GitHub ready before the first class.

### What I did

1. Joined the JEET Batch 12 DevOps program.
2. Created the `devops-journey` folder on my computer, with 14 folders, one for each module.
3. Created a new public repository, `devops-journey`, on my existing GitHub account.
4. Connected the folder to GitHub over SSH and pushed the first commit.
5. Added a main README, and a README in every module folder with topics and space for notes.
6. Added a `.gitignore` to keep keys, credentials, Terraform state, and video and audio files off GitHub.
7. Started this history file.

### Problem and fix

- **Error:** `src refspec main does not match any`
- **Cause:** I ran `git push` before `git commit`, so the main branch had nothing in it.
- **Fix:** Ran `git commit`, then pushed again.

### What I learned

- The daily order is `git add`, then `git commit`, then `git push`.
- Git does not track empty folders. A folder needs at least one file to appear on GitHub.
- `.gitignore` checks file names only. It does not catch a password written inside a notes file.

### Commits

- `51b2da6` Start DevOps journey
- `e7e41a3` Add module READMEs and .gitignore
- `5b5e7fb` Ignore video and audio files

### Next

- Check MFA and a billing alert on my AWS account.
- First live class: Friday, 8 January 2027, 9:30 PM US Central (Saturday, 9 January, 9:00 AM in India).
