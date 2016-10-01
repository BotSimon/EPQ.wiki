[[newpage]]

Things to remember -

Project structure 

git book

Work packages 

Timetable

Git in command line on raspberry pi 

**Latex**

**Look at Jonathan's project proposal as an example**

https://git-scm.com/book/en/v2

Play around with git, understand it

git add [*nameoffile*]  
git add -u (add all changed files)  
git commit -m "*useful message, comments*"  
git push (pushes current branch and all added files to github)  
git log (prints git history)  
git log --oneline (prints previous lines' history)  
git status (shows what has been changed and what has been "staged" and un tracked files(not in git repository, these could be staged files))  

Re create the original project within the new folder, and using Git

`$ . venv/bin/activate`

Replicate existing project
Extend existing project; 
1: Make home page link to the reviews listing page  
2: Make the links on the reviews page direct to the actual reviews, so they display on the web browser  
3: Chapters 1-4  
4: Github  
5: Document everything  
6: Chromebook > Rasberry Pi (VNC)  
7: Initial proposal   
8: Draft project proposal  

24/09/16

Began project. 

Initially I began by attempting to create an *application instance* using

$from flask import Flask
$app = Flask(_name_)

however I was greeted with this error:

*from:can't read /var/mail/flask*

SO I decided to create a new directory using

`$mkdir myproject  `     
`$cd myproject  `    
`$virtualenv venv  `     
`$venv/bin/activate`    

But I was greeted with this error:

*bash:venv/bin/activate: Permission denied*

I looked around on the internet as to what caused this error, and I tried multiple solutions including:

`$/bin/bash --rcfile bin/activate`    
`pi@raspberrypi:~/myproject virtualenv venv`    

I didn't really understand what this did or how it was going to help, so I closed the terminal and started again.

I also started learning some unix code including, ls(listing directory contents) cd(going into a directory) and cd ..(going up a directory).

I was about to give up hope for the day..until I looked at this wiki and I found a command that I had written from last week:

`$. venv/bin/activate`

This for some reason allowed me permission to get into the virtual environment.

**GET VNC WORKING ON LAPTOP**
Learn vi

1/10/16

Created a *very* basic web page. The original code was this:

'''from flask import Flask    
app = Flask(__name__)    

@app.route(')    
def index():    
    return '<h1>hello world</h1>'         

if __name__ == '__main__':        
    app.run(debug=True)    '''

 I saved it using "ZZ" in Vi (I coded all of it in Vi) as hello.py
I then ran it using

'python hello.py run server --host 0.0.0.0'

It gave me an error so I ran it as

'python hello.py runserver --host 0.0.0.0'

which presented "hello world" in H1 text when I typed in "localhost:5000" into the web browser. This only allowed me to view it locally on my machine however.

I then typed the code

