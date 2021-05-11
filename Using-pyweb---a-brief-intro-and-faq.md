This is a semi organised set of pages describing various aspects of pyweb and how to use it.
## Use cases
I wanted a simple way to use any web browser as the gui into Python apps that control hardware on Raspberry Pi's.

Using a web browser front end means the app can be controlled from a phone, pc or tablet on the local network. It can also be run an the Raspberry Pi with the app of course, but I mostly use mine headless. Also it gives access to a very rich set of (mostly js) tools to do smart things like dynamically updated graphs.

There is no real security included here. These front ends are intended just for use on a local, reasonably secure, network.
## Rationale
Most of the real work is done by Flask. There is also some js code (to run in the browser) and associated Python code that means individual fields on the web page can be updated by the app without reloading the page, and likewise fields on the web page can be updated by the user which are immediately passed to app. This includes using buttons on the web page to run methods in the app. This latter is a bit AJAX like, but using js fetch with some home rolled code provides a clean interface with Python.

It is also setup to generate html using Python's str.format functionality rather than a full blown templating system with it's own syntax / language as for this type of use the extra complexity of a templating system did not (for me) justify the learning curve. It does not preclude use of a templating system.
