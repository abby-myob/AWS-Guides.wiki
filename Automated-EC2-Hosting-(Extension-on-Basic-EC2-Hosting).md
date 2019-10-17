Set up a basic s3 bucket with the basic website
Drag and drop the publish file into s3 upload.


edit the permissions of the bucket
[info](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html)
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAccountLevelS3Actions",
            "Effect": "Allow",
            "Action": [
                "s3:ListAllMyBuckets",
                "s3:HeadBucket"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AllowListAndReadS3ActionOnMyBucket",
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Resource": [
                "arn:aws:s3:::abbys-cool-bucket/*",
                "arn:aws:s3:::abbys-cool-bucket"
            ]
        }
    ]
}
```

Set up the EC2 Launch Config 
Then set up an Auto Scaling Group (ASG). Install donet, but you can just find an AMI with dotnet. 
[create config and asg](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-config.html)

- So what was happening
- We need to set up policies in S3 so that it can allow Ec2 to use the s3 files
- Then we need to set up a script in ec2 to automate the transfer of files into s3 

- We also need them to talk to each other and that is where the iam role comes in 
[iam role stuff](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html)

find security groups in the ec2 dashboard under network and security

Then SSH in and curl our website. 
Look into how we could call it from outside. 


[copying files](https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html)
[running commands at launch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

```
#!/bin/bash
aws s3 cp --recursive s3://abbys-cool-bucket/ /home/ec2-user
/usr/bin/dotnet /home/ec2-user/publish/ec2Website.dll &
```    


This is how we see the logs for the output within the ec2 instance. 
```cat /var/log/cloud-init-output.log```

We had to set up the output-input permissions, through the IAM role. To set up what goes in an out. 

