## AWS 3-TIER INFRA

### Introduction:

The Three-Tier Architecture is a widely adopted design pattern used in modern application development. It separates the application into three logical and physical tiers: Proxy-server, Application and Database. This separation enhances scalability, maintainability, and security.

In this project, I have implemented a complete three-tier architecture on AWS using custom VPC, three subnets, and three EC2 instances, each representing a distinct layer of the system

This project simulates a real-world production-like environment and helps understand core AWS networking concepts like:

* Subnet design

* Security groups

* Route tables

* Internet gateways

* EC2 connectivity across layers

### Architecture:

![img](./img/3-tier-app.jpg)

VPC:
VPC (Virtual Private Cloud) is a service in Amazon Web Services (AWS) that lets you create your own isolated, private network inside the AWS cloud. It allows you to launch AWS resources (like EC2 instances, RDS databases, etc.) in a custom-defined network that you control.

 Prerequisites:

*  VPC

* Subnets

* EC2 Instances

* Security Groups

* Internet Gateway

* Route Tables

Application Stack:

| Layer              | Requirements                                |
| ------------------ | ------------------------------------------- |
| **Proxy Layer**      | Nginx / Apache installed                    |
| **App Layer**      | App runtime (e.g., Node.js, Python,Tomcat etc.)   |
| **Database Layer** | MySQL / PostgreSQL installed and configured |

### NOTE: In this project we will be deploying one regsitration form.

Step-1:

First finish with network-side configurations.Create a vpc named "3-Tier-Project"

![img](./img/create%20vpc.png)
IPv4 CIDR:10.0.0.0/16

Step-2:

After creating a secure private network create three subnets i.e one in public and other two in private.

![img](./img/subnets%20association.png)
IPv4 CIDR:10.0.0.0/20
          10.0.16.0/20
          10.0.32.0/20


Step-3:

Now after creating subnets create internet gateway for internet connection for our private network i.e vpc.

![img](./img/IGW.png)

In default route table we will have to make the IGW entry where CIDR will be from anywhere as incoming internet traffic can approach from anywhere over internet.

![img](./img/route%20table%20igw.png)

Step-4:

Next we will need internet access for servers in private subnets.For that we will have to create NAT Gateway.

NAT Gateway:

A NAT Gateway (Network Address Translation Gateway) is an AWS-managed network component that enables instances in a private subnet to access the internet (for updates, downloads, APIs), without allowing inbound access from the internet.

![img](./img/nat.png)

Again make an entry of NAT-Gateway in new route table i.e private-route table.For that first create new RT.

![img](./img/NAT%20Gateway.png)

Step-5:

Make private subnet association in private route table so that our jump-server can readout the database and application.

![img](./img/subnets%20association.png)

Step-6:

Our network side configurations are done and now we will have to create database using RDS Service in AWS.

RDS:

Amazon RDS (Relational Database Service) is a managed database service provided by AWS that makes it easy to set up, operate, and scale relational databases in the cloud.

With RDS, you don’t have to manage hardware, install database software, or handle backups and patching — AWS does all of that for you.

![img](./img/rds.png)

Step-7:

Now we will have to launch 3-instances i.e proxy-server in public subnet and other two in private subnet.

![img](./img/3%20servers.png)

Step-8:

Now in proxy-server we have to install nginx as a proxy webserver using following commands.

yum update

yum install nginx

systemctl status nginx

vim /etc/nginx/nginx.conf

server

location / {

proxy_pass http://Private-IP-of-ApplicationServer:8080/student/;
}

Step-9:

Now we need to install tomcat using same installation commands.

 sudo yum install java -y

 java --version

install tomcat 9

 curl -O <paste url link>

 tar -xvzf <download file name> -C /opt

 cd /opt

 ls

 cd <apache file name>

three tier application deployment 1

 cd bin

 ls

 ./catlina.sh start --> to start tomcat service

copy instance public ip and hit on brrowser hee we can access
your tomcat page

 public ip:8080

now store your java code(.jar) inside webapps folder

 curl -O https://s3-us-west-2.amazonaws.com/studentapicit/student.war

 ls --> here you can see your application

now go to browser and hit public ip:8080/student

Step-10:

Now we will need to create one db-instance for storing data which will be filled in registration form.
Use following commands.

sql -h endpoint -u username -p password

 create database studentapp;

 use studentapp;

create table by using below query

![img](./img/Screenshot%202025-07-04%20194845.png)

to connect java application with database we will required one
connector

 cd /opt/apache/lib

 ls

 curl -O https://s3-us-west-2.amazonaws.com/studentapicit/mysql-connector.jar

 ls --> here you can see your mysqlconnector.jar

now configure inside /opt/apache
 file name/conf/context.xml
 vim /opt/apache/conf/context.xml

write below content on 2nd last line

![img](./img/Screenshot%202025-07-04%20195154.png)

here configure your database name(studentapp),username,password,and endpoint

now stop tomcat and again start tomcat.

 cd /opt/apacheFileName/bin

 ./catlina.sh stop

 ./catlina.sh start

now your data will be stored inside database.

Step-11:

Finally enter the data in registration form and check whether it is stored in database or not.

![img](./img/output.png)

### Summary:

This project implements a Three-Tier Architecture on AWS using a custom VPC with three subnets.The setup follows best practices for network isolation, access control, and scalability—ideal for simulating a real-world, production-like environment.