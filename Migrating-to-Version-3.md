Version 3 of the multiselect widget is intended to keep the best parts of the past versions while making improvements and adding useful features.

Key things to keep in mind:

1.  The CSS files now land in their own sub-folder.  If you have been using prior versions of the widget, you will very likely need to change your file paths for the CSS files.

2.  The names and usage of a number of options have changed.  In most cases, the name changes were intended to make it clearer what the options were actually for.  Option usage was changed where it made sense to combine option values or to keep the number of options from endlessly increasing.

3.  Additionally, there have been a number of new options added.

The purpose of this wiki is not to comprehensively describe each option in Version 3--instead, we are just pointing out where there are changes.  The other wikis that describe the options will be updated to reflect the new options and usage.

1.  Eliminated options
 a. `multiple` - The widget now directly references whether the multiple option is set on the underlying native select.
 b. `minWidth` - This option has been replaced by the buttonWidth option, since essentially minWidth was setting the button width in the past.
 c. `checkAllText` - The linkInfo option is now used for configuring all link text and icons.
 d. `uncheckAllText` - The linkInfo option is now used for configuring all link text and icons.
 e. `closeIcon` - The linkInfo option is now used for configuring all link text and icons.
 f. `showCheckAll` - Specifying the display and order of header links is now done with the header option.
 g. `showUncheckAll` - Specifying the display and order of header links is now done with the header option.

2.  Renamed Options
 a. `height`- Renamed as `menuHeight`.
 b. `show` - Renamed as `openEffect`.
 c. `hide` - Renamed as `closeEffect`.

3.  New Option Usage
 


