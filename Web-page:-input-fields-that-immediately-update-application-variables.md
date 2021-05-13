Html input fields can be setup to update application variables. This means that whenever the user changes the value of the field on the web page (and 'leaves' the field) the new value is immediately sent to the Flask, and then a variable (strictly speaking an attribute) is updated.

If the application needs to take action when the value changes, then it can use `@property.setter` to call a function when this happens.

Here is a simple example:
    <input value="{app.number_A:7.3f}" onchange="field_update(this, 'float')" id="number_A" autocomplete="off" style="width: 7em;" />

1. It is an input field with the default type (string). It is easier to use string even for numbers as more meaning error handling can be included - for example if user enters `7.2.3` in a float field.
2. The initial value on the web page is set from the application class' attribute `number_A`. This means that if the user refreshes the page, it displays the current value. It is formatted as a floating point number with 7 digits, 3 after the decimal point.
3. onchange is set to call the js function field_update (a standard function in pymon.js - part of this library). There are 2 parameters: