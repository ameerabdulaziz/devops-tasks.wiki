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
- Copy file from source to destination
```
$ cp {source} {destination}
```
> - Copy directory from source to destination
> ```
> $ cp -r {source} {destination}
> ```
- Cut or rename files or directories from a source to a destination
```
$ mv {source} {destination}
```
- Delete file
```
$ rm {file-name}
```
> - Ignore nonexistent files and arguments, never prompt
> ```
> $ rm -f {file-name}/{dir-name}
> ```
> - Delete empty directory
> ```
> $ rm -d {dir-name}
> $ rmdir {dir-name}
> ```
> - Delete non-empty directory
> ```
> $ rm -r {dir-name}
> ```
- Create or edit files
```
$ vi {file-name}
$ vim {file-name}
$ nano {file-name}
```
- Show file content
```
$ cat {file-name}
```
- Show file content in reverse
```
$ tac {file-name}
```
- Show the first 10 lines of a file
```
$ head {file-name}
```
> - Show the first n lines of a file
> ```
> $ head -n {number} {file-name}
> ```
- Show the last 10 lines of a file
```
$ tail {file-name}
```
> - Show the last n lines of a file
> ```
> $ tail -n {number} {file-name}
> ```
- Show file content with more features [/ for search ….]
```
$ less {file-name}
```
- Show line, word, and byte counts for each file
```
$ wc {file-name}
```
- Show file type
```
$ file {file-name}
```
- Show disk usage of a file
```
$ du -sh {file-name}
```
- Archive source (directories and files) to tar file
```
$ tar -cvf {archived-file}.tar {source}
```
> - Compress source (directories and files) to compressed file using gzip compression
> ```
> $ tar -cvzf {compressed-file}.tar.gz {source}
> ```
> - Compress source (directories and files) to compressed file using bzip2 compression
> ```
> $ tar -cvjf {compressed-file}.tar.bz2 {source}
> ```
> - Compress source (directories and files) to compressed file using xz compression
> ```
> $ tar -cvJf {compressed-file}.tar.xz {source}
> ```
> - Extract a compressed file to a destination
> ```
> $ tar -xvzf {compressed-file}.tar.xz {destination}
> ```
***
***
# Users & Groups
- Check the logged-in user
```
$ whoami
```
- Get the logged-in user's details his user (id, name) his group (id, name) his groups (ids, names)
```
$ id
```
> - Get a user's details his user (id, name) his group (id, name) his groups (ids, names)
> ```
> $ id {user}
> ```
- Add new user
```
$ adduser {username}
```
> - Add a new user with a specific id
> ```
> $ adduser -uid {id} {username} 
> ```
> - Add a new user with a login shell
> ```
> $ adduser --shell {username} 
> ```
> - Add a user to a group
> ```
> $ adduser {user} {group}
> ```
> - Add a user to a `sudo` group (make him an administrator user)
> ```
> $ adduser {user} sudo
> ```
- Add an inactive user without a password and profile directroy in home
```
$ useradd {usrname}
```
- Set a password for a user
```
$ passwd {user}
```
- Add a new group
```
$ addgroup {group-name}
```
- Delete a user
```
$ userdel {user}
```
> - Delete a user and his directories
> ```
> $ userdel -r {user}
> ```
- Delete a group
```
$ groupdel {group} 
```
- Append a user to a group
```
$ usermod {user} -aG {group}
```
> - Modify user login shell
> ```
> $ usermod {user} -s {shell}
> ```
- Change the owner of a file or dir
```
$ chown {user} {dir-name/file-name}
```
- Change permissions of a file or dir
```
$ chmod 0-7 {dir-name/file-name}
```
***
***
# Processes
- Report a snapshot of the current processes
```
$ ps
```
> - To see every process on the system using BSD syntax
> ```
> $ ps -aux
> ```
> - To see every process on the system using BSD syntax and grep on users' processes
> ```
> $ ps -aux | grep user
> ```
> - To see every process on the system using standard syntax
> ```
> $ ps -ef
> ```
- Display a tree of processes
```
$ pstree
```
> - Show  PIDs
> ```
> $ pstree -p
> ```
> - Show specific PID
> ```
> $ pstree -p {PID}
> ```
- Find the process ID of a running program
```
$ pgrep {program}
```
- Find the process ID of a running program and its child processes
```
$ pidof {program}
```
- Display Linux processes
```
$ top
```
> - Monitor  only  processes  with  specified process IDs
> ```
> $ top -p {PID}
> ```
- signal - overview of signals
```
$ man 7 signal
```
- Kill any process by id (recommended)
```
$ sudo kill -{signal} {PID}
```
- Kill all apps including the entered pattern (not recommended)
```
$ sudo pkill -{signal} {pattern}
```
- Kill all app processes for all users using this app (not recommended)
```
$ sudo killall -{signal} {app-name}
```
***
***
# Services
- Control services by init service
```
$ sudo service {service} {action}
```
> - Start service on reboot by init service
> ```
> $ sudo chkconfig {service} on/off
> ```
- Control services by systemd service
```
$ sudo systemctl {action} {service}
```
> - List all depends on dependencies of a service
> ```
> $ sudo systemctl list-dependencies {serive}
> ```
> - Enable/Disable service to start on boot
> ```
> $ sudo systemctl enable/disable {service}
> ```
> - Mask(stop from starting again)/unmask services
> ```
> $ sudo systemctl mask/unmask {serive}
> ```
***
***
# Network
-
```
$ ifconfig
```
***
***
# Apps
***
***

# Text Processing
grep | {pattern} {destination} |   | Search for pattern in particular   destination
-- | -- | -- | --
-i | Search for pattern in particular destination with ignoring   casesenstive
-v | Search for pattern in particular destination and output   non-matching lines
-n | Search for pattern in particular destination and get line   number

***
***


```linux
sudo apt update
x = 'test'
print(x)
print('test')
```