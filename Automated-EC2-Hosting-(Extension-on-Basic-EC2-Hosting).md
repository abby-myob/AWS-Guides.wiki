Set up a basic s3 bucket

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

[create ec2 launch template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/GettingStartedTutorial.html#gs-create-lt)

find security groups in the ec2 dashboard under network and security


[create config and asg](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-config.html)

