Goal: Use the certificate file you created to set up HTTPS on your web server.

# Setting up Certificate and Key on web server
On your CentOS Web Server - make sure to copy the files into the following locations:
* Web Server certificate: /etc/pki/tls/certs
* Web server private key: /etc/pki/tls/private

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/d166b5c7-c96a-42e4-ad38-be3698b35801)

# Install mod-ssl for Apache
```
yum -y install mod_ssl
```

# Update /etc/httpd/conf.d/ssl.conf
* Find SSLCertificateFile and make sure the path and filename match your certificate file
* Find SSLCertificateKeyFile and make sure the path and filename match your key file
* Save file

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/11cdb077-71a0-42a3-9031-1923a09fa7fd)

# Update firewall to allow port 443 - reload firewall
```
sudo firewall-cmd --permanent --add-port=443/tcp
sudo systemctl reload firewalld
sudo systemctl reload httpd
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/bbb3d2e7-171f-4c67-8158-6f5fa8b4fb58)


# Browse to your server using HTTPS - You should have success

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/20bdf23e-4fcd-4e27-890c-94abf6c81ccb)
* Must be using port 80 for this to work
