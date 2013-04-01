***
Documentation for 'develop' branch only. The API functionality described in this document will almost certainly change.
***

The Search API provides read-only access to metadata records in the DPLA repository.

# The Basics

* You can run queries to search for items from the metadata repository
* All results are returned as [JSON-LD](http://json-ld.org/).


# Sample Queries

## A basic search 

### All items that contain "fruit" in any field:

<http://integration2.qa.dp.la/api/v1/items?q=fruit>

## Boolean and wildcard search

### boolean "AND" 

<http://integration2.qa.dp.la/api/v1/items?q=fruit+AND+banana>

### "*" wildcard

<http://integration2.qa.dp.la/api/v1/items?q=*anana>

## Search a specific field with "AND" boolean

<http://integration2.qa.dp.la/api/v1/items?description=perplexed+AND+Hennepin>

## Search a specific field or fields

### All items that contain "fruit" in the title:

<http://integration2.qa.dp.la/api/v1/items?title=fruit>

### All items that contain "fruit" in the title and "basket" in the description:

<http://integration2.qa.dp.la/api/v1/items?title=fruit&description=basket>

### Fields available for text search are:

* title
* description
* subject
* dplaContributor
* creator
* type
* publisher
* format
* rights
* contributor
* spatial
* isPartOf

## Search by date

* temporal - A date or date range corresponding to what the metadata record is about. For example, a journal entry from May 1, 1863, or a photograph taken sometime between 1920 and 1925.

### Items about something before 1900:

<http://integration2.qa.dp.la/api/v1/items?temporal.before=1900>
 
### Items about something after 1980:

<http://integration2.qa.dp.la/api/v1/items?temporal.after=1980>
 
### Items about something in November of 1963 (aka "between" two dates)

<http://integration2.qa.dp.la/api/v1/items?temporal.after=1963-11-01&temporal.before=1963-11-30>

## Search by location

The location of the item the metadata record is about is maintained in the 'spatial' field

### Items where the string "Cambridge" is part of the location

<http://integration2.qa.dp.la/api/v1/items?spatial=Cambridge>
                                                                           
### Items in the city of Cambridge (more specific spatial search)

<http://integration2.qa.dp.la/api/v1/items?spatial.city=Cambridge>

### Items in the state of Massachusetts

_Note: spatial.state and spatial.iso3166-2 data is not yet available_

<http://integration2.qa.dp.la/api/v1/items?spatial.state=Massachusetts> (using the full name)

<http://integration2.qa.dp.la/api/v1/items?spatial.iso3166-2=US-MA> (using ISO3166-2)

### Items near a coordinate location

<http://integration2.qa.dp.la/api/v1/items?spatial.coordinates=42.3,-71> (within 20 miles, the default)

<http://integration2.qa.dp.la/api/v1/items?spatial.coordinates=42.3,-71&spatial.distance=100mi> (within 100 miles, 'mi' or 'km' units required)

## Paginate results

The default page size is 10 records. You can set page_size=0 to just get facets, or the "total" field, etc.

### Retrieve more records in a single request
<http://integration2.qa.dp.la/api/v1/items?q=town&page_size=25>

_Note: There's no limit on this (yet), so please be nice_

### Retrieve next page of results
<http://integration2.qa.dp.la/api/v1/items?q=town&page=2>

### Retrieve next page of results with custom page size
<http://integration2.qa.dp.la/api/v1/items?q=town&page_size=25&page=2>

## Sort results 

The default sort order is ascending. Most, but not all fields can be sorted on. Attempts to sort on an un-sortable field will return the standard error structure. TODO: Document which ones can be.

### Sort by title
<http://integration2.qa.dp.la/api/v1/items?q=fruit&sort_by=title>

### Sort by subject.name
<http://integration2.qa.dp.la/api/v1/items?q=fruit&sort_by=subject.name>

### Sort by created.start date
<http://integration2.qa.dp.la/api/v1/items?q=fruit&sort_by=created.start>

### Sort by created.start date ascending (which is the default anyways)
<http://integration2.qa.dp.la/api/v1/items?q=fruit&sort_by=created.start&sort_order=asc>

### Sort by created.start date descending
<http://integration2.qa.dp.la/api/v1/items?q=fruit&sort_by=created.start&sort_order=desc>

### Sort by geo_distance from a given coordinate
<http://integration2.qa.dp.la/api/v1/items?sort_by=spatial.coordinates&sort_by_pin=41.3,-71>

Sorting by geo_distance requires a coordinate value in an additional sort_by_pin parameter. The sort_by_pin parameter defines the point from which all search results will have their distances computed and sorted. Its format is the same format used when querying for a specific value in the spatial.coordinates field. The sort_order parameter behaves the same way for geo_distance sorts as it does when sorting on any other type of field.

## Fetch individual items

### Retrieve an item by ID

<http://integration2.qa.dp.la/api/v1/items/a4e2346032cae75b0832abe064c14bcb>

### Retrieve multiple items by ID

<http://integration2.qa.dp.la/api/v1/items/a4e2346032cae75b0832abe0644e9b26,a4e2346032cae75b0832abe064c14bcb> (comma separated IDs)

## Facets

Facets can be requested on their own or as part of a search query. Facets requested on their own will be global facets. Facets requested as part of a search query will be constrained to the results of that search query. A facet's "type" is dictated by a given field's type within the DPLA schema. (Basic facets are almost always "string" type fields that are not tokenized.) All non-geo-distance facets are sorted by their "count" field, descending. Not all fields in the schema are facetable. 

### Basic facets

<http://integration2.qa.dp.la/api/v1/items?facets=format> (facets for a single field)

<http://integration2.qa.dp.la/api/v1/items?facets=format,language.name> (facets for a multiple fields, specified as comma separated list of field names)

### Retrieve only facets (no documents in results set)

<http://integration2.qa.dp.la/api/v1/items?facets=created.start&page_size=0

### Auto-expanded facets

A request for facets on a field that contains sub-fields are **always** be expanded to include all that field's facet-able sub-fields. If a field has no facet-able sub-fields, that request will return an error. If a field has a mix of facet-able and non-facet-able sub-fields, only the facet-able sub-fields will be used, and no error will be returned. Examples: 

<http://integration2.qa.dp.la/api/v1/items?facets=subject> (request facets for a single field with a mix of facet-able and non-facet-able sub-fields)

That will be auto-expanded into this equivalent query: 

<http://integration2.qa.dp.la/api/v1/items?facets=subject.@id,subject.name>

### Date facets

By default, date facets are returned in YYYY-MM-DD format. Date facets with a bucket specified will be formatted differently.

<http://integration2.qa.dp.la/api/v1/items?facets=created.start>

### Date facets with buckets

Facets on a date field can be grouped by the following logical buckets: **century, decade**, year, month, day. Returned facets are formatted to the appropriate level of accuracy. The default date facet bucket is "day". Remember that the default facet size is 50, so you may prefer to request more facets with the facet_size param if you are using smaller facet sizes

Example links (with optional page_size=0 for clarity):

<http://integration2.qa.dp.la/api/v1/items?page_size=0&facets=created.start.century>

<http://integration2.qa.dp.la/api/v1/items?page_size=0&facets=created.start.decade>

<http://integration2.qa.dp.la/api/v1/items?page_size=0&facets=created.start.year>

<http://integration2.qa.dp.la/api/v1/items?page_size=0&facets=created.start.month>

<http://integration2.qa.dp.la/api/v1/items?page_size=0&facets=created.start.day>

### Special note about decade and century date facets

Decade and century date facets are built differently than other date facets. They begin at 0 and increase up to 2100 in their respective increment sizes (100 years and 10 years, respectively.) As with the other date facet types, they are sorted by count, descending. Facet values with zero hits are not returned.

### Geo facets with ranges

Facets on a geo_point field require additional information in a unique format. The additional information is used to define the point from which all distances are computed. We call that the "pin." There is also an option range parameter (to define the size of the facet) with an optional units parameter. The API will take your range parameter (if provided) or the default one and generate 10 facet buckets for it.

<http://integration2.qa.dp.la/api/v1/items?facets=spatial.coordinates:42.3:-71:20mi>

* spatial.coordinates - the geo_point field you want to facet on
* 42.3 - the pin latitude
* -71 - the pin longitude
* 20 - the facet range size. Optional. Default is 50.
* mi - the facet range units. Optional. Default is "mi". Valid values are "mi" or "km". You can also specify the range units while omitting the range size in order to use the default range size but with your choice of range units. (See below.)

Example URLS showing valid uses of default values:
* <http://integration2.qa.dp.la/api/v1/items?facets=spatial.coordinates:42.3:-71> (default range size, default range units)
* <http://integration2.qa.dp.la/api/v1/items?facets=spatial.coordinates:42.3:-71:20> (specific range size, default range units)
* <http://integration2.qa.dp.la/api/v1/items?facets=spatial.coordinates:42.3:-71:km> (default range size, specific range units)

Note that this format still allows requesting multiple facets in a comma-separated list. E.g: 

<http://integration2.qa.dp.la/api/v1/items?facets=spatial.coordinates:42.3:-71:20mi,created,format>

### Facet limits

There is a default limit of 50 facets returned per query. You can request more or less facets via the facet_size param. E.g: 

<http://integration2.qa.dp.la/api/v1/items?facets=created.start.year&facet_size=3>

### Facet sorting

Facets are not currently sorted in a useful way by ElasticSearch. Issue #3406 is currently in-progress and will address this shortly.

# Response Format

## The Basics

### The response is in [JSON-LD](http://json-ld.org/) format. The following fields may be populated:

* title
* description
* subject
* creator
* type
* publisher
* format
* rights
* contributor
* created 
* spatial
* temporal
* source
* isPartOf
            
### JSONP

Add a 'callback' parameter to receive the results wrapped in a function

<http://integration2.qa.dp.la/api/v1/items?title=fruit&callback=myFunc>


### Sample Record

    {
      "@id": "http://dp.la/api/items/4ffda58b-ca22-48de-84b9-2564bea8955c",
      "dplaContributor": {
        "@id": "http://dp.la/api/contributor/bb0c4987-eca5-4eca-bdf6-46977585f68b",
        "name": "South Carolina Digital Library"
      },
      "title": ["A.A. Neves to W.P. & J.P. Neves", "Neves family letter 3"],
      "creator": "Neves, Alsey Albert",
      "type": "Text",
      "publisher": ["Private collection; images created by Greenville County Library System", "Clemson University Libraries"],
      "format": ["image/jpeg", "Manuscripts"],
      "description": "Manuscript letter signed A.A. Neves and addressed to W.P. and J.P. Neves ('Dear sons').  Dated September 5th, 1861.  In it, he describes events in Mush Creek, including farm and military activities and the death of an uncle.",
      "rights": "This item is free from copyright and may be reproduced without prior consent.",
      "contributor": "Original letter from the private collection of a Neves family descendant, who plans to donate it to the South Caroliniana Library of USC.",
      "source": "http://repository.clemson.edu/u?/nev,10",
      "created": {
        "start" : "2012-08-13",
        "end" : "2012-08-13"
      },
      "temporal": [{
        "start" : "1861-09-05",
        "end" : "1861-09-05"
      }, {
        "start" : "2012-03-19",
        "end" : "2012-03-19"
      }],
      "spatial": [{
        "name": "Greenville County (S.C.)",
        "coordinates": "34.8833,-82.3667",
        "state": "South Carolina",
        "iso3166-2": "US-SC"
      }, {
        "name": "Upstate"
      }],
      "subject": [{
        "name": "United States -- History -- Civil War, 1861-1865"
      }, {
        "name": "Confederate States of America. Army"
      }, {
        "name": "Neves family"
      }, {
        "name": "Greenville County (S.C.)"
      }],
      "isPartOf": {
        "@id": "http://dp.la/api/collections/1e983df2-bb22-48a0-8deb-e13b7ae7e6c7",
        "name": "Civil War-Era Letters of the Neves Family of Greenville County"
      },
      "dplaSourceRecord": {
        "publisher": ["Private collection; images created by Greenville County Library System", "Clemson University Libraries"],
        "handle": ["gcls_nvlt_03", "http://repository.clemson.edu/u?/nev,10"],
        "description": "Manuscript letter signed A.A. Neves and addressed to W.P. and J.P. Neves ('Dear sons').  Dated September 5th, 1861.  In it, he describes events in Mush Creek, including farm and military activities and the death of an uncle.",
        "language": "English",
        "rights": "This item is free from copyright and may be reproduced without prior consent.",
        "format": ["image/jpeg", "Manuscripts"],
        "creator": "Neves, Alsey Albert",
        "label": ["A.A. Neves to W.P. & J.P. Neves", "Neves family letter 3"],
        "source": "Original letter from the private collection of a Neves family descendant, who plans to donate it to the South Caroliniana Library of USC.",
        "datestamp": "2012-08-13",
        "relation": "Neves Family Letters",
        "coverage": ["Greenville County (S.C.)", "Upstate"],
        "date": ["1861-09-05", "2012-03-19"],
        "title": ["A.A. Neves to W.P. & J.P. Neves", "Neves family letter 3"],
        "type": "Text",
        "id": "oai:repository.clemson.edu:nev/10",
        "subject": "United States -- History -- Civil War, 1861-1865; Confederate States of America. Army; Neves family; Greenville County (S.C.)"
      },
      "@context": {
        "@vocab": "http://purl.org/dc/terms/",
        "dpla": "http://dp.la/terms/",
        "name": "xsd:string",
        "dplaContributor": "dpla:contributor",
        "dplaSourceRecord": "dpla:sourceRecord",
        "coordinates": "dpla:coordinates",
        "state": "dpla:state",                             
        "start" : {
          "@id" : "dpla:start",
          "@type": "xsd:date"
        },
        "end" : {
          "@id" : "dpla:end",
          "@type": "xsd:date"
        },
        "iso3166-2": "dpla:iso3166-2",
        "iso639": "dpla:iso639",
        "LCSH": "http://id.loc.gov/authorities/subjects"
      }
    }

### A list of records


    {
      "count" : "23423",
      "start" : "0",
      "limit" : "10",
      "docs" : [
        { .... },
        { .... },
        ....
        { .... }
       ],
      "facets" : [
        { .... },
        { .... },
        ....
        { .... }
       ]
    }

