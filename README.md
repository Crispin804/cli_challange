This is a great exercise for practicing terminal basics! Here is a structured `README.md` file that documents the entire workflow, including the specific commands used to complete each step.


# CLI Command Challenge

This project demonstrates the use of basic Command Line Interface (CLI) commands to perform file and directory management tasks.

## Tasks and Execution

Below are the steps followed to complete the challenge, including the commands used in the terminal.

### 1. Navigate to the Home Directory
To ensure the project starts in the correct location:
```bash
cd desktop
cd zindua-school
```

### 2. Create and Enter the Project Directory
Create a new folder named `cli_challenge` and move into it:
```bash
mkdir cli_challenge
cd cli_challenge
```

### 3. Create Files
Generate three empty text files simultaneously:
```bash
touch file1.txt file2.txt file3.txt
```

### 4. Create Backup and Move Files
Create a subdirectory named `backup` and move the first file into it:
```bash
mkdir backup
mv file1.txt backup/
```

### 5. Rename a File
Change the name of `file2.txt` to `renamed_file.txt`:
```bash
mv file2.txt renamed_file.txt
```

### 6. Copy Files
Copy the newly renamed file into the `backup` directory:
```bash
cp renamed_file.txt backup/
```

### 7. Delete Files
Remove `file3.txt` from the current directory:
```bash
rm file3.txt
```

### 8. Remove Directory and Contents
Delete the `backup` directory and everything inside it (the `-r` flag stands for recursive):
```bash
rm -rm backup
```

### 9. Cleanup and Return Home
Move back to the home directory and delete the main project folder:
```bash
cd ..
rm -rf cli_challenge
```

---

## Command Summary Table

| Command | Description |
| :--- | :--- |
| `cd` | Change Directory |
| `mkdir` | Make Directory |
| `touch` | Create an empty file |
| `mv` | Move or Rename a file/directory |
| `cp` | Copy a file/directory |
| `rm` | Remove a file |
| `rm -rf` | Remove a directory and its contents |