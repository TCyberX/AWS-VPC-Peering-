<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Peering

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-peering)

**Author:** Albert  
**Email:** tapcyberx@gmail.com

---

## VPC Peering

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_88727bef)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a foundational networking service that lets us create our own network configurations.



### How I used Amazon VPC in this project

I used this project to practice and understand how VPC architecture funtionality works, specialy peering connections between different VPCs. 

### One thing I didn't expect in this project was...

As always I didn't expect errors, but it is always good to know how to resolve them; it is a good way and figure out, especially, learn from them.

### This project took me...

This project took me around 2.5 hours to fully complete.

---

## In the first part of my project...

### Step 1 - Set up my VPC

I will be using VPC Wizard to create two VPCs + components in minutes. 

### Step 2 - Create a Peering Connection

In this step I'm goin to stablish connection between the two VPCs by peering connections.

### Step 3 - Update Route Tables

I'm updated the route table because after peering both VPCs it's to know how the data traffic is going to pass through between them.

### Step 4 - Launch EC2 Instances

I will launch an EC2 instance in each VPC, so we can use them to test your VPC peering connection later.

---

## Multi-VPC Architecture

I started my project by launching two VPCs with a unique IPv4 CIDR block, also I created one Public Subnet for each VPCs. 

The CIDR blocks for VPCs 1 and 2 are 10.1.0.0/16 and 10.2.0.0/16  They have to be unique because when you set up a VPC peering connection, route tables need unique addresses for correct routing across VPCs. 

### I also launched 2 EC2 instances

I didn't set up key pairs for these EC2 instances because we are using EC2 Instance Connect to directly connect with our EC2 instance later in this project, which handles key pair creation and management for us.



![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_11111111)

---

## VPC Peering

A VPC peering connection is direct connection between two VPCs.

VPCs would use peering connections is like creating a direct, private bridge between two of your virtual networks in the cloud. Instead of sending data over the public internet, which can be less secure and potentially slower, the peering connection allows the VPCs to communicate as if they were a single network, using private IP addresses.

The difference between a Requester and an Accepter in a peering connection is that a Requester is the one asking for permission to connect, and the Accepter can either accept or decline the invitation between VPCs.

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_1cbb1b88)

---

## Updating route tables

After accepting a peering connection, my VPCs' route tables need to be updated because traffic between VPCs still needs directions from each VPC's router table in order to get to the other VPC. The default route table doesn't have a peering connection yet; it needs to be set up so that resources can be directed to the peering connection when trying to reach the other VPC.

My VPCs' new routes have a destination of the other VPCs CIDR block. The routes target was the peering connections.

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_4a9e8014)

---

## In the second part of my project...

### Step 5 - Use EC2 Instance Connect

I'm going to use EC2 Instance Connect to connect Instance - NextWork VPC 1 to try to talk with the other VPC.

### Step 6 - Connect to EC2 Instance 1

I'm going to be using EC2 Instance Connect to Instance NextWork 1 to see if we have an SSH connection.

### Step 7 - Test VPC Peering

In this step, I'm going to be use Instance NextWork VPC 1 to send text messages to Instance NextWork VPC 2 and solve connection errors to send back messages.

---

## Troubleshooting Instance Connect

Next, I used EC2 Instance Connect to directly connect with Instance NextWork VPC 1 just using the AWS Managament Console. 

I was stopped from using EC2 Instance Connect the instance did not have a public IPV4 address. In other EC2 Instance Connect to work must have a public IPV4 address and be in a public subnet.



![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_7685490c)

---

## Elastic IP addresses

To resolve this error, I set up Elastic IP addresses. Elastic IP addresses are static public IPv4 addresses that I can request for the AWS Account, then associate to different resources.

Associating an Elastic IP address resolved the error because it gives the EC2 Instance a public IP address.

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_45663498)

---

## Troubleshooting ping issues

To test VPC peering, I ran the command ping 10.2.3.89 to see if it has some connection between the two Instances.



A successful ping test would validate my VPC peering connection because it can show that the ping test would not get any replies from the other EC2 instances if the peering connection did not successfully connect the two VPCs.



'I had to update my second EC2 instance's security group because it was not letting in ICMP traffic which the type of traffic of a ping message.
I added a new rule that allow ICMP traffic coming in from resource in VPC 2. 

![Image](http://learn.nextwork.org/delighted_indigo_timid_orc/uploads/aws-networks-peering_7a29d352)

---

---
