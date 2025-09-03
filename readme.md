# Copy AMI to another region
Create an AMI from an EC2 instance and copy it to another region
### 📌 About Project

- This project demonstrates the process of **copying an Amazon Machine Image (AMI) from one AWS region to another**.
- The main objective is to enable **multi-region deployment**, **disaster recovery**, and **low-latency access** by replicating the same server configuration across different regions.

---

### 🛠️ Technology Used

1. **Amazon Web Services (AWS)** – Cloud platform for managing resources.
2. **EC2 (Elastic Compute Cloud)** – Source of the AMI being copied.
3. **Amazon Machine Image (AMI)** – The template being transferred.
4. **AWS Management Console / AWS CLI** – Tools used to perform the copy operation.

---

### What is AMI?

- **AMI (Amazon Machine Image):** An **Amazon Machine Image (AMI)** is a pre-configured template in AWS that contains an operating system, application server, and required software, which acts as a blueprint to launch EC2 instances, enabling easy scaling, backup, and rapid deployment of identical virtual servers in the cloud.

### What is EC2?

- **EC2 Instance:** An **EC2 instance (Elastic Compute Cloud instance)** is a virtual server in Amazon Web Services (AWS) used to run applications on the cloud, providing resizable compute capacity where you can install operating systems, deploy software, and host workloads, making it similar to a computer in the cloud that can be scaled up or down based on your needs.

---
## Step 1: Launch an EC2 Instance

1. Go to AWS Console → EC2
2. Launch Instance.
    - Name → MY_AMI
    - Choose AMI → Amazon Linux.
    - Instance type → t2.micro
    - Key pair → pem_server_key
    - security group → launch-wizard-1

![Project Screenshot](/images/launch-instance.png)

## Step 2: Create the AMI from the EC2 instance

1. Go to EC2 service under instance 
2. choose the instance you want to create the AMI
3. Click on **Action** tab
4. Go to **Image and templates → Create Image**
    - **Image name**: Give a name (e.g., `my-server-image`)
    - **Description**: Optional
5. Click the **"Create Image"** button

![Project Screenshot](/images/ami-create1.png)
![Project Screenshot](/images/ami-create2.png)

## Step 3: Copy AMI to Another AWS Region

1. Go to EC2 → AMIs
2. Select AMI you want to copy another region 
3. Click on **Action**
4. Click on the **Copy AMI** option  
    - Choose Region same region now (us-east-1)
5. Click on Create 
6. After repeat Click on **Action**
7. Click on the **Copy AMI** option  
    - Now You Can Choose different Region (ap-south-1)
8. Click on Copy AMI

![Project Screenshot](/images/copy-ami.png)
![Project Screenshot](/images/ami-create3.png)

## Step 4: Check AMI is Copied

1. Go to **Manage Regions** on console directly 
2. click or select this region you copied AMI store that
3. Go to EC2 → AMIs
4. Now see your AMI in Another Region

![Project Screenshot](/images/mumbai-ap-south-01.png)
![Project Screenshot](/images/copy-ami-to-mum.png)

## Step 5: Delete all AMI

1. Now you in your copied region console
2. click on AMIs
3. Select the AMI you wish to delete
4. Go to the Actions menu, choose Deregister AMI.
5. check mark Delete associated snapshots
6. Click on the **Deregister AMI**.

![Project Screenshot](/images/mum-ami-delete1.png)
![Project Screenshot](/images/mum-ami-delete2.png)

7. Now Your AMI is Deleted 
8. Now go to Your **Regular Region**
9. click on AMIs → Go to Action (Select the AMI you wish to delete)
10. choose Deregister AMI (check mark Delete associated snapshots)
11. Click on the **Deregister AMI**.

![Project Screenshot](/images/us-ami-delete.png)
![Project Screenshot](/images/us-ami-delete2.png)

12. Go to EC2 → Select instance you want to delete instance 
13. Go to Instance State
14. **Terminate (delete) instance**

![Project Screenshot](/images/instance-delete.png)
![Project Screenshot](/images/instance-delete2.png)
