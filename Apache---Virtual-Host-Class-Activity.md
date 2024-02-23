Virtual Hosts - Allow multiple websites to run on one Apache Server (and use 1 IP address)

# I. Set up Apache for Virtual Hosts 
* Start the Rock Linux Machine (10.0.17.50 in this case) 
* `mkdir /var/www/vhosts` > creating the vhosts webroot 

Create the root for your first Virtual Host site
* `cd /var/www`
* `cd vhosts`
* `mkdir ciak.com`
* `mkdir html`

Create simple file with "Hello for your-last-name.com" as the index.html file in that directory
* `cd /html`
* `vi index.html`
```
<html>
  <head>
    <title>
      Hello Ciak
    </title>
  </head>
  <body>
    Hello Ciak's page
  </body>
</html>
```

Create Apache configuration file for Virtual host.
* Add following content into /etc/httpd/conf.d/ciak.conf file.
* Apache will automatically load all conf files from conf.d directory.

```
<VirtualHost *:80>
        DocumentRoot "/var/www/vhosts/ciak.com/html"
        ServerName ciak.com
        ServerAlias www.ciak.com

        <Directory /var/www/vhosts/ciak.com/html>
                AllowOverride All
                Options Indexes FollowSymLinks
                Require all granted
        </Directory>
</VirtualHost>
```

<![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/484cf7ce-cbe1-4c6b-9c4f-c49fbb8f2f7e)
* Restart httpd `sudo systemctl restart httpd`

***
# II. Set up Second Virtual Host
* Repeat steps 4-6, but use your First Name instead of your last name

This is what the tree for /var/www should look like now: 
![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ca5b9b7f-7000-4b94-a310-ad2fdcf59764)

***
# III. Connect to the different sites

Editing Host File 
* You can do update the DNS names in the local Hosts file:
  - On Kali: Edit the /etc/hosts file
  - On Windows: C:\Windows\System32\drivers\etc\hosts
    - Keep getting error when attempting to edit the windows file, but you don't actually need it since it is not in the scope of the assignment

Add the following at the end (server IP) (default is port 80)
```
10.0.17.50     savannah.com
10.0.17.50     ciak.com
```
* Save the file.


***
Testing Telnet on Kali for ciak.com and savannah.com

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9f7b7d15-db4d-43a7-a71b-866708ee2139)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/bd53b770-e6d3-45b2-af7b-2c0fedb6985e)

***
Testing Browser on Kali for ciak.com and savannah.com

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1208718d-5541-4505-97c5-6600289a7083)

***
# Deliverables: cat outputs from your successful vhost config files 

HTML Files: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2c3a5a82-14d6-4b6f-9148-4d657c8f83ca)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/0c6cf8fe-1257-47ec-be3d-ebb3bf39c7d9)

Configuration Files: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1dd6811c-cb48-4eda-9595-de3c5e0ad90e)


