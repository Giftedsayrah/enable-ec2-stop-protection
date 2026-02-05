# enable-ec2-stop-protection

This guide demonstrates how to enable **Stop Protection** for an EC2 instance using the **AWS Management Console (GUI)**. 
## What Is EC2 Stop Protection?
EC2 Stop Protection is a safety feature that prevents an instance from being stopped accidentally through the AWS Console, CLI, or API. This is especially important for production or critical workloads where downtime could impact services.

## Step 1: Log in to AWS Console
Sign in to the AWS Management Console using your credentials.

Ensure the region in the top-right corner is set to **us-east-1 (N. Virginia)**.
![AWS Console Login](images/01-aws-console-login.png)

## Step 2: Navigate to EC2 Dashboard
From the **Services** menu, select **EC2** to open the EC2 Dashboard.
![EC2 Dashboard](images/02-ec2-dashboard.png)

## Step 3: Open the Instances Page
In the left-hand navigation pane, click **Instances** to view all EC2 instances.

## Step 4: Select the EC2 Instance
Locate the instance named **devops-ec2** and select it by clicking the checkbox next to it.
![Select EC2 Instance](images/04-select-instance.png)

## Step 5: Open Stop Protection Settings

With the instance selected, click **Actions** at the top.

Navigate to:  

**Instance settings → Change stop protection**
![Change Stop Protection Menu](images/05-change-stop-protection.png)

## Step 6: Enable Stop Protection

In the dialog box:

- Select **Enable**

- Click **Save**
![Enable Stop Protection](images/06-enable-stop-protection.png)

## Step 7: Verify Stop Protection Status

Select the instance and scroll to the **Details** tab.

Confirm that **Stop protection** is set to **Enabled**.
![Stop Protection Enabled](images/07-stop-protection-enabled.png)

## Conclusion
- Enabling stop protection adds an extra layer of security for critical EC2 instances.
- It helps prevent accidental downtime caused by unintended stop actions.
- This configuration aligns with AWS best practices for managing production workloads.
