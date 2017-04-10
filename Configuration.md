TODO

## Locale

Core has a settings section for default that looks much like settings.xml

### settings.xml

default locale in sites or core

```
<Settings Locale="x-pig-latin" Chronology="America/Chicago" />
```

supported locales in sites, not used in core, is in package to indicate what locales the package supports

```
<Settings>
	<Locale Name="x-pig-latin" />
	<Locale Name="en" />
	
	...
</Settings>
```

default locale in domain, not used in Core
(a redirect to example.com after this will still keep the locale in session)

```
<Settings>
	<Domain Name="pig.example.com" Use="Production" Locale="x-pig-latin" Chronology="America/Chicago" />
	...
</Settings>
```

### dictionary.xml

``` xml
<Dictionary>
	<Locale Id="en">
		<Entry Token="mnuHome" Value="Home" />
		<Entry Token="mnuAbout" Value="About" />
		<Entry Token="mnuContact" Value="Contact" />
	</Locale>
	<Locale Id="x-pig-latin">
		<Entry Token="mnuHome" Value="omeHay" />
		<Entry Token="mnuAbout" Value="Aboutyay" />
		<Entry Token="mnuContact" Value="ontactCay" />
	</Locale>
</Dictionary>
```

## Schema

TODO

## Service

TODO

define in Package

	<xServices>
		<Service Name="dga" RunClass="cust.dga.Services" />
	</xServices>


## MIME

The search for a mimedef by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<MimeList>
		<MimeDef Ext="html" Type="text/html" Compress="True" />
		<MimeDef Ext="shtml" Type="text/html" Compress="True" />
		<MimeDef Ext="xml" Type="text/xml" Compress="True" />
		<MimeDef Ext="txt" Type="text/plain" Compress="True" />
		<MimeDef Ext="jpg" Type="image/jpeg" />
		<MimeDef Ext="png" Type="image/png" />
		<MimeDef Ext="gif" Type="image/gif" />
		<MimeDef Ext="css" Type="text/css" Compress="True" />
		<MimeDef Ext="json" Type="application/json" Compress="True" />
		<MimeDef Ext="js" Type="application/javascript" Compress="True" />
		<MimeDef Ext="yaml" Type="text/yaml" Compress="True" />
		<MimeDef Ext="woff" Type="application/x-font-woff" />
		<MimeDef Ext="woff2" Type="application/font-woff2" />
		<MimeDef Ext="cur" Type="image/vnd.microsoft.icon" />
		<MimeDef Ext="ico" Type="image/vnd.microsoft.icon" />
		<MimeDef Ext="svg" Type="image/svg+xml" />
		<MimeDef Ext="pdf" Type="application/pdf" />
	</MimeList>
</Settings>
```

## API

In Core and Site 
(default api session, others will have Account/Alt name)

```
<Settings>
	<Catalog Name="Api-Session">
		<Settings Class="dcraft.api.HyperSessionFactory" Host="root" Port="8443" Secure="True" />
	</Catalog>
</Settings>
```

## Security and Policy

In Core and Site

Bubble = keep going up after applying this policy

```
<Settings>
	<Catalog Name="Policy-Http" Bubble="t/f">
		<Settings>
			<ContentSecurityPolicy Mode="Loose" />
			
			<Headers ... />
		</Settings>
	</Catalog>
</Settings>
```

## Email

Send email in Core and Site

```
<Settings>
	<Catalog Name="Email-Send">
		<Settings>
			...
		</Settings>
	</Catalog>
</Settings>
```

Webmaster list in Core and Site

Bubble = keep going up after collecting this list

```
<Settings>
	<Catalog Name="Email-List-Webmaster" Bubble="t/f">
		<Settings>
			...
		</Settings>
	</Catalog>
</Settings>
```

Ignore send list

```
<Settings>
	<Catalog Name="Email-Send-Ignore">
		<Settings>
			...
		</Settings>
	</Catalog>
</Settings>
```

## Events

In Core and Site

Bubble = keep going up after triggering this event

```
<Settings>
	<Catalog Name="Event-ManagedForm-Subscribe-Submit" Bubble="t/f">
		...
	</Catalog>
</Settings>
```

## Social Media

In Core and Site

```
<Settings>
	<Catalog Name="SocialMedia-Facebook">
		...
	</Catalog>
</Settings>
```

## MD Plugins

The search for a plugin by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<MarkdownPlugins>
		...
	</MarkdownPlugins>
</Settings>
```

## Web Tags

The search for a tag by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<WebTags>
		...
	</WebTags>
</Settings>
```

## Macros (web plus)

The search for a macro type by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<Macros>
		...
	</Macros>
</Settings>
```

## Script Instructions

The search for an instruction by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<ScriptInstructions>
		...
	</ScriptInstructions>
</Settings>
```

## Script Data Type

The search for a data type by name starts at Context and goes up until first match is made.

In Core and Site and Package (package loads into core)

```
<Settings>
	<ScriptType>
		...
	</ScriptType>
</Settings>
```




TODO old

## Server Level

- [catalog](/Configuration-Catalog)

## Tenant Level

Features:

- data
- schema (data types)
- data protection/crypto
- services
- trust managers
- watchers
- schedules 

### Tenant Settings

Details about config

- Trust
- Schedules
- Site
- Root Site Special

## Site Level 

- website files
- website config
- locale config
- domain name linking
- certificates
- dictionary
- [catalog](/Configuration-Catalog)

### Site Settings

Details about config

- Domain
- Locale
- Certificate
- Buckets
- Feed
- Harden

### Website settings

- Package
- Route
- Global
- Meta
