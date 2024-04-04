The website https://xss-game.appspot.com/ has some interesting XSS challenges. In this lab, I will be completing levels one and two. Level 1 covers Reflective XSS, and Level 2 covers Stored XSS. 

***
# XSS Game Level 1: Reflective XSS

From the website: 
* "Mission Description: This level demonstrates a common cause of cross-site scripting where user input is directly included in the page without proper escaping. Interact with the vulnerable application window below and find a way to make it execute JavaScript of your choosing. You can take actions inside the vulnerable window or directly edit its URL bar." 
* "Mission Objective: Inject a script to pop up a JavaScript alert() in the frame below. Once you show the alert you will be able to advance to the next level.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/8087a6fa-43f3-441f-955a-784302c68664)
* `https://xss-game.appspot.com/level1/frame?query=<script>alert("oh no")</script>`

Resource: 
* https://www.w3schools.com/jsref/met_win_alert.asp

***
# XSS Game Level 2: Stored XSS

From the website: 
* "Mission Description: Web applications often keep user data in server-side and, increasingly, client-side databases and later display it to users. No matter where such user-controlled data comes from, it should be handled carefully. This level shows how easily XSS bugs can be introduced in complex apps." 
* "Mission Objective: Inject a script to pop up an alert() in the context of the application. Note: the application saves your posts so if you sneak in code to execute the alert, this level will be solved every time you reload it." 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9eca4203-2217-4863-a4c5-3ecd1ce8650e)
* `<img src='img.png' onerror='alert("oh no, again")'>`

Resources: 
* https://www.washington.edu/accesscomputing/webd2/student/unit5/module2/lesson1.html
* https://www.w3schools.com/howto/howto_js_alert.asp
* https://stackoverflow.com/questions/42285655/pop-up-alert-on-image-click  