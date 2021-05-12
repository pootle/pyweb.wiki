When the application requires only one or a few web pages, my preferred way of generating html is to use python's built-in format.

This provides powerful and consistent functionality without the need to learn new tools / languages / syntax.

## Handling page requests
When the user goes to the application's website root page (i.e. the url without a `/xxxx` on the end - like `192.168.1.37:8000`, Flask receives the request.

In the application's main module (the one set in the environment variable - `export FLASK_APP=tut1.py`), there will typically be:

    app = web_tut1()                          # initialises the application and places it in the variable app

and later:

    @app.route('/')                           # 'app' is an instance of the app's class already setup. When
                                              # the path (the part after the '/') is empty, flask will call
                                              # the function declared after this 'decorator'
    def redir():                              # Here is the function Flask calls (there are no parameters)
        return redirect(url_for('index'))     # and this returns a signpost that tells (Flask to tell)
                                              # the web browser to go somewhere else -
                                              # in this case to set the 'path' to 'index'
(decorators are part of the python language - [the gory detail is here](https://en.wikipedia.org/wiki/Python_syntax_and_semantics#Decorators))

This is followed by :

    @app.route('/index')                      # This tells Flask to call the following function when the path is `index`
    def index():                              # And here is the function....
        with open('templates/index.html', 'r') as tfile:
                                              # use python's context management to open the file `templates/index.html`
            return tfile.read().format(app=app)
                                              # read the file into a string and then format it
                                              # passing the application instance as the only parameter
## Generating the web page html
### inserting variable values in the web page
There are excellent explanations of python's format ([like here](https://pyformat.info/)), here is just a brief overview of part of it.

format looks for pairs of `{}` and expects everything between the braces to tell it how to create a string that will replace the `{...}`.
Inside the `{}` there will be first be a variable, then optionally a `:` followed by an definition of how to convert the variable to a string.

The first part is basically python syntax - in this case it will always start with `app`. So `app.rcount` refers to the app object's rcount attribute. This also works for dict by using `[]`. So for example `app.planets[mars].volcanoes[mons].height`:
* select the variable `height`
* from the object `mons`
* from the dict `volcanoes` 
* from the object `mars` 
* from the dict `planets` in the application.

(Note that strictly anything that maps / indexes can be used in place of dicts). This is _almost_ the same as would be used in straight python to access the variable (`app.planets["mars"].volcanoes["mons"]`
### drop down lists
The class webify has an extra tweak to python's standard format handling to make it easy to include drop down lists in the web page, and to 
set the current value of a var as the currently selected value in the drop down list.

Say our application has am attribute `time_of_day` that can take the values `'morning', 'afternoon', 'evening', 'night'`. Instead of using `{app.time_of_day}`, use the special syntax `{app:time_of_daysel}`. After the `:` the attribute name has `sel` appended. This triggers the tweak code to handle this in a special way:

It expects to find an attribute `time_of_day_LIST` which will be a dict with 1 or 2 entries. 
* If there is only 1 key it will be `values` which is the list shown to the user and used by the application. 
* An optional second key `display` can be used, in which case the user sees the entries in `display` while the application sees the entries in `values`

## setting up input fields to automatically update application attributes
