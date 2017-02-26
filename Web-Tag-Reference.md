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

### dcm.Feed

#### Attributes


#### Examples

**Blog**


**Event Listing**


**Schedule**


**Articles**


#### Research

**LWV HOME BLOG FEED**

- Show the latest first, going back in time.
- Do not show entires more than 1 day in the future
- Show max of 2 entries

```
<dcm.Feed Channel="Blog" Start="P1D" Max="2">
	<a class="ui-link" href="/Blog/@val|Field|Slug@">
		<h3>@val|Field|Title@</h3>
		<img src="@val|Field|Image@" />
		<dc.Markdown><![CDATA[@val|Field|Summary@ [Read More](/Blog/@val|Field|Slug@)]]></dc.Markdown>
	</a>
</dcm.Feed>
```

**LWV HOME SCHEDULE FEED**

- Show the oldest first, going forward in time
- Do not show entries that have already passed
- Show max of 5 entries

```
<dcm.Feed Channel="Schedule" Reverse="true" Start="P0D" Max="5">
	<p>
		@val|Field|StartAt|tdfmt:MMMM~dd yyyy@ @val|HasField|EndAt|-@ @val|Field|EndAt|tdfmt|MMMM~dd@

		<a class="ui-link" href="/Schedule">
			@val|Field|Title@
		</a>
	</p>
</dcm.Feed>
```

**LWV HOME NEWS FEED**

- Show the latest first, going back in time.
- Do not show entires more than 1 day in the future
- Show max of 2 entries

```
<dcm.Feed Channel="News" Start="P1D" Max="2">
	<div>
		<a class="ui-link" href="/News/@val|Field|Slug@">
			<h3>@val|Field|Title@</h3>
			<img src="@val|Field|Image@" />
			<dc.Markdown><![CDATA[@val|Field|Summary@ [Read More](/News/@val|Field|Slug@)]]></dc.Markdown>
		</a>
	</div>
</dcm.Feed>
```

**MEM HOME EVENTS FEED**

- Show the oldest first, going forward in time
- Do not show entires more than 1 day in the past
- Show max of 12 entries
- Same code used on Calendar page for second column

```
<dcm.Feed Channel="Calendar" Reverse="true" Start="-P1D" Max="2">
	<dc.Link class="event-entry" Page="/Calendar/@val|Path@">
		<div class="event-title"><h3>@val|Field|Title@</h3></div>
		<div class="event-date">@val|Field|StartAt@</div>
		<dc.Markdown class="event-content"><![CDATA[@val|Field|Description@ [Read More](/News/@val|Field|Slug@)]]></dc.Markdown>
	</dc.Link>
</dcm.Feed>
```

**MEM EVENT DETAIL FEED**

```
<dcm.FeedDetail Channel="Calendar" PathPart="1" PageMain="true">
	<div class="event-title"><h3>@val|Field|Title@</h3></div>
	<div class="event-date">@val|Field|StartAt@</div>
	<dc.Markdown class="event-content"><![CDATA[@val|Part|article@]]></dc.Markdown>
</dcm.FeedDetail>
```

uses a FeedAdapter to get Field and Part

if PageMain then replace Page attributes with feed's Title, KeyWords, Description, Image 


```
see LWV and DGA

new SelectDirectRequest()
	.withTable("dcmFeed")
	.withSelect(new SelectFields()
		.withField("Id")
		.withField("dcmPath", "Path")
		.withSubField("dcmFields", "Published.en", "Published")
		.withSubField("dcmFields", "StartAt.en", "StartAt")
		.withSubField("dcmFields", "TimeZone.en", "TimeZone")
		.withSubField("dcmFields", "Title.en", "Title")
		.withSubField("dcmFields", "Category.en", "Category")
		.withSubField("dcmFields", "Link.en", "Link")
		.withSubField("dcmFields", "Description.en", "Description")
		.withSubField("dcmFields", "Details.en", "Details")
)
.withCollector(new CollectorFunc("dcmFeedScan").withExtra(new RecordStruct()
	.withField("Channel", "Calendar")
	.withField("Reverse", true)
	.withField("FromDate", new LocalDate().minusDays(1))
)),


new SelectDirectRequest()
	.withTable("dcmFeed")
	.withSelect(new SelectFields()
		.withField("Id")
		.withField("dcmPath", "Path")
		.withSubField("dcmFields", "Published.en", "Published")
		.withSubField("dcmFields", "Title.en", "Title")
		.withSubField("dcmFields", "Image.en", "Image")
		.withSubField("dcmFields", "Description.en", "Description")
		.withSubField("dcmFields", "Apprentice.en", "Apprentice")
)
.withCollector(new CollectorFunc("dcmFeedScan").withExtra(new RecordStruct()
	.withField("Channel", "Case-Studies")
	.withField("Max", 100)			// TODO next page / archive support
)),


** uses tags			

new SelectDirectRequest()
	.withTable("dcmFeed")
	.withSelect(new SelectFields()
		.withField("Id")
		.withField("dcmPath", "Path")
		.withField("dcmContentTags", "Tags")
		.withSubField("dcmFields", "Published.en", "Published")
		.withSubField("dcmFields", "Title.en", "Title")
		.withSubField("dcmFields", "Image.en", "Image")
		.withSubField("dcmFields", "Description.en", "Description")
)
.withCollector(new CollectorFunc("dcmFeedScan").withExtra(new RecordStruct()
	.withField("Channel", "Blog")
	.withField("Max", 100)			// TODO next page / archive support
)),
	
	

new SelectDirectRequest()
	.withTable("dcmFeed")
	.withSelect(new SelectFields()
		.withField("Id")
		.withField("dcmPath", "Path")
		.withSubField("dcmFields", "Published.en", "Published")
		.withSubField("dcmFields", "StartAt.en", "StartAt")
		.withSubField("dcmFields", "EndAt.en", "EndAt")
		.withSubField("dcmFields", "TimeZone.en", "TimeZone")
		.withSubField("dcmFields", "Title.en", "Title")
		.withSubField("dcmFields", "Where.en", "Where")
		//.withSubField("dcmFields", "Description.en", "Description")
)
.withWhere(
	new WhereEqual(new WhereField("dcmFields", "Public.en"), "yes")
)
.withCollector(new CollectorFunc("dcmFeedScan").withExtra(new RecordStruct()
	.withField("Channel", "Calendar")
	.withField("Reverse", true)
	.withField("FromDate", new LocalDate().minusDays(0))
	.withField("Max", 20)
)),
```		

