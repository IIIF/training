# Annotation use cases

## Cookbooks 
 * [Tagging with an External Resource](https://iiif.io/api/cookbook/recipe/0258-tagging-external-resource/)
    * Linking people, places or things (e.g. Wikidata, GeoNames),
 * [Redirecting from one Canvas to another resource (Hotspot linking)](https://iiif.io/api/cookbook/recipe/0022-linking-with-a-hotspot/)    
 * [Using Caption Files with Video Content](https://iiif.io/api/cookbook/recipe/0219-using-caption-file/)
    * web VTT + IIIF
 * [Scholarly Annotation of a Poetry Reading](https://iiif.io/api/cookbook/recipe/0103-poetry-reading-annotations/)   

## Crowdsourcing use cases

### NLW Crowdsourcing use cases: 
 * https://madoc.digirati.com/ 

Tribunal records
 * Searchable: https://www.library.wales/discover-learn/digital-exhibitions/archives/cardiganshire-great-war-tribunal-appeals-records
 * Dataset: https://github.com/NLW-paulm/Welsh-Tribunal-annotations 

```
{
    "@type": "oa:Annotation",
    "motivation": "sc:painting",
    "on": "https://damsssl.llgc.org.uk/iiif/2.0/4078677/canvas/4078678.json#xywh=0,0,3596,5641",
    "resource": {
        "@type": "cnt:ContentAsText",
        "chars": "Name of Local Tribunal: Bwrdeistref/Dosbarth Trefol Aberteifi
                    <p>Number of Case: 2
                    <p>Name: George Richards Davis
                    <p>Age: 19
                    <p>Address: Bryngwyn Farm,  St Dogmaels, Cardigan
                    <p>Occupation, profession or business: Horseman and Ploughman
                    <p>Name of present employer: Griffith Davis
                    <p>Employer address: Bryngwyn Farm,  St Dogmaels, Cardigan
                    <p>Business: Farmer
                    <p>Grounds: A, B, D and G
                    <p>Nature of application: For absolute exemption
                    <p>Tag: Beige R41/42: Page 1",
        "format": "text/plain"
    }
},
```
 * Visualization: https://iiif.gdmrdigital.com/ww1-tribunal/index.html

### Flickr folksonomy tags:
 * https://www.flickr.com/photos/llgc/3467832779/in/gallery-library_of_congress-72157632523608832/

## Transcriptions and IIIF Search API - Journals
 * Example Journal [Ceredigion : Journal of the Cardiganshire Antiquarian Society](https://journals.library.wales/view/1093205/1094155/316#?m=3&h=faenor&cv=316&xywh=-1625%2C671%2C6539%2C3127)
 * Journal Title [collection.json](https://iiif.llyfrgell.cymru/manifests/2.0/1093205/manifest.json)
 * Journal Issue [manifest.json](https://iiif.llyfrgell.cymru/manifests/2.0/1094155/manifest.json)

## Range editing tools
 * https://manifest-editor-docs.netlify.app/docs/creating-ranges 
 * https://timeliner.dlib.indiana.edu/app/index.html#

## Web Annotation 

* IIIF follows the [Web Annotation data model](https://www.w3.org/TR/annotation-model/)

Full Annotation example:
```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno38",
  "type": "Annotation",
  "motivation": "commenting",
  "creator": {
    "id": "http://example.org/user1",
    "type": "Person",
    "name": "A. Person",
    "nickname": "user1"
  },
  "created": "2015-10-13T13:00:00Z",
  "generator": {
    "id": "http://example.org/client1",
    "type": "Software",
    "name": "Code v2.1",
    "homepage": "http://example.org/homepage1"
  },
  "generated": "2015-10-14T15:13:28Z",
  "stylesheet": {
    "id": "http://example.org/stylesheet1",
    "type": "CssStylesheet"
  },
  "body": {
      "type": "TextualBody",
      "purpose": "tagging",
      "value": "love"
  },
  "target": "http://example.com/page1"
}  
```

Creating, updating and deleting annotations (Annotation Server / Annotation Store)
 * [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/)

### Motivations

 * [Web Annotation data model](https://www.w3.org/TR/annotation-model/#motivation-and-purpose)
    * `commenting`, `tagging`, `highlighting` 
 * [IIIF Specification](https://iiif.io/api/presentation/3.0/#35-values)
    * `painting` and `supplementing`

### AI model notation in an annotation  
 * [FromThePage presentation AI4LAM 2026](https://docs.google.com/presentation/d/1IL-e19eRw3tgKv-mgftgFaetGMwdtiZR/edit?slide=id.p28#slide=id.p28)



