EXP 6

1: Update System and Install Java

sudo apt update
sudo apt install openjdk-21-jdk -y

java -version

2. maven installation

wget https://archive.apache.org/dist/maven/maven-3/3.9.6/binaries/apache-maven-3.9.6-bin.tar.gz
sudo tar -xzf apache-maven-3.9.6-bin.tar.gz -C /opt/
echo 'export PATH=/opt/apache-maven-3.9.6/bin:$PATH' | sudo tee /etc/profile.d/maven.sh
source /etc/profile.d/maven.sh
mvn -version

3.Jenkins Installation on Ubuntu (Latest Method)

https://pkg.jenkins.io/

4: Start and Enable Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins  # Check if Jenkins is running

5: Get Jenkins Admin Password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

6: Access Jenkins Web Interface

first allow custom tcp port 8080 by selecting anywhere with ipv4 with all zeros in security grops of that instance 
http://your-server-ip(public-ip):8080

0d740e938eef4641b36cd509577aabfe

7.next go to jenkins ui there under manage plugins , install maven integartion plugin,next go to tools 
there add maven like give name as maven 3.9.6, uncheck install automatically there u type /opt/apache-maven-3.9.6
click save

8.next create a freestyle job under this give git repo(https://github.com/mvsanthi123/) and underbuild steps
select Invoke top-level Maven targets next type maven version as Maven 3.9.6 and goals as clean install and save

9.next run the build, there it will show you the jar file creation

10. to check our jar file
sudo su - jenkins
cd /var/lib/jenkins/.m2/repository/com/mycompany/app/my-app/1.0-SNAPSHOT/

11.to see the outcome of jar file
java -jar my-app-1.0-SNAPSHOT.jar
o/p: Hello world








EXP 7

﻿ansible installation

sudo apt update
sudo apt install -y ansible
ansible --version

ansible localhost -m ping

master to node package installation
====================================

Configure SSH Access to Node Machine
*********************
On the master machine, run:
ssh-keygen // ssh-keygen, copy the public key with that key preapare the follwing line
and run that line in node machine

echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINe5kpziiy0nsgpa0RcY26KmIYYEL/1ehNSbmb1t+tSZ ubuntu@ip-172-31-22-41" >> ~/.ssh/authorized_keys

following things do it on master machine
=================
Create an Ansible Inventory File
*****************
1.nano ~/inventory.ini

now here add the public ip of node machine and save it like cntrl-o+enter+cntrl-x
[node_machines]
3.89.225.137 ansible_ssh_user=ubuntu

to save give cntrl-o+enter+cntrl-x

2.nano ~/install_package.yml

---
- name: Install a package on the node machine
  hosts: node_machines
  become: yes


  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes


    - name: Install Nginx
      apt:
        name: nginx
        state: present


to save give cntrl-o+enter+cntrl-x

3.ansible-playbook -i ~/inventory.ini ~/install_package.yml

4.ssh ubuntu@node-ip

5. systemctl status nginx

6.in aws go to node machine there in security groups allow http 80 port from anywhere ipv4 , after that in broswer page type http://node-ip, it will display nginx welcome page








EXP8

Master Node
1. Install on both master and node

sudo apt update
sudo apt install openjdk-21-jdk -y


2. maven installation

wget https://archive.apache.org/dist/maven/maven-3/3.9.6/binaries/apache-maven-3.9.6-bin.tar.gz

sudo tar -xzf apache-maven-3.9.6-bin.tar.gz -C /opt/

echo 'export PATH=/opt/apache-maven-3.9.6/bin:$PATH' | sudo tee /etc/profile.d/maven.sh

source /etc/profile.d/maven.sh

mvn -version


3.ansible installation

sudo apt install -y ansible
ansible --version


4.jenkins installation

https://pkg.jenkins.io/debian-stable/
===========================


sudo cat /var/lib/jenkins/secrets/initialAdminPassword

first allow custom tcp port 8080 by selecting anywhere with ipv4 with all zeros in security grops of that instance 

http://your-server-ip(public-ip):8080

b91d832b311d4f538e775a07765e29c5


5. now create steps to connect from master to node
sudo systemctl start jenkins
sudo systemctl status jenkins

in master run-
ssh-keygen, from here copy the public key to node machine like

it will be under cd .ssh
ls
 or 
ssh-keygen
cd ~/.ssh
ls
public and private key 
public key with .pub

Run the command
cat id_publickey.pub view the key


echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPIQJSHs1gROFtO1voZ9RrhWNxr4rQxy1idP1L7vnAjO ubuntu@ip-172-31-17-150" 
>> ~/.ssh/authorized_keys  node machine

on master machine run the following commands
===========================================
sudo mkdir -p /var/lib/jenkins/.ssh
sudo cp /home/ubuntu/.ssh/id_ed25519 /var/lib/jenkins/.ssh/
sudo cp /home/ubuntu/.ssh/id_ed25519.pub /var/lib/jenkins/.ssh/
sudo chown -R jenkins:jenkins /var/lib/jenkins/.ssh
sudo chmod 700 /var/lib/jenkins/.ssh


6. now under master machine 

here create inventory and deploy files

inventory file-
nano ~/inventory.ini
or 
inventory.ini-nano ~/inventory.ini this command will be executed


==========
[webserver]
100.52.246.148 ansible_user=ubuntu ansible_ssh_private_key_file=/var/lib/jenkins/.ssh/id_ed25519 ansible_ssh_common_args='-o StrictHostKeyChecking=no'

Or 
[webserver]
98.80.146.231 ansible_user=ubuntu ansible_ssh_private_key_file=/var/lib/jenkins/.ssh/id_ed25519 ansible_ssh_common_args='-o StrictHostKeyChecking=no'


deploy file-
deploy.yml-
nano ~/deploy.yml
============
- name: Deploy Maven JAR to Target Server
  hosts: webserver
  tasks:
    - name: Copy JAR file to Remote Server
      copy:
        src: /var/lib/jenkins/.m2/repository/com/mycompany/app/my-app/1.0-SNAPSHOT/my-app-1.0-SNAPSHOT.jar
        dest: /home/ubuntu/app.jar
        mode: '0755'

    - name: Run Java Application
      shell: nohup java -jar /home/ubuntu/app.jar > app.log 2>&1 &

ls command

after creating these files in ubuntu user move to jenkins user
sudo mv ~/deploy.yml ~/inventory.ini /var/lib/jenkins/
sudo chown jenkins:jenkins /var/lib/jenkins/deploy.yml /var/lib/jenkins/inventory.ini


run ls command also

7.jenkins configure-mavenansiblejenkins
===============
(i)under manage jenkins
=======
install maven, ansible plugins under plugins. 

tools
===========
Ansible, /usr/bin/

maven 3.9.6,   /opt/apache-maven-3.9.6


(ii)under pipeline configure at last write 
======================================
give git hub url: https://github.com/mvsanthi123/simple-java-maven-app.git

bildsteps-- pls select  invoketoplevel maven target-give name as maven and goal as clean install package


execute shell: ansible-playbook -i ~/inventory.ini ~/deploy.yml

8.click on build now, now it will create a jar file from artifact and deploy to node machine

Node machine :- once its build sucessfully

java -jar app.jar








EXP10

Search azure devops organization

Click on view my organization

create new organization

Go to new project+ enter project name and make sure visibility
private.---&gt; click on create

go to “pipeline “ in the left —&gt;create pipeline

click on GitHub

click on “maventestazure “ →

trigger:
  branches:
    include:
    - main
stages:
- stage: __default
  jobs:
  - job: Job
    pool:
      vmImage: ubuntu-latest
    steps:
    - task: Maven@3
      inputs:
        mavenPomFile: 'artifact1/pom.xml'
        mavenOptions: '-Xmx3072m'
        javaHomeOption: 'JDKVersion'
        jdkVersionOption: '17'
        jdkArchitectureOption: 'x64'
        publishJUnitResults: true
        testResultsFiles: '**/surefire-reports/TEST-*.xml'
        goals: 'clean package'
    - task: PublishBuildArtifacts@1
      inputs:
        PathtoPublish: 'artifact1/target'
        ArtifactName: 'drop'
        publishLocation: 'Container'


Press run


