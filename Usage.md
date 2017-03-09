# Usage
Original documentation can be found [here](http://www.erichynds.com/blog/jquery-ui-multiselect-widget)  
Demos can be found [here](http://www.erichynds.com/examples/jquery-ui-multiselect-widget/demos/)

### Requirements
* jQuery 1.4.2+
* jQuery UI 1.11 widget factory and effects (if you'd like to use them)
* A jQuery UI theme
* This widget: jquery.multiselect.js
* The CSS file: jquery.multiselect.css

### The Basics

Construct a standard multiple select box. The `multiple` attribute is required:

    <select id="example" name="example" multiple="multiple">
    <option value="1">Option 1</option>
    <option value="2">Option 2</option>
    <option value="3">Option 3</option>
    <option value="4">Option 4</option>
    <option value="5">Option 5</option>
    </select>

Once the document is ready, initialize the widget on the select box:  

    $(document).ready(function(){
       $("#example").multiselect();
    });

### Filter Plugin

A filtering widget is available which, once initialized on a multiselect instance, will insert a text box inside the widget header. Typing in the input will filter rows and return matches in real time. To view a demo, download, or read the documentation, head to the [demo page.](http://www.erichynds.com/examples/jquery-ui-multiselect-widget/demos/index.htm#filter)

    $("select").multiselect().multiselectfilter();
