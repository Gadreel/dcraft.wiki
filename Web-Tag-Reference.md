TODO

All of the regular html tags work as normal. However, a number of enhanced tags are provided to simplify the coding process.  These enhanced tags all begin with an module name (e.g. dc, dcf, dcm) a period and then an uppercase tag name.  All enhanced tags and enhanced attributes will use uppercase names, while all regular html tags and attributes should use lowercase.

An example of a enhanced tag is `dc.Html` which is a replacement for `html` and provides a number of features - especially including all the standard header code for you.

## Standard Tags with Enhanced Attributes

TODO

## Enhanced Tags

### dc.Button

#### Attributes

- Label = button name, empty for none
- Icon = which FA icon to use, empty for none
- Page = page the button opens
- Click = function called when clicked
- To = direct value for href

### dc.Callout

#### Attributes

- Title: title for the callout box
- Scope: Default, Primary, Success, Info, Warning, Danger

### dc.Html

#### Attributes

- Cms: the default CMS feature, pull content for this Page feed
- CmsPath: path to pook for the CMS content on (in Page feed)
- Skeleton: file to use as the skeleton (template) for the content, not including the CMS content

TODO explain specials like dc.Require

### dc.Label

#### Attributes

- Title: title for the label box
- Scope: Default, Primary, Success, Info, Warning, Danger

### dc.Link

#### Attributes

- Label = button name, empty for none
- Icon = which FA icon to use, empty for none
- Page = page the button opens
- Click = function called when clicked
- To = direct value for href

### dc.Markdown

#### Attributes

- Mode: Sage, Unsafe

### dc.MixIn

#### Attributes

- Cms: the default CMS feature, pull content for this Page feed
- CmsPath: path to pook for the CMS content on (in Page feed)

### dc.PagePart

#### Attributes

- For:
- Format:
- Locale:

### dc.Panel

#### Attributes

- Title: title for the panel header
- Scope: Default, Primary, Success, Info, Warning, Danger

### dc.ServerScript

TODO

## Enhanced Fragment Tags

### dc.IncludeFrag

### dc.Param

### dc.Fragment

### dc.IncludeParam

## Enhanced Form Tags

TODO

dcf.Form
dcf.Text
dcf.Password
dcf.Hidden
dcf.Label
dcf.InputControl
dcf.Aligned
dcf.FormButtons
dcf.SubmitButton
dcf.AlignedInstructions
dcf.Instructions
dcf.ButtonGroup
dcf.Select
dcf.TextArea
dcf.MultiText
dcf.YesNo
dcf.RadioGroup
dcf.HorizRadioGroup
dcf.RadioButton
dcf.Checkbox
dcf.CheckGroup
dcf.HorizCheckGroup
dcf.CheckInput


## Enhanced CMS Tags

TODO


### dc.QotD

### dc.ServerInfo
