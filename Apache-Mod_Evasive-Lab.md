# Introduction
Make sure to have the [pre-lab work](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Apache-Mod_Security-Configuration-Class-Activity-1#pre-lab) done before continuing (ie. disabling the test page, creating index.html, etc). 

**_From Champlain College Canvas:_**
"The mod_evasive Apache module, formerly known as mod_dosevasive, helps protect against DoS, DDoS (Distributed Denial of Service), and brute force attacks on the Apache web server. It can provide evasive action during attacks and report abuses via email and syslog facilities. The module works by creating an internal dynamic table of IP addresses and URIs as well as denying any single IP address from any of the following:
* Requesting the same page more than a few times per second
* Making more than 50 concurrent requests on the same child per second
* Making any requests while temporarily blocklisted

If any of the above conditions are met, a 403 response is sent and the IP address is logged. Optionally, an email notification can be sent to the server owner or a system command can be run to block the IP address."

***
# Step 1: Installing mod_evasive

```
sudo yum install epel-release
sudo dnf install https://pkgs.dyn.su/el8/base/x86_64/raven-release-1.0-1.el8.noarch.rpm 
```
* Install the `EPEL (Extra Packages for Enterprise Linux)`. This is a dependency for mod_evasive. 

```
sudo dnf --enablerepo=raven-extras install mod_evasive 
```
* Enable the EPEL repository that was just installed 

***
# Step 2: Verify the Installation

```
ls -al /etc/httpd/conf.d/mod_evasive.conf
```
* We now want to check that mod_evasive's configuration file was actually installed during the Raven EPEL installation
  - Installation File: /etc/httpd/conf.d/mod_evasive.conf 

Expected Output: `-rw-r--r-- 1 root root 3473 Jul 21 01:41 /etc/httpd/conf.d/mod_evasive.conf`

<img width="402" alt="image" src="https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/20077dec-b67e-4403-847d-b257ba6a38bb">

***

```
LoadModule evasive20_module modules/mod_evasive24.so 
```
* Add this line to the top of the configuration file `/etc/httpd/conf.d/mod_evasive.conf`
* This will tell the Apache Web server to load with and use the mod_evasive module 

***

```
sudo  httpd -M | grep evasive 
```
* Run this line and look for the mod_evasive module named `evasive20_module (shared)`

***
# Step 3 - Testing mod_evasive
Run `sudo systemctl restart httpd` before proceeding. Now, I will install a `perl` test script written by mod_evasive devlopers to make sure the module is working correctly. 

```
yum install -y perl
```
* This should be installed in the following location: `/usr/share/doc/mod_evasive/test.pl`
* "By default, the test script requests the same page from your Apache web server 100 times in a row to trigger mod_evasive"

```
sudo perl /usr/share/doc/mod_evasive/test.pl
```

Output similar to:
```
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
...
```
* The script makes 100 requests to your web server. the 403 response code indicates access is denied by the web server.

## Step 3 Troubleshooting
"NOTE: If you are receiving 400 Bad Requests - that may be because the Apache server is expecting a host header.  The test.pl script may have an issue on some versions of Apache due to Carriage Return/New line syntax.  Changing “/n/n” in script to “/r/n/r/n” should fix it. Can also update to HTTP/1.1 by adding Host Header to HTTP request in script “...HTTP/1.1\r\nHost:test.co\r\n\r\n”" 

<img width="335" alt="image" src="https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/7e6c8a7c-5e7c-466f-adc2-6d9d77483f98">
* Not pictured here, but make sure to change the IP PeerAddr to the web server you're testing the script on (in my case 10.0.17.103)

<img width="329" alt="image" src="https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1c944c30-1228-419a-adb8-d9c0ce1f7d01">


***
# Step 4: Customizing mod_evasive
mod_evasive can be easily customized through the mod_evasive.conf configuration file. Settings found in /etc/httpd/conf.d/mod_evasive.conf

1. DOSPageCount: DOSPageCount sets a threshold of how many times a client IP can load a single page during the DOSPageInterval.The default page count is 2. 
* Change the DOSPageInterval from 1 second to 20 seconds
* Restart httpd
* From your workstation, refresh your page multiple times.  You should receive a Forbidden (403) after 2 reloads.
* It will only Blacklist your IP for 10 seconds (the DOSBlockingPeriod)

A screenshot of the mod_evasive.conf file: 

<img width="348" alt="image" src="https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/4bb3270d-9aca-48f7-a63e-ecec1ffaf1b0">

***
403 message from Google Chrome Developer Mode (F12): 

<img width="959" alt="image" src="https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/29f0c58a-3646-4910-a80b-3a2274c3469a">
