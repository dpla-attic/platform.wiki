The Search API provides read-only access to metadata records in the DPLA repository.

# The Basics

* You can run queries to retrieve items from the metadata repository
* All results are returned as [JSON-LD](http://json-ld.org/).


# Sample Queries

## Retrieve an item by ID (NOT YET WORKING ON THIS ENVIRONMENT)

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items/2>

## Retrieve multiple items by ID  (NOT YET WORKING ON THIS ENVIRONMENT)

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items/2,3>

## A basic search 

### All items that contain "fruit" in any field:

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?q=fruit>

## Search a specific field 

### All items that contain "fruit" in the title:

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?title=fruit>

Fields available for text search are:

* title
* description
* dplaContributor
* creator
* type
* publisher
* format
* rights
* contributor
* spatial

## Search by date

There are two date fields

* temporal - A date or date range corresponding to what the metadata record is about. For example, a journal entry from May 1, 1863, or a photograph taken sometime between 1920 and 1925.
* created - The date that the object was created. (This might be the original physical object or the date that it was digitized).

### Items about something before 1900:

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?temporal.before=1900>
 
### Items about something after 1980:

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?temporal.after=1980>
 
### Items about something in November of 1963

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?temporal.after=1963-11-01&temporal.before=1963-11-30>

### Items created in November of 2010

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?created.after=2010&created.before=2010>

## Search by location

The location of the item the metadata record is about is maintained in the 'spatial' field

### Items where the string "Cambridge" is part of the location

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?spatial=Cambridge>
                                                                           
### Items in the city of Cambridge 

_Note: identifying and tagging the state is not yet implemented_

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?spatial.city=Cambridge>

### Items in the state of Massachusetts

_Note: identifying and tagging the state is not yet implemented for all records_

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?spatial.state=Massachusetts> (using the full name)

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?spatial.iso3166-2=US-MA> (using ISO3166-2)

### Items near a location

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?items?spatial.coordinates=42.3,-71> (within 50 miles, the default)

<http://camp.dpla.berkman.temphost.net:9046/api/v1/items?items?spatial.coordinates=42.3,-71&spatial.distance=100mi> (within 100 miles)



## Facets

TBD
 
# Response Format

## The Basics

The response is in [JSON-LD](http://json-ld.org/) format. The following fields may be populated:

* title
* description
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
            
### JSONP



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
        "@id": "http://lccn.loc.gov/sh85140205",
        "@type": "LCSH",
        "name": "United States -- History -- Civil War, 1861-1865"
      }, {
        "@id": "http://lccn.loc.gov/n80001144",
        "@type": "LCSH",
        "name": "Confederate States of America. Army"

      }, {
        "name": "Neves family"
      }, {
        "@id": "http://lccn.loc.gov/n80107304",
        "@type": "LCSH",
        "name": "Greenville County (S.C.)"
      }],
      "language": {
        "name": "English",
        "iso639": "eng"
      },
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
