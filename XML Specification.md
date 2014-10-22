Each project is a zip file – renamed to have a .sapelli extension – containing an XML file called PROJECT.xml which defines the structure of the project, as well as the pictorial icons (img folder) and sounds (snd folder) that are used in the user interface. 

Decision trees are built by nesting &lt;Choice&gt; nodes, where the outermost node represents the first decision that must be made. Users navigate the decision space by repeatedly selecting a child node until they reach a leaf node, which represents a final selected value. This hierarchic description makes the structure of the decision space immediately apparent by looking at the XML code. Sapelli also supports conventional 
textual forms — containing widgets like checkboxes, text fields, etc. In order to avoid repetition, "jumps" to another branch of the same decision tree are supported. Capturing of photos, audio recordings and location (with GPS coordinates) can easily be enabled by adding the corresponding XML tag.

Download our [Example Project](https://www.ucl.ac.uk/excites/software/sapelli/Transport_Demo_v2.0.excites) and its [decision tree](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/XML%20format/Examples/transport_XML.pdf?raw=true) documentation.

<img src="https://raw.githubusercontent.com/ExCiteS/Sapelli/master/Documentation/XML%20format/XML%20diagram.png"  width="400px" align="right"/>

### XML Reference (version 2)
**Subject to change until final Sapelli v2.0 release**

[&lt;SapelliCollectorProject&gt;](#SapelliCollectorProject)<br/><br/>
[&lt;Configuration&gt;](#Configuration)<br/>
[&lt;Logging&gt;](#Logging)<br/>
[&lt;Transmission&gt;](#Transmission)<br/>
[&lt;DropboxUpload&gt;](#DropboxUpload)<br/>
[&lt;HTTPUpload&gt;](#HTTPUpload)<br/>
[&lt;SMSUpload&gt;](#SMSUpload)<br/>
[&lt;Encryption&gt;](#Encryption)<br/><br/>
[&lt;Form&gt;](#Form)<br/>
[&lt;Page&gt;](#Page)<br/>
[&lt;Choice&gt;](#Choice)<br/>
[&lt;Location&gt;](#Location)<br/>
[&lt;Orientation&gt;](#Orientation)<br/>
[&lt;Audio&gt;](#Audio)<br/>
[&lt;Photo&gt;](#Photo)<br/>
[&lt;Button&gt;](#Button)<br/>
[&lt;Label&gt;](#Label)<br/>
[&lt;Text&gt;](#Text)<br/>
[&lt;Check&gt;](#Check)<br/>
[&lt;List&gt;](#List)<br/>
[&lt;Multilist&gt;](#Multilist)<br/>
[&lt;Item&gt;](#Item)<br/>

<br/><br/><br/>


<a name="SapelliCollectorProject"></a>
### &lt;SapelliCollectorProject&gt;

| Attribute  | Required | Values                     | Default Value |
| -----------|----------| -------------------------- |---------------|
| id         | Yes      | Unsigned Integers (24 bit) | n/a           |
| name       | Yes      | Any String                 | n/a           |
| format     | No       | Unsigned Integers          | 2             |
| variant    | No       | Any String                 | null          |
| version    | No       | Any String                 | 0             |
| startForm  | No       | Any String (id of a Form)  | (first form)  |


<a name="Configuration"></a>
### &lt;Configuration&gt;
No Attributes.

<a name="Logging"></a>
### &lt;Logging&gt;
| Attribute  | Required | Values      | Default Value |
| -----------|----------| ----------- |---------------|
| enabled    | No       | true, false | true          |

<a name="Transmission"></a>
### &lt;Transmission&gt;
No Attributes.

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

| Attribute             | Required | Values                                | Default Value   |
| ----------------------|----------| ------------------------------------- |-----------------|
| id                    | Yes      | Any unique String                     | n/a             |
| schema-version        | No       | Any Integer                           | 0               |
| storeEndTime          | No       | true|false                            | false           |
| startField            | No       | Any String (id of a Field)            | (first field)   |
| clickAnimation        | No       | true, false                           | true            |
| screenTransition      | No       | none, vertical, horizontal            | none            |
| audioFeedback         | No       | none, long_click, sequential          | none            |
| obfuscateMediaFiles   | No       | true, false                           | false           |
| next                  | No       | loopform, exitapp, prevform           | “loopform”      |
| saveSound             | No       | Relative path to sound file           | null            |
| saveVibrate           | No       | true, false                           | true            |
| forwardButtonImg      | No       | Relative Path to Forward Button Image | null            |
| forwardButtonDesc     | No       | any String                            | "Forward"       |
| cancelButtonImg       | No       | Relative Path to Cancel Button Image  | null            |
| cancelButtonDesc      | No       | any String                            | "Cancel"        |
| backButtonImg         | No       | Relative Path to Back Button Image    | null            |
| backButtonDesc        | No       | any String                            | "Back"          |
| buttonBackgroundColor | No       | Hex Colour String (e.g. #000000)      | "#BABABA" (grey)|
| shortcutImage         | No       | Relative Path to Shortcut Button Image| null            |
| singlePage            | No       | true, false                           | false           |
 
<a name="Choice"></a>
### &lt;Choice&gt; 

| Attribute       | Required    | Values                                | Default Value   |
| ----------------|-------------| ------------------------------------- |-----------------|
| id              | Yes if root | Any String                            | n/a             |
| value           | No          | Any String                            | =id             |
| optional        | No          | true, false                           | false           |
| jump            | No          | Any String (id of a Field)            | n/a             |
| img             | No          | Relative Path to Image File           | n/a             |
| answerDesc      | No          | String containing the description of the choice used by TTS if audioFeedback is enabled<br /><br /> 
or path to audio file (relative snd/ folder)                            | n/a             |
| questionDesc    | No          | String containing the description of the question imposed by the choice used by TTS if audioFeedback is enabled<br /><br /> 
or path to audio file (relative snd/ folder)                            | n/a             |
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
| Attribute | Required | Values | Default value |
| --- | --- | --- | --- |
| id | Yes | Any String | n/a |
| optional | No | true, false | false |
| jump | No | Any String (id of another Field) | n/a |
| max | No | positive Integer | 255 |
| disableField | No | Relative Path to Image File | n/a |
| startRecImg | No | Relative Path to Image File | n/a |
| stopRecImg | No | Relative Path to Image File) | n/a |
| backgroundColor | No | Colour String (e.g. #000000) | "#FFFFFF" |
| useNativeApp | No | true, false | false |
| showBack | No | true, false | true |
| showCancel | No | true, false | true |
| showForward | No | true, false | true |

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