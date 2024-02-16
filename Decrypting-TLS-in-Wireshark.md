"If Wireshark knows the session key of a TLS session (the symmetric that gets created) it can decode encrypted TLS packets.

Systems can store these keys in a logfile if the SSLKEYLOGFILE environmental variable is set.  Some browsers (Chrome and Firefox) will look for this variable and store the keys there" (Champlain College Canvas)

***
I. Tell Windows to create the Log File

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f20dc578-db92-438d-87ce-06406a707609)
* On your Windows VM, go to Environment Variables
* Create a new System Variable:
  - Variable name: SSLKEYLOGFILE
  - Variable Value: c:\users\champuser\sslkeylog.log

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ccdb00f0-b21c-48f1-a082-bac9e8744858)


*** 
II. Test Logging 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/05f097e1-9b6b-4f21-8ffc-1a49a3b1d717)
* Kill all running instances of any browser (if any)
* Open Chrome and go to any HTTPS website
* Look in Windows Explorer for logfile you created above

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/b2d2d4c3-474e-4fb8-958f-13cffb43743c)
* Open in Notepad - you should see some key info recorded
* Do not go on to the next step until you see key data
* Close the .log file

***
III. Configure Wireshark

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/c4229c56-3448-4f21-ae59-27c7cc1e4e2c)
* Open up Wireshark > Edit > Preferences
* Click on Protocols and browse to TLS
* Under Pre Master Secret Log File - browse to the file you created above
* Restart Wireshark


* Start a capture
* Browse to https://192.168.4.243 until you see its page display
* Stop capture
* View results and filter on IP address above

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/bb59958f-19f0-496c-9b8c-bc31ce7863d0)
* Can you find GETs and Responses decrypted? Can you see the content?

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9d64a215-9544-4bc0-9707-a451630ee041)
* Post a screenshot of the keys in your SSL KeyLog file and post a screenshot of decrypted SSL packet in Wireshark with the super secret phrase!