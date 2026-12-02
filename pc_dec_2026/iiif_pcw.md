# Peoples Collection Wales IIIF Implementation

So far we have looked at creating IIIF Manifests which link to the IIIF Image API. This allows you to share Manifests and provide zoomable images without having to download the images. This is how the NLW and many other institutions provide access to their collections. The People Collection is a slightly different type of organization, in that it does host content but it also acts an aggregator of collections from different sources. 

In an ideal world all PCW partners would be able to provide IIIF Manifests and images and the PCW could just host a viewer like in this example from Yale University:

* [Caernarvon Castle](https://www.peoplescollection.wales/items/1398586)

Unfortunately not everyone has implemented IIIF but PCW does create a manifest for every image. It does this by creating a Manifest which points to non-IIIF images. For example:

 * [Capel Dewi](https://www.peoplescollection.wales/items/401499)
 * [Manifest](https://www.peoplescollection.wales/iiif/manifest/401499)

This is a valid way of implementing IIIF (see this recipe [Simplest Manifest - Single Image File](https://iiif.io/api/cookbook/recipe/0001-mvm-image/)) and for those institutions that don't support IIIF it is the only option. It still allows you to use the Manifest in different viewers:

 * [Mirador](https://projectmirador.org/embed/?iiif-content=https://www.peoplescollection.wales/iiif/manifest/401499)
 * [Clover](https://clover.iiif.library.northwestern.edu/?iiif-content=https://www.peoplescollection.wales/iiif/manifest/401499)
 * [Theseus](https://theseusviewer.org/?iiif-content=https://www.peoplescollection.wales/iiif/manifest/401499)
 * [Triiiceratops](https://triiiceratops.org/viewer/?iiif-content=https://www.peoplescollection.wales/iiif/manifest/401499)

but some tools will expect a IIIF image and will not show the manifest. This also only works for smaller images as you have to download the full image before you zoom into it. 

This is a common approach with aggregators. For example see this example from Europeana which is also a non IIIF image with a Manifest created by Europeana:

 * [Düsseldorf: Kunstakademie](https://www.europeana.eu/en/item/542/item_G6ATAUFZVRZGNCRKSX6O2FRVRNOCMVZO)

There are some examples of items in PCW which aren't connected to a IIIF Manifest in the NLW and these are presumably older items added before the NLW implemented IIIF. This can be show the difference between a PCW created Manifest and a NLW Manifest hosted on PCW:

 * [Sheep mart, Narberth - NLW](https://viewer.library.wales/1125798)
 * [Sheep mart, Narberth - PCW](https://www.peoplescollection.wales/items/16733)

In this example the PCW version is of lower quality (597,431) compared to the NLW version (5968, 4307). Also the NLW one has much more metadata. This was the only example I could find which had the difference in quality. Most of the NLW collections use the NLW Manifest. For example:

 * [Joseph Harris, 'Gomer'](https://www.peoplescollection.wales/items/922846) - using IIIF from NLW

I also found this example with is a Video:

 * [Google Docks – Wedding](https://www.peoplescollection.wales/items/1830861) - video example (no IIIF)

This doesn't seem to have a IIIF Manifest but since IIIF version 3 Audio/Video items are supported. See the [Simplest Manifest - Video](https://iiif.io/api/cookbook/recipe/0003-mvm-video/) recipe for an example and a list of viewers which support AV. 