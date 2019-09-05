## Creating the server and storage volumes on AWS

This tutorial covers how to set up the cloud server environment for your wireless sensor network. We use Amazon Web Services (AWS) to host a time-series database (Influxdb) that receives and stores data transmitted from our nodes in the field. At the end of this tutorial, we will have set up a server environment capable of facilitating two-way communication between our nodes and a database.

### 1. Creating the server instance

The first step in setting up the server environment is to create an Amazon Elastic Compute Cloud (EC2) instance. An instance is a virtual computing environment that allows you to, among other things, host a web-accessible database. More about what EC2 is can be found [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), in Amazon's documentation. 

Launching an EC2 instance requires that you first set up an AWS account, which can be done [here](https://portal.aws.amazon.com/billing/signup#/start). Running an EC2 instance costs money, and as part of the sign up process, you will have to enter credit card information. At the time of writing, AWS offers one year of access to free-tier services for new accounts, so you have some time to experiment and orient yourself with the technology before you start racking up charges. 

AWS offers step-by-step instructions on how to set up an EC2 instance [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html). Make sure that you complete the prerequisite steps covered in [Setting Up with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) as well.

Notes: 
* Creating your AWS account: If there is any trouble verifying your card details (e.g. you are travelling and your bank locks down you card), your account will not activate.
* IAM Users: If you are a lab group, you will want to pay attention to how IAM users and permissions work. It is standard practice to create one AWS account for a lab and add a new user for each lab member who uses AWS. Good security practices dictate that admin permission should only be given to those users who really need it while giving other users more limited access. 
* AMI Choice: To run Influxdb, you will need to choose a Linux-based Amazon Machine Image (AMI) when launching your template. Depending on which AMI you choose, your Influxdb installation experience will be slightly different. Amazon Linux will work with the RedHat & Centos download instructions, while the Ubuntu Linux AMI will work with the Ubuntu & Debian download instructions. Aside from small differences like these, it doesn't really matter which AMI you choose. 
* Instance Type: Our up-and-running sensor network runs on a t2.small instance, but we recommend sticking to the free-tier t2.micro instance while you are still figuring things out.
* Naming your instance: naming instances can be done in the Instances tab by clicking the edit arrow next to the blank space in the "Name" column. We recommend naming your instance something short but descriptive. This will make it slightly easier to keep track of the instance when doing things like attaching an EBS volume. 

### 2. Creating & Attaching storage volumes

To facilitate running an Influxdb database, we will need to partition and attach some storage space using the AWS service Elastic Block Store (EBS).  Your EC2 instance is already EBS backed, meaning its root volume is an EBS volume. This volume only provides 8Gb storage, however, which is not enough for our purposes.  To enable a separate storage volume, we need to create an EBS volume and attach it to our EC2 instance. Follow Amazon's guide to [create an EBS volume](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-volume.html). 

Notes:
* Size of volume: If you don't know how much storage space you need, 100 GiB is a fine starting point.
* Availability zone: It is really important that your EBS volume is in the same availability zone as your EC2 instance, otherwise you will not be able to attach them.

Next, follow the steps to [attach an EBS volume to your EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html).

Notes:
* In the attach volume window, your desired EC2 instance should appear from a drop down menu under 'instances'. Instances are listed by their instance ID's, but if you named your instance, that will be shown in parenthesis. 
* It is Linux convention to name your first attached volume "/dev/sdf", your second "/dev/sdg", and so on until "/dev/sdp"

### 3. Connecting to the EC2 Instance

Now that you have launched your instance, it is time to connect to it. Amazon documentation on how to do this can be found [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html). Just like before, make sure you complete the [prerequisite steps](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs.html) first! 

Notes:
* Having chosen a Linux-based AMI, we will be communicating with our instance via SSH. This will require using a command line interface (CLI). 
* If you are using a Mac or Linux computer, you can SSH ([secure shell](https://en.wikipedia.org/wiki/Secure_Shell)) into your instance through terminal. If you are using a Windows computer, you will need to download a terminal emulator (the most widely used is [PuTTY](https://putty.org/)) and use that to SSH into your instance. 
* If you are unfamiliar with the Linux command line, this free ebook - [The Linux Command Line](http://www.linuxcommand.org/tlcl.php/) by William Shotts - serves as a good overview and reference.
* A really common error: Make sure your private key permissions are 0400, not 0777. If the permissions are wrong, you will get an [Error: Unprotected Private Key File](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key) message. You can fix this error with the following line of code ("/path/my-key-pair.pem" is replaced by the actual file path and name of your key pair .pem file). 
