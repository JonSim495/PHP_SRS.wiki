# Background  
Our playground is located at https://swe30010.tzhongyan.com. Please do not attempt to DDOS my server, the server is only secured by default apache2 and basic ubuntu securities. 

All http connections are forced to secure https for security measure (and to persuade Ms Foo for non-functional requirement, security). Thanks [letsencrypt](https://letsencrypt.org/) for the free SSL certificate.

# Software Availability  
- [LAMP stack](https://en.wikipedia.org/wiki/LAMP_(software_bundle))
- phpmyadmin

# How to access  
Since it is my private server and I paid for the rental, I have loosely blocked ssh (sorry guys!!). However, we can still access sftp using WinSCP or Filezilla or whatever sftp client of your liking. Remember the port is opened on the same port as our blackboard: 8443  

After connected onto the server, the web server root will be inside the folder public_html. Treat it as htdocs in xampp and you will find yourself at home.  

Authentication is listed on our Slack.