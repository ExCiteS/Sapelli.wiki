
# Walkthrough of a Sapelli Project

The structure of a Sapelli project is best explained using an example. This section will explore the "Transport Demo" example project which can be downloaded [here](https://www.ucl.ac.uk/excites/software/sapelli/Transport_Demo_v2.2.sap). If you are unable to download the project, its XML file is reproduced in full at [the end of this section](#transport).

## General structure
Sapelli projects are simply ZIP files renamed to have a ".sapelli" or ".sap" extension and consist of the project description (as an XML file) bundled with any other resources that are required for data collection. In order to ensure compatibility with the Collector app, the top-level contents of this ZIP must be as follows:

* PROJECT.xml -- the XML file that holds the configuration of the project along with the transmission settings
* /snd (optional) -- a folder containing sound files to be used within the project
* /img (optional) -- a folder containing image files to be used within the project

The Transport Demo omits the "/snd" folder as no custom sounds are played during data collection.

Within the "/img" and "/snd" folders, files should be given short but descriptive filenames so that they can easily be referred to in the XML file. Sapelli does not support a hierarchical structuring of resources within these folders - they must all be stored at the top-level of their corresponding folder in order to be included in the project.

Note that Sapelli supports the inclusion of both conventional raster graphics and ".svg"/".svgz" vector graphics in the "/img" folder. In most cases vector graphics are preferable as they generally have a lower file size while the image can be scaled to an arbitrarily large size without any detriment to quality.

## The PROJECT.xml file

The PROJECT.xml file describes the data model and the corresponding series of interfaces that will be presented to the user during data collection. Since a detailed description of the contents of this file is provided in the [XML specification](XML specification.md) we will just take a glance at some important sections.

Any XML file is a hierarchical list of _elements_ (represented by _tags_) which may themselves either be standalone elements, or contain a set of _child_ elements.

A standalone element has a tag of the form

```
<StandAloneElement />
```
Where `StandAloneElement` is the _tag_ _name_. This element is terminated by the forward-slash `/` within the tag.

By contrast, an container element has a tag of the form
```
<ContainerElement>
  <ChildElement1 />
    <ChildElement2>
      ...
    </ChildElement2>
</ContainerElement>
```
Here the container element is terminated by the `</ContainerElement>` tag that appears after the list of child elements (which may themselves have children, and so on).

Both standalone and container elements can have a list of __attributes__ within their starting tag. Attributes are always presented in the form `attributeName="attributeValue"` and their order within the tag does not matter. For example,
```
<StandAloneElement id="14" />
```
Describes a StandAloneElement with a single attribute `id` whose value is `14`.

### Project declaration

The PROJECT.xml file has only one outer element: the `SapelliCollectorProject` element.

```
<SapelliCollectorProject id="1234" name="Transport Demo" defaultLanguage="en-GB" version="2.2">
...
</SapelliCollectorProject>
```

This element declares various aspects of the project as a whole, such as its name, ID and version. From the line above we can see that our project is named "TransportDemo", has an ID of 1234, a default language of "en-GB" (or British English) and the version number 2.2.

The `SapelliCollectorProject` element of our file has two child elements: [`Configuration`](#configuration) and [`Form`](#form).

<a name="configuration"></a>
### Project configuration

The `Configuration` element houses any settings that are general to the project but not specific to a data collection form. This includes settings for the transmission of records or for logging user actions. Each project can only have one `Configuration` element, and the `Configuration` tag does not itself have any attributes.

```
<Configuration>
  <Logging enabled="true" />
</Configuration>
```

In our sample project, the `Configuration` element is used to enable logging.

<a name="form"></a>
### Data collection forms
A project can have one or more `Form` elements. These element map directly to the actual data collection that takes place in the project - a single form encapsulates a set of fields that should be grouped together.

The "Transport Demo" project has a single form, with the ID "Survey".

```
<Form id="Survey">
...
</Form>
```

<a name="field"></a>
### Individual fields

Fields are the only valid child elements of a `Form`. With some exceptions, each field element represents a column in the data model -- it is in this way that there is a clear translation from a data model to a Sapelli data collection project.

One example of a field used in this project is the `Photo` field:
```
<Photo id="Picture" max="1" optional="true"/>
```
This is a standalone element that represents a cue for the user to submit a photo taken using the Android device's inbuilt camera. We see that the form designer has specified some attributes about this field:

* `id="Picture"` - this specifies the ID of this field, which corresponds to the title of the column in the data model
* `max="1"` - referring to the full [XML specification](XML specification.md) informs us that this means the user may only submit a single photo for this form
* `optional="true"` - this specifies that the user is not obligated to submit data for this field and thus that it can be skipped

### Decision trees
A more complex type of field is the `Choice`, which represents a decision tree -- a hierarchical set of pictorial options from which the user can pick a single answer. These pictorial decision trees have proven to be invaluable tools for data collection in non-literate communities and thus we have endeavoured to make their creation as simple as possible within Sapelli.

The hierarchical nature of a decision tree corresponds well to the hierarchical structure of an XML file and thus we build a single "choice field" out of multiple nested `Choice` elements. Only one data point is collected for a single tree, with the "leaves" of the tree representing possible values that the user can select.

The nested `Choice` elements in our example project corresponds to the following decision tree:

![Diagram of the Transport Demo decision tree](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/XML%20format/Examples/Transport%20Demo%20Overview.png)
<a name="transport"></a>
### Transport Demo: PROJECT.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<SapelliCollectorProject id="1234" defaultLanguage="en-GB" name="Transport Demo" version="2.2">
  <Configuration>
    <Logging enabled="true" />
  </Configuration>
  <Form id="Survey">
    <Choice id="TransportMode" cols="1">
      <Choice img="private.svg" value="Private">
        <Choice img="motorised.svg" value="Motorised" rows="3">
          <Choice img="car.svg" value="Car"/>
          <Choice img="motorcycle.svg" value="Motorcycle"/>
          <Choice img="scooter.svg" value="Scooter"/>
        </Choice>
        <Choice img="unmotorised.svg" value="Unmotorised" rows="3">
          <Choice img="bicycle.svg" value="Bicycle"/>
          <Choice img="skateboard.svg" value="Skateboard"/>
          <Choice img="walking.svg" value="Walking" jump="Position"/>
        </Choice>
      </Choice>
      <Choice img="public.svg" value="Public" cols="2">
        <Choice img="bus.svg" value="Bus"/>
        <Choice img="tram.svg" value="Tram"/>
        <Choice img="subway.svg" value="Subway"/>
        <Choice img="train.svg" value="Train"/>
      </Choice>
    </Choice>
    <Photo id="Picture" max="1" optional="true"/>
    <Location id="Position" type="GPS" timeout="120" optional="true"/>
    <Choice id="Confirmation" noColumn="true" showCancel="false" showForward="false">
      <Choice img="ok.svg" alt="Confirm" showBack="false" showCancel="false" showForward="false">
        <Choice img="restart.svg" alt="Another" jump="_SAVE+LOOPFORM"/>
        <Choice img="exit.svg" alt="Exit" jump="_SAVE+EXITAPP"/>
      </Choice>
      <Choice img="cancel.svg" alt="Discard" jump="_LOOPFORM"/>
    </Choice>
  </Form>
</SapelliCollectorProject>

```

## What now?

If you haven't done so already, please refer to the [XML specification](XML specification.md) for a more detailed description of each part of a Sapelli project file.
