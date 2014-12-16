# XML Reference (version 2)

#### NOTE: Subject to change until final Sapelli v2.0 release

Each Sapelli Collector project is a zip file – renamed to have a _.sapelli_ or _.sap_ extension – containing an XML file called PROJECT.xml which defines the structure of the project, as well as the pictorial icons (img folder) and sounds (snd folder) that are used in the user interface.

Listed below are the valid elements that can comprise a Sapelli project's XML file, with the intention that they be nested in the arrangement illustrated in the diagram on the right. Clicking any of the following  elements will present a more detailed description of that element and a list of valid attributes that the project designer may wish to set on that element.

Specifications such as this one are often best understood by comparing them to a working example. Please download our [example project](https://www.ucl.ac.uk/excites/software/sapelli/Transport_Demo_v2.0.excites) and an explanation of its [decision tree](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/XML%20format/Examples/transport_XML.pdf?raw=true) to better understand the context of the elements described in this document.

<img src="https://raw.githubusercontent.com/ExCiteS/Sapelli/master/Documentation/XML%20format/XML%20diagram.png"  width="400px" align="right"/>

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
      - [&lt;Drawing&gt;](#Drawing) - media field which captures drawings made by the user
    - [&lt;Button&gt;](#Button) - field which represents a button the user can press
    - [&lt;Label&gt;](#Label) - field which represents a non-interactive text label
    - [&lt;Text&gt;](#Text) - field which allows a string of text to be captured
    - [&lt;Check&gt;](#Check) - field which represents a 'true'/'false' check box the user can check
    - [&lt;List&gt;](#List) - field which represents a flat list of items
      - [&lt;Item&gt;](#Item) - field which represents a single list item
    - [&lt;Multilist&gt;](#Multilist) - field which represents a hierarchical list of items
  - [_Advanced form components_](#Advanced) - other components of a form that do not directly correspond to data fields
      - [&lt;BelongsTo&gt;](#BelongsTo) - express a "belongs-to" relationship between instances of forms
      - [&lt;Constraint&gt;](#Constraint) - filter a set of forms based on a condition
      - [&lt;LinksTo&gt;](#LinksTo) - jump from the current form to some separate "foreign" form
      - [&lt;Trigger&gt;](#Trigger) - declare that a certain action occur when a button is pressed or after a timeout



<br/><br/><br/>

<a name="SapelliCollectorProject"></a>
### &lt;SapelliCollectorProject&gt;
The container for all of the project's content. Nothing should be written before or after this element.

| Attribute  | Required | Values                     | Default Value | Explanation                     |
| -----------|----------| -------------------------- |---------------|---------------------------------|
| id         | Yes      | Unsigned Integers (24 bit) | n/a           | ID for recognising this project. |
| name       | Yes      | Any String                 | n/a           | Human-readable name of this project. |
| format     | No       | Unsigned Integers          | 2             | The Sapelli XML version that was used to create this project. |
| variant    | No       | Any String                 | n/a          | String used to further differentiate projects (beyond name and version). |
| version    | No       | Any String                 | 0             | Version number of this project. |
| startForm  | No       | Any String (id of an existing Form)  | (first form)  | The first form (of those specified in the project XML file) to be displayed to the user. If this attribute is not present then the first form will be displayed by default. |
| defaultLanguage | No | A string representing a language according to the BCP-47 syntax (e.g. "fr-CA" for Canadian French) | en (English) | The language to use when displaying the project to the user (e.g. for text-to-speech synthesis). A warning will be produced if the project includes a feature that queries this attribute but the attribute was not specified. Note that languages can also be defined on a per-form basis. Languages are represented by a BCP-47 string whose validity can be checked [here](http://schneegans.de/lv/). |

<a name="Configuration"></a>
### &lt;Configuration&gt;
This element contains the project's configuration settings for various aspects of the Sapelli application. Since each of its children declares settings specific to a different aspect of the application, it does not itself have any attributes.

<a name="Logging"></a>
### &lt;Logging&gt;

This element configures whether the application generates a log file with records on the execution of the project and the user interactions.

| Attribute  | Required | Values      | Default Value | Explanation |
| -----------|----------| ----------- |---------------|-------------|
| enabled    | No       | true, false | true          | Whether or not log messages should be recorded when the application executes this project. |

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
| relay           | Yes      | Any valid phone number | n/a  |
| allowRoaming    | No       | true, false   | false         |

<a name="Encryption"></a>
### &lt;Encryption&gt;

| Attribute       | Required | Values        | Default Value |
| ----------------|----------| ------------- |---------------|
| enabled         | No       | true, false   | false         |

<a name="Form"></a>
### &lt;Form&gt;

A Form element consists of one or more __fields__ and allows users to collect data. A project can have more than one Form that can be used to isolate groups of fields and collect data on different topics. For instance a project could have a Form for collecting data about schools and a form for collecting data about the students.

| Attribute             | Required | Values                                | Default Value   | Explanation |
| ----------------------|----------| ------------------------------------- |-----------------|-------------|
| id                    | Yes      | Any unique String                     | n/a             | ID used to recognise and refer to this Form. |
| ~~schema-version~~ (__deprecated__)        | No (unless on v1.x projects)       | Any Integer                           | n/a               | Only required on 1.x project. Specifies the version of this form's schema. |
| storeEndTime          | No       | true, false                           | false           | Whether or not to store the time at which the user saved and exited this form. |
| startField            | No       | Any String (id of an existing Field)            | (first field)   | Which of the form's fields should be presented to the user first. If no field is specified then the first defined field in the form will be shown to the user. |
| clickAnimation <br/>_(formerly_ animation_)_       | No       | true, false                           | true            | Whether or not to animate the widget that the user has clicked for providing visual feedback. |
| screenTransition      | No       | none, vertical, horizontal            | none            | Whether the next screen in this form should transition onto the display vertically or horizontally, or if no transition should be shown at all. | 
| <a name="audioFeedback"></a>audioFeedback         | No       | none, long_click, sequential          | none            | Whether or not audio feedback ('speaking' various aspects of the user interface out to the user)  should be enabled on this form and, if it should, whether an item should only be spoken when long-pressed ("long_click") or whether every choice should be spoken to the user in-sequence when they enter a choice field ("sequential"). |
| obfuscateMediaFiles   | No       | true, false                           | false           | Whether or not the names of media files captured by the user (e.g. photo, video, audio recordings) should be obfuscated to impede their detection. __NOTE:__ This is not a form of safe encryption and the obfuscation can still be reverted to retrieve the media files. |
| next <br/>_(formerly_ end_)_ | No       | loopform, exitapp, prevform           | loopform        | What to do once the user completes this form: start this form again ("loopform"), exit the application ("exitapp") or return to the previous form ("prevform"). |
| saveSound <br/>_(formerly_ endSound_)_            | No       | Relative path to sound file           | null            | A relative path to the sound file that should be played when the user saves their input for this form. |
| saveVibrate <br/>_(formerly_ endVibrate_)_          | No       | true, false                           | true            | Whether or not to make the device vibrate when the user saves their input for this form. |
| forwardButtonImg      | No       | Relative Path to Forward Button Image | null            | A relative path to the image that should be used instead of the default "forward" button. |
| forwardButtonDesc     | No       | any String                            | Forward         | A brief description of the "forward" button to be used in combination with the Audio Feeback or Android's accessibility support. |
| cancelButtonImg       | No       | Relative Path to Cancel Button Image  | null            | A relative path to the image that should be used instead of the default "cancel" button. |
| cancelButtonDesc      | No       | any String                            | Cancel          | A brief description of the "cancel" button to be used in combination with the Audio Feeback or Android's accessibility support. |
| backButtonImg         | No       | Relative Path to Back Button Image    | null            | A relative path to the image that should be used instead of the default "back" button. |
| backButtonDesc        | No       | any String                            | Back            | A brief description of the "back" button to be used in combination with the Audio Feeback or Android's accessibility support. |
| buttonBackgroundColor | No       | Hex Colour String (e.g. #000000)      | #BABABA   (grey)| The colour of the background for the control buttons (back, forward, cancel) as a hexadecimal #RRGGBB string
| shortcutImage         | No       | Relative Path to Shortcut Button Image| null            | A relative path to the image file that should be used as a project shortcut for Android's Home Launcher or for Sapelli Launcher. Only the image of the first form in a project file will be used as a shortcut.
| singlePage            | No       | true, false                           | false           | Whether or not all of the fields included in this form should be displayed on a single page. The default behaviour is to use a different page for every defined field, for instance a Choice field will occupy a full page and so will a Text field. |
| defaultLanguage | No | A string representing a language according to the BCP-47 syntax (e.g. "fr-CA" for Canadian French) | en (English) | The language to use when displaying this particular form to the user (e.g. for text-to-speech synthesis). Setting this attribute will override the global project language. Languages are represented by a BCP-47 string whose validity can be checked [here](http://schneegans.de/lv/). |

<a name="Fields"></a>
### _Fields_

A field is an abstract notion of some item in a form which can be used to collect (usually a single piece of) data from the user. For example, fields can be used to collect a choice that a user makes given a list of options (a [Choice](#Choice)) or to request that the user takes a photo and attach it to the record (a [Photo](#Photo)) or finally a field can be a simple text box for the user to input his name (a [Text](#Text)).

All fields share the following basic attributes (although their functionality may be altered in some special cases):

| Attribute        | Required    | Values                                 | Default Value | Explanation        |
|-----------------|-------------|----------------------------------------|---------------|--------------------|
| <a name="id"></a> id              | Yes if the field is a root | Any string                            | n/a             | A unique identifier for a particular field. |
| <a name="caption"></a> caption (_alias_: label)        | No          | Any string                            | n/a         | A textual description of what this field represents (to display alongside the field where necessary). |
| <a name="optional"></a> optional        | No          | true, false                           | false           | Whether or not the user can skip this field without entering information. |
| <a name="jump"></a> jump            | No          | Any String (id of an existing Field)            | n/a             | The ID of the field to jump to once the user has finished with this field. |
| <a name="description"></a> description  (_alias_: desc) | No | Either a string to synthesise to speech or a relative path to an audio file in the snd/ folder | n/a | A description that corresponds to this field, either as a string that will be synthesised to speech, or as a prerecorded audio file. If no value is set the the [_caption_](#caption) (if there is one) will be used instead as the string to synthesise. When/if the audio will actually be played depends on the form's [_audioFeedback_](#audioFeedback) setting. |
| <a name="skipOnBack"></a> skipOnBack | No | true, false | false | Whether or not this field should be skipped when the user goes backwards through fields they have already encountered. This behaviour could be useful in fields such as the [Location](#Location) or the [Orientation](#Orientation). |
| <a name="showOnCreate"></a> showOnCreate | No | true, false | true | Whether or not to show this field when the user is in 'create' mode (they are creating a new record, rather than editing an existing one). |
| <a name="showOnEdit"></a> showOnEdit | No | true, false | true | Whether or not to show this field when the user is in 'edit' mode (they are editing an existing record). |
| <a name="editable"></a> editable | No | true, false | true | Whether or not the value originally set for this field can later be changed when the user is in 'edit' mode. |
| <a name="showBackOnCreate"></a> showBackOnCreate | No | true, false | true | Whether or not to show the 'back' button when the user is on this field and in 'create' mode. |
| <a name="showBackOnEdit"></a> showBackOnEdit | No | true, false | true | Whether or not to show the 'back' button when the user is on this field and in 'edit' mode. |
| <a name="showCancelOnCreate"></a> showCancelOnCreate | No | true, false | true | Whether or not to show the 'cancel' button when the user is on this field and in 'create' mode. |
| <a name="showCancelOnEdit"></a> showCancelOnEdit | No | true, false | true | Whether or not to show the 'cancel' button when the user is on this field and in 'edit' mode. |
| <a name="showForwardOnCreate"></a> showForwardOnCreate | No | true, false | true | Whether or not to show the 'forward' button when the user is on this field and in 'create' mode. |
| <a name="showForwardOnEdit"></a> showForwardOnEdit | No | true, false | true | Whether or not to show the 'forward' button when the user is on this field and in 'edit' mode. |
| <a name="showBack"></a> showBack        | No          | true, false                           | true            | Whether or not to present the 'back' button to the user on this field. __NOTE:__ Overrides mode-specific settings above. |
| <a name="showCancel"></a> showCancel      | No          | true, false                           | true            | Whether or not to present the 'cancel' button to the user on this field. __NOTE:__ Overrides mode-specific settings above. |
| <a name="showForward"></a> showForward     | No          | true, false                           | true            | Whether or not to present the 'forward' button to the user on this field. __NOTE:__ Overrides mode-specific settings above. |

<a name="Page"></a>
### &lt;Page&gt;

A Page consolidates multiple separate fields on a single screen. Rather than presenting whole-screen fields one-at-a-time to the user, a page houses a vertical list of fields so that the user can better understand the context of a particular field and (depending on the design of the form) may be less constrained in the order in which they complete the fields.

Some fields may have a different appearance when nested on a page as opposed to being a top-level field within a form. For example, choice fields are represented on a page as a small image displaying the user's currently-selected choice (or a question mark if a choice is yet to be selected) and when clicked, expand to match the familiar full-page interface that would have been displayed immediately had the choice been a top-level field instead. 

Note that a Page is the only field type which cannot itself exist within another Page. All of a Page's attributes are inherited from the abstract notion of a field -- there are none specific to the Page itself.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
| [_showBackOnCreate_](#showBackOnCreate) |||||
| [_showBackOnEdit_](#showBackOnEdit) |||||
| [_showCancelOnCreate_](#showCancelOnCreate) |||||
| [_showCancelOnEdit_](#showCancelOnEdit) |||||
| [_showForwardOnCreate_](#showForwardOnCreate) |||||
| [_showForwardOnEdit_](#showForwardOnEdit) |||||
| [_showForward_](#showForward) |||||
| [_showBack_](#showBack) |||||
| [_showCancel_](#showCancel) |||||
| [_showForward_](#showForward) |||| &nbsp;|


<a name="Choice"></a>
### &lt;Choice&gt; 

A Choice field presents the user with a series of pictorial or textual choices. A single Choice item can represent both a question and an answer, and the project designer must create a 'decision tree' of nested Choice items in order to collect the answer to a single question. An example is as follows:

Main question: "What is your favourite species of animal?"

This main question represents the root of the decision tree, and the only question whose answer will be recorded by the application. A Choice item is used to represent this question even though it is not itself a choice, but rather acts as a container for the actual choices. No visual representation of this root choice will be presented to the user.

Choices presented to the user at the first level of this decision tree could be:

* Mammal
* Reptile
* Fish
* Bird
* Amphibian

While each of these choice items will have its own visual representation (so that the user can select it), none of the possible choices is an answer to the original question (as none of these choices is a valid species). Instead, selecting one of the above choices will present a new set of choices to the user. When this happens, a choice that was once presented as an answer (e.g. "mammal") now becomes the new (sub-)question that they have to answer - "what type of mammal?".

This process will repeat with the user "traversing the decision tree" until they get to a stage where they are able to select a choice that has no new choices leading out of it - this is a 'leaf' in the decision tree. In this example, a leaf of the tree could have the value "lion", as a lion is a species of animal and thus answers the original question. The value "lion" would be recorded for the user's answer to the outermost choice field (that asked the main question in the first place) but none of the intermediate answers ("mammal" etc.) would be preserved.

Thus a Choice field can be utilised in three different ways:

* to represent a question and act as a container for the actual choices (the root in the choice tree);
* to represent both a question and an answer (an intermediate node in the decision tree - these nodes are optional as the immediate children of the root node could themselves be leaves)
* to represent an answer (a leaf in the choice tree).

Decision trees are built by nesting choice fields, in the traditional XML way.

<br>

| Attribute       | Required    | Values                                | Default Value   | Explanation |
| ----------------|-------------| ------------------------------------- |-----------------|-------------|
| [_id_](#id) |             |                                       |                 |             |
| [_caption_](#caption) (_aliases_: [_label_](#caption), <a name="alt"></a>alt) |        |                                       |                 | If a caption is present for a non-root Choice field, it will be displayed beneath the choice's image whenever the choice is to be presented as an answer. For root choices, the caption will only ever be displayed above the choice field if it is on a page. To control how the caption is displayed on non-root items see the [_captionHeight_](#captionHeight) attribute. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| value           | No          | Any string                            | n/a             | The value that this choice represents when the user selects it as an answer (i.e. the data to record for this field, if this choice was a leaf of the choice tree).           |
| img             | No          | Relative Path to Image File           | n/a             | The image to display for this choice when it is presented to the user as one possible answer to a question.  |
| <a name="captionHeight"></a>captionHeight   | No          | Any decimal between 0 and 1 (inclusive)           | 0.25; or 0 when caption is given using the [_alt_](#alt) alias; or inherited from parent choice            | Determines what proportion of the UI element that represents the choice as an answer should be taken up by the caption text, as opposed to the corresponding image. For example, setting captionHeight to 0.4 would give 60% of the choice's height to its image and the remaining 40% to the textual caption. |
| matchTextSize      | No          | true, false      | true; or inherited from parent choice | Whether or not the font size of text displayed on choices (as captions or instead of an image) should be coordinated across choice siblings (i.e. per "screen"). |
| backgroundColor | No          | Hex Colour String (e.g. #000000)      | #FFFFFF       | Background colour for the UI element that represents this choice when presented as an answer, expressed as a hexadecimal #RRGGBB string. |
| crossed         | No          | true, false                           | false           | Whether or not a cross should be positioned on top of the UI element for this choice when it is presented as an answer. |
| crossColor      | No          | Hex Colour String (e.g. #000000)      | #A5FF0000 (Red with 65% alpha)| The colour of the cross that could be positioned on top of the choice, expressed as a hexadecimal #AARRGGBB string (supports an opacity value). |
| noColumn | No | true, false | false | Setting this attribute to _true_ on the _root_ of a choice tree (it is ignored on children) specifies that the choice tree will no produce any data (i.e. the field will not be backed by a database column). such choice trees without a column are useful as a means to direct control flow in a form or project. |
| questionDescription (_aliases_: questionDesc, [_description_](#description), [_desc_](#description))    | No          | Either a string (to synthesise to speech) or a relative path to an audio file in the snd/ folder | n/a | A description of the "question" that this choice asks the user (when chosing between one of  this choice's children), either as a string that will be synthesised to speech, or as a prerecorded audio file. The [_caption_](#caption) is __not__ used as a fallback. When/if the audio will actually be played depends on the form's [_audioFeedback_](#audioFeedback) setting. |
| answerDescription (_alias_: answerDesc)      | No          | Either a string (to synthesise to speech) or a relative path to an audio file in the snd/ folder | n/a | A description of the "answer" that this choice represents (when chosing between this choice and its siblings), either as a string that will be synthesised to speech, or as a prerecorded audio file. If no value is set the the [_caption_](#caption) (if there is one) will be used instead as the string to synthesise. When/if the audio will actually be played depends on the form's [_audioFeedback_](#audioFeedback) setting. |
| cols            | No          | Any positive Integer                  | 1               | The number of columns with which to display children (answers) of this choice when it is presented as a question. |
| rows            | No          | Any positive Integer                  | 2               | The number of rows with which to display children (answers) of this choice when it is presented as a question. |

<a name="Location"></a>
### &lt;Location&gt;

A Location field allows the project designer to store various components of the device's location at the time this field was reached, including latitude and longitude, altitude, bearing and speed.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| startWith | No | form, page, field | form | When to start 'listening' for location data -- as soon as the user enters the form ('form'), as soon as the user enters the page containing this field ('page' -- only valid if the location field is actually on a page), or not until the user reaches this particular field ('field'). |
| waitAtField | No | true, false | false | If true, the application will force the user to wait until a sufficiently accurate and recent  (as specified by the __maxAccuracyRadius__ and __maxAge__ attributes respectively) __new__ location is received using the provider specified in the  __type__ attribute. The user must wait at this field until an acceptable location is found in the time since they entered this field, regardless of the setting on the 'startWith' attribute. Once such a location is received the user can proceed to the next field. If false, the current best known location will be used if it is sufficiently recent and accurate and is from the specified provider, even if it was recorded before the user entered this location field. |
| useBestKnownLocationOnTimeout | No | true, false | true | Whether or not to accept a sub-optimal location (in terms of accuracy, recency and provider) if no satisfactory location is detected after listening for __timeout__ seconds. |
| timeout | No | Any positive Integer (seconds) | 300s (5min) | Amount of time to wait before using the best known location regardless of whether or not it is sufficient in terms of accuracy, recency and provider. |
| maxAge | No | Any positive Integer (seconds) | 600s (10min) | The maximum age that location data can be before it is deemed too old to record. |
| maxAccuracyRadius | No | Any positive Float (meters) | 75.0m | The maximum accuracy that location data can be before it is deemed to inaccurate to record, expressed as a float that represents the maximum accuracy radius in metres. |
| doublePrecision | No | true, false | false | Whether to use double precision (64 bits) or single precision (32 bits) when storing latitude, longitude and altitude values. |
| storeAltitude | No | true, false | true | Whether or not the user's altitude should be stored for this field (if the survey device supports it). |
| storeBearing | No | true, false | false | Whether or not the user's bearing should be stored for this field (if the survey device supports it). |
| storeSpeed | No | true, false | false | Whether or not the user's speed should be stored for this field (if the survey device supports it). |
| storeAccuracy | No | true, false | true | Whether or not the accuracy of the final location data that is stored with this field should also be stored. |
| storeProvider | No | true, false | false | Whether or not the location provider used to obtain the final location data should also be stored. |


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
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| storeAzimuth | No | true, false | true | Whether or not to store azimuth. |
| storePitch | No | true, false | true | Whether or not to store pitch. |
| storeRoll | No | true, false | true | Whether or not to store roll. |

<a name="Media"></a>
### _Media_ _fields_

Sapelli has dedicated fields for collecting and storing media such as photos, video and audio recordings. All are presented with a similar interface consisting of three separate stages or screens:

1. __Capture__: This interface allows the user to capture a single piece of media. It will usually offer some kind of preview so that the user will have some idea of what they are about to capture - for example, in a Photo field this screen displays the camera viewfinder.
2. __Single-item review__: This interface allows for the review and possible deletion of a single piece of media (such as a photo).
3. __Multi-item review__: This interface allows for the review of multiple media attachments, presented in a gallery-like layout. Selecting a single item in the gallery will present it in single-item review mode, from which it can be deleted.

Any field that permits the capture of media in the way described above will also possess the following attributes:

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| <a name="max"></a> max | No | Any integer | 255 | The maximum number of media captures (e.g. separate photos, video or audio recordings) that can be attached to this field. If max is set to 1, then the multi-item review interface is disabled and the user can only ever visit the single-item review interface to review their capture.
| <a name="review"></a> review | No | true, false | true | Whether or not to allow the user to review the media capture (e.g. photo) they have just made. If set to false, the user will be taken straight to the next field when they make a capture. |
| <a name="discardImg"></a> discardImg | No | A relative path to an image file | n/a | Path to a custom image to use on the "discard media" button (default is a trash can icon). |
| <a name="disableField"></a>~~disableField~~ (__deprecated__) | No | A field ID | n/a | Field to disable when the maximum number of media attachments has been reached. |
| <a name="useNativeApp"></a>~~useNativeApp~~ (__deprecated__) | No | true, false | false | Whether to use the device's native application to capture media (_true_) or to use the Sapelli interface as described above (_false_). Note: this functionality has been removed for version 2.0 but may be re-added at a later date. |

<a name="Audio"></a>
### &lt;Audio&gt;

Allows for the collection of one or more audio recordings.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| [_~~disableField~~_](#disableField) |||||
| [_~~useNativeApp~~_](#useNativeApp) |||||
| startRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "start recording" button. |
| stopRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "stop recording" button. |

<a name="Photo"></a>
### &lt;Photo&gt;

Allows for the collection of one or more photos.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| [_~~disableField~~_](#disableField) |||||
| [_~~useNativeApp~~_](#useNativeApp) |||||
| useFrontCamera  | No       | true, false | false | Whether or not to use the device's front-facing camera (if it exists). |
| captureImg      | No       | Relative Path to Image File  | n/a | Path to a file containing the custom image to be used for the "take photo" button. |
| flash           | No       | on, always, true, auto, off, never, false | auto | Which setting to use for the camera's flash (if it exists -- note that most phones do not have flashes on their front-facing cameras). |

<a name="Video"></a>
### &lt;Video&gt;

Allows for the collection of one or more videos.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| [_~~disableField~~_](#disableField) |||||
| [_~~useNativeApp~~_](#useNativeApp) |||||
| useFrontCamera  | No       | true, false | false | Whether or not to use the device's front-facing camera (if it exists). |
| startRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "start recording" button. |
| stopRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "stop recording" button. |

<a name="Drawing"></a>
### &lt;Drawing&gt;

Presents the user with a canvas onto which they can draw a picture (by dragging their finger along the device's touchscreen).

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| [_discardImg_](#discardImg) |||| Also used to "wipe" the canvas before the user has saved a drawing. |
| [_~~disableField~~_](#disableField) |||||
| [_~~useNativeApp~~_](#useNativeApp) |||||
| captureImg      | No       | Relative Path to Image File  | Image of a check mark | Path to a file containing the custom image to be used for the "confirm drawing" button. |
| addDrawingImg | No | Relative Path to Image File | Image of a pencil | Path to a file containing the custom image to be used for the "add another drawing" button (only visible when the Drawing field has a [_max_](#max) larger than 1). |
| canvasImg | No | Relative Path to Image File | Image of a pencil | Path to a file containing the custom image to be used on the background of the drawing canvas. |
| canvasColor | No | Hex Colour String (e.g. #000000)      | #BABABA   (grey)| The colour of the drawing canvas as a hexadecimal #RRGGBB string. |
| strokeColor | No | Hex Colour String (e.g. #000000)      | #000000   (black)| The colour of the paint stroke as a hexadecimal #RRGGBB string. |
| strokeWidth | No | Any positive number (Float) | 20 | The width of the paint stroke. |

<a name="Button"></a>
### &lt;Button&gt;

A conventional button that can be pressed by the user, either to denote some form of true/false answer to a question or to capture the timestamp for a specific point in time. Button fields are usually displayed on a Page.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) | Yes ||| The field caption is used as the button's text label. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| column | No | none, boolean, datetime | none | The type of data to store, associated with this button. If "none", no data is stored regardless of user interaction. If "boolean", then "true" will be stored if the button was pressed and "false" will be stored if the button was displayed to the user but they chose not to press it. If "datetime", then pressing the button will store the timestamp for the point in time when the button was pressed. Note that if the column type is set to "datetime" and the field is not marked as optional then the user will not be able to complete the form until they press the button. |

<a name="Label"></a>
### &lt;Label&gt;

A non-interactive field that displays a string of text to the user.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) | Yes ||| The field caption is used to populate the text label. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| scale | No |Any positive number |1.0| Factor by which to scale the text in the label from the default size specified by Android. |
| centered | No | true, false | false | Whether or not the text should be centred within the label. |

<a name="Text"></a>
### &lt;Text&gt;

A text box into which the user can type a string.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) | Yes ||| The field caption is used to populate the text box before the user has interacted with it. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| minLength | No | Any unsigned integer greater than or equal to 0 | 0 (if this field is optional), 1 (if this field is not optional) | The minimum number of characters that should be deemed an acceptable submission for this field. |
| maxLength | No | Any unsigned positive integer | 128 | The maximum number of characters that should be deemed an acceptable submission for this field.|
| multiLine | No | true, false | false | Whether or not the user's submission for this field may span multiple lines. |
| defaultValue, initialValue TODO | No | Any string | Null if field is optional, empty string otherwise  | The default value to submit for this field if the user does not provide a response. |
| content | No | text, password, email, phonenumber, unsignedint, signedint, unsignedlong, signedlong, unsignedfloat, signedfloat, unsigneddouble, signeddouble | text | The content type that this field expects (this may alter how the user interacts with the field - for example, selecting a numerical content type may present a numerical keyboard rather than the usual alphanumeric). |
| regex | No | A Java-syntax regular expression as a string | n/a | A regular expression against which to match the user's submission. If this attribute is provided, only submissions which match the regular expression will be accepted. |
| autoCaps | No | none, all, words, sentences | none | The mode for auto-capitalising user submissions for this field: none (no auto-capitalisation), all (capitalise all characters), words (only capitalise letters at the start of words), sentences (only capitalise letters at the start of sentences) Note these are only applied if content = "text". |

<a name="Check"></a>
### &lt;Check&gt;

A checkable (tickable) box which represents some true/false answer.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) | Yes ||| The field caption is used as the check box's text label. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| defaultValue, initialValue TODO | No | true, false | false | Whether or not to check this check box before the user has interacted with it. |


<a name="List"></a>
### &lt;List&gt;

A field that allows the user to select an [Item](#Item) from a flat (non-hierarchical) list of options.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) | Yes ||| The title of the list. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| preSelectDefault | No | true, false | true | Whether or not to automatically select the default item before the user has interacted with the list. |

<a name="Multilist"></a>
### &lt;Multilist&gt;
A field that allows the user to select an [Item](#Item) from a hierarchical list of options. An example of a hierarchical list is as follows:

"Where do you live?"

* Europe
  * UK
    * London
    * Cardiff
    * Edinburgh
    * ...
  * France
    * Paris
    * Calais
    * Lyon
    * ...
  * ...
* Africa
* ...
  
<br> 
Creating a hierarchical list is achieved by nesting [Item](#Item) fields within a containing MultiList, in a fashion similar to [Choices](#Choice). The nesting of items would have a similar appearance to the example shown above, however each sub-list would be presented to the user separately, as if they were answering a series of questions that increase in specificity. The options provided to the user at each step will depend on those defined in the nesting for the options they have already selected.

Titles for the sub-lists are specified by providing the containing MultiList with multiple captions. In the above example the _caption_ attribute for the MultiList could be set to something like "Continent:;Country:;Town:".

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| captions (_aliases_: labels, [_caption_](#caption), [_label_](#caption)) | Yes | A list of caption strings, one for each level of the list hierarchy, separated by a semi-colon (;) | n/a | The titles for each sub-list, increasing in specificity from left to right. |
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| preSelectDefault | No | true, false | true | Whether or not to automatically select the default item before the user has interacted with the list. |

<a name="Item"></a>
### &lt;Item&gt;

A single list item.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| value | Yes | Any string | n/a | The value to be displayed on this list item. |
| default | No | true, false | false | Whether or not this item is the default item in its containing list. If multiple items are marked as the default then the first such item will be used as the default |

<a name="Advanced"></a>
### _Advanced form components_

Sapelli also includes some 'special' elements which, although contained in a form, do not correspond to a data field in the traditional sense of the elements listed above. These special form components could for example be used to represent relationships between separate forms. Often these elements are best understood by bearing in mind that the project's XML file defines not only the series of interfaces that will be viewed by the user but also the schema of the database into which their submissions will be saved.

Note that these elements will still inherit attributes from the abstract notion of a Field.

<a name="BelongsTo"></a>
### &lt;BelongsTo&gt;

The BelongsTo element is used to declare a one-to-many relationship between an instance of this form and an instance of the "owning" form.

Imagine that we are collecting data about school pupils and their pets. We might design one form to collect data about the pupil, and then a separate form to be used for each pet that they own. In this design, however, we would need some way to express that each submission for the "pet" form _belongs to_ a particular submission for the "pupil" form. Apart from columns representing the data we are collecting for each pet (such as name, age etc), a database table holding entries for pets would also need a column holding a value for a [_foreign key_](http://en.wikipedia.org/wiki/Foreign_key) that maps from each entry in the "pets" table to a particular entry in the "pupils" table.

To express this kind of relationship within Sapelli, the BelongsTo element is included within a form description, with attributes used in order to declare which form this one "belongs to" as well as how the "owning" form should be presented to the user.

As with other types of field, it is possible to jump to a BelongsTo simply by setting the _jump_ attribute of the source field to the ID of the destination BelongsTo element. However to express the desire to __edit__ a foreign form after jumping to a BelongTo element, it is necessary to include an _argument_ as a child element within the __source__ field:
```
<Argument param="edit" value="true"/>
```

Note that BelongsTo can also be used to express one-to-one relationships between form instances by setting the _hold_ attribute to false (see below).

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| form | Yes | The ID of a different form | n/a | The ID of the form to which this one "belongs" (e.g. the "pet" form belongs to the "pupil" form). |
| hold | No | true, false | false | Whether or not an instance of the "owning" form (e.g. "pupil") should be remembered. If "true", any submissions of the "owned" form (e.g. "pet") will be associated with the same instance of the owning form until the user explicitly requests that a new instance of the owning form be created (a one-to-many relationship). If "false" the user will be prompted to create a new instance of the "owning" form each time they start a new instance of the "owned" form (a one-to-one relationship). |

<a name="Constraint"></a>
### &lt;Constraint&gt;

Constraint elements are not fields and can only be used as child elements of a relationship field such as [BelongsTo](#BelongsTo). They are used to impose constraints on the set of form instances that can be included on the "foreign" side of that relationship, in a fashion similar to the constraints used when constructing a query on a relational database.

A Constraint is constructed by specifying the column that will be considered for constraint, and then the property with which to constrain values in this column. Continuing the example described above, when declaring that an instance of the "pet" form belongs to an instance of the "pupil" form we might want to only consider pupils who have confirmed that they do indeed own a pet. This would be achieved by adding a Constraint to our BelongsTo over some "hasPet" column such that the value in this column must equal "true".

Each Constraint can only act on a single columnm, however if multiple Constraints are imposed on a single relationship field then they will be combined with the "AND" operator.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| column | Yes | The ID of a field in the "foreign" form | n/a | The ID of the field whose value we will use to constrain the set of instances of the "foreign" form in the relationship. |
| __One of __ {smaller, smallerEqual, equal, notEqual, greaterEqual, greater} | Yes | The value to use in this condition | n/a | The value against which every value in the specified column should be compared, using the specified comparision operator.

<a name="LinksTo"></a>
### &lt;LinksTo&gt;

The LinksTo element is used to create a navigational jump from one form into another, without any relationship between the two forms being represented in their schemas (unlike BelongsTo).

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_id_](#id) |||||
| [_caption_](#caption) (_alias_: [_label_](#caption)) |||||
| [_optional_](#optional) |||||
| [_jump_](#jump) |||||
| [_description_](#description) (_alias_: [_desc_](#description)) |||||
| [_skipOnBack_](#skipOnBack) |||||
| [_showOnCreate_](#showOnCreate) |||||
| [_showOnEdit_](#showOnEdit) |||||
| [_editable_](#editable) |||||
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
| form | Yes | The ID of a different form | n/a |The ID of the form to link to. |

<a name="Trigger"></a>
### &lt;Trigger&gt;

A Trigger is used to jump to a particular field in the form when the user presses a particular hardware key on the collection device. It can also be used to enact a jump after a specified timeout. Once declared, a Trigger will apply to the entire form unless contained in a Page, in which case it only applies to that Page.

| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- | --- |
| [_jump_](#jump) |||| The ID of the field to jump to when this trigger is activated. |
| key, keys TODO | No | A list of keys in {BACK, SEARCH, HOME, VOLUME_DOWN, VOLUME_UP, VOLUME_MUTE}, separated by &#124;, or "ANY" | n/a | The key(s) that will activate this trigger when pressed |
| fixedTimer | No | Any positive integer | No timeout | The duration (in seconds) to wait before enacting the specified jump. |

