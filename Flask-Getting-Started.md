# FLASK

![Course Intro Image](https://github.com/Sciederrick/python-edu/blob/main/flask-intro.png)

Flask, the micro-framework for Python, was developed by Armin Ronacher and was first released in April 2010. It emerged as a lightweight solution that integrates the Werkzeug WSGI toolkit and the Jinja2 template engine, allowing developers to create web applications with minimal dependencies on external libraries[1](https://kinsta.com/blog/flask-vs-django/)[2](https://www.intellectsoft.net/blog/flask-vs-django/)[5](https://hackr.io/blog/flask-vs-django). Flask's design philosophy emphasizes simplicity and flexibility, making it particularly appealing for small to medium-sized applications.

The founder, on the Real Python Podcast, still sees it as a shipping tool. Helping developers focus on creativity and let Flask focus on the runtime.

--------------------------------------------------------------------------------------------------------------------------------------------

- [Installation instructions](https://flask.palletsprojects.com/en/3.0.x/installation/)
- [Use dotenv for easier env management](https://flask.palletsprojects.com/en/3.0.x/cli/#dotenv)
- [Quickstart](https://flask.palletsprojects.com/en/3.0.x/quickstart/)

```Python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return __name__
```

- What does `__name__` resolve to? 
- What URL should trigger our function `hello_world`?

-----------------------------------------------------------------

```Bash
flask run --app <module> --debug
```

- If the name is `app.py` or `wsgi.py` you don't have to use `--app`
- Use `--debug` options for an interactive debugger and reloader

------------------------------------------------------------------

```Bash
pip install python-dotenv
```

Will save you time. You won't have to define environment variables every time you start your app like so:

```Bash
export FLASK_RUN_PORT=8000
flask run
```

--------------------------------------------------------------------

[Deploying to production](https://flask.palletsprojects.com/en/3.0.x/deploying/)

In production, use a dedicated WSGI server or hosting platform. The development 
environment running the built-in server is not designed to be secure, stable or
efficient.

A WSGI server converts incoming HTTP requests to the standard WSGI environ, and
converting outgoing WSGI responses to HTTP responses.

WSGI servers have HTTP built-in but dedicated HTTP server are safer, more efficient
and capable. I recommend an HTTP server in front of the WSGI server ("reverse proxy").

[Gunicorn](https://flask.palletsprojects.com/en/3.0.x/deploying/gunicorn/)

**HTML ESCAPING**

```Python
from markupsafe import escape

@app.route("/<name>")
def hello(name):
    return f"Hello, {escape(name)}!"
```

If a user managed to submit the name `<script>alert("bad")</script>`, escaping 
causes it to be rendered as text, rather than running the script in the user’s 
browser.

**Routing**

```Python
@app.route('/')
def index():
    return 'Index Page'

@app.route('/hello')
def hello():
    return 'Hello, World'
```

**Variable Rules**

```Python
from markupsafe import escape

@app.route('/user/<username>')
def show_user_profile(username):
    # show the user profile for that user
    return f'User {escape(username)}'

@app.route('/post/<int:post_id>')
def show_post(post_id):
    # show the post with the given id, the id is an integer
    return f'Post {post_id}'

@app.route('/path/<path:subpath>')
def show_subpath(subpath):
    # show the subpath after /path/
    return f'Subpath {escape(subpath)}'
```

Converter types:

`string` | (default) accepts any text without a slash
`int`    | accepts positive integers
`float`  | accepts positive floating point values
`path`   | like `string` but also accepts slashes
`uuid`   | accepts UUID strings

**Unique URLs / Redirection Behavior**

```Python
# Accessing `/hello/` will lead to error 404
# `/hello/` in this case is treated as another resource
# This feature helps search engines avoid indexing the same page twice
@app.route("/hello")
def hello():
    return "<h1>hello</h1>"
```

```Python
# Accessing `/hello` works fine but Flask will redirect to `/hello/`
@app.route("/hello/")
def hello():
    return "<h1>hello</h1>"
```

To turn off strict slashes
```Python
@app.route("/hello", strict_slashes=False)
def hello():
    return "<h1>hello</h1>"
```

Or

```Python
app.url_map.strict_slashes = False
```

**URL Building**
