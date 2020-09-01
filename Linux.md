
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

wget command: (to download file from internet)  
wget https://github.com/git/git/archive/v2.1.2.tar.gz -O git.tar.gz  

to check if any website is working or not  
curl -Is localhost:8080 | head -n 1  
curl -Is http://server_name:8080 | head -n 1  

vi filename -> for editing the file  
cat filename -> for reading file in read-only mode  

copy folder from local machine to linux server:  
scp -r cicd/ user_name@server_name:/home/user_name/  

**ls -alrt/ll command header info:**  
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


