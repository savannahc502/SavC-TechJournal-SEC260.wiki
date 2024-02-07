# Pre-Lab: Diagram of CA

Used miro.com to create the below diagram: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8fd35b12-18c2-4afc-8fa7-2750f3264c13)

***
# Lab Procedure

Goal: Configure a Private Certificate Authority using OpenSSL, request a certificate from a separate web server, and use the CA to issue/sign the certificate. 

## File Setup for CA 
On the machine you want to be the CA (in this instance, Kali): 
* Choose a directory to store all keys and certificates
  - `mkdir /root/ca`
  - `cd /root/ca`
    - to run these commands, enter a privileged root session using the `sudo -i` command
* `touch index.txt` > CA uses this file to keep track of certs
* `echo 1000 > serial` > used to assign SNs to the certs 
* `vi /usr/lib/ssl/openssl.cnf` > default configuration file for OpenSSL
  - Change the directory under [CA_default] to the new location
    - In this instance, `dir = /root/ca`

## Creating the CA Private Key: 
`openssl genrsa -des3 -out private/cakey.pem 2048`
* This command and its arguments created a private key on my Kali Server and the specifications of the private key. OpenSSL is an open-source SSL/TLS cryptographic, command-line tool that can create private/public key pairs and certificates in Linux machines.
  - `genrsa` asks for a RSA private key to be created
  - `des3` specifies the Triple DES algorithm for encryption
  - `out private/cakey.pem` specifies the directory and file name for the key to be written to
  - `2048` specifies that the newly generated RSA key should be 2048 bits.
     - After running the command, there will be a prompt for a passphrase to keep the newly generated private key secure.

## Creating the CA Certificate 
`openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`
* This command and its arguments created a self-signed certificate using the open-source OpenSSL tool and the private key I generated a step before.
  - `openssl req` signifies that I will be using the OpenSSL tool to do openssl req signifies that I will be using the OpenSSL tool to do something with a certificate.a certificate.
  - `new` specifies that a new certificate is to be created.
  - `x509` specifies that the certificate will be self signed.
  - `days` 365 means the certificate is valid for 365 days,
  - `key` private/cakey.pem is the private key used to generate the certificate. This means that the certificate will have a matching public key to this private key embedded in itself.
  - `out cacert.pem` specifies the file name and path the new certificate should be saved to.
    - After running the command, there will be several prompts. Remember what you fill in for each prompt.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2efa93a6-208a-44e3-a390-3b0f34904dce)

## Creating the Certificate Request 
`openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr`
* This step generates the certificate for the Rocky Web server, which is not signed yet by the CA.
However, it will be signed by Rocky so that Kali knows it is an auhtentic request.
  - `openssl req` signifies that I will be using the OpenSSL tool to do something with a certificate.
  - `newkey` specifies that a new key pair is to be created.
  - `rsa:2048` specifies the key should be 2048 bits
  - `-keyout websrv.key` specifies the file the key should be saved to
  - `-out websrv.csr` specifies the file the certificate request should be saved to, which is signed with the private key and contains the matching public key
    - Some prompts will be asked, make sure it is consistent with previous steps.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/a2f11623-43fa-4f59-aa1c-aae468f2a08b)
* On the Rocky VM, this is the private key I created that is encrypted. When the certificate request is sent to Kali, Rocky signs the request with the private key and sends with the certificate the public key. When the public key is able to open the certificate request, Kali can confirm the authenticity of the sender.

### SCP the certificate request (csr) to the CA
Resource: https://www.hypexr.org/linux_scp_help.php

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/7783d83f-f3f0-4d34-bfdb-e139306f48d6)
* `scp websrv.csr champuser@10.0.17.54:~/`
  - When this arrives at the Kali machine, login as the root user and move the file to the ca directory using the `mv` command

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/6c339e73-a8e0-45be-9e05-d6d841f4009e)

## Sign the Certificate from Rocky on the Kali CA
`openssl ca -out websrv.crt -infiles websrv.csr`
* Once the websrv.csr is copied over to Kali via SCP, the Rocky server can sign it using the
OpenSSL tool.
  - `openssl ca` signifies that openssl will be using my certificate authority, which was setup in step one, to sign and authenticate the Rocky certificate.
  - `-out` specifies the file the signed certificate should be saved to
  - `-infiles` specifies the file that is unsigned and is requesting to be signed
    - Some prompts will be asked, make sure it is consistent with previous steps. One then has to use SCP to transfer the websrv.crt file back to the Rocky web server.


![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/0139fd2d-7295-4531-aad7-52b8dceb5e6b)
* Use SCP to send the signed file back over to Rocky on a privileged user account, and then move the file to the root user account. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/baa40020-1e34-4472-ab5c-999479395539)
* This is the signed Rocky Web server certificate. I ran the cat command against it on the Kali machine since it’s easier to read in the CLI – however, for it to actually work, I eventually copied it over to Rocky with SCP. All of the parameters that were requested were met.

***
Source(s):
* https://linux.die.net/man/1/openssl



