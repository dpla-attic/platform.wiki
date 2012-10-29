The Search API provides read-only access to metadata records in the DPLA repository.

## The Basics

* There are two types of records : items and collections.
* All results are returned as [JSON-LD](http://json-ld.org/).

## A basic query 

All items that contains "oyster" in any field

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?q=oyster>