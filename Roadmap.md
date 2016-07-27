For past releases, see the [Releases Tab](https://github.com/gwu-libraries/obento/releases).

## Current Release (m10_002) - Summer 2016

Enhancements:

* Did You Mean suggestions ([#148](https://github.com/gwu-libraries/obento/issues/148))
* Improved indexing of special characters (e.g. C++, C#) ([#319](https://github.com/gwu-libraries/obento/issues/319))
* Updated scope of articles "see all" link results to exclude results beyond WRLC ([#336](https://github.com/gwu-libraries/obento/issues/336))
* Improved Solr indexing of titles and descriptions containing special characters ([#319](https://github.com/gwu-libraries/obento/issues/319))
* Added full launchpad result into JSON response when debug flag is set ([#375](https://github.com/gwu-libraries/obento/issues/375))
* Results count in library web site results box ([#287](https://github.com/gwu-libraries/obento/issues/287))
* Show full stack trace in log/email ([#323](https://github.com/gwu-libraries/obento/issues/323))
* Enhance security with SSL ([#230](https://github.com/gwu-libraries/obento/issues/230))
* Record whether search was from on or off campus ([#296](https://github.com/gwu-libraries/obento/issues/296))
* Document available API request parameters ([#362](https://github.com/gwu-libraries/obento/issues/362))
* Update versions of Python libraries

Bugfixes:

* Eliminate indexing of javascript code in library website results ([#368](https://github.com/gwu-libraries/obento/issues/368))
* Improved passing of special characters to Summon search UI ([#319](https://github.com/gwu-libraries/obento/issues/319))
* Repaired Database and Journals results "more" and "less" links ([#386](https://github.com/gwu-libraries/obento/issues/386))
* Eliminated back end warning when no query parameter is present Repaired Database and Journals results "more" and "less" links ([#370](https://github.com/gwu-libraries/obento/issues/370))

## Near Term
* Reduce clickthroughs:
 - Articles currently passing through 360link landing page ([#389](https://github.com/gwu-libraries/obento/issues/389))
 - Electronic resources in catalog results ([#174](https://github.com/gwu-libraries/obento/issues/174)) - [Launchpad #1158](https://github.com/gwu-libraries/launchpad/issues/1158) is a predecessor
* Add schema.org tags to results and configure /search-all as the gw libraries search interface in Google ([#387](https://github.com/gwu-libraries/obento/issues/387))
* **Begin research with Primo API sandbox ([#390](https://github.com/gwu-libraries/obento/issues/390))**
* Review /searches data and add Best Bets
* Replatform to Ubuntu 14 (and Apache 2.4) ([#392](https://github.com/gwu-libraries/obento/issues/392))
* Work with RUS to determine whether (and where) any help text may be needed

## Longer Term
* Add automated testing
* Integrate GW ScholarSpace content ([#338](https://github.com/gwu-libraries/obento/issues/338))
* Consider integrating SPEC content


## Seeking stakeholder input:
* #222 - analytics on clickthroughs
* #385 - JSON download of /searches
* #162 - database identifiers
* #261 - journal info