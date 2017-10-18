# How to configure Thunderbird
This is an example on how to read the email from Greenmail with Thunderbird client.

The file docker-compose.yml run finances application and a greenmail server with this configuration.
* __SMTP port:__ 3025
* __POP3 port:__ 3110
* __Username:__ user
* __Password:__ 1234
* __E-mail:__ user@finances.com

And those are the step to configure Thunderbird:
* Open preferences and Select add Mail Account
[[mail1.png]]
![Preferences](mail1.png)
* Insert the correct value and click on manual config
![User values](mail2.png)
* Config server values, re-test and done
![Server values](mail3.png)
* Accept the certificate
![Certificate](mail4.png)
* The results
![Recive mail](mail5.png)
