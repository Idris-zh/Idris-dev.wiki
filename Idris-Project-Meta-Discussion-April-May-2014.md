During the Goteborg Meet-up in April/May 2014 a meta discussion was held to discuss various community related items.
The minutes are given below. 

## Distribution of Maintainance Work

The aim is to ease the burden of ongoing maintenance of the Idris project on the lead maintainer: Edwin Brady.

### Pull requests
It was decided that to increase the through put of pull requests we are giving commit rights to idris-dev to: David Christiansen and Raichoo.
Each developer who has commit rights will be responsible for areas of Idris they are knowledgeable in.
If a committer has concerns over a pull request they shall defer to Edwin.

## Web site updates
David nad raichoo have been given access to edit the project web site.

### How to make library stuff become included
Developers adding content to the idris prelude and library, should make a pull request but be prepared to have said request sit until authorized for inclusion.

Major changes to the library should ideally be first discussed in the pull request or on the mailing list, wiki, or IRC.

## Contribs
It was decided to deprecate the contribs folder away from the main project and into a separate project: idris-contrib.

## Release Patterns
It was decided to use release milestones and issues on GitHub to track the status of the projects for release.

There is an *ad hoc* backwards compatibility checking script used to construct/check releases that will be added to the list of milestones. This script should be polished and made publishable.
It was also agreed upon that there should be more general documentation relating to how releases are done

As part of the release updated versions of idris doc for the prelude and library should be made available.

## How to handle Interest from Corporation i.e. people who make money
It was decided that industry should be reminded that idris is nto necessarily production ready, and is a research tool.

It was agreed that the status of Idris being predominately a research tool, should be explicitly stated on the landing page, and in the banner for the Idris REPL.

## Website idris-lang.org

David Christiansen and Raichoo have been granted admin rights and editor rights to dris-lang.org.
## Idris Hackers GitHub IO
A decision was made to deprecate the Idris Hackers GitHub IO page, in favour of using idris-lang.org to highlight projects.
##  When Idris 1.0?
Never.

The use of a Version `1.0` implies that Idris is production ready, it is primarily a research project. However, it was agreed that releases are good. The discussion turned to better version numbering.
Consensus was that a `year.day.number` format would better suit the project and still fit in with cabal's version number requirements.

## Light Continuous Integration Testing.
Edwin has currently a shell script to determine backwards compatibility issues by pulling from named projects.
It was agreed that this would be of benefit for testing Idris locally and included in the current CI tests.

## Resolve names of double and floats?
There has been prior discussion over this topic. A FAQ question should be added.
## IRC
Discussions relating to IRC
### Abusive IRC members
It was decided that if IRC members are being abusive they can be booted from the channel. In the past the issue over booting people was not agreed upon.
### Support Calls No time
If an IRC member is constantly asking for help and you have no time, it is okay to tell them you have no time. 
### Communicating results of discussion
Discussions over Idris can take place in: the mailing list, over IRC, on the wiki, and in person.
We officially encourage the use of the mailing list, but allow all forms of discussion. In the case than an IRC conversation provides interesting results then the discussion can be scraped and place on the wiki IFF permission has been obtained from the participants.

David Christiansen was going to add an to the IRC FAQ on scraping.

## Release Tagging of Supported Projects.
There was a request to tag related projects in accordance to the version of Idris that they work with.
## Documentation
Concerning documentation related to Idris
### Interactive Features
+ It was suggested that a short 2--3 page document be created that maps interactive editing commands from emacs to vim and the REPL.

### Planet Idris
It was suggested that more tutorials be added to idris-lang.org. This would potentially be cumbersome, and it would be better to collate blog postings.
The issue of creating a blog planet for idris was then raised to provide a central location for collecting blog posts involving Idris.
People agreed that this is a good idea. 

### Idris The Book
The language is too young for an Idris Book to be developed.
### Idris The Tutorial as Markdown
There is ongoning work to convert the existing Idris tutorial to markdown to facilitate easy generation of both HTML and LaTeX versions of the work.
### Idris Screencasts
Given the success of recent screencasts demonstrating Idris, it would be a good idea to produce more screencasts highlighting various parts of the language.
### Comparisons to Agda
Raichoo highlighted interest in the creation of a document that looks at how to use Idris in comparison to Agda.