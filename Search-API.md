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

## Search by date

There are two date fields

* temporal - A date or date range corresponding to what the metadata record is about. For example, a journal entry from May 1, 1863, or a photograph taken sometime between 1920 and 1925.
* created - The date that the object was created. (This might be the original physical object or the date that it was digitized).

Items about something before 1900:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.before=1900>
 
Items about something after 1980:

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.after=1980>
 
Items about something in November of 1963

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?temporal.after=1963-11-01&temporal.before=1963-11-30>

Items created in November of 2010

<http://camp.dpla.berkman.temphost.net:9031/api/v1/items?created.after=2010&created.before=2010>

## Facets

TBD
 
# Response Format

## The Basics

* The response is in JSON-LD format
* The following fields may be populated. 
** title
** description
** creator
** type
** publisher
** format
** rights
** contributor
** created 
** spatial
** temporal



