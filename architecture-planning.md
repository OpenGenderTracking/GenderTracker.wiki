Brainstorming Images

There will be four components to GenderTracker:

* ImportManager
* StorageManager
* MetricRunner
* OutputManager

### ImportManager

Responsible for handling the import of data. It should have the following methods:
* fetch (gets the data from the source)
* parse (parses the data into the appropriate form.)

There will be some basic importers:
* URLImporter
* A local file
* A string

Note this doesn't do any actual parsing, it just passes on the elements it extracts back to whoever instantiated it so it can be passed to a parser.

### Parser

Converts the data that comes from the Importers into [TextFragment](wiki/architecture-planning#text-fragment).

For each source, a new parser will need to be created. I'm envisioning them for:

* NYTimesParser
* GlobeParser
* GuardianParser etc...

#### TextFragment

A TextFragment is a generic structured version of input text content. It will have some set properties like:

* title
* body
* author
* _original_text (prior to stripping any markup and so on.)

There will be some specialized versions of TextFragment that extend it, like
* Article (might have additional attributes like publication name, publication date)
* ... any other?

##### Questions

1. Do we need to have custom TextFragments or is it enough to just have extra properties stored in some custom property object? Not sure how complicated this needs to be.



TODO: Translate images below to actual plan... 

![Brainstorm1](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3078.JPG)
![Brainstorm2](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3080.JPG)
![Database Sample](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3079.JPG)
![Job Types](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3081.JPG)

