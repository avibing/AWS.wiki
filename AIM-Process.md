Go to AIM
Users
Security Credentials    

**check the command aws configure**

Get the .pem file
Convert the .pem file to .ppk file through puttygen.

![PuttyKeyGenerator](https://github.com/avibing/AWS/blob/master/images/PuttyKeyGenerator.png)
Click on Load button -> Select .pem file
Click on **Save Private Key** button
Save **.ppk** file

Open putty software
type the host name
expand **SSH **--> **Auth** ->> Click on **Browse** button --> Select **.ppk** file
Click on **Open** button.
In Login: type **ec2-user**

https://github.com/avibing/AWS/blob/master/images/putty.png

Load the .ppk file through putty.





