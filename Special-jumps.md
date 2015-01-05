[Jump attributes](XML-specification#jump) are conventionally used in order to manipulate the control flow of a data collection project, so that the user may visit various fields within a form out of their usual sequence. However, Sapelli also supports a set of "special jumps" which enact more unusual behaviour and require further explanation.

All special jumps are prefixed by an underscore and written in capital letters (to differentiate them visually from regular field IDs). There are five special jumps in total:

* `_LOOPPROJ` - clear all data for the current form (remember that a project contains one or more forms and thus data collected within other forms will be preserved) and start the project again from the beginning
* `_EXITAPP` - clear all data for the current form and close the Sapelli data collection application
* `_LOOPFORM` - clear all data for this form and start it again from the beginning
* `_PREVFORM` - clear all data for this form and return to the previous form
* `_NEXTFORM` - clear all data for this form and move to the next form

By default, executing any of these jumps will cause the user's progress in the current form to be discarded. If the desire is to save the user's progress before the jump is executed, this must be specified by prefixing each jump keyword with `SAVE+`. For example, `_SAVE+LOOPFORM` describes a jump that first saves the user's submission for this form, and then begins the form again with all data cleared.