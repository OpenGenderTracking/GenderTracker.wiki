# Overall High Level Layout

![Diagram](http://gyazo.com/6075a6c962ea531a54c0bc24bca2b455.png?1357311994)

There will be four components to GenderTracker:

* [DataManager](#data-manager)
 * [Importer](#importer)
 * [Parser](#parser)
     * [Article](#article)
* [MetricRunner](#metric-runner)
 * [Metric](#metric)
* [StorageManager](#storage-manager)
* [OutputManager](#OutputManager)

<a name="importer"></a>
## Importer

Responsible for handling the import of data. It should have the following methods:
* fetch (gets the data from the source)
* parse (parses the data into the appropriate form.)

There will be some basic importers:
* URLImporter
* FileImporter
* StringImporter

Note this doesn't do any actual parsing, it just passes on the elements it extracts back to whoever instantiated it so it can be passed to a parser.

<a name="parser"></a>
## Parser

Converts the data that comes from the Importers into [Article](#article).

For each source, a new parser will need to be created. I'm envisioning them for:

* NYTimesParser
* GlobeParser
* GuardianParser etc...

<a name="article"></a>
### Article

An Article is a generic structured version of input text content. It will have some set properties like:

* title
* body
* author
* _original_text (prior to stripping any markup and so on.)

Any additional properties can be added to an Article, like (publication date, publication name...?)

<a name="metric-runner"></a>
## MetricRunner

The MetricRunner is responsible for knowing:

* What [metric](#metric)s should be computed on an article
* What metrics are currently running (maintain a job queue)
* Where each metric should report its result (or what should happen with the result.)

MetricRunner needs to report the results of every job. These results either:
1. Get written to a database
2. Get stored in memory
3. Get compiled into a report of some form.

#### Questions

1. Not sure if we should separate storage from the reporting aspect... Not even sure the reporting aspect is necessary.

<a name="metric"></a>
### Metric

A metric takes in a single article.
A metric is a unit of computation that returns the result for how gender biased a specific article is (although it really doesn't have to be this specific, if we want to make it as such.)

A Metric has:

* A type ("name", "pronoun" etc.)
* scores 
 * male [0,1] (does it need to be -1?)
 * female [0,1] (does it need to be -1?)
* threshold (how high does the result need to be to return a positive indication in either direction?)
* compute method (performs the actual computation.

#### Questions

1. What about metrics that need to know the metrics of their other articles? For example, if we build a classifier? I think this assumes you had to have built it outside the context of this system.

<a name="storage-manager"></a>
## StorageManager

Responsible for 

TODO: Translate images below to actual plan... 

![Brainstorm1](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3078.JPG)
![Brainstorm2](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3080.JPG)
![Database Sample](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3079.JPG)
![Job Types](https://dl.dropbox.com/u/47185/OpenGenderTracker/IMG_3081.JPG)