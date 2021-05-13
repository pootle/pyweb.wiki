Html input fields can be setup to update application variables. This means that whenever the user changes the value of the field on the web page (and 'leaves' the field) the new value is immediately sent to the Flask, and then a variable (strictly speaking an attribute) is updated.

If the application needs to take action when the value changes, then it can use `@property.setter` to call a function when this happens.

## simple input fields
    <input value="{app.number_A:7.3f}" onchange="field_update(this, 'float')" 
     id="number_A" autocomplete="off" style="width: 7em;" />

1. It is an input field with the default type (string). It is easier to use string even for numbers as more meaning error handling can be included - for example if user enters `7.2.3` in a float field.
2. `value` The initial value on the web page is set from the application class' attribute `number_A`. This means that if the user refreshes the page, it displays the current value. It is formatted as a floating point number with 7 digits, 3 after the decimal point.
3. `onchange` is set to call the js function field_update (a standard function in pymon.js - part of this library). There are 2 parameters:
   1. the html field (this) - used to temporarily disable the field while the update takes place, then re-enable afterwards.
   2. the type of field - used to convert the characters in the field to the appropriate type for the attribute.
4. `id` The id of the field (it's html unique identifier on the web page) must be the same as the attribute name in the applications class.
5. `autocomplete="off"`. Some web browsers will use the last value they saw on this field of the web page to override the value by default. This setting prevents the value being changed.
6. `style="width: 7em;"` By default input fields are quite long, this just sets the field size. Change as appropriate

## drop down (select) fields
This approach can also be used with drop down menus, although some extra parts are needed in this case. This example also shows the use of a setter to intercept the update to provide added functionality - in this example, setting the rotation applied to a camera image.

First here are the code snippets used in the application code:

`self._cam_rotation = tempcam.rotation`  Initialise a variable to the current camera's setting. Because the physical camera may not be 'open' all the time, we hold the value in the application class. Note the `_` prefix


`self.cam_rotation_LIST = {'values': (0, 90, 180, 270), 'display': ('0', '90', '180', '270')}`.
`self.cam_rotation_LIST = {'values': (0, 90, 180, 270), 'display': ('0', '90', '180', '270')}`. For drop down menus (html `select` fields) use the attribute's name _ `_LIST` to hold a small dict the defines the application values (integers) and the values shown to the user (strings) in 2 matching lists.

    @property
    def cam_rotation(self):
        return self._cam_rotation
This sets up a function that is automatically called when the attribute `cam_rotation` is read. It just returns the internal value held in `_cam_rotation`

    @cam_rotation.setter
    def cam_rotation(self, val):
        if not self.picam is None:
            self.picam.rotation = val
        self._cam_rotation = val
This sets up a function that is automatically called when the attribute `cam_rotation` is written. The standard code in `flaskextras.py` will already have made sure the value is valid usind the dict in `self.cam_rotation_LIST`. If the camera is running, it updates the camera live. It always also updates the local value held in `self._cam_rotation`

Now here is the html:
    <select id="cam_rotation" onchange="field_update(this, 'sel')" style="width:8pc;" >{app:cam_rotationsel}</select>
1. Use an html `select` tag
2. `id="cam_rotation"` set the id to the name of the attribute used with `@property` and `@property setter`.
3. `onchange="field_update(this, 'sel')"` similar to the simple input fields, we call `field_update` onchange, but use the type `sel` so the code in flaskextras.py knows what to do.
4. `style="width:8pc;"` sets the field width to a size consistent with other fields.
5. `{app:cam_rotationsel}` For select fields a set of `option` tags is needed and 1 should have `selected` set so the drop down shows the current value. The content of this field starts with `app` - the standard name used to reference the application's class instance. After the `:` is the name of the attribute with `sel` appended. (This triggers the special version of `__format__` in `flaskextras.webify` to use the current value of the attribute and its assocated `_LIST` attribute to generate the appropriate html)