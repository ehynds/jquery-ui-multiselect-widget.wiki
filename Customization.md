### HTML In Button Label
Do you want to put HTML in your button label? You can! Just remember that this opens you up to XSS vulnerabilities.

By overriding the `_setButtonValue` method of the widget you can allow HTML in all the multiselect widgets on your page. For example:

    $( "#foo" ).multiselect().data( "echMultiselect" )._setButtonValue = function( value ) {
       this.buttonlabel.html( value );
    };

The parameter `value` being passed in contains the text being updated.


### Images in the Drop down
You can have images in the menu next to the checkbox for each option by adding the attribute `data-image-src` to any options that you would like to contain an image. The image will appear to the right of the checkbox for that option.

### Custom Link Icons, Link Text, or Link Title Text
The linkInfo option is intended to enable a high degree of customization of the icons and text used for links in the header and button.

Refer to the linkDefaults object in the widget code for the overall object structure.  However, keep in mind that you do not need to provide a complete object for the linkInfo option.  You only need to provide the object properties that should be replaced in the linkDefaults object.  Additionally, you can specify link customizations to be used by all widget instances by using `$.ech.multiselect.prototype.options.linkInfo =` _(your customizations)_

Thus the following are possibilities:

_Example with custom link text and titles:_

    var linkText = {
                checkAll: {text: 'All', title: 'Check All foos'},
                uncheckAll: {text: 'None', title: 'Un-check All foos'}
            };
    $( "#foo" ).multiselect({ linkInfo: linkText});


_Example with Font Awesome icons:   (Assuming you have Font Awesome loaded.)_

    var faIcons = {
                checkAll: {icon: '<i class="fa fa-check-square-o" aria-hidden="true"></i>'},
                uncheckAll: {icon: '<i class="fa fa-square-o" aria-hidden="true"></i>'}
            };
    $( "#foo" ).multiselect({ linkInfo: faIcons});

