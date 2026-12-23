---
title: delete files other than
date: 2026-12-23
draft: false
---
# Delete All Files Except Those Matching a Specific Pattern

There may be situations where you need to delete all files in a directory except those matching a specific filename pattern.

For example, imagine you have 100 files in a directory, but you only want to keep files that start with `uly` and end with `.txt`. Manually selecting and deleting the unwanted files would be tedious, especially when dealing with hundreds or thousands of files.

Fortunately, the Linux `find` command provides a simple and efficient way to accomplish this.

## Step 1: Preview the Files Before Deleting

Before running any destructive command, it's always a good practice to verify which files will be affected.

Run the following command to list all files in the current directory **except those matching `uly*.txt`**:

```bash {preview="false"}
find . -maxdepth 1 -type f ! -name 'uly*.txt' -print
```

Review the output carefully to ensure that only the files you intend to remove are listed.

**Important:** This command only displays matching files. Nothing is deleted.

## Step 2: Delete the Unwanted Files

Once you've verified the list, run the following command to permanently delete those files:

```bash {preview="false"}
find . -maxdepth 1 -type f ! -name 'uly*.txt' -delete
```

This removes all regular files in the current directory except those whose names begin with `uly` and end with `.txt`.

**Warning:** The `-delete` option permanently removes files without prompting for confirmation. Make sure you've reviewed the results from Step 1 before proceeding.

## Understanding the Command

Here's a breakdown of the options used:

- **`find .`**: Searches the current directory.
- **`-maxdepth 1`**: Limits the search to the current directory without traversing subdirectories.
- **`-type f`**: Matches regular files only, excluding directories.
- **`! -name 'uly*.txt'`**: Excludes files whose names start with `uly` and end with `.txt`.
- **`-print`**: Displays the matching filenames without modifying them.
- **`-delete`**: Permanently deletes the matching files.

The `*` wildcard matches any number of characters between `uly` and `.txt`.

For example, the following files would be preserved:

- `uly.txt`
- `uly_notes.txt`
- `uly_backup_2026.txt`

All other regular files in the current directory would be deleted, including hidden files that don't match the pattern.

## Final Thoughts

The Linux `find` command is a powerful tool for managing files, particularly when you need to perform bulk operations based on filename patterns.

The key takeaway is simple: **Always preview before deleting.**

A few seconds spent verifying the results can prevent accidental data loss.