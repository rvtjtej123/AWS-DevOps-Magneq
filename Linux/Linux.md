[Linux.txt](https://github.com/user-attachments/files/34369284/Linux.txt)


# Linux Commands — Complete Notes, Corrections and Examples

## 1. Introduction to Linux Commands

Linux commands are used to manage files, directories, users, permissions, processes, storage, networks and software packages.

The original notes list these seven categories:

1. File management commands
2. File permission commands
3. User management commands
4. Process management commands
5. Storage management commands
6. Network management commands
7. Package management commands

These notes cover all the topics and commands present in the uploaded `Linux.txt` file, including corrections, examples, explanations and safety precautions.

---

# 2. File Management Commands

## 2.1 Create an Empty File — `touch`

Command:

    touch filename.txt

Explanation:

- `touch` → creates an empty file if the file does not already exist. If the file exists, it normally updates its timestamps.
- `filename.txt` → the name of the file.

Example:

    touch file1.txt

This creates `file1.txt` in the current directory if it does not already exist.

## 2.2 Check Files and Directories — `ls`

Command:

    ls

Explanation:

- `ls` → lists files and directories in the current directory.

Example output:

    file1.txt
    file2.txt
    documents

Show hidden entries:

    ls -a

- `-a` → shows all entries, including hidden files and directories whose names begin with `.`.

Show detailed information:

    ls -l

- `-l` → displays information in long format, including permissions, ownership, size and modification time.

Show detailed information with human-readable file sizes:

    ls -lh

- `-h` → displays file sizes in a human-readable format, such as KB, MB or GB, when used with a size-reporting option such as `-l`.

## 2.3 Clear the Terminal Screen

Command:

    clear

Explanation:

- `clear` → clears the visible terminal screen.

Important correction:

- Use lowercase `clear`, not `Clear`.
- Clearing the screen does not delete files or erase the shell command history.

## 2.4 Create Multiple Files at Once

Command:

    touch filename.txt filename.ppt filename.doc

Explanation:

- `touch` → creates files if they do not exist.
- `filename.txt` → first file.
- `filename.ppt` → second file.
- `filename.doc` → third file.
- Spaces separate the file arguments.

Example:

    touch file1.txt file2.ppt file3.doc

This creates three files in the current directory.

Note: The extensions do not automatically determine the actual contents or format of a file.

## 2.5 Delete One File — `rm`

Command:

    rm filename

Example:

    rm file1.txt

Explanation:

- `rm` → removes files.
- `file1.txt` → the file to remove.

Important: `rm` generally does not move files to a recycle bin. Deleted files may be difficult or impossible to recover.

## 2.6 Delete Multiple Files

Command:

    rm filename1 filename2 filename3

Explanation:

- `rm` → removes files.
- `filename1`, `filename2` and `filename3` → the files to remove.

Example:

    rm file1.txt file2.txt file3.txt

## 2.7 Delete Files Whose Names Start with a Particular Pattern

Command:

    rm starting_filename*

Example:

    rm report*

This matches names beginning with `report`, such as:

    report.txt
    report1.txt
    reports.doc

Explanation:

- `rm` → removes matched files.
- `report` → the starting pattern.
- `*` → shell wildcard matching zero or more characters.

The wildcard is expanded by the shell before `rm` runs.

## 2.8 Delete Files Whose Names End with a Particular Pattern

Command:

    rm *ending_filename

Example:

    rm *backup

This matches names ending in `backup`, such as:

    filebackup
    oldbackup

Explanation:

- `*` → matches zero or more characters.
- `ending_filename` → the ending pattern.

For a common extension:

    rm *.log

This matches filenames ending in `.log`.

## 2.9 Delete Files with a Pattern in the Middle of Their Names

Command:

    rm *middle_filename*

Example:

    rm *test*

This matches names containing `test`, such as:

    test.txt
    mytestfile
    latest_backup_test.log

Be careful: wildcard matching can select more files than expected.

## 2.10 Delete All Non-Hidden Files in the Current Directory

The original notes contain:

    rm*

This is incorrect for the intended purpose.

Correct command:

    rm *

Explanation:

- `rm` → removes files.
- `*` → shell wildcard matching non-hidden entries in the current directory.

**Warning:** `rm *` can delete many files at once. It normally does not remove directories unless options such as `-r` are used.

Hidden files beginning with `.` are not normally matched by `*`.

## 2.11 Create an Empty Directory — `mkdir`

Command:

    mkdir dir_name

Explanation:

- `mkdir` → creates a directory.
- `dir_name` → the directory name.

Example:

    mkdir documents

This creates a directory named `documents`.

## 2.12 Create Multiple Directories at Once

Command:

    mkdir dir1 dir2 dir3

Explanation:

- `mkdir` → creates directories.
- `dir1`, `dir2`, `dir3` → directory names.

Example:

    mkdir documents images backups

This creates three directories in the current directory.

## 2.13 Check Whether an Entry Is a File or Directory

Command:

    ls -l

Example output:

    drwxr-xr-x 2 user user 4096 Nov 4 08:00 documents
    -rw-r--r-- 1 user user   20 Nov 4 08:00 file1.txt

Explanation:

- `ls` → lists entries.
- `-l` → shows detailed information.
- Starting with `d` → directory.
- Starting with `-` → regular file.

Other first characters can represent symbolic links, sockets, devices and other file types.

## 2.14 Display the Current Working Directory — `pwd`

Command:

    pwd

Explanation:

- `pwd` → prints the current working directory's path.

Example output:

    /home/ravi/documents

This means the terminal is currently inside `/home/ravi/documents`.

## 2.15 Understand the Current Directory — `.`

The symbol:

    .

means the current directory.

Example:

    ls .

This lists entries in the current directory.

Another example:

    mkdir -p projects/linux

Here, the relative path begins from the current working directory.

Related symbol:

    ..

means the parent directory.

## 2.16 Create Nested Directories — `mkdir -p`

Command:

    mkdir -p dir1/dir2/dir3

Explanation:

- `mkdir` → creates directories.
- `-p` → creates missing parent directories as needed.
- `dir1/dir2/dir3` → nested directory path.

If none exists, this creates:

    dir1/
    └── dir2/
        └── dir3/

The command does not fail merely because the parent directories already exist.

## 2.17 Create Nested Directories and Display Messages — `mkdir -pv`

Command:

    mkdir -pv dir1/dir2/dir3

Explanation:

- `mkdir` → creates directories.
- `-p` → creates missing parent directories.
- `-v` → verbose; prints information about directories created.
- `dir1/dir2/dir3` → nested directory path.

Example output may include:

    mkdir: created directory 'dir1'
    mkdir: created directory 'dir1/dir2'
    mkdir: created directory 'dir1/dir2/dir3'

Exact output depends on the system and which directories already exist.

## 2.18 Display Directory Contents as a Tree — `tree`

Command:

    tree .

Explanation:

- `tree` → displays a directory hierarchy in a tree-like format.
- `.` → the current directory.

Example:

    .
    ├── file1.txt
    ├── documents
    │   └── notes.txt
    └── images

The `tree` utility may not be installed by default. Install it using your distribution's package manager if necessary.

## 2.19 Delete a Directory Containing Files — `rm -rf`

The original notes contain:

    rm -rf

This command is incomplete because it does not specify a target.

Correct example:

    rm -rf directory_name

Explanation:

- `rm` → removes files and directories.
- `-r` → recursive; processes a directory and its contents.
- `-f` → force; suppresses many prompts and ignores missing files.
- `directory_name` → the directory to remove.

**Danger:** `rm -rf` can permanently remove large amounts of data. Verify the target path before executing it. Avoid running it with broad or uncertain paths.

## 2.20 Delete Everything Matched in the Current Directory

The original notes contain:

    rm -rf *

Explanation:

- `rm` → removes entries.
- `-r` → recursively removes directories and their contents.
- `-f` → forces removal without many prompts.
- `*` → matches non-hidden entries in the current directory.

**EXTREMELY DANGEROUS:** This can delete nearly all non-hidden files and directories in the current directory.

It normally does not match hidden entries beginning with `.`. Never use this command unless you have deliberately verified the current directory and all matched contents.

Safer inspection first:

    pwd
    ls -la

- `pwd` → confirms your current path.
- `ls -la` → displays all entries, including hidden ones.

## 2.21 Display File Contents — `cat`

Command:

    cat file_name

Example:

    cat notes.txt

Explanation:

- `cat` → reads and displays file contents.
- `notes.txt` → the file being displayed.

`cat` is useful for small text files. Large files may be better viewed using `less`, `head` or `tail`.

## 2.22 Display File Contents in Reverse Line Order — `tac`

Command:

    tac file_name

Example:

    tac notes.txt

Explanation:

- `tac` → prints the file's lines in reverse order.
- `notes.txt` → the input file.

Important: `tac` reverses the order of lines; it does not reverse every character within each line.

## 2.23 View Command History — `history`

Command:

    history

Explanation:

- `history` → displays commands recorded by the current shell's history mechanism.

The exact history behaviour depends on the shell and its configuration.

## 2.24 Check File Size — `ls -lh`

Command:

    ls -lh

Explanation:

- `ls` → lists directory entries.
- `-l` → displays detailed information.
- `-h` → uses human-readable size units.

Example:

    -rw-r--r-- 1 user user 2.5K Nov 4 08:00 notes.txt

This shows an approximate size of 2.5 KB.

Important: `ls -lh` displays individual file sizes. It is not a reliable way to calculate the total disk usage of an entire directory tree.

## 2.25 Display Only One Directory Entry — `ls -ld`

Command:

    ls -ld directory_name

Example:

    ls -ld documents

Explanation:

- `ls` → lists entries.
- `-l` → long format.
- `-d` → displays the directory entry itself instead of listing its contents.
- `documents` → the directory being inspected.

---

# 3. Vi/Vim Editor

`vi` and `vim` are terminal-based text editors.

The following commands are mainly used in Vim-compatible normal and command-line modes.

## 3.1 Open a File

Command:

    vi file_name

Example:

    vi notes.txt

Explanation:

- `vi` → opens the Vi editor; on many systems it launches Vim or a compatible implementation.
- `notes.txt` → the file to open.

If the file does not exist, the editor can create it when you save it.

## 3.2 Enter Insert Mode

Press:

    i

Explanation:

- `i` → enters Insert mode and inserts text before the cursor.

You can also press:

    Insert

The Insert key may toggle insert/replace behaviour depending on the editor and terminal.

## 3.3 Type Data

After entering Insert mode, type the required text.

When finished, press:

    Esc

Explanation:

- `Esc` → exits Insert mode and returns to Normal mode in Vim.

## 3.4 Delete a Line — `dd`

Steps:

1. Press `Esc` to enter Normal mode.
2. Move the cursor to the line you want to delete.
3. Press:

       dd

Explanation:

- `dd` → deletes the current line in Normal mode.

It does not mean that you must type the letters `dd` into the file.

## 3.5 Undo a Change — `u`

Steps:

1. Press `Esc`.
2. Press:

       u

Explanation:

- `u` → undoes a change in Normal mode.

The original notes say `Esc + u`. This is a sequence of key presses, not a single combined command.

## 3.6 Move to the First Line — `gg`

Press:

    gg

Explanation:

- `gg` → moves the cursor to the first line in Normal mode.

## 3.7 Move to the Last Line — `G`

Press:

    G

Explanation:

- Capital `G` → moves the cursor to the last line in Normal mode.

The original notes say `Shift + G`; this produces capital `G` on a standard keyboard layout.

## 3.8 Display Line Numbers — `:set number`

First press `Esc`, then type:

    :set number

Press Enter.

Explanation:

- `:` → opens Vim's command-line mode.
- `set` → changes an editor option.
- `number` → enables line numbers.

## 3.9 Hide Line Numbers — `:set nonu`

Type:

    :set nonu

Press Enter.

Explanation:

- `:` → opens command-line mode.
- `set` → changes an option.
- `nonu` → an abbreviation for `nonumber`; disables line numbers.

The longer equivalent is:

    :set nonumber

## 3.10 Save a File — `:w`

Press `Esc`, then type:

    :w

Press Enter.

Explanation:

- `:` → opens command-line mode.
- `w` → writes/saves the current buffer to the file.

## 3.11 Save and Quit — `:wq!`

Command:

    :wq!

Explanation:

- `:` → command-line mode.
- `w` → write/save.
- `q` → quit the editor.
- `!` → force modifier; overrides certain restrictions.

In many cases, the simpler command is sufficient:

    :wq

Use `:wq!` only when you understand why force is needed.

## 3.12 Quit Without Saving — `:q!`

Command:

    :q!

Explanation:

- `:` → command-line mode.
- `q` → quit.
- `!` → discard unsaved changes and force quitting.

**Warning:** Unsaved edits will be discarded.

---

# 4. Copy Files and Directories — `cp`

## 4.1 Copy File 1 to File 2

Command:

    cp file1 file2

Explanation:

- `cp` → copies files.
- `file1` → source file.
- `file2` → destination file.

If `file2` does not exist, it is created. If it exists, its contents may be overwritten.

## 4.2 Copy a File into a Directory

Command:

    cp file_name dir_name

Example:

    cp notes.txt documents/

Explanation:

- `cp` → copies.
- `notes.txt` → source file.
- `documents/` → destination directory.

The file is copied into the directory while retaining its filename.

## 4.3 Copy Multiple Matching Files into a Directory

Command:

    cp file* dir_name

Example:

    cp report* backups/

Explanation:

- `cp` → copies files.
- `report*` → shell pattern matching names beginning with `report`.
- `backups/` → destination directory.

Check the pattern carefully before copying because it may match several files.

## 4.4 Copy an Entire Directory — `cp -r`

Command:

    cp -r Copy_dir_name Paste_dir_name

Example:

    cp -r project project_backup

Explanation:

- `cp` → copies.
- `-r` → recursively copies directories and their contents.
- `project` → source directory.
- `project_backup` → destination path.

If the destination does not exist, this normally creates a copy under that name. If the destination already exists, the resulting directory structure can differ.

## 4.5 Copy All Non-Hidden Entries from One Directory to Another

Command:

    cp -r source_dir/* destination_dir/

Explanation:

- `cp` → copies.
- `-r` → permits recursive copying of directories.
- `source_dir/*` → non-hidden entries matched in the source directory.
- `destination_dir/` → destination directory.

Important: `*` normally does not match hidden entries beginning with `.`. Also, the destination directory should exist for this example.

## 4.6 Copy One File from a Directory to Another

Command:

    cp source_dir/file_name destination_dir/

Example:

    cp documents/notes.txt backups/

Explanation:

- `cp` → copies.
- `documents/notes.txt` → source file.
- `backups/` → destination directory.

The original notes use `cp -r` for this case. Recursive copying is unnecessary when copying a single regular file.

---

# 5. Display Specific Lines — `head` and `tail`

## 5.1 Display the First 10 Lines — `head`

Command:

    head file_name

Example:

    head notes.txt

Explanation:

- `head` → displays the beginning of a file.
- By default, it displays the first 10 lines.
- `notes.txt` → input file.

## 5.2 Display the Last 10 Lines — `tail`

Command:

    tail file_name

Example:

    tail notes.txt

Explanation:

- `tail` → displays the end of a file.
- By default, it displays the last 10 lines.

## 5.3 Display the First Two Lines

Command:

    head -n 2 file_name

Example:

    head -n 2 notes.txt

Explanation:

- `head` → displays the beginning of the file.
- `-n` → specifies the number of lines.
- `2` → number of lines to display.
- `notes.txt` → input file.

The original notes contain:

    head -2 file_name

This shorter form is also accepted by GNU `head`, but `head -n 2 file_name` is clearer.

The original notes also contain:

    head -n file_name

This is incomplete because the number of lines is missing.

## 5.4 Display the Last Line

Command:

    tail -n 1 file_name

Example:

    tail -n 1 notes.txt

Explanation:

- `tail` → displays the end of the file.
- `-n 1` → displays one line.
- `notes.txt` → input file.

The shorthand `tail -1 notes.txt` is accepted by GNU `tail`, but `tail -n 1 notes.txt` is clearer.

## 5.5 Display the Last Two Lines

Command:

    tail -n 2 file_name

Example:

    tail -n 2 notes.txt

Explanation:

- `tail` → displays the end of the file.
- `-n 2` → displays the last two lines.
- `notes.txt` → input file.

## 5.6 Display Only the Sixth Line

Command:

    head -n 6 file_name | tail -n 1

Example:

    head -n 6 notes.txt | tail -n 1

Explanation:

- `head -n 6 notes.txt` → displays lines 1 through 6.
- `|` → pipe; sends the first command's output to the next command.
- `tail -n 1` → takes the final line from that output.

The result is line 6 of the original file.

## 5.7 Display Lines 10, 11 and 12

Command:

    head -n 12 file_name | tail -n 3

Example:

    head -n 12 notes.txt | tail -n 3

Explanation:

- `head -n 12` → gets lines 1 through 12.
- `|` → passes the output to the next command.
- `tail -n 3` → selects the last three lines of that output.

The result is lines 10, 11 and 12.

## 5.8 Display Lines 3, 5 and 6

The original notes mark this command as unknown (`??`).

Correct command:

    sed -n '3p;5,6p' file_name

Example:

    sed -n '3p;5,6p' notes.txt

Explanation:

- `sed` → processes text.
- `-n` → suppresses automatic printing.
- `'3p;5,6p'` → print line 3, then print lines 5 through 6.
- `file_name` → input file.

The output contains lines 3, 5 and 6, in that order.

---

# 6. Search Text — `grep`

The original notes repeatedly write `grey`. The correct command is:

    grep

`grep` searches text for matching patterns.

## 6.1 Find Lines Containing a Word

Command:

    grep "Teja" file_name

Example:

    grep "Teja" notes.txt

Explanation:

- `grep` → searches for matching text.
- `"Teja"` → the search pattern.
- `notes.txt` → file to search.

By default, `grep` prints the entire lines containing the match.

## 6.2 Display Only the Matching Text — `grep -o`

Command:

    grep -o "Teja" file_name

Example:

    grep -o "Teja" notes.txt

Explanation:

- `grep` → searches text.
- `-o` → prints only the matching part of each matching line.
- `"Teja"` → search pattern.
- `notes.txt` → input file.

Important: `-o` does not mean that `grep` prints only one result. It can print multiple matches.

## 6.3 Ignore Uppercase and Lowercase Differences — `grep -i`

Command:

    grep -i "Teja" file_name

Example:

    grep -i "Teja" notes.txt

Explanation:

- `grep` → searches text.
- `-i` → ignores case when matching.
- `"Teja"` → search pattern.
- `notes.txt` → input file.

This can match `Teja`, `TEJA`, `teja` and other case variations.

## 6.4 Display Lines That Do Not Match — `grep -v`

Command:

    grep -v "Teja" file_name

Example:

    grep -v "Teja" notes.txt

Explanation:

- `grep` → searches text.
- `-v` → inverts the match; prints lines that do not match the pattern.
- `"Teja"` → search pattern.
- `notes.txt` → input file.

## 6.5 Write Non-Matching Lines to Another File

Command:

    grep -v "Teja" file_name > newfile_name

Example:

    grep -v "Teja" notes.txt > filtered.txt

Explanation:

- `grep -v "Teja" notes.txt` → prints lines that do not contain the pattern.
- `>` → redirects output to a file.
- `filtered.txt` → destination file.

Important: `>` creates the destination file or overwrites its existing contents. Use a different destination if you need to preserve the original file.

## 6.6 Display Line Numbers and Ignore Case — `grep -in`

Command:

    grep -in "Teja" file_name

Example:

    grep -in "Teja" notes.txt

Explanation:

- `grep` → searches text.
- `-i` → case-insensitive matching.
- `-n` → prints line numbers.
- `"Teja"` → search pattern.
- `notes.txt` → input file.

The combined option `-in` applies both options.

---

# 7. Edit Text — `sed`

`sed` is a stream editor used to select, delete, replace and transform text.

## 7.1 Display Lines 10 Through 17

Command:

    sed -n '10,17p' file_name

Example:

    sed -n '10,17p' notes.txt

Explanation:

- `sed` → text-processing utility.
- `-n` → suppresses automatic printing.
- `'10,17p'` → prints lines 10 through 17.
- `p` → print the selected lines.
- `notes.txt` → input file.

## 7.2 Delete the First Four Lines

Command:

    sed -i '1,4d' file_name

Example:

    sed -i '1,4d' notes.txt

Explanation:

- `sed` → text editor for streams/files.
- `-i` → modifies the file in place.
- `'1,4d'` → selects lines 1 through 4 and deletes them.
- `d` → delete the selected line(s).
- `notes.txt` → file being modified.

**Warning:** This changes the original file. Keep a backup if the data matters.

## 7.3 Delete the Last Line

Command:

    sed -i '$d' file_name

Example:

    sed -i '$d' notes.txt

Explanation:

- `sed` → text-processing utility.
- `-i` → edits the file in place.
- `$` → represents the last line.
- `d` → deletes that line.
- `notes.txt` → input file.

## 7.4 Delete Only the Fifth Line

Command:

    sed -i '5d' file_name

Example:

    sed -i '5d' notes.txt

Explanation:

- `sed` → text editor.
- `-i` → modifies the original file.
- `5` → fifth line.
- `d` → delete.
- `notes.txt` → input file.

## 7.5 Replace One Word with Another

The original notes contain:

    sed -I 's/Old_Word_Name/New_Word_Name/g' file_name

The option is incorrectly written as uppercase `-I` for the intended in-place editing operation.

Correct command:

    sed -i 's/Old_Word_Name/New_Word_Name/g' file_name

Example:

    sed -i 's/Old/ New/g' notes.txt

This example would replace `Old` with ` New`, including the leading space in the replacement. Usually, you should avoid an unintended leading space.

A clearer example:

    sed -i 's/Old/New/g' notes.txt

Explanation:

- `sed` → processes text.
- `-i` → edits the file in place.
- `s` → substitute.
- `Old` → text to find.
- `New` → replacement text.
- `g` → replaces every matching occurrence on each line, rather than only the first.
- `notes.txt` → file being modified.

Important: This simple substitution is case-sensitive. It may also match `Old` inside a larger word. Back up important files before using in-place replacements.

---

# 8. Compress and Extract ZIP Files

ZIP is an archive format that supports compression. The `zip` and `unzip` utilities are commonly used to create and extract ZIP archives.

## 8.1 Install ZIP on Debian/Ubuntu

Command:

    sudo apt install zip unzip

Explanation:

- `sudo` → runs the command with elevated privileges, if authorised.
- `apt` → Debian/Ubuntu package-management command.
- `install` → installs packages.
- `zip` → utility for creating ZIP archives.
- `unzip` → utility for extracting ZIP archives.

The original notes contain:

    apt install zip -y

This can work when the user has sufficient privileges, but `sudo` is commonly required on a normal Ubuntu system. The `-y` option automatically answers yes to package-manager confirmation prompts.

Example:

    sudo apt install zip unzip -y

## 8.2 Add Files to a ZIP Archive

Command:

    zip New_Zip_file_Name.zip file1 file2

Example:

    zip backup.zip notes.txt report.txt

Explanation:

- `zip` → creates or updates a ZIP archive.
- `backup.zip` → archive filename.
- `notes.txt` and `report.txt` → files to include.

## 8.3 Extract a ZIP Archive

Command:

    unzip zip_file_name

Example:

    unzip backup.zip

Explanation:

- `unzip` → extracts files from a ZIP archive.
- `backup.zip` → archive to extract.

The files are normally extracted into the current directory, subject to archive paths and overwrite prompts.

## 8.4 Compress Files and Directories into a ZIP Archive

Command:

    zip -r New_Zip_file_Name.zip file_name dir_name

Example:

    zip -r backup.zip notes.txt documents/

Explanation:

- `zip` → creates a ZIP archive.
- `-r` → recursively includes directory contents.
- `backup.zip` → archive filename.
- `notes.txt` → file to include.
- `documents/` → directory to include recursively.

---

# 9. Tar and Gzip

The original notes say that tar and gzip produce a lower size than ZIP.

That is **not universally true**. Compression ratios depend on the data, compression algorithm and settings.

Important distinction:

- `tar` → packages files and directories into an archive. By itself, it does not compress data.
- `gzip` → compresses a file, commonly producing a `.gz` file.
- `.tar.gz` or `.tgz` → usually a tar archive compressed with gzip.
- `.zip` → an archive format that commonly compresses individual entries.

## 9.1 Create a Tar Archive

Original command:

    tar -cvf New_tar_filename file1 file2

Example:

    tar -cvf backup.tar notes.txt report.txt

Explanation:

- `tar` → archive utility.
- `-c` → create a new archive.
- `-v` → verbose; display processed filenames.
- `-f` → specify the archive filename.
- `backup.tar` → output archive.
- `notes.txt` and `report.txt` → files to include.

The command creates an uncompressed tar archive.

## 9.2 Check File Sizes

Original command:

    ll -lh

`ll` is commonly an alias for `ls -l`, but it is not guaranteed to exist on every Linux system.

Portable command:

    ls -lh

Explanation:

- `ls` → lists entries.
- `-l` → long format.
- `-h` → human-readable sizes.

## 9.3 Compress a Tar Archive with Gzip

Command:

    gzip Tar_file_name

Example:

    gzip backup.tar

Explanation:

- `gzip` → compresses a file.
- `backup.tar` → input file.

By default, this creates:

    backup.tar.gz

The original uncompressed file is normally removed after successful compression.

To retain the original file, use:

    gzip -k backup.tar

- `-k` → keeps the input file, where supported by the installed gzip implementation.

## 9.4 Check the Size After Compression

Command:

    ls -lh

Run it before and after compression to compare the file sizes.

Remember: compression does not guarantee a smaller result for every possible input.

## 9.5 Extract an Uncompressed Tar Archive

Command:

    tar -xvf backup.tar

Explanation:

- `tar` → archive utility.
- `-x` → extract files.
- `-v` → show processed filenames.
- `-f` → specify the archive filename.
- `backup.tar` → archive to extract.

## 9.6 Extract a Gzip-Compressed Tar Archive

If the archive is named:

    backup.tar.gz

Use:

    tar -xvzf backup.tar.gz

Explanation:

- `-x` → extract.
- `-v` → verbose output.
- `-z` → process gzip compression.
- `-f` → specify the archive file.
- `backup.tar.gz` → compressed tar archive.

The original notes say:

    tar -xvf Tar_file_name

That command is appropriate for a normal `.tar` archive, but for a `.tar.gz` archive, `tar -xvzf` is the clearer explicit form.

## 9.7 Archive Files and Directories with Tar

Command:

    tar -cvf New_tar_filename file_name dir_name

Example:

    tar -cvf project.tar notes.txt documents/

Explanation:

- `tar` → archive utility.
- `-c` → create archive.
- `-v` → verbose output.
- `-f` → set archive filename.
- `project.tar` → output archive.
- `notes.txt` → file to include.
- `documents/` → directory to include.

This creates an uncompressed archive. To create a gzip-compressed tar archive directly:

    tar -czvf project.tar.gz notes.txt documents/

Here, `-z` enables gzip compression.

---

# 10. User Management Commands

User-management commands create and modify Linux user accounts, passwords and groups.

Some commands require root privileges or `sudo`.


- `useradd username` : You can't set the password. (It won't create a directory in the home directory.)
- `adduser username` : You can set the password. (It will ask for more details.)

## 10.1 Create a User — `useradd`

Command:

    sudo useradd username

Example:

    sudo useradd teja

Explanation:

- `sudo` → requests elevated privileges.
- `useradd` → creates a Linux user account.
- `username` → the login name to create.

Important correction to the original notes:

- `useradd` does not always create a home directory by default.
- Behaviour depends on options and system configuration.
- It does not automatically mean the user has a usable password configured.

To explicitly create a home directory:

    sudo useradd -m teja

- `-m` → creates the user's home directory if required.

For example, the home directory may be:

    /home/teja

The exact path depends on the system configuration.

## 10.2 Create a User Interactively — `adduser`

Command:

    sudo adduser username

Example:

    sudo adduser teja

Explanation:

- `sudo` → requests elevated privileges.
- `adduser` → a user-friendly user-management command on systems that provide it, including common Debian/Ubuntu installations.
- `teja` → the new login name.

On typical Ubuntu installations, `adduser` prompts for a password and may ask for additional user information.

Important correction:

The original note says that you cannot set a password with `adduser`. That is not generally correct on Ubuntu/Debian: the usual interactive `adduser` workflow prompts for a password.

`useradd` and `adduser` are not identical across all Linux distributions.

## 10.3 Set or Change a User's Password — `passwd`

Command:

    sudo passwd user_name

Example:

    sudo passwd teja

Explanation:

- `sudo` → requests elevated privileges.
- `passwd` → changes a password.
- `teja` → the target user account.

You will be prompted to enter and confirm the password.

For changing your own password, a normal user can generally run:

    passwd

## 10.4 Check User ID and Group Membership — `id`

Command:

    id user_name

Example:

    id teja

Explanation:

- `id` → displays user and group identity information.
- `teja` → the user to inspect.

The output can include the user's UID, primary GID and supplementary groups.

## 10.5 Create a Group — `groupadd`

Command:

    sudo groupadd group_name

Example:

    sudo groupadd developers

Explanation:

- `sudo` → requests elevated privileges.
- `groupadd` → creates a group.
- `developers` → the group name.

## 10.6 Add a User to a Supplementary Group

Command:

    sudo usermod -aG group_name user_name

Example:

    sudo usermod -aG developers teja

Explanation:

- `sudo` → requests elevated privileges.
- `usermod` → modifies a user account.
- `-a` → append; adds to supplementary groups without removing existing supplementary memberships.
- `-G` → specifies supplementary groups.
- `developers` → group to add.
- `teja` → user being modified.

**Important:** When using `-G` to add supplementary groups, include `-a` unless you deliberately intend to replace the existing supplementary-group list.

The new group membership may not be reflected in an already-running login session. A new session may be required.

## 10.7 Change the Primary Group of a User

Command:

    sudo usermod -g group_name user_name

Example:

    sudo usermod -g developers teja

Explanation:

- `sudo` → requests elevated privileges.
- `usermod` → modifies a user.
- `-g` → sets the primary group.
- `developers` → new primary group.
- `teja` → user being modified.

This changes the primary group, not merely the list of supplementary groups.

---

# 11. Check Current User and Switch Users

## 11.1 Check the Current Username — `whoami`

Command:

    whoami

Explanation:

- `whoami` → displays the effective username of the current process.

Example output:

    teja

This means the current effective user is `teja`.

## 11.2 Create a User Named Teja

Original command:

    adduser Teja

Typical Ubuntu/Debian command with elevated privileges:

    sudo adduser teja

Explanation:

- `sudo` → requests elevated privileges.
- `adduser` → creates a user interactively on systems that provide this utility.
- `teja` → chosen login name.

Linux usernames are case-sensitive in many contexts. It is generally simpler to use lowercase usernames consistently.

## 11.3 Switch to Another User — `su`

Command:

    su user_name

Example:

    su teja

Explanation:

- `su` → switches to another user identity.
- `teja` → target user.

Depending on the invocation and system configuration, `su teja` may ask for the target user's password and may not start a full login environment.

To start a login shell for another user:

    su - teja

- `-` → requests a login-style environment.

## 11.4 Switch to a Root Login Shell — `sudo -i`

Command:

    sudo -i

Explanation:

- `sudo` → runs a command with elevated privileges when authorised.
- `-i` → starts a login shell for the target user, normally root when no other target is specified.

Use root privileges carefully. Commands run as root can modify or delete system files.

---

# 12. Change File Ownership — `chown`

`chown` means **change owner**.

It changes the owner and/or group associated with a file or directory.

## 12.1 Change the Owner of a File

Command:

    sudo chown user_name file_name

Example:

    sudo chown teja notes.txt

Explanation:

- `sudo` → requests elevated privileges.
- `chown` → changes ownership.
- `teja` → new owner.
- `notes.txt` → target file.

## 12.2 Change Only the Group Owner

Command:

    sudo chown :group_name file_name

Example:

    sudo chown :developers notes.txt

Explanation:

- `sudo` → requests elevated privileges.
- `chown` → changes ownership metadata.
- `:` → separates the owner and group fields; leaving the owner field empty means the owner is not being changed.
- `developers` → new group owner.
- `notes.txt` → target file.

## 12.3 Change Both User Owner and Group Owner

Command:

    sudo chown user_name:group_name file_name

Example:

    sudo chown teja:developers notes.txt

Explanation:

- `sudo` → requests elevated privileges.
- `chown` → changes ownership.
- `teja` → new user owner.
- `:` → separates owner from group.
- `developers` → new group owner.
- `notes.txt` → target file.

## 12.4 Change Ownership Recursively

The original notes contain:

    sudo chown -R group_name:user_name directory_name

The order is reversed for the intended user-and-group assignment.

Correct command:

    sudo chown -R user_name:group_name directory_name

Example:

    sudo chown -R teja:developers project/

Explanation:

- `sudo` → requests elevated privileges.
- `chown` → changes ownership.
- `-R` → recursive; applies the operation to the directory and its contents, including nested directories and files.
- `teja` → new owner.
- `:` → separates owner and group.
- `developers` → new group owner.
- `project/` → target directory.

**Warning:** Recursive ownership changes can affect many files. Verify the target directory before running the command.

---

# 13. File Permissions — `chmod`

`chmod` means **change mode**. It changes the permissions of files and directories.

## 13.1 Understand File-Type and Permission Symbols

The original notes list:

- `d` → directory.
- `-` → regular file.
- `r` → read permission.
- `w` → write permission.
- `x` → execute permission.
- `a` → all user classes in symbolic `chmod` expressions.

Important correction:

- `d` and `-` are file-type indicators shown by `ls -l`.
- They are not permission letters accepted as ordinary permission settings.
- `a` is used in symbolic permission expressions, such as `chmod a+r file.txt`.

## 13.2 Understand `ls -l` Permissions

Example:

    drwxr-xr-x

The characters are grouped as:

    d rwx r-x r-x
    |  |   |   |
    |  |   |   └── Others
    |  |   └────── Group
    |  └────────── Owner/User
    └───────────── File type

Explanation:

- `d` → directory.
- First `rwx` → owner's permissions.
- Second `r-x` → group's permissions.
- Third `r-x` → others' permissions.

For a regular file, the first character is usually `-`.

## 13.3 User, Group and Other

Permission classes:

- `u` → user/owner.
- `g` → group.
- `o` → others.
- `a` → all three classes: user, group and others.

Example:

    chmod g+w file_name

Explanation:

- `chmod` → changes permissions.
- `g` → group class.
- `+` → adds a permission.
- `w` → write permission.
- `file_name` → target file.

## 13.4 Check Permissions — `ls -l`

Command:

    ls -l

Explanation:

- `ls` → lists entries.
- `-l` → displays detailed information, including permissions.

Example:

    -rw-r--r-- 1 teja developers 100 Nov 4 08:00 notes.txt

The permission string `-rw-r--r--` means:

- `-` → regular file.
- `rw-` → owner can read and write.
- `r--` → group can read.
- `r--` → others can read.

## 13.5 Add Write Permission for the Group

Command:

    chmod g+w file_name

Example:

    chmod g+w notes.txt

Explanation:

- `chmod` → changes permissions.
- `g` → group.
- `+w` → adds write permission.
- `notes.txt` → target file.

## 13.6 Remove All Permissions from Others

Command:

    chmod o-rwx file_name

Example:

    chmod o-rwx notes.txt

Explanation:

- `o` → others.
- `-` → remove.
- `rwx` → read, write and execute permissions.

This removes all three of those permissions from others.

## 13.7 Remove Read and Write Permissions from the Owner

Command:

    chmod u-rw file_name

Example:

    chmod u-rw notes.txt

Explanation:

- `u` → owner.
- `-rw` → removes read and write permissions.
- `notes.txt` → target file.

This does not remove execute permission if it was already present.

## 13.8 Give All Permissions to Everyone

Command:

    chmod a+rwx file_name

Example:

    chmod a+rwx script.sh

Explanation:

- `a` → owner, group and others.
- `+rwx` → adds read, write and execute permissions.
- `script.sh` → target file.

**Security warning:** Giving everyone write and execute permissions can be dangerous. Do not use this command indiscriminately.

## 13.9 Remove Read Permission from Everyone

Command:

    chmod a-r file_name

Example:

    chmod a-r notes.txt

Explanation:

- `a` → all permission classes.
- `-r` → removes read permission.
- `notes.txt` → target file.

## 13.10 Add Read Permission to Everyone

Command:

    chmod a+r file_name

Example:

    chmod a+r notes.txt

Explanation:

- `a` → owner, group and others.
- `+r` → adds read permission.
- `notes.txt` → target file.

## 13.11 Remove Read and Write Permissions from Everyone

Command:

    chmod a-rw file_name

Example:

    chmod a-rw notes.txt

Explanation:

- `a` → all permission classes.
- `-rw` → removes read and write permissions.
- `notes.txt` → target file.

## 13.12 Remove Read and Write Permissions and Add Execute Permission

Command:

    chmod a-rw,a+x file_name

Example:

    chmod a-rw,a+x script.sh

Explanation:

- `chmod` → changes permissions.
- `a-rw` → removes read and write permissions from all classes.
- `,` → separates symbolic permission operations.
- `a+x` → adds execute permission for all classes.
- `script.sh` → target file.

The final result depends on the previous permissions, but read and write are removed and execute is added for all three classes.

---

# 14. Numeric Permissions — `chmod`

Linux numeric permission values are based on three bits:

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Add the values together for each permission class.

Examples:

- `r--` → 4.
- `-w-` → 2.
- `--x` → 1.
- `rw-` → 4 + 2 = 6.
- `r-x` → 4 + 1 = 5.
- `-wx` → 2 + 1 = 3.
- `rwx` → 4 + 2 + 1 = 7.
- `---` → 0.

## 14.1 Understand Three-Digit Numeric Permissions

A numeric mode normally has three digits:

    chmod XYZ file_name

- `X` → owner permissions.
- `Y` → group permissions.
- `Z` → others' permissions.

Each digit ranges from `0` to `7`.

## 14.2 Understand `--x -w- r-x = 125`

The original notes contain:

    --x -w- r-x = 125

This is correct.

Breakdown:

- Owner `--x` → execute only → `1`.
- Group `-w-` → write only → `2`.
- Others `r-x` → read + execute → `4 + 1 = 5`.

Therefore:

    --x -w- r-x = 125

## 14.3 Set Owner Read-Only Permissions — `chmod 400`

Command:

    chmod 400 file_name

Example:

    chmod 400 secret.txt

Explanation:

- `chmod` → changes permissions.
- `4` → owner has read permission.
- `0` → group has no permissions.
- `0` → others have no permissions.
- `secret.txt` → target file.

Final permissions:

    r-------- 

## 14.4 Give Others Execute Permission — `chmod 001`

Command:

    chmod 001 file_name

Example:

    chmod 001 script.sh

Explanation:

- First digit `0` → owner has no permissions.
- Second digit `0` → group has no permissions.
- Third digit `1` → others have execute permission.

This sets the complete mode; it does not merely add execute permission.

## 14.5 Give the Group Write Permission — `chmod 020`

Command:

    chmod 020 file_name

Example:

    chmod 020 notes.txt

Explanation:

- First digit `0` → owner has no permissions.
- Second digit `2` → group has write permission.
- Third digit `0` → others have no permissions.

## 14.6 Give the Owner Read and Write Permissions — `chmod 600`

Command:

    chmod 600 file_name

Example:

    chmod 600 secret.txt

Explanation:

- `6` → owner gets read + write (`4 + 2`).
- `0` → group gets no permissions.
- `0` → others get no permissions.

Final permissions:

    rw-------

## 14.7 Remove All Ordinary Permissions — `chmod 000`

Command:

    chmod 000 file_name

Example:

    chmod 000 notes.txt

Explanation:

- `0` → owner gets no read, write or execute permissions.
- `0` → group gets no permissions.
- `0` → others get no permissions.

This can prevent normal access to the file. The file owner or a privileged administrator can change its permissions again.

## 14.8 Give Everyone Read, Write and Execute Permissions — `chmod 777`

Command:

    chmod 777 file_name

Example:

    chmod 777 script.sh

Explanation:

- First `7` → owner gets `rwx`.
- Second `7` → group gets `rwx`.
- Third `7` → others get `rwx`.

**Security warning:** `777` gives every permission class full permissions. This is usually too permissive and should not be used as a routine fix for permission errors.

---

# 15. Storage Management

## 15.1 Check Filesystem Disk Space — `df -h`

Command:

    df -h

Explanation:

- `df` → reports filesystem disk-space usage.
- `-h` → displays human-readable sizes.

Example:

    df -h

Use this to inspect total, used and available space on mounted filesystems.

## 15.2 Check Directory Disk Usage — `du -h`

Command:

    du -h directory_name

Example:

    du -h documents/

Explanation:

- `du` → estimates disk usage.
- `-h` → human-readable units.
- `documents/` → directory to inspect.

This may display sizes for subdirectories as well.

To display a single total for a directory:

    du -sh documents/

Explanation:

- `-s` → summary; show the total rather than a detailed listing of every subdirectory.
- `-h` → human-readable sizes.
- `documents/` → directory to measure.

Important distinction:

- `df -h` → available/used space on filesystems.
- `du -sh directory/` → disk space attributed to a directory's contents.

---

# 16. Process Management

A process is a running instance of a program.

## 16.1 Display Running Processes — `top`

Command:

    top

Explanation:

- `top` → displays a continuously updating view of running processes and system resource usage.

It can show information such as:

- Process ID (PID).
- CPU usage.
- Memory usage.
- Process owner.
- Process state.

To exit `top`, press:

    q

## 16.2 Stop a Process — `kill`

The original notes contain:

    kill -i PID_Number

This is incorrect for the intended operation. `-i` is not the normal `kill` option for terminating a process.

Basic command:

    kill PID

Example:

    kill 1234

Explanation:

- `kill` → sends a signal to a process.
- `1234` → example process ID (PID).

By default, `kill PID` sends the `TERM` signal, requesting the process to terminate gracefully.

A clearer explicit command is:

    kill -TERM 1234

Explanation:

- `-TERM` → sends the termination signal.
- `1234` → process ID.

If a process does not respond to a normal termination request, a forceful signal may be used as a last resort:

    kill -KILL 1234

- `-KILL` → sends a signal that cannot be caught or ignored by the target process.

**Warning:** Verify the PID before sending a signal. Killing the wrong process can interrupt important work or system services.

---

# 17. Network Management

## 17.1 Test Connectivity — `ping`

Command:

    ping hostname

Example:

    ping example.com

Explanation:

- `ping` → sends ICMP echo requests to test whether a destination responds.
- `example.com` → hostname being tested.

You can also test a server's IP address:

    ping 192.0.2.10

Here, `192.0.2.10` is an example IP address reserved for documentation.

The original notes say that ping checks internet connectivity and connectivity between two servers. This is broadly useful, but the result must be interpreted carefully.

### What does 0% packet loss mean?

It means no packets were lost among the packets reported in that test.

It does **not** prove that the entire internet is working. For example:

- The destination may respond while a different website is unavailable.
- A firewall may block ICMP even when a service is working.
- DNS may fail even when direct IP connectivity works.
- A server may respond to ping while its web or application service is down.

Use ping as one diagnostic test, not as proof that everything is working.

## 17.2 Stop a Continuous Ping

On many Linux systems, `ping` continues sending requests until stopped.

Press:

    Ctrl + C

This interrupts the command and commonly displays a summary.

To send a limited number of requests:

    ping -c 4 example.com

Explanation:

- `ping` → tests destination responsiveness.
- `-c 4` → sends four echo requests.
- `example.com` → destination hostname.

## 17.3 Check the IP Address — `ifconfig`

Command:

    ifconfig

Explanation:

- `ifconfig` → a traditional utility for displaying/configuring network interfaces.
- It may not be installed by default on modern Linux distributions.

A common modern alternative is:

    ip addr

Explanation:

- `ip` → network configuration and inspection utility.
- `addr` → displays IP address information for network interfaces.

To show interface information in a concise format:

    ip -brief addr

Explanation:

- `-brief` → requests a concise output format.
- `addr` → displays interface address information.

Use these commands to inspect local network interface addresses. They do not, by themselves, prove that internet access is working.

---

# 18. Package Management Commands

The original notes list package management as one of the seven categories but do not provide detailed package-management commands beyond ZIP installation.

Package managers install, update and remove software.

On Debian/Ubuntu systems, a common command is:

    sudo apt update

Explanation:

- `sudo` → requests elevated privileges.
- `apt` → package manager.
- `update` → refreshes package-index information; it does not itself upgrade all installed packages.

To install a package:

    sudo apt install package_name

Example:

    sudo apt install tree

Explanation:

- `install` → installs the requested package.
- `tree` → example package name.

To remove a package:

    sudo apt remove package_name

Example:

    sudo apt remove tree

Explanation:

- `remove` → removes the package while generally leaving some configuration files behind.

Package names and package managers differ between Linux distributions. For example, Ubuntu commonly uses APT, while RHEL-family distributions commonly use DNF.

---

# 19. Complete Command Revision Table

| Task | Command | Purpose |
|---|---|---|
| Create a file | `touch file.txt` | Creates an empty file if absent |
| List entries | `ls` | Lists files and directories |
| Show hidden entries | `ls -a` | Includes hidden entries |
| Clear terminal | `clear` | Clears the visible screen |
| Create a directory | `mkdir dir1` | Creates a directory |
| Show current path | `pwd` | Prints working directory |
| Show directory tree | `tree .` | Displays hierarchy |
| Remove a file | `rm file.txt` | Removes a file |
| Remove a directory tree | `rm -r dir1` | Recursively removes a directory |
| Display file contents | `cat file.txt` | Prints file contents |
| Reverse line order | `tac file.txt` | Prints lines in reverse order |
| Copy a file | `cp a.txt b.txt` | Copies a file |
| Copy a directory | `cp -r dir1 dir2` | Recursively copies a directory |
| First 10 lines | `head file.txt` | Shows beginning of file |
| Last 10 lines | `tail file.txt` | Shows end of file |
| Search text | `grep "word" file.txt` | Prints matching lines |
| Ignore case | `grep -i "word" file.txt` | Searches without case sensitivity |
| Show line numbers | `grep -n "word" file.txt` | Prints matching line numbers |
| Select lines | `sed -n '2,5p' file.txt` | Prints lines 2–5 |
| Replace text in place | `sed -i 's/old/new/g' file.txt` | Replaces matching text |
| Create ZIP | `zip backup.zip file.txt` | Creates ZIP archive |
| Extract ZIP | `unzip backup.zip` | Extracts ZIP archive |
| Create tar | `tar -cvf backup.tar file.txt` | Creates uncompressed tar archive |
| Create gzip tar | `tar -czvf backup.tar.gz file.txt` | Creates gzip-compressed tar |
| Check disk space | `df -h` | Reports filesystem usage |
| Check directory usage | `du -sh dir1` | Reports directory total |
| View processes | `top` | Displays running processes |
| Request process termination | `kill 1234` | Sends default termination signal |
| Check user | `whoami` | Displays effective username |
| Inspect user ID | `id teja` | Displays UID/GID information |
| Create user | `sudo useradd -m teja` | Creates user and home directory |
| Change password | `sudo passwd teja` | Sets user's password |
| Create group | `sudo groupadd developers` | Creates a group |
| Add supplementary group | `sudo usermod -aG developers teja` | Adds user to group |
| Change ownership | `sudo chown teja:developers file.txt` | Changes owner and group |
| Check permissions | `ls -l` | Displays permission information |
| Change permissions | `chmod 640 file.txt` | Sets numeric permissions |
| Check network interface | `ip addr` | Displays interface addresses |
| Test connectivity | `ping -c 4 example.com` | Sends four ping requests |

---

# 20. Important Safety Corrections

1. `rm*` is not the intended command for deleting all matched files. `rm *` is the correct syntax, but it can delete many files.
2. `rm -rf *` is destructive. Verify the current directory and target contents before running it.
3. `rm -rf` without a target is incomplete.
4. `sed -I` should be `sed -i` for the intended in-place edit.
5. `grep` is the correct command, not `grey`.
6. `head -n file_name` is incomplete; specify the line count, such as `head -n 2 file_name`.
7. `kill -i PID_Number` is not the normal process-termination command. Use `kill PID` or `kill -TERM PID`.
8. `chown -R` uses the owner/group order `user:group`, not `group:user`.
9. `useradd` home-directory and password behaviour depends on options and system configuration.
10. On typical Ubuntu/Debian systems, `adduser` can prompt for a password interactively.
11. `ll` is often an alias, not a command guaranteed to exist. Use `ls -lh` for portability.
12. `tar -cvf` creates an archive but does not compress it. Use `tar -czvf` for gzip-compressed tar archives.
13. `chmod 000`, `chmod 400`, `chmod 600` and similar numeric modes set the complete permission mode; they do not merely add or remove one permission.
14. `ping` with 0% packet loss only describes the tested packets and destination. It does not prove that every internet service works.

---

# 21. Simple Memory Guide

Think of Linux as a computer managed through commands.

- **Files and directories:** `touch`, `ls`, `mkdir`, `rm`, `cp`
- **Read text:** `cat`, `tac`, `head`, `tail`
- **Search text:** `grep`
- **Edit text:** `vi`, `sed`
- **Archive and compress:** `zip`, `unzip`, `tar`, `gzip`
- **Manage users and groups:** `useradd`, `adduser`, `passwd`, `groupadd`, `usermod`, `id`
- **Change ownership:** `chown`
- **Change permissions:** `chmod`
- **Check storage:** `df`, `du`
- **Manage processes:** `top`, `kill`
- **Inspect networking:** `ping`, `ip`, `ifconfig`
- **Install software:** `apt`

The most important habit is to understand the command, its options and its target before executing it. This is especially important for destructive commands such as `rm -rf`, in-place edits such as `sed -i`, and recursive ownership or permission changes.

---

# 22. Technical References Cross-Checked

- GNU Coreutils manual — file operations, `ls`, `cp`, `rm`, `head`, `tail`, `df` and related utilities.
- GNU Grep manual — search patterns and options such as `-i`, `-n`, `-o` and `-v`.
- GNU Sed manual — line selection, substitution, deletion and in-place editing.
- Vim reference manual — Insert mode, Normal mode, line deletion, undo, line numbers and saving.
- Linux man-pages — `useradd`, `passwd`, `chmod`, `chown`, `kill` and other Linux commands.
- Debian/Ubuntu package-management documentation — APT installation and package operations.

These references were used to cross-check the commands and correct the technical errors noted above.
