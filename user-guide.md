# 06 User Guide: Save and Trace GitHub README Changes

This guide is for technical writing students using GitHub.com in a desktop browser with the English interface. Start with the [quick start](quick-start.md) to edit and preview an existing README, then use this guide to save a revision and inspect its history.

## Commit a README update

### Before you start

- Sign in to GitHub and open an edited `README.md` in your course repository.
- Check the draft in **Preview**. Confirm which branch your course allows you to update and that you can commit there.

### Steps

1. Above the editor, select **Commit changes…**.
2. In **Commit message**, describe what you changed, for example `Clarify the guide introduction`.
3. Select the option to commit directly to the permitted branch. Check the branch name before continuing. If direct commits are unavailable, keep a copy of the draft and use a branch where you have permission to commit.
4. In the dialog, select **Commit changes** to save the revision.

### Check the result

Open `README.md` on the branch you committed to. Confirm that the updated text appears in **Preview**. Use **History** in the file header to check that the latest entry shows your commit message.

## Trace a README change to its commit

### Before you start

- Open `README.md` on the branch that contains the saved change.
- Have the wording you changed or your commit message ready.

### Steps

1. Above the file contents, select **Blame**.

   ![GitHub file view with the Blame control beside Preview and Code](assets/task-2.png)

2. Find the line containing the updated text. In a long file, use your browser’s Find command to search for a short phrase from that line.
3. Select the commit message next to that line.
4. On the commit page, find `README.md` in the file list. Read the removed and added lines in its diff.

### Check the result

In the `README.md` diff, confirm that your new wording appears in the added lines. If you replaced text, confirm that the old wording appears in the removed lines. Check that the commit message describes that same change.
