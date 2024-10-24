# FLASK

![Course Intro Image](https://github.com/Sciederrick/python-edu/blob/main/flask-intro.png)

▶︎ •၊၊||၊|။|||| | [10 years of Flask](https://www.youtube.com/watch?v=saW18UvYLQg&ab_channel=RealPython)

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

Use `url_for()` instead of hard-coding URLs into the template because:
- Its descriptive
- You can change URLs without needing to manually change hard-coded URLs.
- URL building handles escaping of special characters transparently.
- It handles relative paths for you

```Python
from flask import url_for

@app.route('/')
def index():
    return 'index'

@app.route('/login')
def login():
    return 'login'

@app.route('/user/<username>')
def profile(username):
    return f'{username}\'s profile'

with app.test_request_context():
    print(url_for('index'))
    print(url_for('login'))
    print(url_for('login', next='/'))
    print(url_for('profile', username='John Doe'))
```

**HTTP Methods**

By default, a route only answers to GET requests.

```Python
from flask import request

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        return do_the_login()
    else:
        return show_the_login_form()
```

You can also separate views for different methods into different functions.

```Python
@app.get('/login')
def login_get():
    return show_the_login_form()

@app.post('/login')
def login_post():
    return do_the_login()
```

**Static Files**

Create a folder called `static` in your package or next to your module and 
it will be available at /static on the application.

To generate URLs for static files, use special `static` endpoint name.

```Python
url_for('static', filename='style.css')
```

The file has to be stored on the filesystem as `static/style.css`

**Rendering Templates**

Generating HTML from within Python is not fun, and actually pretty cumbersome because you have to do the HTML escaping on your own to keep the application secure. 
Flask configures [Jinja2](https://palletsprojects.com/projects/jinja/) template engine for you automatically.

Flask will look for templates in a special `templates` folder.
*Module:*
/application.py
/templates
    /hello.html

*Package*
/application
    /__init__.py
    /templates
        /hello.html

```Python
from flask import render_template

@app.route('/hello/')
@app.route('/hello/<name>')
def hello(name=None):
    return render_template('hello.html', person=name)
```

```HTML
<!doctype html>
<title>Hello from Flask</title>
{% if person %}
  <h1>Hello {{ person }}!</h1>
{% else %}
  <h1>Hello, World!</h1>
{% endif %}
```

- Use `render_template` to render templates
- Use [template inheritance](https://flask.palletsprojects.com/en/3.0.x/patterns/templateinheritance/) to build a base "skeleton" template that contains
common elements of your site
- Templates have access to:
    - [config](https://flask.palletsprojects.com/en/3.0.x/api/#flask.Flask.config)
    - [request](https://flask.palletsprojects.com/en/3.0.x/api/#flask.request)
    - [session](https://flask.palletsprojects.com/en/3.0.x/api/#flask.session)
    - [g](https://flask.palletsprojects.com/en/3.0.x/api/#flask.g)
    - [url_for()](https://flask.palletsprojects.com/en/3.0.x/api/#flask.url_for)
    - [get_flashed_messages()](https://flask.palletsprojects.com/en/3.0.x/api/#flask.get_flashed_messages)
- Templates are automatically escaped

```Python
from markupsafe import Markup
# Mark HTML safe (do not escape)
Markup('<strong>Hello %s!</strong>') % '<blink>hacker</blink>'
# Escape
Markup.escape('<blink>hacker</blink>')
# strip HTML tags
Markup('<em>Marked up</em> &raquo; HTML').striptags()
```

**Request Object**

```Python
from flask import request

@app.route('/login', methods=['POST', 'GET'])
def login():
    error = None
    if request.method == 'POST':
        if valid_login(request.form['username'],
                       request.form['password']):
            return log_the_user_in(request.form['username'])
        else:
            error = 'Invalid username/password'
    # the code below is executed if the request method
    # was GET or the credentials were invalid
    return render_template('login.html', error=error)
```

Accessing parameters
```Python
searchword = request.args.get('key', '')
```

**File Uploads**

A `<form>` is marked with `enctype=multipart/form-data` and `<input type=file>` 
is placed in that form then:

```Python
from werkzeug.utils import secure_filename

@app.route('/upload', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        file = request.files['the_file']
        file.save(f"/var/www/uploads/{secure_filename(file.filename)}")
        
```

**Cookies**

*Reading cookies:*
```Python
from flask import request

@app.route('/')
def index():
    username = request.cookies.get('username')
    # use cookies.get(key) instead of cookies[key] to not get a
    # KeyError if the cookie is missing.
```

*Storing cookies:*
```Python
from flask import make_response

@app.route('/')
def index():
    resp = make_response(render_template(...))
    resp.set_cookie('username', 'the username')
    return resp
```

**Redirects and Errors**

```Python
from flask import abort, redirect, url_for

@app.route('/')
def index():
    return redirect(url_for('login'))

@app.route('/login')
def login():
    abort(401)
    this_is_never_executed()
```

Customizing an error page:

```Python
from flask import render_template

@app.errorhandler(404)
def page_not_found(error):
    return render_template('page_not_found.html'), 404
```

**How Flask handles responses**

- Return value from a view function (*function tied to a route*) is automatically converted into a response object.
- If a string, a `string` as response body with `200 OK` status and `text/html` mimetype
- If a dict or list, response object is created using `jsonify()`
- If a tuple, it has to be in the form:
    - `(response, status)`
    - `(response, headers)`
    - `(response, status, headers)`
- If an iterator or generator returning strings or bytes, its treated as a streaming response.

To modify the reponse object, use `make_response()`

```Python
from flask import make_response

@app.errorhandler(404)
def not_found(error):
    resp = make_response(render_template('error.html'), 404)
    resp.headers['X-Something'] = 'A value'
    return resp
```

**Sessions**

- Allows you to store information from one request to the next.
- Implemented on top of cookies and signs the cookies cryptographically (*secure*)
- To use sessions, you have to set a secret key.

```Python
from flask import session

# Set the secret key to some random bytes. Keep this really secret!
app.secret_key = b'_5#y2L"F4Q8z\n\xec]/'

@app.route('/')
def index():
    if 'username' in session:
        return f'Logged in as {session["username"]}'
    return 'You are not logged in'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        session['username'] = request.form['username']
        return redirect(url_for('index'))
    return '''
        <form method="post">
            <p><input type=text name=username>
            <p><input type=submit value=Login>
        </form>
    '''

@app.route('/logout')
def logout():
    # remove the username from the session if it's there
    session.pop('username', None)
    return redirect(url_for('index'))
```

To quickly generate a value for `Flask.secret_key(or SECRET_KEY)`

```bash
python -c 'import secrets; print(secrets.token_hex())'
```

**Message Flashing**

- Use `flash()` to flash a message. (for user feedback)
- Use `get_flashed_messages()` to get hold of the messages.

