This lab follows: [Simple Web Server and Page CentOS](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Simple-Web-Server-and-Page-CentOS)

***
# Basics of Creating Web Pages in Directories

## Helpful Commands: 
* `mkdir`
* `rmdir`
* `cd`
* `rmdir`
* `tree`
* `mv`
  - Renaming files 
* `wget`
  - Gets an image from a link
  - Use the "image link" of a photo
  - Must use an authorized page 

## Basic HTML Format: 
```
<HTML>
  <head>
    <title>
      Title goes here
    </title>
  </head>
  <body>
    stuff goes here
  </body>
</html>
```

***
My Directory Tree at the End: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8dddb7e6-5162-41c0-a2a2-de0381b69979)

***

# Relative vs. Absolute Paths

Defining: 
* Absolute Paths = the entire path to the resource
* Relative Paths = part of the absolute path, assumes the missing first half is in the current working directory
  - You can only use relative links when linking to pages or files within your site, and you must use absolute links if you're linking to a location on another website.

***

# Demonstrating Relative vs. Absolute Paths

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f6aa9d3e-8132-40c0-a7c7-04628dc47e9d)
* A relative path on my default home page, index.php, leads to the about directory's test HTML file

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/26678f13-16a8-4ee8-bfba-9e136afc6404)
* The about page has three more absolute paths, two on my own web server and one to a classmate's server

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/eee1c981-bf5a-4a8d-a216-745e7b9d5dad)
* Here I have four relative paths and one absolute path
* This means that the relative path directories have to be subdirectories in _locations_

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ea1049e3-2df9-45b2-8d2a-55df8f1efc84)
* On the Montreal Page, I included an image that I had to download using the `wget` command