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

Once you've got the "DNS->Instance" script written,    
Create a new one for "DNS->Load Balancer->Auto-scaling Group->Launch Configuration"

* The "Launch Configuration" -> creates a template that can be used to launch instances.   
* You give the "Launch Configuration" to an "Auto-scaling Group", and it will launch the instances for you.

* You can hook up monitoring to the instances, so if they are using more than, say, 80% CPU for more than five minutes, it will automatically increase the number of instances to satisfy the demand.
* Being able to build a system that will automatically scale up and down depending on load is a critical plank in
building cloud architectures that can scale handle bursts in demand, but minimize costs at other times.
