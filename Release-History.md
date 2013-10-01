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
