# Basic
- Print the current working directory
```
$ pwd
``` 
- List all previous commands
```
$ history
```
- Show command description (args & options)
```
$ man
```
- Show machine info
```
$ hostnamctl
```
- Print date time now
```
$ date
``` 
- Run commands as admin
```
$ sudo {command}
```
***
***
# Files & Directories
- List all current directory   contents (directories & files)
```
$ ls
```
> - with hiden (files & direcories)
> ```
> $ ls -a
> ```
> - with index numbers of (files & directories)
> ```
> $ ls -i
> ``` 
> - with a long listing format of (files & directories)
> ```
> $ ls -l
> ```
> - show only directories info
> ```
> $ ls -d
> ```
- Change the current directory to the logged-in user home profile directory
```
$ cd 
$ ~
```
> - Change the current directory to the previous path
> ```
> $ cd -
> $ -
> ```
> - Change the current directory to the current directory (DO NOTHING)
> ```
> $ cd .
> ```
> - Change the current directory to the parent directory 
> ```
> $ cd ..
> ```
> - Change the current directory to the passing directory name
> ```
> $ cd {dir-name}
> ```
> - Change the current directory to this passing directory path
> ```
> $ cd {absolute--dir-path}
> ```
- Create a new file
```
$ touch {file-name}
```
> - Create a new hidden file
> ```
> $ touch .{file-name}
> ```
> - Create a new file with whitespaces
> ```
> $ touch "{file name}"
> ```
> - Create a new hidden file with whitespaces
> ```
> $ touch ".{file name}"
> ```
> - Create a new file in a directory
> ```
> $ touch {dir-name/file-name}
> ```
> - Create a new file in an absolute directory path
> ```
> $ touch {absolute-dir-path/file-name}
> ```
- Create a new directory
```
$ mkdir {dir-name}
```
> - Create a new hidden directory
> ```
> $ mkdir .{dir-name}
> ```
> - Create a new directory with whitespaces
> ```
> $ mkdir "{dir name}"
> ```
> - Create a new hidden directory with whitespaces
> ```
> $ mkdir ".{dir name}"
> ```
> - Create a new directory in another directory
> ```
> $ mkdir {dir-name/dir-name}
> ```
> - Create a new directory in another absolute directory path
> ```
> $ mkdir {absolute-dir-path/file-name}
> ```


cp | {source} {destination} |   | Copy file from source   to destination
-r | Copy directory from source to   destination
mv | {source}   {destination} |   | Cut or rename file or   directory from source to destination
rm | {file-name} |   | Delete file
-f | Don't prompt the user and to ignore   nonexistent files and arguments
{dir-name} | -d | Delete empty directory
-r | Delete non-empty directory
vi | {file-name} |   | Create or edit files
vim |  
nano |  
cat |   | Show file conent
tac |   | Show file conent in reverse
head |   | Show first 10 lines of file
-n {number} | Show first n lines of file
tail |   | Show last 10 lines of   file
-n {number} | Show last n lines of file
less |   | Show file conent with more features [/ for search ….]
wc |   | Show line, word, and byte counts for   each file
file | {file-name} |   | Show file type
du | {file-name} | -sh | Show disk usage of   files
tar | {archived-file}.tar {destination} | -cvf | Archive to file
{compressed-file}.tar.gz   {destination} | -cvzf | Compress to file using gzip   compresion
{compressed-file}.tar.bz2   {destination} | -cvjf | Compress to file using bzip2   compresion
{compressed-file}.tar.xz   {destination} | -cvJf | Compress to file using xz compresion
{compressed-file}.tar.gz   {destination} | -xvzf | Extract compressed file to destination


***
***
# Users & Groups

***
***
# Processes
- Report a snapshot of the current processes
```
$ ps
```
> - Report a snapshot of the current processes
> ```
> $ ps -aux | grep user
> ```

- Kill any process by id
```
$ sudo kill {signal} {PID}
```
***
***

# Services

***
***

# Network

***
***

# Apps
***
***

# Text Processing
***
***