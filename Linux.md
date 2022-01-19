
to login to server (using ssh protocol):  
ssh user-name@server-name  

sudo (super user and do) - to run command as super user  
su - switch user  

sudo vs su -> sudo allows you to run single command with root privileges and su allows you to switch to different user  

sudo su - (similar command: sudo -i) -> command to login as root user  
sudo su - svc-account-name -> command to login as service-account-name user  

The /etc/sudoers file defines who can perform what commands with sudo  
if a particular user needs to be given with permission to execute a command, entry should be made in /etc/sudoers  
login as root user  
visudo (to open sudoers file)  
add below line(service-account HOST_NAME= NOPASSWD: path_and_command)  
svc-fr ALL= NOPASSWD: /appl/azure-agent/svc.sh install, /appl/azure-agent/svc.sh start, /appl/azure-agent/svc.sh stop, /appl/azure-agent/svc.sh uninstall, /appl/azure-agent/svc.sh status  

Each user has his own directory in /home/user-name/  
if we create service-account, service-account will have his own directory in /home/service account/  

create service-account:  
useradd -M service-account-name  
chage -M 99999 service-account-name (to set non-expiring password)  
sudo chown -R service-account-name /appl/ (to give service-account ownership for folder /appl/)  


Application directory creation:  
login as root user, create folder in root i.e /appl and under it create application specific folder  
/ -> root folder  

to install java 11 and set java 11 as default java version instead of java 8  
yum install java-11-openjdk-devel  
alternatives --config java  
2  

