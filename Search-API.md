The Search API provides read-only access to metadata records in the DPLA repository.

# The Basics

* There are two types of records : items and collections.
* All results are returned as [JSON-LD](http://json-ld.org/).

# Sample Queries

## A basic search 

All items that contain "fruit" in any field:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?q=fruit>

## Search a specific field 

All items that contain "fruit" in the title:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?title=fruit>

## Search a date field

Items about something before 1900:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.before=1900>
 
Items about something after 1980:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.after=1980>
 
Items about something in November of 1963

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.after=1963-11-01&temporal.before=1963-11-30>

## Facets

TBD
 
# Responses


