add dotnet to your ec2 instance
[dotnet install](https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial/install)


SSH into the ec2 instance    
`ssh -i ~/.ssh/abby-key-pair.pem ec2-user@ec2-52-65-239-226.ap-southeast-2.compute.amazonaws.com`

Publishes the build as a centos type Linux system. (this being done where the website.csproj file is found)   
`dotnet publish -c Release --self-contained -r centos-x64`

Transfer the dll file into the ec2  [example](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)   
`scp -i ~/.ssh/abby-key-pair.pem ~/Development/ec2Website/ec2Website/bin/Debug/netcoreapp3.0/ec2Website.dll ec2-user@ec2-52-65-239-226.ap-southeast-2.compute.amazonaws.com:~`

Recursively copies a folder (/publish/) into the ec2 instance      
`scp -i ~/.ssh/abby-key-pair.pem -r publish ec2-user@ec2-52-65-239-226.ap-southeast-2.compute.amazonaws.com:~`

Go into the folder in the ec2 and run the dll file for centos.    
`dotnet ec2Website.dll`

Run the website if it's running on localhost    
`curl 'http://localhost:5000'`