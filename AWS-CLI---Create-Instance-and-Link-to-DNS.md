## Create Instance
* This creates an instance of t2.micro, my key name, my security group and with the name Abby-Linux. 
* This creation is output as text to the instance id variable
* Which is then asked if it's status is ok, waits until it is. 
* Then the public DNS is gathered to then be able to ssh into it. 

### create_ec2.sh
```
#!/bin/bash

echo "creating the instance"
instance_id=`aws ec2 run-instances                     \
    --image-id ami-0814ad1e4bdaeb148                   \
    --iam-instance-profile Name=abby-iam-role          \
    --count 1                                          \
    --instance-type t2.micro                           \
    --key-name abby-key-pair                           \
    --security-group-ids sg-06b1c7796f9dd7784          \
    --subnet-id subnet-007a1849                        \
    --tag-specifications 'ResourceType=instance,
      Tags=[
         {Key=Name,Value=abby-linux},
         {Key=Owner,Value=abby}
      ]'                                               \
    --user-data file://user_data.txt                   \
    --associate-public-ip-address                      \
    --query 'Instances[].InstanceId'                   \
    --output text`

echo "waiting until it is initialized"
aws ec2 wait instance-status-ok --instance-ids $instance_id

echo "getting the public DNS name from the instance"
public_dns=`aws ec2 describe-instances                 \
    --instance-ids $instance_id                        \
    --query 'Reservations[].Instances[].PublicDnsName' \
    --output text`
```

We then need to create a text file to describe the user data
### user_data.txt
```
#!/bin/bash
aws s3 cp --recursive s3://abbys-cool-bucket/ /home/ec2-user
/usr/bin/dotnet /home/ec2-user/publish/ec2Website.dll --urls http://*:5000 &
```

## Set up DNS Record
I added this following code to the first script.
### create_ec2.sh
```
echo "creating a DNS record"
cat route53_setup.json | sed "s/ToReplace/$public_dns/g" > route53_output.json

dns_id=`aws route53 change-resource-record-sets      \
    --hosted-zone-id Z3BVGSTHYNIRYT                  \
    --change-batch file://route53_output.json        \
    --query 'ChangeInfo.Id'                          \
    --output text`

echo "waiting for new DNS to be created"
aws route53 wait resource-record-sets-changed        \
    --id $dns_id
```

For this part, the script is referencing two different files, route53_output.json and route53_setup.json. 

The setup is a temporary file that contains the structure that will create a DNS and relate it to our public DNS name from the instance we created. 

### route53_setup.sh
```
{
            "Comment": "CREATE a record ",
            "Changes": [{
            "Action": "CREATE",
                        "ResourceRecordSet": {
                                    "Name": "abbyiscool.saish.xyz.",
                                    "Type": "CNAME",
                                    "TTL": 300,
                                 "ResourceRecords": [{ "Value": "ToReplace"}]
}}]
}
```

The difference between the setup file and the output file is that in the first line of the script the setup file gets the word "ToReplace" replaced with the public DNS from the instance we created. 

So instead of rewriting the setup file and only being able to run the script once, we write the output file with the unique public DNS name. The following is an example of the output file

### route53_output.sh
```
{
            "Comment": "CREATE a record ",
            "Changes": [{
            "Action": "CREATE",
                        "ResourceRecordSet": {
                                    "Name": "abbyiscool.saish.xyz.",
                                    "Type": "CNAME",
                                    "TTL": 300,
                                 "ResourceRecords": [{ "Value": "ec2-54-252-225-78.ap-southeast-2.compute.amazonaws.com"}]
}}]
}
```



## Other
get route 53 going
creating a dns name for the machine
2 ways of naming machine
dns name to an ip address (link to ip)
alias dns name points to dns name

Once you've got the "DNS->Instance" script written, create a new one for "DNS->Load Balancer->Auto-scaling Group->Launch Configuration"

The "Launch Configuration" takes a set of parameters that is almost the same as is used in AWS ec2 run-instances,
but it creates a template that can be used to launch instances, rather than actually launching them straight away.
You give the "Launch Configuration" to an "Auto-scaling Group", and it will launch the instances for you.

If you tell the "Auto-scaling Group" you want 5 instances running, it will launch 5 of them. If you then tell it you want 7 running, it will launch another two.

If you then tell it you only want three instances running, it will kill four of the running instances to satisfy your request.

You can hook up monitoring to the instances, so if they are using more than, say, 80% CPU for more than five minutes, it will automatically increase the number of instances to satisfy the demand (perhaps your site
"kawaii-kittens.com" just hit the front page of Reddit, and now everyone wants to see the kitten pics).
Being able to build a system that will automatically scale up and down depending on load is a critical plank in
building cloud architectures that can scale handle bursts in demand, but minimize costs at other times.


