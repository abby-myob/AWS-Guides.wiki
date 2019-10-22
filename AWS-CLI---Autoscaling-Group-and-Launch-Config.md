This script creates a launch config and then creates an autoscaling group. 

#### create_launch_config.sh
```
#!/bin/bash

echo "creating launch config"
aws autoscaling create-launch-configuration    \
   --launch-configuration-name abby-lc         \
   --image-id ami-0814ad1e4bdaeb148            \
   --key-name abby-key-pair                    \
   --security-groups abby-security-group       \
   --user-data file://user_data.txt            \
   --instance-type t2.micro                    \
   --iam-instance-profile abby-iam-role

echo "creating asg"
aws autoscaling create-auto-scaling-group      \
   --auto-scaling-group-name abby-autoscaling  \
   --launch-configuration-name abby-lc         \
   --min-size 0                                \
   --max-size 1                                \
   --desired-capacity 1                        \
   --tags Key=Name,Value=abby-asg-instance     \
   --availability-zone ap-southeast-2a
```
