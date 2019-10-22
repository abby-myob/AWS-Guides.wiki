* This creates an instance of t2.micro, my key name, my security group and with the name abby-linux. 
* This creation is output as text to the instance id variable
* Which is then asked if it's status is ok, waits until it is. 
* Then the public dns is gathered to then be able to ssh into it. 

```
instance_id=`aws ec2 run-instances      \
    --image-id ami-0814ad1e4bdaeb148            \
    --count 1                           \
    --instance-type t2.micro            \
    --key-name abby-key-pair       \
    --security-group-ids sg-06b1c7796f9dd7784    \
    --subnet-id subnet-007a1849         \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=abby-linux},{Key=Owner,Value=abby}]'                \
    --user-data file://user_data.txt    \
    --associate-public-ip-address       \
    --query 'Instances[].InstanceId'    \
    --output text`

aws ec2 wait instance-status-ok --instance-ids $instance_id

public_dns=`aws ec2 describe-instances  \
    --instance-ids $instance_id         \
    --query 'Reservations[].Instances[].PublicDnsName' \
    --output text`

ssh -i ~/.ssh/abby-key-pair.pem  ec2-user@$public_dns pwd
```

We then need to 
* user_data.txt
```
#!/bin/bash
aws s3 cp --recursive s3://abbys-cool-bucket/ /home/ec2-user
/usr/bin/dotnet /home/ec2-user/publish/ec2Website.dll --urls http://*:5000 &
```

* set up dns to instance

get route 53 going
creating a dns name for the machine
2 ways of naming machine
dns name to an ip address (link to ip)
alias dns name points to dns name

so the next bit will be change-resource-thingo

```
aws route53 change-resource-record-sets        \
    --hosted-zone-id Z3BVGSTHYNIRYT            \
    --change-batch file://route53_setup.json   
```

Once you've got the "DNS->Instance" script written, create a new one for "DNS->Load Balancer->Auto-scaling Group->Launch Configuration"

The "Launch Configuration" takes a set of parameters that is almost the same as is used in aws ec2 run-instances,
but it creates a template that can be used to launch instances, rather than actually launching them straight away.
You give the "Launch Configuration" to an "Auto-scaling Group", and it will launch the instances for you.

If you tell the "Auto-scaling Group" you want 5 instances running, it will launch 5 of them. If you then tell it you want 7 running, it will launch another two.
If you then tell it you only want three instances running, it will kill four of the running instances to satisfy your request.

You can hook up monitoring to the instances, so if they are using more than, say, 80% CPU for more than five minute,
it will automatically increase the number of instances to satisfy the demand (perhaps your site
"kawaii-kittens.com" just hit the front page of Reddit, and now everyone want to see the kitten pics).
Being able to build a system that will automatically scale up and down depending on load is a critical plank in
building cloud architectures that can scale handle bursts in demand, but minimize costs at other times.


