Each project is a zip file – renamed to have a .sapelli extension – containing an XML file called PROJECT.xml which defines the structure of the project, as well as the pictorial icons (img folder) and sounds (snd folder) that are used in the user interface. 

Decision trees are built by nesting &lt;Choice&gt; nodes, where the outermost node represents the first decision that must be made. Users navigate the decision space by repeatedly selecting a child node until they reach a leaf node, which represents a final selected value. This hierarchic description makes the structure of the decision space immediately apparent by looking at the XML code. Sapelli also supports conventional 
textual forms — containing widgets like checkboxes, text fields, etc. In order to avoid repetition, "jumps" to another branch of the same decision tree are supported. Capturing of photos, audio recordings and location (with GPS coordinates) can easily be enabled by adding the corresponding XML tag.

Download our [Example Project](https://www.ucl.ac.uk/excites/software/sapelli/Transport_Demo_v2.0.excites) and its [decision tree](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/XML%20format/Examples/transport_XML.pdf?raw=true) documentation.

<img src="https://raw.githubusercontent.com/ExCiteS/Sapelli/master/Documentation/XML%20format/XML%20diagram.png"  width="400px" align="right"/>

### XML Reference (version 2)
**Subject to change until final Sapelli v2.0 release**

Listed below are the valid elements that can comprise a Sapelli project, with the intention that they be nested in the XML project file in the arrangement illustrated in the diagram on the right. Clicking any of the following  elements will present a more detailed description of that element and a list of valid attributes that the project designer may wish to set on that element.


[&lt;SapelliCollectorProject&gt;](#SapelliCollectorProject) - container for any Sapelli project

- [&lt;Configuration&gt;](#Configuration) - container for project preferences
  - [&lt;Logging&gt;](#Logging) - logging-related preferences
  - [&lt;Transmission&gt;](#Transmission) - transmission-related preferences
    - [&lt;DropboxUpload&gt;](#DropboxUpload) - configure record upload through Dropbox
    - [&lt;HTTPUpload&gt;](#HTTPUpload) - configure record upload through HTTP
    - [&lt;SMSUpload&gt;](#SMSUpload) - configure record upload through SMS
    - [&lt;Encryption&gt;](#Encryption) - settings for encrypting transmissions
- [&lt;Form&gt;](#Form) - container for a single data collection form within a project 
  - [_Fields_](#Fields) - abstract notion which allows a particular piece of data to be collected within a form
    - [&lt;Page&gt;](#Page) - field which allows multiple sub-fields to be displayed together on a page
    - [&lt;Choice&gt;](#Choice) field which allows the collection of a user's "choice" from a set of options
    - [&lt;Location&gt;](#Location) - field which captures the device's location
    - [&lt;Orientation&gt;](#Orientation) - field which captures the device's orientation
    - [_Media fields_](#Media) - abstract notion of a field which can collect one or more media attachments
      - [&lt;Audio&gt;](#Audio) - media field which captures audio recordings
      - [&lt;Photo&gt;](#Photo) - media field which captures photos
      - [&lt;Video&gt;](#Video) - media field which captures video recordings
    - [&lt;Button&gt;](#Button) - field which represents a button the user can press /?
    - [&lt;Label&gt;](#Label) - field which represents a non-interactive text label /?
    - [&lt;Text&gt;](#Text) - field which allows a string of text to be captured
    - [&lt;Check&gt;](#Check) - field which represents a 'true'/'false' check box the user can check
    - [&lt;List&gt;](#List) - /?
      - [&lt;Item&gt;](#Item) - /?
    - [&lt;Multilist&gt;](#Multilist) - /?



<br/><br/><br/>


<a name="SapelliCollectorProject"></a>
### &lt;SapelliCollectorProject&gt;
The container for all of the project's content. Nothing should be written before or after this element.

| Attribute  | Required | Values                     | Default Value | Explanation                     |
| -----------|----------| -------------------------- |---------------|---------------------------------|
| id         | Yes      | Unsigned Integers (24 bit) | n/a           | ID for recognising this project |
| name       | Yes      | Any String                 | n/a           | Human-readable name of this project |
| format     | No       | Unsigned Integers          | 2             | Sapelli application version for which this project was created /? |
| variant    | No       | Any String                 | null          | /? |
| version    | No       | Any String                 | 0             | Version number of this project |
| startForm  | No       | Any String (id of a Form)  | (first form)  | The first form (of those specified in the project XML file) to be displayed to the user. If this attribute is not present then the first form will be displayed by default |


<a name="Configuration"></a>
### &lt;Configuration&gt;
This element contains the project's configuration settings for various aspects of the Sapelli application. Since each of its children declares settings specific to a different aspect of the application, it does not itself have any attributes.

<a name="Logging"></a>
### &lt;Logging&gt;

This element contains settings for how the application's execution of the project should be logged.

| Attribute  | Required | Values      | Default Value | Explanation |
| -----------|----------| ----------- |---------------|-------------|
| enabled    | No       | true, false | true          | Whether or not log messages should be recorded when the application executes this project |

<a name="Transmission"></a>
### &lt;Transmission&gt;
This element contains project preferences related to how completed records should be transmitted. It does not itself have any attributes.

<a name="DropboxUpload"></a>
### &lt;DropboxUpload&gt;
| Attribute       | Required | Values      | Default Value |
| ----------------|----------| ----------- |---------------|
| enabled         | No       | true, false | false         |
| allowMobileData | No       | true, false | false         |
| allowRoaming    | No       | true, false | false         |

<a name="HTTPUpload"></a>
### &lt;HTTPUpload&gt;
| Attribute       | Required | Values        | Default Value |
| ----------------|----------| ------------- |---------------|
| enabled         | No       | true, false   | false         |
| server          | Yes      | Any valid URL | n/a           |
| allowMobileData | No       | true, false   | false         |
| allowRoaming    | No       | true, false   | false         |

<a name="SMSUpload"></a>
### &lt;SMSUpload&gt;
| Attribute       | Required | Values        | Default Value |
| ----------------|----------| ------------- |---------------|
| enabled         | No       | true, false   | false         |
| relay           | Yes      | Any valid pnone number | n/a  |
| allowRoaming    | No       | true, false   | false         |

<a name="Encryption"></a>
### &lt;Encryption&gt;
| Attribute       | Required | Values        | Default Value |
| ----------------|----------| ------------- |---------------|
| enabled         | No       | true, false   | false         |

<a name="Form"></a>
### &lt;Form&gt;

A Form element consists of one or more fields and allows data to be collected from users of the application. A project can have more than one Form - a project designer may choose to use multiple forms in a project so that data spanning multiple topics can be encapsulated.

| Attribute             | Required | Values                                | Default Value   | Explanation |
| ----------------------|----------| ------------------------------------- |-----------------|-------------|
| id                    | Yes      | Any unique String                     | n/a             | ID used to recognise and refer to this Form |
| schema-version        | No       | Any Integer                           | 0               | Which version of this form's schema is currently being used to collect new data /? |
| storeEndTime          | No       | true, false                           | false           | Whether or not to store the time at which the user exited this form /? |
| startField            | No       | Any String (id of a Field)            | (first field)   | Which of the form's fields should be presented to the user first (if no field is specified then the first field to be shown to the user is that which was defined first within this form) |
| clickAnimation        | No       | true, false                           | true            | Whether or not to animate items that the user has clicked |
| screenTransition      | No       | none, vertical, horizontal            | none            | Whether the next screen in this form should transition onto the display vertically or horizontally, or if no transition should be shown at all | 
| audioFeedback         | No       | none, long_click, sequential          | none            | Whether or not audio feedback ('speaking' various aspects of the user interface out to the user)  should be enabled on this form and, if it should, whether an item should only be spoken when long-pressed ("long_click") or whether every choice should be spoken to the user in-sequence when they enter a choice field ("sequential") |
| obfuscateMediaFiles   | No       | true, false                           | false           | Whether or not the names of media files captured by the user (e.g. photo, video, audio recordings) should be obfuscated to impede their detection |
| next                  | No       | loopform, exitapp, prevform           | loopform        | What to do once the user completes this form: start this form again ("loopform"), exit the application ("exitapp") or return to the previous form ("prevform") /? |
| saveSound             | No       | Relative path to sound file           | null            | A relative path to the sound file that should be played when the user saves their input for this form |
| saveVibrate           | No       | true, false                           | true            | Whether or not to make the device vibrate when the user saves their input for this form |
| forwardButtonImg      | No       | Relative Path to Forward Button Image | null            | A relative path to the image that should be used instead of the default "forward" button |
| forwardButtonDesc     | No       | any String                            | Forward         | A brief description of the "forward" button |
| cancelButtonImg       | No       | Relative Path to Cancel Button Image  | null            | A relative path to the image that should be used instead of the default "cancel" button |
| cancelButtonDesc      | No       | any String                            | Cancel          | A brief description of the "cancel" button |
| backButtonImg         | No       | Relative Path to Back Button Image    | null            | A relative path to the image that should be used instead of the default "back" button |
| backButtonDesc        | No       | any String                            | Back            | A brief description of the "back" button |
| buttonBackgroundColor | No       | Hex Colour String (e.g. #000000)      | #BABABA   (grey)| The colour of the background for the control buttons (back, forward, cancel) as a hexadecimal RRGGBB string
| shortcutImage         | No       | Relative Path to Shortcut Button Image| null            | A relative path to the image file that should be used as a shortcut to this form /?
| singlePage            | No       | true, false                           | false           | /? |

<a name="Fields"></a>
### _Fields_

A field is an abstract notion of some item in a form which can be used to collect (usually a single piece of) data from the user. For example, fields can be used to collect a choice that a user makes given a list of options (a [Choice](#Choice)) or to request that the user take a photo and attach it to the record (a [Photo](#Photo)).

All fields share the following basic attributes (although their functionality may be altered in some special cases):

| Attribue        | Required    | Values                                 | Default Value | Explanation        |
|-----------------|-------------|----------------------------------------|---------------|--------------------|
| <a name="id"></a> id              | Yes if root | Any string                            | n/a             | A unique identifier for a particular field |
| <a name="caption"></a> caption         | No          | Any string                            | n/a /?         | A textual description of what this field represents (to display alongside the field where necessary) |
| <a name="optional"></a> optional        | No          | true, false                           | false           | Whether or not the user can skip this field without entering information |
| <a name="jump"></a> jump            | No          | Any String (id of a Field)            | n/a             | The ID of the field to jump to once the user has finished with this field |
| <a name="audioDescription"></a> audioDescription  /? | No | Either a string to synthesise to speech or a relative path to an audio file in the snd/ folder | n/a /? | Audio description item that corresponds to this field. When it is played will depend on the form's __audioFeedback__ setting |
| <a name="enabled"></a> enabled | No | true, false | true | Whether or not this field is enabled /? |
| <a name="skipOnBack"></a> skipOnBack | No | true, false | false | Whether or not this field should be skipped when the user goes backwards through fields they have already encountered |
| <a name="showOnCreate"></a> showOnCreate | No | true, false | true | Whether or not to show this field when the user is in 'create' mode (they are creating a new record, rather than editing an existing one) |
| <a name="showOnEdit"></a> showOnEdit | No | true, false | true | Whether or not to show this field when the user is in 'edit' mode (they are editing an existing record) |
| <a name="editable"></a> editable | No | true, false | true | Whether or not the value originally set for this field can later be changed when the user is in 'edit' mode |
| <a name="noColumn"></a> noColumn | No | true, false | false | /? |
| <a name="showBackOnCreate"></a> showBackOnCreate | No | true, false | true | Whether or not to show the 'back' button when the user is on this field and in 'create' mode |
| <a name="showBackOnEdit"></a> showBackOnEdit | No | true, false | true | Whether or not to show the 'back' button when the user is on this field and in 'edit' mode |
| <a name="showCancelOnCreate"></a> showCancelOnCreate | No | true, false | true | Whether or not to show the 'cancel' button when the user is on this field and in 'create' mode |
| <a name="showCancelOnEdit"></a> showCancelOnEdit | No | true, false | true | Whether or not to show the 'cancel' button when the user is on this field and in 'edit' mode |
| <a name="showForwardOnCreate"></a> showForwardOnCreate | No | true, false | true | Whether or not to show the 'forward' button when the user is on this field and in 'create' mode |
| <a name="showForwardOnEdit"></a> showForwardOnEdit | No | true, false | true | Whether or not to show the 'forward' button when the user is on this field and in 'edit' mode |
| <a name="showBack"></a> showBack        | No          | true, false                           | true            | Whether or not to present the 'back' button to the user on this field. __NOTE:__ Overrides mode-specific settings above |
| <a name="showCancel"></a> showCancel      | No          | true, false                           | true            | Whether or not to present the 'cancel' button to the user on this field. __NOTE:__ Overrides mode-specific settings above |
| <a name="showForward"></a> showForward     | No          | true, false                           | true            | Whether or not to present the 'forward' button to the user on this field. __NOTE:__ Overrides mode-specific settings above |

<a name="Page"></a>
### &lt;Page&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
/?

<a name="Choice"></a>
### &lt;Choice&gt; 

A Choice field presents the user with a series of pictorial or textual choices. A single Choice item can represent both a question and an answer, and the project designer must create a 'decision tree' of nested Choice items in order to collect the answer to a single question. An example is as follows:

Main question: "What is your favourite species of animal?"

This main question represents root of the decision tree, and the only question whose answer will be recorded by the application. A Choice item is used to represent this question even though it is not itself a choice. No visual representation of this root choice will be presented to the user. 

Choices presented to the user at the first level of this decision tree could be:

* Mammal
* Reptile
* Fish
* Bird
* Amphibian

While each of these choice items will have its own visual representation (so that the user can select it), none of the possible choices is an answer to the original question (as none of these choices is a valid species). Instead, selecting one of the above choices will present a new set of choices to the user. When this happens, a choice that was once presented as an answer (e.g. "mammal") now becomes the new (sub-)question that they have to answer - "what type of mammal?".

This process will repeat with the user "traversing the decision tree" until they get to a stage where they are able to select a choice that has no new choices leading out of it - this is a 'leaf' in the decision tree. In this example, a leaf of the tree could have the value "lion", as a lion is a species of animal and thus answers the original question. The value "lion" would be recorded for the user's answer to the outermost choice field (that asked the main question in the first place) but none of the intermediate answers ("mammal" etc) would be preserved.

Thus we have three types of Choice:

* those which may only represent a question (the root in the choice tree);
* those which may represent both a question and an answer (an intermediate node in the decision tree - these nodes are optional as the immediate children of the root node could themselves be leaves)
* those which may only represent an answer (a leaf in the choice tree).

Decision trees are built by nesting choice fields, in the traditional XML way.

<br>

| Attribute       | Required    | Values                                | Default Value   | Explanation |
| ----------------|-------------| ------------------------------------- |-----------------|-------------|
| [_id_](#Fields) |             |                                       |                 |             |
| [_caption_](#Fields) |        |                                       |                 | If a caption is present for a non-root Choice field, it will be displayed beneath the choice's image whenever the choice is to be presented as an answer. For root choices, the caption will only ever be displayed above the choice field if it is on a page. To control how the caption is displayed on non-root items see the __captionHeight__ attribute |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| value           | No          | Any string                            | id             | The value that this choice represents when the user selects it as an answer (i.e. the data to record for this field, if this choice was a leaf of the choice tree)           |
| img             | No          | Relative Path to Image File           | n/a             | The image to display for this choice when it is presented to the user as one possible answer to a question  |
| answerDesc      | No          | Either a String (to synthesise to speech) or a relative path to an audio file in the snd/ folder | n/a        | The audio description item to play when presenting this choice to the user as an answer (i.e. when it is one of the possible options the user may select) |
| questionDesc    | No          | Either a String (to synthesise to speech) or a relative path to an audio file in the snd/ folder | n/a             | The audio description item to play when presenting this choice to the user as a question (i.e. when it becomes the root of some subtree of the choice tree) | 
| backgroundColor | No          | Hex Colour String (e.g. #000000)      | “#FFFFFF”       | Background colour for the UI element that represents this choice when presented as an answer, expressed as a hexadecimal #RRGGBB string.
| cols            | No          | Any positive Integer                  | 1               | The number of columns with which to display children (answers) of this choice when it is presented as a question |
| rows            | No          | Any positive Integer                  | 2               | The number of rows with which to display children (answers) of this choice when it is presented as a question |
| crossed         | No          | true, false                           | false           | Whether or not a cross should be positioned on top of the UI element for this choice when it is presented as an answer |
| crossColor      | No          | Hex Colour String (e.g. #000000)      | "#A5FF0000" (Red with 65% alpha)| The colour of the cross that could be positioned on top of the choice, expressed as a hexadecimal #AARRGGBB string (supports an opacity value) |
| captionHeight   | No          | Any decimal between 0 and 1           | 0.3             | Determines what proportion of the UI element that represents the choice as an answer should be taken up by the caption text, as opposed to the corresponding image. For example, setting captionHeight to 0.4 would give 60% of the choice's height to its image and the remaining 40% to the textual caption |

<a name="Location"></a>
### &lt;Location&gt;

A Location field allows the project designer to store various components of the device's location at the time the project was used, including latitude and longitude, altitude, bearing and speed. 

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| type | No | any, GPS, network | GPS | Specifies which source of location data should be recorded at this field
| startWithForm | No | true, false | true | If true, the app will start listening for location data as soon as the containing form is entered. Any new location is compared with the previous best and is stored as the new best location if it is deemed better than the previous |
| waitAtField | No | true, false | false | If true, the application will force the user to wait until a sufficiently accurate and recent __new__ location (as specified by the __maxAccuracyRadius__ and __maxAge__ attributes respectively) is received using the provider specified in the  __type__ attribute. Once such a location is received the user can proceed to the next field. If false, the current best known location will be used if it is sufficiently recent and accurate and is from the specified provider |
| useBestKnownLocationOnTimeout | No | true, false | true | Whether or not to accept a sub-optimal location (in terms of accuracy, recency and provider) if no satisfactory location is detected after listening for __timeout__ seconds |
| timeout | No | Any positive Integer (seconds) | 300s (5min) | Amount of time to wait before using the best known location regardless of whether or not it is sufficient in terms of accuracy, recency and provider |
| maxAge | No | Any positive Integer (seconds) | 600s (10min) | The maximum age that location data can be before it is deemed too old to record |
| maxAccuracyRadius | No | Any positive Float (meters) | 75.0m | The maximum accuracy that location data can be before it is deemed to inaccurate to record, expressed as a float that represents the maximum accuracy radius in metres |
| doublePrecision | No | true, false | false | Whether or not to use double-precision when reporting location coordinates /? |
| storeAltitude | No | true, false | true | Whether or not the user's altitude should be stored for this field (if the survey device supports it) |
| storeBearing | No | true, false | false | Whether or not the user's bearing should be stored for this field (if the survey device supports it) |
| storeSpeed | No | true, false | false | Whether or not the user's speed should be stored for this field (if the survey device supports it)
| storeAccuracy | No | true, false | true | Whether or not the accuracy of the final location data that is stored with this field should also be stored |
| storeProvider | No | true, false | false | Whether or not the location provider used to obtain the final location data should also be stored |


<a name="Orientation"></a>
### &lt;Orientation&gt;

An Orientation field allows for the recording of the device's location at a precise point in time - including its azimuth, pitch and roll.

* Azimuth is the rotation around the Z axis, varying from 0° to 360°. 0° means the top of the device is pointing to magnetic North.
* Pitch is the rotation around the X axis, varying from -90° to 90°. 90° mean the device is pointed to the ground, -90° means it is pointed to the sky.
* Roll: Rotation around the Y axis, varying from -180° to 180°. 0° means the device is lying on its back (screen facing upwards), (-)180° means it is lying on its "face" (screen facing downwards).

Consult the [Android Developer documentation](http://bit.ly/1v8hDiW) for more information on orientation sensing.
<br>

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| storeAzimuth | No | true, false | true | Whether or not to store azimuth |
| storePitch | No | true, false | true | Whether or not to store pitch |
| storeRoll | No | true, false | true | Whether or not to store roll |

<a name="Media"></a>
### _Media_ _fields_

Sapelli has dedicated fields for storing media such as photos, video and audio recordings. All are presented with a similar interface consisting of three separate stages or screens:

1. __Capture__: This interface allows the user to capture a single piece of media. It will usually offer some kind of preview so that the user will have some idea of what they are about to capture - for example, in a Photo field this screen displays the camera viewfinder.
2. __Single-item review__: This interface allows for the review and possible deletion of a single piece of media (such as a photo).
3. __Multi-item review__: This interface allows for the review of multiple media attachments, presented in a gallery-like layout. Selecting a single item in the gallery will present it in single-item review mode, from which it can be deleted.

Any field that permits the capture of media in the way described above will also possess the following attributes:

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| <a name="max"></a> max | No | Any integer | 255 | The maximum number of media captures (e.g. separate photos, video or audio recordings) that can be attached to this field. If max is set to 1, then the multi-item review interface is disabled and the user can only ever visit the single-item review interface to review their capture.
| <a name="review"></a> review | No | true, false | true | Whether or not to allow the user to review the media capture (e.g. photo) they have just made. If set to false, the user will be taken straight to the next field when they make a capture |
| <a name="discardImg"></a> discardImg | No | A relative path to an image file | n/a | Path to a custom image to use on the "discard media" button (default is a trash can icon) |


<a name="Audio"></a>
### &lt;Audio&gt;

Allows for the collection of one or more audio recordings.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| [_max_](#max) |||||
| [_review_](#review) |||||
| [_discardImg_](#discardImg) |||||
| useNativeApp | No | true, false | false | /? not used? |
| disableField | No | Relative Path to Image File | n/a | /?
| startRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "start recording" button |
| stopRecImg | No | Relative Path to Image File) | n/a | Path to a file containing the custom image to be used for the "stop recording" button |

<a name="Photo"></a>
### &lt;Photo&gt;

Allows for the collection of one or more photos. /? use native app?

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| [_max_](#max) |||||
| [_review_](#review) |||||
| [_discardImg_](#discardImg) |||||
| useFrontCamera  | No       | true, false | false | Whether or not to use the device's front-facing camera (if it exists) |
| captureImg      | No       | Relative Path to Image File  | n/a | Path to a file containing the custom image to be used for the "take photo" button |
| flash           | No       | on, always, true, auto, off, never, false | auto | Which setting to use for the camera's flash (if it exists -- note that most phones do not have flashes on their front-facing cameras) |

<a name="Video"></a>
### &lt;Video&gt;

Allows for the collection of one or more videos. /? use native app?

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| [_max_](#max) |||||
| [_review_](#review) |||||
| [_discardImg_](#discardImg) |||||
| useFrontCamera  | No       | true, false | false | Whether or not to use the device's front-facing camera (if it exists) |
| startRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "start recording" button |
| stopRecImg | No | Relative Path to Image File) | n/a | Path to a file containing the custom image to be used for the "stop recording" button |

<a name="Button"></a>
### &lt;Button&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| column | | | | /?|

<a name="Label"></a>
### &lt;Label&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| scale | No |Any positive number |1.0| Factor by which to scale the text in the label from the default size specified by Android /?|
| centered | No | true, false | false | Whether or not the text should be centred within the label|

<a name="Text"></a>
### &lt;Text&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
| minLength |||||
| maxLength |||||
| multiLine |||||
| defaultValue / initialValue /? |||||
| content |||||
| regex |||||
| autoCaps |||||

<a name="Check"></a>
### &lt;Check&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||

<a name="List"></a>
### &lt;List&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||

<a name="Item"></a>
### &lt;Item&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||

<a name="Multilist"></a>
### &lt;Multilist&gt;

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_audioDescription_](#audioDescription) |||||
| [_enabled_](#enabled) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_noColumn_](#noColumn) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||||
