## What do you need?

### Knowledge

You'll need to be a reasonably proficient Java programmer.  Knowledge of Google App Engine is an advantage, but not required.

### Prerequisites

These instructions assume you've got the following:

* Then [Git](http://git-scm.com/) source control system
* The [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk-7u3-download-1501626.html) development kit version 7 or later (current is version 8)
* [Apache Maven 3](http://maven.apache.org/)

Clone the source code:

    $ git clone https://github.com/sanity/LastCalc.git

Then launch the development server through Maven (it may take several minutes to download the various dependencies the first time you do this):

    $ cd LastCalc
    $ mvn appengine:devserver

If you now visit http://localhost:8080/ in your browser you should see a local copy of LastCalc.  If you have problems please [let us know](https://groups.google.com/forum/?fromgroups#!forum/lastcalc).

## Next

Read about LastCalc's [[Architecture]]