### dcm.SocialMediaIcon

#### Attributes

- For: Social Media service to link (Facebook, Instagram, Houzz, LinkedIn, Yelp, Google-Plus)
- Alternate: Optional, defaults to Facebook. Name of the alternate account to use
- Icon: Optional, override the default icon for the service


### dcm.Facebook

#### Attributes

- Alternate: Optional, defaults to Facebook. Name of the alternate account to use
- Count: number of items to list

TODO move configure, examples, details too specific page

#### Configure


``` xml
<Catalog Name="Facebook">
	<Settings NodeId="nodeid" AccessToken="token" CachePeriod="seconds between checks, default 900" />
</Catalog>
```

#### Examples

``` xml
<dcm.Facebook />
```

calls

S: dcmSocialMedia
F: Facebook
O: Feed

returns

``` javascript
[
	{
		By: 'from name (entry.from.name)',
		ById: 'from name (entry.from.id',
		Posted: 'time posted (entry.created_time)',
		Message: 'posted message (entry.message)',
		Picture: 'if a photo post, ulr to picture (entry.type == "photo") ? entry.full_picture : null)',
		PostId: 'id of the post (entry.id.substring(entry.id.indexOf("_") + 1))'
	},
	... etc ...
]
```

becomes

``` xml
<div class="dcm-fb-listing">
	<div class="dcm-fb-entry">
		<div class="dcm-fb-header">
			<div class="dcm-fb-icon">
				<img src="https://graph.facebook.com/259192910805712/picture?type=small" style="width: 50px;">
			</div>
			<div class="dcm-fb-stamp">
				<h3>Edinger Surgical Options</h3><i>Oct 18 at 11:44 am</i>
			</div>
		</div>
		<div class="dcm-fb-body">
			<p>Badger is ready to chase squirrels and play fetch 12 weeks after his right TPLO!</p>
		</div>
		<div class="dcm-fb-link">
			<img src="https://scontent.xx.fbcdn.net/v/t1.0-9/14705620_1193053507419643_7383462936684562562_n.jpg?oh=33da27ee09054f2ec4725c77cfdddab4&amp;oe=589B6419" style="max-width: 100%;"><p><a href="http://www.facebook.com/permalink.php?id=259192910805712&amp;story_fbid=1193053507419643" target="_blank">View on Facebook - Share</a>
		</div>
	</div>
	... etc ...	
</div>
```


					var entry = $('<div class="fb-entry"></div>');
					var hdr = $('<div class="fb-entry-hdr"></div>');
					var info = $('<div class="fb-entry-info"></div>');

					hdr.append('<div><img src="https://graph.facebook.com/' + item.ById + '/picture?type=small" style="width: 50px;" /></div>');
					info.append('<h3>' + item.By + '</h3>');
					info.append('<i>' + moment(item.Posted).format('MMM D \\a\\t h:mm a') + '</i>');

					hdr.append(info);
					entry.append(hdr);

					if (item.Message)
						entry.append('<p>' + item.Message + '</p>');
					
					if (item.Picture)
						entry.append('<img src="' + item.Picture + '" style="max-width: 100%;" />');
					
					entry.append('<p><a href="http://www.facebook.com/permalink.php?id='
						+ item.ById + '&story_fbid=' + item.PostId
						+ '" target="_blank">View on Facebook - Share</a></p>');

					prom = list.append(entry).promise();

					if (pcnt >= 2)
						break;
				}				


### dcm.Instagram

TODO document

### dcm.Twitter

TODO not coded

### dcm.TwitterTimelineLoader

Unlike the Twitter tag this uses the Twitter Javascript to load the feed - an easier approach to loading.

TODO document

### dcm.ManagedForm

### dcm.QotD

### dcm.ServerInfo
