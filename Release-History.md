## v3.0.0 - January 28, 2016

* Remove Contentqa engine
* Pin rspec-rails and pg
* Remove Gemfile.lock

These changes reference https://issues.dp.la/issues/8261 and https://issues.dp.la/issues/8262.

## v2.4.2 - December 10, 2015

* Update gems with security issues (fixes [#8179](https://issues.dp.la/issues/8179))

## v2.4.1 - April 21, 2015

* Allow cross-origin requests (fixes [#4320](https://issues.dp.la/issues/4320))

## v2.4.0 - April 10, 2015

* Elasticsearch schema changes
    * Use Elasticsearch `ignore_malformed` on begin/end for date fields
    * ISO language code should be sourceResource.language.iso639_3 (fixes [#7745](https://issues.dp.la/issues/7745))
    * Change sourceResource.language.name to a multi_field (fixes [#7745](https://issues.dp.la/issues/7745))


## v2.3.0 - April 3, 2015

* Use ElasticSearch for item "fetch"
* Update to Rails 3.2.21 (fixes CVE-2014-7829)
* Skip failing metacharacter scenario in Travis (refs [#7676](https://issues.dp.la/issues/7676))

## v2.2.3 - November 13, 2014

* Set field boosts to match PROD (fixes [#7742](https://issues.dp.la/issues/7742))
* Apply `twitter-bootstrap-rails` security patch (see [here](http://blog.nvisium.com/2014/03/reflected-xss-vulnerability-in-twitter.html))
* Update devise and rails

## v2.2.1 - October 30, 2014

* Add [turnout](https://github.com/biola/turnout) to provide a simple "maintenance mode"

## v2.2.0 - October 7, 2014

* Fetch up to 50 items-by-id per call (pull request [#26](https://github.com/dpla/platform/pull/26), task [#7691](https://issues.dp.la/issues/7691))
* Sync QA reports with new aggregate views in the ingestion app (pull request [#24](https://github.com/dpla/platform/pull/24), tasks [#7542](https://issues.dp.la/issues/7542) and [#7622](https://issues.dp.la/issues/7622))

This version of the platform app is **compatible with v33.0.0 or higher of the [ingestion app](https://github.com/dpla/ingestion)**.

## v2.1.20 - September 22, 2014

* Escape forward slashes in API requests (pull request [#25](https://github.com/dpla/platform/pull/25), task [#7695](https://issues.dp.la/issues/7695))
* Remove unimplemented HomeController (pull request [#22](https://github.com/dpla/platform/pull/22))
* Add pryrails gem for debugging (test and development groups only) (pull request [#23](https://github.com/dpla/platform/pull/23))

Release names are following the [Semantic Versioning](http://semver.org/) standard.

## v2.1.19 - August 25, 2014

* [#7596](https://github.com/dpla/platform/pull/19) Add facet and field search for `admin.contributingInstitution`, which is an aggregation of `dataProvider` and `intermediateProvider`
* Add awesomeprint gem to assist with testing and development (test group only)

## v2.1.18 - July 25, 2014

* #7591 MAPV3.1 changes
* #7606 Redirect API root in PROD

## v2.1.16 - July 03, 2014

* #4776 Updated the repository module with a method to fetch from the bulk_download database's all_docs/by_contributor view, added a bulk_download module to parse the view results, added a utils controller with a method to fetch the parsed view, and dded an RSpec test for the bulk_download method

## v2.1.15 - May 29, 2014

* #7289 Correct naming of `admin.validate_on_enrich` to `admin.valid_after_enrich` and add `admin.validation_message` to schema and platform
* Fix minor error in JSON-LD item context mapping for sourceResource

## v2.1.12 - May 23, 2014

* #4187 Integrate JSON-LD @context into platform  (no API key required)
* #6761 API error messages are not always returned as JSON
* #7404 Boolean admin.validate_on_enrich property to item and collection
schemas for Elasticsearch/platform
* Rails updated to the latest 3.2.18 security update
* Small speed improvement from more efficient config file handling
* Add optional dpla.yml config options for documents_database, dashboard_database, api_auth_database
* Add error handling to "running?" loop in compact-bigcouch.rb
* Add view/database compaction options to bin/compact-bigcouch.rb
* Improve robustness of river creation code under heavy load situations

## v2.1.10 - October 1, 2013

* Fix API key creation error and improve api key rake tools
* Fail-fast on one class of invalid date query rather than letting search cluster fail on it
* Cache BadRequestSearchError queries because they will always fail

## v2.1.9 - September 25, 2013

* Fix handling of multiple phrase searches in the same field
* Implement v1:search_shard_status rake task
* Fix BigCouch support for v1:river_test

## v2.1.8 - September 6, 2013

* Re-work old repo status endpoint to /status/repository for easier monitoring
* Add v1:river_velocity task
* More data from v1:river_test (formally v1:test_river)
* Add bin/get-api-status.rb script
* Sort null values in date fields last
* Make object and isShownAt not-facetable

## v2.1.7 - August 28, 2013

* Sort empty sourceResource.title fields last, ascending
* Add sourceResource.specType to schema
* Use script sort for dataProvider field

## v2.1.6 - August 20, 2013

* Increase page_size limit to 500

## v2.1.5 - August 11, 2013

* Improve canonical_sort to remove layered non-sort strings
* Fix twitter-bootstrap-rails's breaking change from 2.2.6 to 2.2.7
* Fix un-disable-able API keys bug when caching is turned on

## v2.1.4 - August 5, 2013

* Tighten up canonical_sort analyzer and filter leading stop-words when sorting on sourceResource.title 
* Rename sourceResource.id to sourceResource.identifier

## v2.1.3 - July 29, 2013

* Sorting on sourceResource.title now ignores leading non-alphanumeric
characters and is case-insensitive.

## v2.1.2 - July 19, 2013

* Fixed parse error with query strings containing embedded
double-quotes
* sourceResource.title now sorts on the first element of the
source array as expected