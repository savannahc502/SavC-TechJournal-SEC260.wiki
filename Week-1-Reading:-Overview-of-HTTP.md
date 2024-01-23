Gourley, David, and Brian Totty. HTTP: The Definitive Guide. O’Reilly, 2002. 

***
# Read Chapter 1 (Overview of HTTP)
* HyperText Transfer Protocol uses reliable data-transmission protocols 

# HTTP, Web Clients and Servers
* Web servers host the content of the web, and are often called HTTP servers

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1449bbe5-ca4f-4071-a1ea-59238e627085)
* Most common HTTP clients are browsers 
* Communication is request/response 

***
# Web Resources
* Web servers host content, aka web resources (the source of web content)
  - Includes Static Files: text files, HTML files, Microsoft Word files, Adobe Acrobat files, JPEG image files, AVI movie files
  - Includes dynamic content via software (camera feed, stocks, online stores)
![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/50314cf2-e9aa-4659-8461-dd4b8dacffd7)

## Media Types
* HTTP tags transported objects with a label called a MIME type (Multipurpose Internet Mail Extensions)
* The server attaches a MIME to all HTTP objects, the browser interprets 
* MIME tag examples
  - text/html
  - text/plain
  - image/jpeg
  - image/gif
  - video/quicktime
  - application/vdn.ms-powerpoint

## URI (Uniform Resource Identifier) and URL (Uniform Resource Locator)
* Type of URI are URLs
* URLs describe the specific location of a resource on a particular serve

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8cbd1384-154a-43a6-b0c6-6feaa0bab438)

## URN (Uniform Resource Name) 
* Type of URI
* "A URN serves as a unique name for a particular piece of content, independent of where the resource currently resides."

***
# Transactions 
* HTTP responses and requests are sent via messages 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/cf5da77c-b2a1-45a4-a258-836913f4d65c)
* HTTP requests have a method, typically GET and POST. The method tells the server what action to perform

| HTTP Method | Description |
| ----------- | ----------- | 
| GET | Send named resource from server to the client | 
| PUT | Store data from client into a named server resource | 
| DELETE | Delete the named resource from the server | 
| POST | Send client data into a server gateway application | 
| HEAD | Send just the HTTP headers from the response for the named resource | 

## Status Codes 
* HTTP responses messages 
* Three digits (200, 302, 404) 

_**Web Pages Can Consist of Multiple Objects**_

***
# Messages
