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

cd |   |   | Change directory to your home
~ |  
- |   | Change directory to the previous path
. |   | Change directory to the current path   (DO NOTHING)
.. |   | Change directory to the parent path
{dir-name} |   | Change directory to this directory   name
{absolute--dir-   path} |   | Change directory to this directory   path
touch | {file-name} |   | Create new file
.{file-name} |   | Create new hidden file
"{file   name}" |   | Create new file with space
".{file   name}" |   | Create new hidden file with space
{dir-name/file-name} |   | Create new file in directory
{absolute--dir-   path/file-name} |   | Create new file in   aboslute directory path
mkdir | {dir-name} |   | Create new directory
.{dir-name} |   | Create new hidden directory
"{dir   name}" |   | Create new directory with space
".{dir   name}" |   | Create new hidden directory with space
{dir-name/dir-name} |   | Create new directory in directory
{absolute--dir-   path/dir-name} |   | Create new directory   in aboslute directory path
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



