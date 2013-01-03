Brainstorming Images

There will be four components to GenderTracker:

* [DataManager](#data-manager)

** [Importer](#importer)
** [Parser](#parser)

*** [Article](#article)

* [StorageManager](#storageManager)
* [MetricRunner](#MetricRunner)
* [OutputManager](#OutputManager)

<a name="importer"></a>
### Importer

Responsible for handling the import of data. It should have the following methods:
* fetch (gets the data from the source)
* parse (parses the data into the appropriate form.)

There will be some basic importers:
* URLImporter
* FileImporter
* StringImporter

Note this doesn't do any actual parsing, it just passes on the elements it extracts back to whoever instantiated it so it can be passed to a parser.

<a name="parser"></a>
### Parser

Converts the data that comes from the Importers into [Article](#article).

For each source, a new parser will need to be created. I'm envisioning them for:

* NYTimesParser
* GlobeParser
* GuardianParser etc...

<a name="article"></a>
#### Article

An Article is a generic structured version of input text content. It will have some set properties like:

* title
* body
* author
* _original_text (prior to stripping any markup and so on.)

Any additional properties can be added to an Article, like (publication date, publication name...?)





TODO: Translate images below to actual plan... 

![Brainstorm1](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3078.JPG)
![Brainstorm2](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3080.JPG)
![Database Sample](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3079.JPG)
![Job Types](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3081.JPG)