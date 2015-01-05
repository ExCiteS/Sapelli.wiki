# Disambiguation of terms

The terms "Project", "Form" and "Page" may initially sound as though they have similar meanings but in fact they refer to very specific things in Sapelli.

A **Form** is a tool used for data collection, that consists of a set of data fields whose values will be supplied by the user. A **Project** is the container for all Forms that are to be used for a related purpose, along with settings that apply to all such Forms (including transmission configurations).

A **Page** is a type of data field that does not itself collect any data. Instead it is able to contain other data fields and display these multiple fields simultaneously, in a vertical list. If the same fields were to be displayed without a containing Page element then each field would be presented one-at-a-time with a single field's interface consuming the entire screen. In this sense, a Page allows the project designer to emulate a traditional paper "form" with a series of fields for the user to fill out. However, it is important not to confuse the Page with the conceptual Form when working with Sapelli.

A **Project** contains one or more **Forms**. Each **Form** contains one or more fields, some of which may be **Pages**. A **Page** also contains one or more fields, but cannot itself contain another Page.

# Appearance and behaviour of a Page

Since a Page displays multiple fields on a single screen, it is sometimes necessary that the appearance of each such field is altered to fit this new constraint. Often, the page-specific representation of a field will appear as a button which, when clicked, takes the user to the traditional full-screen representation of that field. Once an appropriate piece of data has been collected for this field the user is returned to the containing Page. An attempt is made to reflect the data that has been submitted for such a field in its Page representation so that the user does not have to re-enter the field to confirm their answer - an example of this can be seen in Choice fields, which display a small pictorial or textual representation of the user's choice:

![A Choice field displayed as part of a Page](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/Screenshots/Choice%20field%20on%20page.png)
_**Left**: a Choice field preceded by two Text fields which the user is yet to enter._

_**Centre**: clicking the Choice field's Page representation takes the user to the full-screen decision tree._

_**Right**: the user selects a leaf of the decision tree and is returned to the Page, but can see the selection they have made for the Choice field._

Other fields, such as Text fields, have a more obvious Page representation and thus can be manipulated without leaving the Page screen:

![A Text field displayed as part of a Page](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/Screenshots/Text%20field%20page.png)
_The user can interact directly with the Page representation for a Text field._

If the user is yet to submit a value for a non-optional field within a Page then they will be unable to leave that Page until a value is submitted. This is communicated to the user by highlighting uncompleted fields when the user attempts to leave the Page:

![A Text field is incomplete](https://github.com/ExCiteS/Sapelli/blob/master/Documentation/Screenshots/Text%20field%20page%20incomplete.png)
_The user is prevented from leaving the Page because they are yet to complete the second Text field._