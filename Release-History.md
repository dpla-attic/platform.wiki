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
