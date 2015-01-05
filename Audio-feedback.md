The latest version of the Sapelli data collection application includes support for audio feedback. This feature enables descriptions of various items on the display to be spoken aloud by the data collection advice, to further aid the user's understanding of the interface.

Form designers who wish to use audio feedback during data collection can choose to pre-record descriptions of interface items, or to instead type the description in plain text so that it will be synthesised by the Android operating system. Designers must be aware that Android will only be able to synthesise languages which are widely spoken within the OS's user base.

## Settings for audio feedback

Two general settings are required to enable audio feedback:

* **Audio feedback mode** - controls when audio feedback should be played. This is specified using the [audioFeedback](XML-specification#audioFeedback) at the form level. The options for this setting are _none_ (never play audio feedback), _long_\__click_ (play the audio description of an item when the user long-clicks on that item) and _sequential_ (sequentially play the audio description of each item on the page where available).

* **Audio synthesis language** - controls which language is used when synthesising the provided textual descriptions (if the form designer has not chosen to pre-record the descriptions). Languages can be specified using the defaultLanguage attribute both at the [project level](XML-specification#projDefaultLanguage) and at the [form level](XML-specification#formDefaultLanguage). Form-specific language settings will override the project language if both are specified. Please read [this document](#Declaring languages) for an explanation of how to declare a language in a Sapelli project.

The method for adding audio descriptions to particular items that appear on the interface can be understood by reading the [XML specification](XML-specification).

## Support for audio feedback within the Sapelli application

Currently, audio feedback is only enabled for Choice fields, along the controls that appear at the top of the interface.

### Audio feedback behaviour on Choice fields

Remember that [Choice fields](XML-specification#Choice) represent a decision tree of options from which the user can select a single answer. Except for the root and leaf items, all items in a decision tree can be presented both as a question and an answer. Thus, in most cases where audio feedback is to be used on Choice fields, the form designer should specify two separate audio descriptions for each item.

With audio feedback on _long_\__click_ mode, the current **question** description will be played as soon as the user enters a new level of the decision tree. No other audio description will be played unless the user long-clicks on a particular option that is on display, in which case the **answer** description corresponding to that item will be played.

With audio feedback on _sequential_ mode, the current question description will be played and then each of the answer descriptions will be played for the options presented on the screen. When the answer description is played for a particular item, its visual representation will be animated to reflect that it corresponds to what is being heard by the user.

### Audio feedback behaviour on controls

Regardless of whether the audio feedback is set to _long_\__click_ or _sequential_, the audio description for each of the controls will only be played when it is long-clicked by the user.