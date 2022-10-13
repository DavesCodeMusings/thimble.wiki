# Welcome to the Thimble wiki!
Here you will find a step by step guide to using the Thimble web framework to add a REST API to your MicroPython projects.

# Getting Started
You'll need a microcontroller running MicroPython and you'll need to have it configured to access your wifi network. There are plenty of examples on the web covering how to do that. You can also have a look at the [boot.py](https://github.com/DavesCodeMusings/esp/blob/main/lolin32oled/boot.py) I use on my ESP32.

Once you're booting and connected to wifi, you'll need a copy of [thimble.py](https://github.com/DavesCodeMusings/thimble/blob/main/thimble.py). It can go in the /lib directory or directly in the root of your flash storage.

Now you're ready to start using Thimble.

# Creating a Simple Example
Hello World! It's everybody's favorite. Here's how you do it with Thimble:

```
from thimble import Thimble

app = Thimble(default_content_type='application/json')

@app.route('/')
def say_hello(req):
    return 'Hello World!'

app.run()
```

Save the code above as main.py and reboot your microcontroller. You should see something like this when Thimble starts up:

```
Listening on 0.0.0.0:80
```

0.0.0.0 represents the default interface and :80 indicates the port.

All you have to do is point your web browser to the IP address of your microcontroller. In your browser, you should see Hello World! displayed.

# Creating Additional Routes
Thimble works on the concept of linking functions to routes. If you've ever written an app with Python Flask or NodeJS Express, you should be familiar with the concept. If not, don't worry, it's not hard.

You can think of a route as a url. In the Hello World example, there's only one route for / (or the root). Let's add a route to say "Hello Cleveland" in addition to "Hello World".

The code in main.py becomes this:

```
from thimble import Thimble

app = Thimble(default_content_type='application/json')

@app.route('/')
def say_hello(req):
    return 'Hello World!'

@app.route('/cleveland')
def say_hello_cleveland(req):
    return 'Hello Cleveland!'

app.run()
```

Notice what was added:

```
@app.route('/cleveland')
def say_hello_cleveland(req):
    return 'Hello Cleveland!'
```

Let's take a closer look, line by line, to understand what's going on.

At the top, we have `@app.route('/cleveland')`. The technical term for this is "function decorator". Just think of it as the way to tell Thimble the URL path that will trigger your function. There's a little more to it, but we'll get to that in the next section.

The next line, `def say_hello_cleveland(req):` , defines the function. You're probably already familiar with this if you've been using Python for more than five minutes.

What's important to note here is the parameter `req` that gets passed to the function. This is how Thimble communicates the details of the HTTP request to your function. Like the example above, you don't have to use it, but you do have to include it. Otherwise, you're going to get an error.

The last line, `return 'Hello Cleveland!'` is the body of the response to the HTTP request. Thimble takes care of the HTTP status code and headers, but it's up to your function to supply the body of the reply. In this case, it's just a simple "Hello Cleveland!"

Try it out with a browser or REST API client.

