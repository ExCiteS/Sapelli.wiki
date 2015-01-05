Sapelli adopts the BCP-47 standard for declaring languages within a project (e.g. for speech synthesis in audio feedback). According to the [official IETF document](https://tools.ietf.org/html/bcp47) on this standard,

> A language tag is composed from a sequence of one or more "subtags", each of which refines or narrows the range of language identified by the overall tag. Subtags, in turn, are a sequence of alphanumeric characters (letters and digits), distinguished and separated from other subtags in a tag by a hyphen ("-", [Unicode] U+002D).

This specification describes language tabs such as "en-GB" (British English) in which an initially broad language declaration ("en" for English) is made more specific by the addition of a subtag declaring a particular region ("GB" for British). Subtags that follow the initial language subtag can specify a region, a variant, an extension or a script for that language - hence it can be legal for tags to be formed of more than two subtags. Subtags must be declared in the following order, each separated by a hyphen:

- Primary language subtag (non-optional)
- Language extension subtag (optional, usually omitted)
- Script subtag (optional, usually omitted)
- Region subtag (optional)
- Variant subtag (optional, usually omitted)

The list of valid registered subtags can be found [here](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry). Alternatively, [this tool](http://schneegans.de/lv/) can be used to confirm whether or not potential subtag combinations are valid.

Note that the Android platform's support for the synthesis of text is limited to a small subset of valid language declarations. Google does not seem to maintain a list of these supported languages, hence if a form designer is unsure of whether or not a specific language can be synthesised on the Android platform (the likelihood of which will decrease with the number of speakers of the language and the technological advancement of the areas in which it is spoken) then they should consider recording their own audio descriptions where necessary.