# Wordpress Deployment using Two-tier Architecture
In this project we describe how to deploy a ***Wordpress website*** using **two-tier architecture** on Amazon EC2. This website is dynamic website, which we can use database. In two-tier architecture we create ***web-tier*** as _app-server_ and  ***database tier*** as _database-server_. 
- **App server:** EC2 instance running Apache, PHP, and WordPress files.
- **Database server:** Amazon RDS running a managed MySQL database.

This setup separates the App server and database server, ensuring better **security**, **scalability**, and **management**.
##  AWS Services Used

- **EC2** – Virtual server for hosting the WordPress web server.
- **RDS** – Managed MySQL database for storing WordPress data.
- **VPC** – Virtual Private Cloud for network isolation.
- **Security Groups** – To control inbound/outbound traffic.
- **Key Pair (.pem)** – For SSH access.

## Step to Deploy Wordpress
### Step.1 : Create a VPC network ( Virtual Private cloud )
- Go to _AWS_ console and in _search bar_ , Search ***VPC*** and click on that VPC
- After going into VPC ,Click on `Your VPCs` in the left side panel, to create VPC
- In ` Your VPCs ` , click on ` Create VPC  `
- In create VPC ,VPC settings make some configuration
```
# VPC Settings

--> Resources to create : VPC only
--> Name tag : wordpress-vpc    # give name to VPC
--> IPv4 CIDR block : IPv4 CIDR manual input    # kept as it is no change
--> IPv4 CIDR : 10.0.0.0/16       # Give a CIDR range to VPC
--> And OTHER configuration kept as it is NO CHANGE
--> and Click on ( Create VPC )
```
- In left panel `VPC DASHBOARD` ,click on ***Filter by VPC*** and select our Cretaed VPC
![alt text](<image/Screenshot 2025-07-17 221911.png>)
### Step.2 : Create Subnets, Public and Private
- Below the _Your VPCs_ their is ` Subnets `, click on that to create subnets,
- In Create VPC ,
```
# VPC

--> In VPC ID : mention our ( wordpress-vpc ) which we created

# Subnet Settings, 
# In subnet settings we have to create three subnets

# for public subnet

--> subnet name : Public-subnet
--> Availability zone : select one AZ
--> IPv4 VPC CIDR  block : default it come from VPC ( 10.0.0.0/16 )
--> IPv4 subnet CIDR block : 10.0.0.0/20   # we have calculate the CIDR range of subnet
--> click on add new 

# for Private subnet

--> subnet name : Private-subnet 
--> Availability zone : select one AZ
--> IPv4 VPC CIDR  block : default it come from VPC ( 10.0.0.0/16 )
--> IPv4 subnet CIDR block : 10.0.16.0/20   # we have calculate the CIDR range of subnet
--> click on , create subnet
```
![alt text](<image/Screenshot 2025-07-17 222023.png>)
- After creating subnets ***select the Public Subnet and click on Actions***,and ***select Edit subnet settings*** and In ***Auto-assign IP settings***, just click on ***Enable auto-assign public IPv4 address*** and click on save settings
- This auto-assigning settings for only Public Subnet to making it Public to accept the requests.
![alt text](<image/Screenshot 2025-07-17 222036.png>)
### Step.3 : Create Internet Gateways( IGW )
- In Left panel under Routes tables, click on `Internet Gateways `, After clicking on that click on `create Internet Gateways`
- Inside create internet gateways 
```
# Internet Gateways settings 
--> Name tag : Wp-IGW

# Tags-optional
--> click on , Cretae internet gateways
```
![alt text](<image/Screenshot 2025-07-17 222140.png>)
- After creating IGW it is in Detached State now attach to VPC, _attach to VPC_
- In right side of IGW console ,click on `Actions` and then click on `Attach to VPC`
- Inside the Attach to VPC ,
```
# Attach to VPC

--> VPC : select the VPC which we created( wordpress-vpc )
--> click on , Attach internet Gateway
```
### Step.4 : Create NAT Gateway
- In left panel vpc, click on `NAT Gateways`
- In NAT gateway, click on `Create NAT gateway`
- Inside create NAT gateway,
```
# NAT gateway settings

--> Name : Wp-NAT
--> Subnet : SELECT public-subnet
--> Connectivity type : public
--> Elastic IP allocation ID : CLICK ON ( Allocate Elastic IP )
--> click on ( Create NAT gateway )
```
- After creating NAT gateway Add  it into Private Route table 
![alt text](<image/Screenshot 2025-07-17 224731.png>)
### Step.5 : Edit Routes and Create One Private Route Table
- In left panel click on `Routes Tables`
- inside Route Table , One defult Public route table are Created with our VPC 
- click on _Route table ID_of that Public-RT and below it select `Routes` , in that Routes click on ` Edit Routes` 
- Inside Edit routes
```
# Edit Routes

--> Click on , Add route 
--> Destination : 0.0.0.0/0 
--> Target : Internet Gateway and select the IGW created
--> click on save changes
```
![alt text](<image/Screenshot 2025-07-17 222201.png>)
#### Create Private Route Table 
- Go to Route tables and click on `Create route table`
- Inside create route tables
```
# Route table settings

--> Name : private-Rt
--> VPC : SELECT CRAETED VPC ( wordpress-vpc )
--> Click on Create Route Table
```
- Then click on _Route table ID_ of private-Rt route table and
- below it select `Routes` , in that Routes click on ` Edit Routes` 
- Inside Edit routes
```
# Edit Routes

--> Click on , Add route 
--> Destination : 0.0.0.0/0 
--> Target : NAT Gateway and select the NAT gateway which we created
--> click on save changes
```
- after that we have to associate private subnet,
- for that click on `Subnet Associations` right side of Routes, click on them
- In Explicit subnet association click on `Edit subnet associations`, 
- Inside the Edit subnet assoctions, in `Available  subnets` SELECT  private-subnet 
- then click on `Save association`
![alt text](<image/Screenshot 2025-07-17 224809.png>)
### Step.6 : Create security Group
- In search bar search _EC2_
- In EC2 console, in left panel in `Network & Security` click on `Security group`
- In security group click on `Create security group`
- Inside create security group,
```
# Basic details

--> Security group name : wp-SG
--> Description : allow https http ssh mysql
--> VPC : wordpress-vpc

# Inbound rules

click on Add rule

--> Type :HTTPS         Port range :443    Source :Anywhere-IPv4
--> Type :HTTP          Port range :80     Source :Anywhere-IPv4
--> Type :SSH           Port range :22     Source :Anywhere-IPv4
--> Type :MYSQL/Aurora  Port range :3306   Source :Anywhere-IPv4

# clcik on create security group
```
![alt text](<image/Screenshot 2025-07-17 222524.png>)
### Step.7 : Create RDS 
- In search bar , search **RDS** and and click on Aurora and RDS
- In left side of RDS console, click on `Databases`
- Click on ` create Database`
- Inside create database
```
# Create Database
--> choose a database creation method : standard create

# Engine options
--> Engine type : SELECT MariaDB
-->other kept default

# Templates
--> Templates : Dev/Test - for free tier

# settings
--> DB cluster identifier : wordpress-rds

# credentials settings

--> Master username : NO CHANGE 
--> Credentials management : SELECT Self managed
--> click on Auto generate password  

# Cluster storage configuration 
--> configuration options : NO CHANGE

# Instance configuration
--> DB-class :All configuration kept as it is 

# Availability $ Durability
--> multi-AZ deployment : SELECT Dont create an Aurora Replica 

# Connectivity

--> compute resource :Dont connect to an Ec2 compute resource
--> Network type : IPv4
--> In VPC : SELECT CREATED VPC( wordpress-vpc )
--> DB subnet group  : select created subnets
--> Public access : NO
--> VPC security group : choose existing
--> Existing VPC security group : wp-SG
--> AZ : select AZ
--> other no change kept as it is

--> Click on  create Database
```
- after DB created copy the password which come in the notification of RDS console , Open it and copy the password paste in your notepad ***It only reflect one Time*** 
- RDS take 5-10 min to come in _AVAILABLE_ state

