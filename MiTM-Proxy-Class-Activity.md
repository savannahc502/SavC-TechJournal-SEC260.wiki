# Lab Introduction 
Objective: Intercept an Encrypted Session to understand how attacks against the human protocol can lead to breaches

Note: This is not an attack on the SSL/TLS protocols.  It is an attack on the host (e.g. malicious code) or an attack against a user (e.g. social engineering, carelessness, etc.).  Also, organizations may deploy SSL/TLS proxies to filter traffic, as well.

***
# Lab Procedure 
Goal: Configure MitmProxy to intercept all web traffic. Configure Chrome Web Browser to use the attacking host as a proxy. 

```
easy_install --upgrade pip
pip install mitmproxy
```

***
## Configure MitmProxy and Chrome 
Let's first start Chrome with security options disabled: Create a .bat file with the following content and start chrome using this .bat file: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2f3503d6-f89f-4aef-869f-0a1f4085b8d5)

***
* Go to settings
* Type proxy
* Choose open your computer's proxy settings
* Check "Use Proxy Server"
* Enter IP address of your Kali VM and port 8080 

NOTE: This process is being done manually for the purposes of demonstration of this lab.  However, malicious software can modify the configuration files for Firefox etc. and inject their own Proxies IP address.

In Chrome, browse to a site like http://burlingtoncityarts.org . Watch the MITMProxy screen in Kali.  Notice how you can see all traffic.  That is how a standard proxy works.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9ac84eb5-b0f4-4e18-8734-be339f67d0f3)

***
## Intercept and View HTTPS Traffic

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/209a4b73-e6e1-4421-84e3-cf087f314b82)

When browsing to  https://login.comcast.net/login with the MITMProxy on, my Windows browser warned me that the certificate for the website was not valid. This is because the certificate authority appears to be my MITMProxy on Kali since traffic is being intercepted and routed through it. My browser does not trust it as a CA since it is not listed in the certificate store and therefore rejects it. 

***
Malware can also add CA's to the certificate store
* Browse to http://mitm.it 
* Click on the Windows icon (read the instructions first)
  - Note: if the site doesn't link, then View Source to view the raw HTML & it's relative reference. 
* Click on the .p12 file to install the MiTM Proxy CA cert
> Important: Make sure to change the Certificate Store during the certificate import. Select Trusted Root Certification Authorities.


![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/aca9a611-a97c-40ba-94d2-ed0337a80283)

Once I added my MITMProxy as a trusted CA in the devices certificate store, the certificates of https websites were no longer showing up as invalid.

***

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/fed37cd4-feed-4ef2-9240-e24b04d6fdd2)

With my MITMProxy, I can view web traffic from my Windows machine that would otherwise encrypted. As seen above, all of the information is decrypted and visible to view. 

***

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/4659d13d-588e-4d54-98c8-681da4304935)

This is another example of how the MITMProxy logs show clear text information from my Windows machines that should be encrypted. After visiting a simple website login page and entering a random login/password, I can see the credentials in plain text via the proxy logs. 

***
## Configure MITMProxy to modify the Victim’s network traffic in real-time

MITMProxy supports modifying data on the fly.  That means modifying data in transit.  MITMProxy can stop a connection, allow you to view it, and then arbitrarily modify data. 
* On Kali - type "q" and answer yes to quit mitmproxy
* Then restart mitmproxy with the command: `sudo mitmproxy --map-remote "|https://champlain.edu|https://uvm.edu"`
* Type https://champlain.edu in your web browser

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/fdf530a9-76a6-445d-9ef5-b8f57b715d39)
* You can see in the GET request above, that I have typed in the address for Champlain College’s website. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8f40ca46-7c4e-4437-b111-d503cc9b1297)
* However, since my MITMProxy was opened with a command to redirect Champlain College website traffic to UVM’s website, the GET request is modified and my client is redirected. 