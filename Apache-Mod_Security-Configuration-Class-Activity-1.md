# Mod_Security Notes 
_**From Champlain College Canvas Module:**_ 

Mod Security is an open-source Web Application Firewall that integrates with Apache. It comes as a module which has to be compiled and installed. In order to provide protection to generic web applications, the Core Rules use the following techniques:
* HTTP Protection – detects violations of the HTTP protocol and a locally defined usage policy
* Real-time Blacklist Lookups – utilizes 3rd Party IP Reputation
* Web-based Malware Detection – identifies malicious web content by check against the Google Safe Browsing API.
* HTTP Denial of Service Protections – defends against HTTP Flooding and Slow HTTP DoS Attacks.
* Common Web Attacks Protection – detects common web application attacks
* Automation Detection – Detects bots, crawlers, scanners and other recognizable malicious activity
* Integration with AV Scanning for File Uploads – detects malicious files uploaded through the web application.
* Tracking Sensitive Data – Tracks Credit Card usage and blocks leakages.
* Trojan Protection – Detects access to Trojans horses.
* Identification of Application Defects – alerts on application misconfigurations.
* Error Detection and Hiding – Disguises error messages sent by the server.

***
# Pre-Lab 
1. Apache is running without errors, and a custom index.html file is located in the /var/www/html directory. 

2. To compare with later results, try the following simulated URLs attacks (read: not real) to your server from a browser and record what happens (for instance: server does not take any action and displays the page, server does not display the page etc.):

```
http://server-IP/?../../boot
```
```
http://server_ip??<script>XSS Attack</script>
```

Results: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/d706fb04-9164-44da-9582-061e034b0db4)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/355bc70a-4f6b-490e-a8fc-80cc3dddfd94)

3. Disable the Apache "Testing123" sample page
* Rename /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.
  - Ex. /etc/httpd/conf.d/backUpOfWelcome

```
mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/backupwelcome
```

***
# Download and Install ModSecurity

```
yum install mod_security -y
```
* Check for the configuration file generated with the default set of rules. The configuration file will be located inside the Apache custom modules folder `/etc/httpd/conf.d/mod_security.conf`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f1473a82-8214-4b34-8407-135e2298ac2c)

***
Now restart the Apache and verify whether the Mod_security module is loaded on restart in the Apache logs.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1f4d321b-cb5a-4c73-921d-74c9cf48f02e)
```
tail -n 15 /etc/httpd/logs/error_log
```

***
The ModSecurity configuration file contains the include path for the rules which we can add for customization and also identify the log file path for further analysis.

Inspect `/etc/httpd/conf.d/mod_security.conf` and look for the following and then verify that the activated_rules folder was created:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ae873790-d8a4-4679-8dc1-748d67592646)
* As above, the rules will be loaded from the activated_rules folder
* And we can also verify that the log file was created at /var/log/httpd/modsec_audit.log

***
# Core Ruleset Configuration 

We can get the custom rule sets from the official repo. These rule sets are automatically symlinked to the activated rules and are made effective on install by default.
```
yum -y install mod_security_crs 
systemctl restart httpd
```
* Review the directory /etc/httpd/modsecurity.d/activated_rules to make sure that the rules were loaded.
* Do not forget to restart Apache web server

***
# Deliverables 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8a746e01-1773-4b14-b2ae-54c9b05b9f3a)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9387ca08-9533-4f21-be3f-82727e58db83)

