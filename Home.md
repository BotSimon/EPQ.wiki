![](http://imgur.com/flrm9GJ)[[newpage]]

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

    $ . venv/bin/activate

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

**24/09/16**

Began project. 

Initially I began by attempting to create an *application instance* using

    $from flask import Flask
    $app = Flask(_name_)

however I was greeted with this error:

    from:can't read /var/mail/flask

SO I decided to create a new directory using

    mkdir myproject         
    cd myproject      
    virtualenv venv       
    venv/bin/activate       

But I was greeted with this error:

    bash:venv/bin/activate: Permission denied

I looked around on the internet as to what caused this error, and I tried multiple solutions including:

    $/bin/bash --rcfile bin/activate   
    pi@raspberrypi:~/myproject virtualenv venv
   

I didn't really understand what this did or how it was going to help, so I closed the terminal and started again.

I also started learning some unix code including, ls(listing directory contents) cd(going into a directory) and cd ..(going up a directory).

I was about to give up hope for the day..until I looked at this wiki and I found a command that I had written from last week:

    $. venv/bin/activate

This for some reason allowed me permission to get into the virtual environment.

**GET VNC WORKING ON LAPTOP**
Learn vi

**1/10/16**

Created a *very* basic web page. The original code was this:

    from flask import Flask       
    app = Flask(__name__)        

    @app.route(')        
    def index():        
        return '<h1>hello world</h1>'             

    if __name__ == '__main__':            
    app.run(debug=True)        

 I saved it using "ZZ" in Vi (I coded all of it in Vi) as hello.py
I then ran it using

    python hello.py run server --host 0.0.0.0        

It gave me an error so I ran it as

    python hello.py runserver --host 0.0.0.0    

which presented "hello world" in H1 text when I typed in "localhost:5000" into the web browser. This only allowed me to view it locally on my machine however.

After an hour or two I came up with this code:


    from flask import Flask    
    from flask script import Manager    
    app = Flask(__name__)    
    manager = Manager(app)    

    @app.route('/')     
    def index():    
        return """<html>    
       <head>    
       <title>this is my website</title>    
       </head>    
       <body>    
       <h1>Welcome to my book review site</h1>   
       <p>There are book reviews on this site</p>    
       <body>    
       </html>"""        

    @app.route('/search/<name>')    
    def search(name):    
        return '<h1> This is the review for %s<h1><p><i>Review text</i></p> & name    

    #@app.route('write')    
    #@app.route('read')    
    #@app.route ('error')    

    if __name__ == '__main__':    
        manager.run()    
        app.run(debug=True)    

I made use of dymamic pages, and about half of chapter 2. This ^ is the basic structure of the site.

**9/10/16**

Made use of templates and bootstrap. The top section of my "hello.py" looked like this:

    from flask import Flask, render_template
    from flask_script import Manager
    from flask_bootstrap import Bootstrap
    app = Flask(__name__)
    bootstrap = Bootstrap(app)
    manager = Manager(app)

I made use of templates...my app routes now rendered templates instead of rendering hard code as they have done previously. It looked like this.

    @app.route('/)
    def home():
        return render_template('index.html')

I also used parameter parsing within the routes:
  
    @app.route('/user/<name>')
    def user(name):
        return render_template('user.html', name=name)

I also wrote some error handlers

    @app.errorhandler(404)
    def page_not_found(e):
        return render_template('404.html')

    @app.errorhandler(500)
    def internal_server_error(e):
        return render_template('500.html')

The base template I used is on page 30 of the Python book.

This is what the base template bootstrap code looks like:

    {% extends "bootstrap/base.html" %}

    {% block title %}Flasky{% endblock %}
    {% block styles %}
    {{super()}}
    <link rel="stylesheet"
        	href="{{url_for('.static', filename='mystyle.css')}}">
    {% endblock %}
    {% block navbar %}
    <div class="navbar navbar-inverse" role="navigation">
	    <div class="container">
		    <div class="navbar-header">
			    <button type="button" class="navbar-toggle"
			    data-toggle="collapse" data-target=".navbar-collapse">
				    <span class="sr-0only">Toggle navigation</span>
				    <span class="icon-bar"></span>
				    <span class="icon-bar"></span>
				    <span class="icon-bar"></span>
			    </button>
			    <a class="navbar-brand" href="/">BookReviewSite</a>
		    </div>

		    <div class="navbar-collapse collapse">
			    <ul class="nav navbar-nav">
			    <li class="{{home_active}}"><a href="/">Home</a></li>
			    <li class="{{write_active}}"><a href="write">Write</a></li>
			    <li class="{{read_active}}"><a href="read">Read</a></li>
			    <li class="{{search_active}}"><a href="search">Search</a><li>	
			    </ul>
		    </div>
	    </div>
    </div>
    {% endblock %}
    {% block content %}
    <div class="container">
	    {% for message in get_flashed_messages() %}
	    <div class="alert alert-warning">
		    <button type="button" class="close" data-dismiss="alert">&times;</button>
		    {{ message }}
	    </div>
	    {% endfor %}

	    {% block page_content %}{% endblock %}
    </div>
 
    {% endblock %}


An example of a template is the index template here:

    {% extends "base.html" %}
    {% block page_content %}
    <h1>Hello world</h1>
    {% endblock %}

An example of one of the error templates, the 404 template, is here:

    {% extends "base.html" %}
    {% block page_content %}
    {<h1>page not found :(</h1>
    {% endblock %}
![](http://imgur.com/flrm9GJ) (This is an example of both the base template and the error template) http://imgur.com/flrm9GJ
**16/10/16**

Today I managed to get the 'write' app route to actually ask for and save a word document. I did this by using validators, classes and functions.

I did this first by writing the class which I will use to receive the following variables from the user in the "write a review" page: Author of the review, the review itself, the author of the book and the title of the book. I used validators to ensure that the user actually writes something in each of the boxes.

Here is the class that I wrote:

    class NameForm(Form):
    name = StringField('What is your name?', validators=[Required()])
    review = TextAreaField('Write a review', validators=[Required()])
    author = StringField('Name of author', validators=[Required()])
    title = StringField('Title of book reviewed', validators=[Required()])
    submit = SubmitField('submit')

Name, review, author and title are all variables which hold the text inputted by the user.

I then created a function named "writetofile". This is where I would write the data from the class function into .txt files which will be recalled at a later date.

Here is what my function looks like:

    def writetofile (name, review, author, title):
        text="name: {}, \nreview: {}, \nauthor: {}, \ntitle: {}".format(name, review, author, title)
        filename="{}_{}_{}".format(author, title, name)
        completename = (filename+".txt")
        file1 = open(completename, "w")
        file1.write(text)
        file1.close()

I then passed those variables into my 'write' approute. This is what it looks like:

    def write():
        form = NameForm()
            name = form.name.data
            review = form.review.data
            author = form.author.data
            title = form.title.data
            writetofile(name, review, author, title)
        return render_template('write.html',
            form = form, write_active="active")

Basically "if form.validate_on_submit:", validates on submit (passes the validation) then the variables from the class are passed into the "writetofile" function, where the writetofile function is passed. I haven't however created an alternative as to what happens if the class does *not* validate on submit, or a way to acknowledge whether or not the file has been sucessfully uploaded.

**15/11/16**

The files kept saving to the cwd (current working directory) instead of my /reviews folder. 

This is a picture of the files going into the cwd: http://i.imgur.com/neHflFh.png

So after spending an hour or so searching the internet, I re wrote the "writetofile" function so it writes the files straight into the reviews folder.

This is what my code looked like after I changed it:

    def writetofile (name, review, author, title):    
        text="name: {}, \nreview: {}, \nauthor: {}, \ntitle: {}".format(name, review, author, title)  
        save_path = '/home/pi/Desktop/foldera/reviews'    
        filename="{}_{}_{}".format(author, title, name)    
        completename = os.path.join(save_path, filename+".txt")    
        file1 = open(completename, "w")    
        file1.write(text)    
        file1.close()    

The path in which the files are saved is now hard coded into the filename.

This is a picture of the reviews going into the review folder: http://imgur.com/XT4Uviy

I decided that I wanted there to be some sort of confirmation for the user if they have either failed the validation, or have submitted a successful review. I decided to use the "flash" command for this.

Here is an example of the banner confirming that the user has submitted a review:  http://imgur.com/jjvjOiv

Here is the updated write function, showing the code I used to show the notification banner:

    form = NameForm()
    if form.validate_on_submit():
        name = form.name.data
        review = form.review.data
        author = form.author.data
        title = form.title.data
        writetofile(name, review, author, title)
        flash('Your review has been submitted.')
        return render_template('write.html',
            form = form, write_active="active")
    else:
        return render_template('write.html',
            form = form, write_active="active")
        flash('You need to write something in all of the boxes.')

Here is a copy of the original Vi code so you can see the "app.route" and parameter passing at the top: http://imgur.com/q6jb4Yc

**3/12/16**

Today I decided that I was going to do the "browse" and "recall" parts of the program. So namely do the part where users would be able to view a list of Reviews, and select which one they wanted to view and recall it.

I created two new app.routes, 'browse" and '/read/<filename>'). These would be the browse and recall routes respectively.

For the 'browse' approute I wrote this code:

@app.route('/browse')
def browse():

    filenames=['name_title_author.txt']
    path='/home/pi/Desktop/foldera/reviews'
    for filename in os.listdir(path):
        print(filename)	
	filenames.append(filename)
    reviews=[]
    for filename in filenames:
	print(filename)
	prefix=filename.split('.',1)[0]
	print(prefix)
	(name,title,author)=prefix.split('_',3)
	
        displayname="{} {} {}".format(title, author, name)
	url="read/{}".format(filename)
	review={'url':url, 'displayname': displayname}
	print(review)
	reviews.append(review)
    return render_template('browse.html', browse_active="active", reviews=reviews)

The path to the reviews folder is '/home/pi/Desktop/foldera/reviews'. 

I then call a for loop where the program lists the contents of the 'reviews' folder and prints them for the user to see. This can be seen here:

The format of 'name_title_'author' is then appended to each of the reviews (hence the loop).

I wanted to separate'name_title_author.txt' and isolate the variables by splitting it so I would have the 'name' 'title' and 'author' individually. The following code does this:

    for filename in filenames:
        print(filename)
        prefix=filename.split('.',1)[0]
        print(prefix)
        (name,title,author)=prefix.split('_',3)

I started by splitting 'name_title_author' from '.txt'. I did this using "prefix.split". I initially split 'name_title_author' from '.txt' and discarded '.txt'. I did this by splitting the string **once** at the first instance of a '.' into two parts (hence the 1). I was then left with 'name_author_txt' and split it using 
  
    (name,title,author)=prefix.split('_',3)

I split the string at each of the instances of '_', three times (hence the three) into three parts (name,title,author). I had now successfully separated the variables from each other and isolated them!

*hooray*

I then went about creating the link, so when one clicked on one of the reviews (as shown above in the image above) it would take them to a page that would have the review on it. I did this using this code:
   
    displayname="{} {} {}".format(title, author, name)
    url="read/{}".format(filename)
    review={'url':url, 'displayname': displayname}
    print(review)
    reviews.append(review)

'{}' is a placeholder for a variable outside of the statement. So 

    displayname="{} {} {}".format(title, author, name)

Puts the variables 'title, author, name' into a statement contained in displayname in the format displayed. So essentially '{} {} {}' in displayname is a placeholder for 

    "title author name"

Which is in turn a placeholder for whatever is inside of the variables, for example

    "Harry Potter JK Rowling Sam Yelland"

The URL is then saved as 

    "read/{}".format(filename) 

so whatever the filename is will be the name of the URL, as can be seen here:

So now that the URL has been created, we need to be able to navigate to it. This is what

    review={'url':url, 'displayname': displayname}
    print(review)
    reviews.append(review)

does. The 'review' is what appears on the screen (the list). What we see is the displayname. It is also a link, so when you click on it it sends you to the correct url. So basically it appears to be the displayname but when you click on it it sends you to a specific URL. 

The 'read' app.route looks like this:

    @app.route('/read/<filename>')
    def read(filename):
        prefix=filename.split('.',1)[0]
        (name,title,author)=prefix.split('_',3)
        read_path = '/home/pi/Desktop/foldera/reviews'
        completename = os.path.join(read_path, filename)
        file1 = open(completename, "r")
        review=file1.read()
        file1.close()

        return render_template('read.html, review=review, name=name, author=author)

'read_path' is the variable containing the path to the reviews so the program knows where they are and can access them.

'completename' is the 'filename' and the 'read_path' combined. I used os.path.join (joining a path to a string).

Essentially what happens is when a user clicks on a review the program takes a note of the name of the review, then goes into the 'read_path' and finds the matching review and returns it. The review a user chooses is stored in 'filename' which is then accessed by searching for 'filename' in the 'read_path'.

    file1 = open(completename, "r")
    review=file1.read()
    file1.close()

Completename is then opened for reading (hence the '"r"', not a 'w' as seen in the "writetofile" function") by accessing the filepath. The review is then opened for reading, presented and then the file is closed again. This is a picture of the read function in action:





