Each project is a zip file – renamed to have a .sapelli extension – containing an XML file called PROJECT.xml which defines the structure of the project, as well as the pictorial icons (img folder) and sounds (snd folder) that are used in the user interface. 

Decision trees are built by nesting &lt;Choice&gt; nodes, where the outermost node represents the first decision that must be made. Users navigate the decision space by repeatedly selecting a child node until they reach a leaf node, which represents a final selected value. This hierarchic description makes the structure of the decision space immediately apparent by looking at the XML code. Sapelli also supports conventional 
textual forms — containing widgets like checkboxes, text fields, etc. In order to avoid repetition, "jumps" to another branch of the same decision tree are supported. Capturing of photos, audio recordings and location (with GPS coordinates) can easily be enabled by adding the corresponding XML tag.

Download our [Example Project](https://www.ucl.ac.uk/excites/software/sapelli/Transport_Demo_v2.0.excites) and its [decision tree](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/XML%20format/Examples/transport_XML.pdf?raw=true) documentation.

<img src="https://raw.githubusercontent.com/ExCiteS/Sapelli/master/Documentation/XML%20format/XML%20diagram.png"  width="400px" align="right"/>

### XML Reference (version 2)
**Subject to change until final Sapelli v2.0 release**


[&lt;SapelliCollectorProject&gt;](#SapelliCollectorProject)

- [&lt;Configuration&gt;](#Configuration)
  - [&lt;Logging&gt;](#Logging)
  - [&lt;Transmission&gt;](#Transmission)
    - [&lt;DropboxUpload&gt;](#DropboxUpload)
    - [&lt;HTTPUpload&gt;](#HTTPUpload)
    - [&lt;SMSUpload&gt;](#SMSUpload)
    - [&lt;Encryption&gt;](#Encryption)
- [&lt;Form&gt;](#Form)
  - [_Field_](#Field)
    - [&lt;Page&gt;](#Page)
    - [&lt;Choice&gt;](#Choice)
    - [&lt;Location&gt;](#Location)
    - [&lt;Orientation&gt;](#Orientation)
    - [_Media_](#Media)
      - [&lt;Audio&gt;](#Audio)
      - [&lt;Photo&gt;](#Photo)
      - [&lt;Video&gt;](#Video)
    - [&lt;Button&gt;](#Button)
    - [&lt;Label&gt;](#Label)
    - [&lt;Text&gt;](#Text)
    - [&lt;Check&gt;](#Check)
    - [&lt;List&gt;](#List)
      - [&lt;Item&gt;](#Item)
    - [&lt;Multilist&gt;](#Multilist)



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

<a name="Field"></a>
### _Field_

A field is an abstract notion of some item in a form which can be used to collect (usually a single piece of) data from the user. For example, fields can be used to collect a choice that a user makes given a list of options (a [Choice](#Choice)) or to request that the user take a photo and attach it to the record (a [Photo](#Photo)).

All fields share the following basic attributes (although their functionality may be altered in some special cases): 

| Attribue        | Required    | Values                                 | Default Value | Explanation        |
|-----------------|-------------|----------------------------------------|---------------|--------------------|
| id              | Yes if root | Any String                            | n/a             |
| value           | No          | Any String                            | =id             |
| optional        | No          | true, false                           | false           |
| jump            | No          | Any String (id of a Field)            | n/a             |

<a name="Choice"></a>
### &lt;Choice&gt; 

| Attribute       | Required    | Values                                | Default Value   |
| ----------------|-------------| ------------------------------------- |-----------------|
| id              | Yes if root | Any String                            | n/a             |
| value           | No          | Any String                            | =id             |
| optional        | No          | true, false                           | false           |
| jump            | No          | Any String (id of a Field)            | n/a             |
| img             | No          | Relative Path to Image File           | n/a             |
| answerDesc      | No          | String containing the description of the choice used by TTS if audioFeedback is enabled or path to audio file (relative snd/ folder)                    | n/a             |
| questionDesc    | No          | String containing the description of the question imposed by the choice used by TTS if audioFeedback is enabled or path to audio file (relative snd/ folder)| n/a             |
| alt             | No          | Any String                            | n/a             |
| backgroundColor | No          | Hex Colour String (e.g. #000000)      | “#FFFFFF”       |
| cols            | No          | Any positive Integer                  | 1               |
| rows            | No          | Any positive Integer                  | 2               |
| noColumn        | No          | true, false                           | false           |
| crossed         | No          | true, false                           | false           |
| crossColor      | No          | Hex Colour String (e.g. #000000)      | "#A5FF0000" (Red with 65% alpha)|
| showBack        | No          | true, false                           | true            |
| showCancel      | No          | true, false                           | true            |
| showForward     | No          | true, false                           | true            |

<a name="Location"></a>
### &lt;Location&gt;
| Attribute | Required | Values | Default value |
| --- | --- | --- | --- |
| id | Yes | Any String | n/a |
| optional | No | true, false | false |
| jump | No | Any String (id of another Field) | n/a |
| type | No | any, GPS, network | GPS |
| startWithForm | No | true, false | true |
| waitAtField | No | true, false | false |
| timeout | No | Any positive Integer (seconds) | 300s (5min) |
| maxAge | No | Any positive Integer (seconds) | 600s (10min) |
| maxAccuracyRadius | No | Any positive Float (meters) | 75.0m |
| useBestKnownLocationOnTimeout | No | true, false | true |
| doublePrecision | No | true, false | false |
| storeAltitude | No | true, false | true |
| storeBearing | No | true, false | false |
| storeSpeed | No | true, false | false |
| storeAccuracy | No | true, false | true |
| storeProvider | No | true, false | false |
| showBack | No | true, false | true |
| showCancel | No | true, false | true |
* When _startWithForm_=true the app will start listening for locations (using an appropriate LocationProvider  as defined by the _type_ attribute) at the start of the form, any new location is compared with the previous best one and stored as the new best one if it is better
* When a _location_ field is reached the current best known location will be used if _waitAtField_ is not true and if it recent and accurate enough (as defined by the maxAge and maxAccuracyRadius attributes) and has an appropriate provider (as defined by the _type_ attribute)
* When _waitAtField_=true the app will show the waiting screen and try to use each *new* location that is received after that point in time, if a location is received that is recent and accurate enough (as defined by the _maxAge_ and _maxAccuracyRadius_ attributes) and has an appropriate provider (as defined by the type attribute) it will be used and the app will move on to the next field
* When no (good enough) location is received before the _timeout_ happens the app will use the best known location if _useBestKnownLocationOnTimeout_=true.


<a name="Orientation"></a>
### &lt;Orientation&gt;
| Attribute | Required | Values | Default value |
| --- | --- | --- | --- |
| id | Yes | Any String | n/a |
| optional | No | true, false | false |
| jump | No | Any String (id of another Field) | n/a |
| storeAzimuth | No | true, false | true |
| storePitch | No | true, false | true |
| storeRoll | No | true, false | true |
| showBack | No | true, false | true |
| showCancel | No | true, false | true |
* Azimuth is the rotation around the Z axis, varying from 0° to 360°. 0° means the top of the device is pointing to magnetic North.
* Pitch is the rotation around the X axis, varying from -90° to 90°. 90° mean the device is pointed to the ground, -90° means it is pointed to the sky.
* Roll: Rotation around the Y axis, varying from -180° to 180°. 0° means the device is lying on its back (screen facing upwards), (-)180° means it is lying on its "face" (screen facing downwards).
* More info: [http://developer.android.com/reference/android/hardware/SensorManager.html#getOrientation(float[], float[])](http://developer.android.com/reference/android/hardware/SensorManager.html#getOrientation(float[], float[]))



<a name="Audio"></a>
### &lt;Audio&gt;
| Attribute | Required | Values | Default value | Explanation |
| --- | --- | --- | --- |
| id | Yes | Any String | n/a | |
| optional | No | true, false | false | Whether or not this field can be skipped |
| jump | No | Any String (id of another Field) | n/a | Which field to jump to once this field has been completed /? |
| max | No | positive Integer | 255 | The maximum number of audio recordings that can be associated with this field
| disableField | No | Relative Path to Image File | n/a | /?
| startRecImg | No | Relative Path to Image File | n/a | Path to a file containing the custom image to be used for the "start recording" button |
| stopRecImg | No | Relative Path to Image File) | n/a | Path to a file containing the custom image to be used for the "stop recording" button |
| backgroundColor | No | Colour String (e.g. #000000) | "#FFFFFF" | /? No longer relevant? |
| useNativeApp | No | true, false | false | /? not used? |
| showBack | No | true, false | true | Whether or not the "back" control button should be displayed when in this field |
| showCancel | No | true, false | true | Whether or not the "cancel" control button should be displayed when in this field |
| showForward | No | true, false | true | Whether or not the "forward" control button should be displayed when in this field |

<a name="Photo"></a>
### &lt;Photo&gt;

| Attribute       | Required | Values | Default value |
| --------------- | -------- | ------ | --- |
| id              | Yes      | Any String | n/a |
| optional        | No       | true, false | false |
| jump            | No       | any String (id of another Field) | n/a |
| max             | No       | positive Integer | 255 |
| disableField    | No       | any String (id of another Field) | n/a |
| useFrontCamera  | No       | true, false | false |
| captureImg      | No       | Relative Path to Image File  | n/a |
| approveImg      | No       | Relative Path to Image File  | n/a |
| discardImg      | No       | Relative Path to Image File  | n/a |
| backgroundColor | No       | Color String (e.g. #000000) | "#FFFFFF" |
| flash           | No       | on, always, true, auto, off, never, false | auto |
| useNativeApp    | No       | true, false | false |
| showBack        | No       | true, false | true |
| showCancel      | No       | true, false | true |