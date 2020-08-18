### [Common commands used at the MS-DOS prompt (Windows) and their counterparts in Linux](http://archive.download.redhat.com/pub/redhat/linux/7.3/emea/doc/RH-DOCS/rhl-gsg-en-7.3/ch-doslinux.html#FTN.AEN7353)

Command's Purpose | MS-DOS | Linux | Basic Linux Example
:------------- | :-------------: | :-----: | :-------------
Copies files | copy | cp | cp thisfile.txt /home/thisdirectory
Moves files | move | mv | mv thisfile.txt /home/thisdirectory
Lists files | dir | ls | ls
Clears screen | cls | clear | clear
Closes prompt window | exit | exit | exit
Displays or sets date | date | date | date
Deletes files | del | rm | rm thisfile.txt
"Echoes" output on the screen | echo | echo | echo this message
Edits files with simple text editor | edit | pico [[1]](#notes) | pico thisfile.txt
Compares the contents of files | fc | diff | diff file1 file2
Finds a string of text in a file | find |  | grep | grep this word or phrase thisfile.txt
Formats a diskette | format a: (if diskette is in A:) | mke2fs or mformat [[2]](#notes) /sbin/mke2fs/dev/fd0 (/dev/fd0 is the Linux equivalent of A:)
Displays command help | command /? | man [[3]](#notes) | man command
Creates a directory | mkdir | mkdir | mkdir directory
View a file | more | less [[4]](#notes) | less thisfile.txt
Renames a file | ren | mv | mv thisfile.txt thatfile.txt [[5]](#notes)
Displays your location in the file system | chdir | pwd | pwd
Changes directories with a specified path (absolute path) | cd pathname | cd pathname | cd /directory/directory
Changes directories with a relative path | cd .. | cd .. | cd ..
Displays the time | time | date | date
Shows amount of RAM and use | mem | free | free


#### Notes:
1. `Pico` is a simple text editor; other editors you can use in place of `Pico` include `Emacs` and `vi`.
2. This formats a disk for the DOS filesystem.
3. You can also use `info` for some commands.
4. The `more pager` can also be used to page through a file a screen at a time.
5. The `mv` command can both move a file and, if you want to rename a file in the same directory, you "move" that file to the same directory with a new name, as in the given example.