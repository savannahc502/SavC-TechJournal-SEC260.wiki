This lab covers three methods of conducting an HTTP request via Linux CLI: Telnet, NC, and CURL commands. 
***
# Telnet HTTP Request 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/492463ba-599a-40ab-9f64-ef95d094a796)
* `yum install telnet`
* Syntax for tenlet is easy: `telnet ipaddress portnumber`
* After hitting enter, you have to manually write the HTTP request start line
  - See the GET request line
***

# NC HTTP Request 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/c9a22f76-b175-4c81-aa05-84ce6dde3229)
* Figuring out the Netcat command syntax was more difficult since you have to fit everything onto one line. Utilizing the below link, I was able to forward the start line with the HEAD specification (enumerating through the headers only) with the pipeline symbol to the netcat command. 
* Resource: [How do I interactively type \r\n-terminated query in netcat? - Super User](https://superuser.com/questions/942217/how-do-i-interactively-type-r-n-terminated-query-in-netcat)

***

# CURL HTTP Request 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/5fe65ecf-d861-4b05-8341-9afadb770c18)
* The curl command was not too difficult, I used previous documentation from SEC300 found on my [GitHub](https://github.com/savannahc502/SavC-TechJournal-SEC300/wiki/Lab-2---ElasticSearch-Queries). 