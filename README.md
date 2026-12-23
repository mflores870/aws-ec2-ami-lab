# AWS EC2 AMI Lab

A guided AWS Academy lab from my cloud computing coursework at Northwest Vista College. I practiced creating an Amazon Machine Image (AMI) from an EC2 instance and launching an instance from the image.

## What I practiced

- Initiated AMI creation from an existing EC2 instance.
- Reviewed the console message advising me to wait for the AMI to become available.
- Initiated a new EC2 instance launch from the image, as recorded in my lab notes.

## Lab evidence

### AMI creation initiated

![Redacted AWS console message showing AMI creation in progress](ami-creation-status.png)

### EC2 launch initiated

![Redacted AWS console message showing a successful launch initiation](ec2-launch-success.png)

The screenshots show creation and launch initiation. They do not independently confirm the AMI reached Available or that the new instance completed its status checks.

## Troubleshooting approach

If an image is not ready, I would check the AMI status and any failure details. Before launching, I would verify the Region, instance type, network settings, security group, and key pair. After launch, I would check the instance state and status checks.

## What I learned

An AMI provides a reusable starting point for launching EC2 instances. This lab helped me connect image creation with repeatable instance deployment and the importance of checking status before taking the next step.

The screenshots are cropped and redacted. This was a guided educational lab.

## Reference

[Amazon EC2 AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
