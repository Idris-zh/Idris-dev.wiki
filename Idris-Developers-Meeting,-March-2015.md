There will be an Idris Developers Meeting in St Andrews, Scotland, from Monday 16th-Friday 20th March 2015. The meeting is open to anyone who is interested in contributing to Idris, implementing libraries or applications in Idris, or just interested in watching progress. 

Location
--------

It will be hosted by the [School of Computer Science](http://www.cs.st-andrews.ac.uk/) at the [University of St Andrews](http://www.st-andrews.ac.uk/). ([map](http://osm.org/go/e6gEAExX?way=27027491))

* We will begin at 9:30am on Monday, meeting in the coffee area in the Jack Cole Building
* For those arriving on Sunday evening, we will meet at 8pm in Aikman's on Bell Street ([map](http://www.openstreetmap.org/#map=19/56.33928/-2.79896))

Content
-------

Watch this space for updates as the week progresses. There will be:

* Talks (Most likely on Wednesday; please add to this list)
  + Idris quasiquotation (David Christiansen)
  + Guarded recursion in Idris (Sune Alkærsig and Thomas Didriksen)
  + A new tactic system (David Christiansen)
  + A library for command-line flags / options (Guillaume Allais)
  + Uniqueness types and communication protocols (Edwin Brady)
  + Progress on refactoring and dependent types (Andreas Reulaeux)
  + ...
* Discussion (Please add to this list)
  + Future funding sources
  + Website
    + Does the content of the website need updating/adjusting?
    + Is there content from the GitHub Wiki pages that should be on the Website, and vice-versa?
    + Does anyone want to volunteer to help maintain the website?
  + Documentation
    + Generation of new (and updates of) tutorial materials.
       + 10 minute and 30 minute guides...
       + Add beginner, intermediate, and advanced parts to the idris tutorial.
    + Format and dissemination of documentation.
       + Keep on using the [Wiki](https://github.com/idris-lang/Idris-dev/wiki) and `LaTeX`?
       + Standalone HTML hosted on [idris-lang.org](http://www.idris-lang.org), or `idris-dev.github.io`?
       + Utilise [read-the-docs](http://www.readthedocs.org), this requires the use of [Sphinx](http://sphinx-doc.org).
       + [Licensing](http://creativecommons.org/) of new (and old) documentation
    + API documentation.
      + [Should the 'idrisdoc' for the libraries in `libs` be placed in a more accessible place?](https://github.com/idris-lang/Idris-dev/issues/1249)
      + Should documentation for libraries be generated in a single accessible place rather than a project's root?
  + Libraries
     + Does `libs` need sorting/pruning/adding?
       - Yes --- David will do it. A new "contrib" package will contain things that are less canonical.
  + Externally hosted Idris Backends.
    + Can we find maintainers?
  + Branding: We now have a logo and a re branded website.
    + Should we consider the creation on a lambda/pi Idris mark, for use alongside the logo? or is the 'dragon ear' the mark as well as the logo?
      - The participants are not sure what "mark" means in contrast to logo. But we're keeping the thing we have.
    + Should similar considerations be given to an Idris mascot, and also a colour scheme?
      - We won't have a mascot and a colour scheme will not be worked on this week
    + Should we outsource the above if required?
      - It's not really required, but if we want it, we only really have pocket change
    + Should we consider authorised merch for Idris?
      - Yes, Edwin will open up the Spreadshirt instance that he has.
  + Record syntax
  + ...
* Focussed hacking sessions (Please add to this list)
  + [Refactoring of Idris Internals](https://github.com/idris-lang/Idris-dev/issues/1539)
  + [Tidying of `IdrisMain`](https://github.com/idris-lang/Idris-dev/issues/1454)
  + Things in the Issue Tracker marked as:
    + [Feature Request](https://github.com/idris-lang/Idris-dev/labels/Feature%20request)
      + [Deprecation Annotation](https://github.com/idris-lang/Idris-dev/issues/1455)
      + [Packages and Options](https://github.com/idris-lang/Idris-dev/issues/1448)
      + [Documentation Coverage](https://github.com/idris-lang/Idris-dev/issues/1449)
      + [Literate Programming Support](https://github.com/idris-lang/Idris-dev/issues/1736)
    + [Low Hanging Fruit](https://github.com/idris-lang/Idris-dev/labels/Low%20hanging%20fruit)
      + [Package Import Case Sensitivity](https://github.com/idris-lang/Idris-dev/issues/1865)
  + Evaluate different components that were contributed by people as to whether they still work, should still be included, or removed and proposed as a future feature/project.
  + Improvements to Travis/CI: getting the issue found by #1907 fixed so we can merge it, consider adding Coverity scanning of the RTS, and Appveyor Windows testing if a Windows user shows up
  + Packaging: automated binary package and HTML doc builds from each commit would be wonderful 
  + Reflection/Ring Solver: Finish FranckS's ring solver by adding reflection 

Things we decided not to do:
----------------------------
 + Generation of a language specification to describe:
    + Language constructs and their use.
    + Underlying implementation details such as elaborater operation, and FFI.
    + Design rationale and guidance.
 + The 'Idris Package Manager'.

Registration
------------

Space will be fairly limited, so if you plan to attend, please send an email to [Edwin Brady](mailto:edwin.brady@gmail.com) stating:

* Which days you will be attending
* Whether you'd like to give a talk (please also add this to the list above)

Optionally, you can also add your name to the list below.

Attendees
---------

* Edwin Brady
* David Christiansen
* Andreas Reuleaux
* Thomas Didriksen (Monday-Thursday)
* Sune Alkærsig (Monday-Thursday)

Practicalities
-------------
There is a [hostel](http://www.standrewshostel.com)

## Progress Log

Monday 16th
-----------

* Edwin
  + Added provenance information to unification errors
  + Fixed a bug or two
* David
  + Wrote a pretty-printer for TT
  + Added :core to REPL and its equivalent to IDE mode
* Matus
  + Started work on [byte buffers](https://github.com/ziman/idris-bytes) -- hopefully a new back-end for [text](https://github.com/ziman/text).

Tuesday 17th
-------------

* Jan
  + Proposed, and provided a PR, for Sphinx-Based documentation for Idris.
* Edwin
  + Resolved some issues
  + Tidying up type class resolution, in particular avoiding resolving too early
  + Implemented 'determining parameters' for typeclasses - a way of annotating which parameters are used for resolving instances.
* David
  + Made it so the new tactic language can declare types
  + Fixed some issues
  + Discussed library reorg
* Matus
  + Implemented an alpha of byte buffers + ported `Data.Text` to it

Wednesday 18th
--------------

Talks

Thursday 19th
-------------

* Edwin
  + Various type class resolution improvements and fixes