to install github version 2: (default centos package manager usually doesn't have latest versions of S/W, in those cases, ius can be used - it's a good alternative to default yum package manager)  
yum install https://repo.ius.io/ius-release-el7.rpm https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm  
yum install git2u (if this command isn't working use below command)  
yum --enablerepo=ius-archive install git2u  
 
`wget https://github.com/git/git/archive/v2.1.2.tar.gz -O git.tar.gz` to download file from internet  
`tar -xzf kafka_2.13-2.8.0.tgz` to un archive tar file.  

to check if any website is working or not  
curl -Is localhost:8080 | head -n 1  
curl -Is http://server_name:8080 | head -n 1  

`cat filename` -> for reading file in read-only mode  
`vi filename` -> for editing the file  
&nbsp;`/text` -> for finding text  
&nbsp;`n` -> for finding next occurence  
&nbsp;`:q!` -> exit without saving  
&nbsp;`:wq!` -> exit with saving  
&nbsp;`Shift + g` -> to go the end  
&nbsp;`i` -> for insert  

copy folder from local machine to linux server:  
scp -r cicd/ user_name@server_name:/home/user_name/  

**ls -alrt (sorted by datetime)/ll command header info:**  
`[svc-fr@tpc003410 azure-agent]$ ls -alrt`  
`total 80`  
`-rwxrwxrwx  1 svc-fr svc-fr  2014 Aug  3 05:54 run.sh`  
`-rwxrwxrwx  1 svc-fr svc-fr   734 Aug  3 05:54 env.sh`  
`-rwxrwxrwx  1 svc-fr svc-fr  2863 Aug  3 05:54 config.sh`  
`drwxrwxrwx  6 svc-fr svc-fr    63 Aug  3 05:55 externals`  
1. indicates file type(d for DIR, - for Files, l for links) and access details for UGO (User Group Others aka file permission).  
2. Number of links , the number of names there are for the file. Generally an ordinary file will only have one link, but a directory will have more, because you can refer to it as dirname, dirname/, etc. 
3. File/directory owner  
4. File/directory group  
5. Size of the file and Dir  
6. Date of the file/DIR created  
7. File/Directory name  

**File permissions**  
File control mechanism - Classes and Permissions.  
Classes determines who can access the file - each 3 letters indicates owner, group and others permissions.  
Permissions determines the kind of action the user can do to the file - r/w/x indicates the permission for each type of user w.r.t numbers:  
0 – no permission  
1 – execute  
2 – write  
3 – write and execute  
4 – read  
5 – read and execute  
6 – read and write  
7 – read, write, and execute  

**Disk usage commands**  
`du -sk *` all directories size from current directory
`du -h` directory size  
`du  -sh` total size of a directory  
`du -h --max-depth=1 /var` disk usage of the first-level subdirectories  
`du -h /var/ | sort -rh | head -5` to print the 5 largest directories within the /var directory  
`df -h or df -h /appl/` is used to show the amount of free disk space available on Linux.  


Command to change file permission: **chmod 775 file-name**  
1st 7 indicates user has all the permission,  
2nd 7 indicates group has all the permission,  
3rd 5 indicates other has read and execute permission.  
it can also be executed like below:  
**chmod u+x file-name** -> execute permission to user  
chmod g+x file-name -> execute permission to group  
chmod o+x file-name -> execute permission to other  
chmod a+x or +x file-name -> execute permission for all user types  

to change ownership of the file/directory:  
**chown -R account-name-or-user-name file-or-directory**  

to change group ownership of the file/directory:  
**chgrp group-name file-or-directory**  

`last reboot` -> to know when server was rebooted/restarted last.  

**Writing Linux command output to a file**  
STDIN - 0  
STDOUT - 1  
STDERR - 2  
If we want to save command's output to a file,  
`1 > output.log` -> creates output.log file & writes output to it.  
`2 > error.log` -> write errors to error.log file.  
`1 >> output.log` -> if output.log already exits, output will be amended to output.log file.  
`linux_command 2 >> error.log 1 >> output.log` -> error will be amended to error.log file and output will be written to output.log  
`1 >> /dev/null` -> /dev/null means output will be ignored. /dev/null is called null device or also called as blackhole or bit-bucket, anything you write to it will be ignored and EOF will returned.  
`> /dev/null` -> STDOUT is default if nothing is given. here STDOUT is written to /dev/null.  
`&>/dev/null` -> STGDOUT & STDERR will be written to /dev/null.  
`linux_command &` -> if & is at the end, command will be executed in the background.  
`nohup linux_command` -> command will keep executing if user is logged out as well.  


### Debug tools
`jstack -l <pid> > jstack.out` To Take A Thread Dump When You Suspect Deadlocks Or When Server Is Stuck.  
`jmap -dump:live,format=b,file=/tmp/heapdump.hprof <pid>` To Take A Heap Dump For Analysis When Memory Utilisation Is Very High.  
`jhat -J-Xmx2g -port 7001 /tmp/heapdump.hprof` To Analyse Heap Dump Run JHAT server on port 7001  
`http://server_name:7001` -> To Access JHAT Server  

`ps -ef | grep java` to list all process with details.  
`UID, PID, PPID, Processor utilization information in %, start time of the process, terminal from which the process was started, Total time for which the process has utilized CPU, The command and arguments executed.` ps -ef output headers.  
`ls -ld /proc/pid` to check from how long process is running  
`lsof -i -P -n | grep LISTEN` to see all open/active ports  
`lsof -i:8082` to see process and if it's active and listening  


### systemd & systemctl
The fundamental purpose of an **init system** is to initialize the components that must be started after the Linux kernel is booted (traditionally known as “userland” components). The init system is also used to manage services and daemons for the server at any point while the system is running.  

**systemd is an init system and system manager** in many Linux distro.  
**systemctl** command - is the central management tool for controlling the init systems.
ex:
`sudo systemctl enable docker`  
`sudo systemctl start docker`  
`sudo systemctl stop docker`  
`sudo systemctl status docker`  

systemctl operates mainly with the core systemd process, but there are other components as well like log management (`journald/journalctl`) and user sessions (`logind/loginctl`) are handled by separate daemons and management utilities.


**To create alias in Mac zshell**<br>
`vi ~/.zshrc`<br>
`alias gs='git status'`<br>
`alias gf='git fetch'`<br>
`alias gp='git pull'`<br>
`alias gca='git commit -a -m'`<br>
`alias gpo='git push origin'`<br>
`source ~/.zshrc`<br>

# Command line shortcuts
`Option + click` to place cursor where ever you want in command line <br>
`Control + a & e` to move the cursor to the beginning or to the end <br>
`Control + U` to clear text in command line <br>

