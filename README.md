<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Fredrick Momanyi  
**Email:** momanyifredm@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/determined_lavender_smart_antelope/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create a virtual private cloud on AWS and then configure a subnet and then an internet gateway for it. I'm doing this project to learn how to build VPCs with Amazon AWS and what it offers.

### What is Amazon VPC?

Amazon VPC is a private virtual space for AWS users to put their resources and it is useful because it hides their private resources from public access across the internet.

In today's project, I used Amazon VPC to to create a VPC and then created subnets for it which i then configured to have public IP addresses assigned to them automatically and then created an internet gateway for them to be able to access the internet and also enable external user to acess the resources inside them.

### Personal reflection

This project took me about 2 hrs as i was learning on how to do it as i went but it should take about 20 minutes to setup now.

One thing I didn't expect in this project was there would an CLI for AWS instead of using the console.

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will access the VPC console in AWS and create a VPC.

### How VPCs work

VPCs are like your own private cloud space on AWS that other people dont have access to in them you have your resources separated from the access of other AWS users. You are the one incharge of what is private to you and what goes public to the internet.

### Why there is a default VPC in AWS accounts

There was already a default VPC in my account ever since my AWS account was created. This is because some services like creating EC2 instances need a VPC to be created and by default AWS creates you one so you can get up and running without having to configure a new VPC before using those services. Although, not all services on AWS need a VPC to run and they can actually be used without it. They include AWS S3 services and Lambda.

![Image](http://learn.nextwork.org/determined_lavender_smart_antelope/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

To set up my VPC, I had to define an IPv4 CIDR block, which is more like the address on which my resources in the vpc can accessed through.

---

## Subnets

### What I did in this step

In this step, I will be creating subnets inside the VPC i just created above because the subnets help us organize our resources inside our vpc.

### Creating and configuring subnets

Subnets are like mini sections of your VPC or groups where your resources are organized. They can be either private or public and each should have unique IP addresses in your VPC. They are deployed in availability zones across the region your VPC is in. There are already subnets existing in my account, one for every Availability zone for the region my VPC is currently deployed.

### Public vs private subnets

The difference between public and private subnets are that public subnets are open to access from the internet while private are only accessed inside your VPC. For a subnet to be considered public, it has to be connected to an internet gateway that allows it access externally.

![Image](http://learn.nextwork.org/determined_lavender_smart_antelope/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled auto-assign public IPv4 addresses so that the subnet can be able to access the internet or be accessed from the internet. This setting makes sure that when I create an EC2 instance in that subnet it will instantly get a public IP address so that I wont have to create one manually.

---

## Internet gateways

### What I did in this step

In this step, I will be creating the internet gateway that will allow our subnet to actually access the internet because we need our resources to communicate outside our private space in the VPC.

### Setting up internet gateways

Internet gateways are key to communication with the outside internet and they will enable us to get our applications on the internet thus allowing access by external users.

Attaching an internet gateway to a VPC means the bridge to the internet is now connected and resources in your VPC can now access the internet. The EC2 instances with public IP addresses also become accessible to users, so your applications hosted on those servers become public too.  If I missed this step the public resources would have had the public IPs but no access to the internet.

![Image](http://learn.nextwork.org/determined_lavender_smart_antelope/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

### What I'm doing in this extension

In this project extension, I will try to redo what i did above but now using the AWS CloudShell Command Line Interface because it should be faster than navigating the AWS console.

### Exploring CloudShell and CLI

VPC resources could also be created with CloudShell, which is a space for you to run code and it comes with AWS CLI already installed for your account. CLI is an acronym for command line interface in full which is you can use to configure your aws resources using commands rather than navigating the aws console.

### Debugging my setup

To set up a VPC or a subnet, you can use the command 
aws ec2 create-vpc --cidr-block 10.0.0.0/24 --query Vpc.VpcId --output text (For creating the VPC on CloudShell CLI)

aws ec2 create-tags --resources=VPC-ID --tags Key=Name,Value="NextWork VPC 2" (For naming the VPC: Be sure to ensure that you are getting replacing the VPC-ID with the the id you got from the command above for creating the vpc) 

aws ec2 create-subnet --vpc-id VPC-ID --cidr-block ADD-CIDR-BLOCK-HERE( For creating a subnet inside your VPC ensure to replace the VPC-ID with the id of the vpc you want the subnet created in also replace ADD-CIDR-BLOCK-HERE with the cidr that your subnet will have)
Make sure to avoid errors by including 

![Image](http://learn.nextwork.org/determined_lavender_smart_antelope/uploads/aws-networks-vpc_9b2465411)

### Comparing CloudShell vs AWS Console

Compared to using the AWS Console, an advantage of using commands is you move faster as you dont have to go through different pages everytime as you are working on creating the VPC to getting it a Subnet although the commands can be a bit complex. An advantage of using the Console is the User inteface makes it easy to navigate through the process as it is more visual. Overall, I preferred the console as I am still new to this but would prefer to move onto the CLI as my experience grows.

---

---