![alt text](<image/Screenshot 2025-07-17 225131.png>)
### Step.8 : Create Instance or (server) 
- Search for ***EC2*** in search bar 
- we have to created three server in EC2 
- inside EC2 , click on `Instance` and click on `Launch instances` 
- Inside Launch instance, 
#### Create ***app-server***
```
# Launch an instance

--> Name : app-server
--> AMI & OS : Amazon Linux 2 ( free-tier )
--> Instance type : t2.micro ( free-tier )
--> key pair : SELECT EXISTING KEY ( key.pem )

# Network settings

click on EDIT
--> VPC : wordpress-vpc
--> Subnet : public-subnet
--> AZ : select one AZ
--> auto-assign public IP : Enable
--> fierwall : select existing security group
--> Security group name : wp-SG    # created SG
--> other kept as it is NO CHNAGE

```
- click on `Launch instance`
####  Create ***database-server***
```
# Launch an instance

--> Name : database-server
--> AMI & OS : Amazon Linux 2 ( free-tier )
--> Instance type : t2.micro ( free-tier )
--> key pair : SELECT EXISTING KEY ( key.pem )

# Network settings
click on EDIT

--> VPC : wordpress-vpc
--> Subnet : private-subnet
--> AZ : select one AZ
--> auto-assign public IP : Disable
--> fierwall : select existing security group
--> Security group name : wp-SG    # created SG
--> other kept as it is NO CHNAGE

```
- click on `Launch instance`
![alt text](<image/Screenshot 2025-07-17 222835.png>)
### Step.9 : Set up app server
- Connect the app-Server 
- Copy the command line from `SSH client`
- Paste on Git bash and enter
![alt text](<image/Screenshot 2025-07-17 224613.png>)
#### Install Apache , PHP , php-mysqlnd
- `Apache` nothing but package `httpd`, the web server software that serves your WordPress site.
- `php` for database configuration, the scripting language WordPress is built with.
- `php-msqlnd` is a connector to communicate MySQL database
- update and install :
```bash
# install httpd, php, php-mysqlnd

sudo -i                                    # switch to root user
yum update                                 # update the system
yum install httpd php php-mysqlnd -y       # to install all this

```
- start apache :
```bash
# start and enable the server

systemctl start httpd
systemctl enable httpd

```
#### Download Wordpress :
```bash

wget https://wordpress.org/latest.tar.gz     # to download the wordpress

tar -xzf latest.tar.gz                  # to extract the tar file

sudo cp -r wordpress/* /var/www/html/     # to copy the wordpress to the /html/ dir.

cd /var/www/html/                    # to change dir. to /html/ dir.

```
- Now hit the public ip to browser to check whether it is running or not
- result, its not running because it does not have permissions
- set the permissions
#### Set permissions :
```bash

sudo chown -R apache:apache /var/www/html/         # Change ownership , give ownership to (user:group)(apache:apache) inside to html directory 
sudo chmod -R 755 /var/www/html/      # Give permissions read write execute to owner and read execute to group and user

```
### Step.10 : Set up Database server
- for that we have to get connect database server through __app-server__
- for that __copy__ the __.pem key__ to _app-server_
- go to git bash
```bash
exit     # to go to git bash
```
- To copy Key 
```bash
scp -i <key> <key> ec2-user@<app-server public IP>:/home/ec2-user/
```
- Now connect to _app-server_
```bash
ssh -i <key> ec2-user@<public IP of app-server>
```
- Now get connect to _database-server_
```bash
sudo ssh -i <key> ec2-user@< Private Ip Of database-server >
```
- Now you get connected with database server
#### Install MySQL
```bash
sudo -i 
yum update
yum install mariadb105-server -y  # package name of mysql server
systemctl start mariadb
systemctl enable mariadb
```
#### Now connect to RDS
```bash
mysql -h < endpoint of RDS > -u admin -p
password :         # In password paste the copied password from RDS and click enter
```
- Create database _wordpressdb_
```bash
show databases;
create database wordpressdb;
use wordpressdb;

exit;
```
![alt text](<image/Screenshot 2025-07-17 225308.png>)
### Step.11 : Configure WordPress
- Go back to ___app-server___
- hit command `exit` 
- Now you on _app-server_
- Now configure file `wp-config-sample.php`
```bash
cd /var/www/html/        #go to the directory where file is
```
![alt text](<image/Screenshot 2025-07-17 230746.png>)
- Edit the file
```bash
sudo vim wp-config-sample.php
```
- Inside the `wp-config-sample.php` file make some changes
```bash
# press ( i ) to edit or insert

define('DB_NAME', 'yourdbname');
define('DB_USER', 'username');
define('DB_PASSWORD', 'password');
define('DB_HOST', 'your-rds-endpoint.amazonaws.com');

# after certain changes press ( 'esc' key) & then press ( :wq ) to save & exit
```
![alt text](<image/Screenshot 2025-07-17 230055.png>)
### Step.12 : Final Setup
- Restart the apache 
```bash
sudo systemctl restart httpd
```
#### Now open EC2, copy public IP and Hit on Browser

<video controls src="image/wordpress-project.mp4" title="Title"></video>

- and also check the database, that create table.
## Summary
In this project, I deployed a fully functional WordPress website using a two-tier architecture on AWS. The setup consists of an Amazon EC2 instance that serves as the web server, running Apache and PHP to host the WordPress application, and an Amazon RDS MySQL database that securely stores all website data. I configured the EC2 instance with the necessary software packages, set up secure SSH access using a key pair, and ensured the web server could communicate with the RDS database by defining proper Security Groups and network settings. By separating the web and database tiers, this deployment follows best practices for scalability, maintainability, and security. This hands-on project demonstrates my ability to provision and manage cloud resources, configure network rules, install and configure open-source software, and deploy publicly over the internet.