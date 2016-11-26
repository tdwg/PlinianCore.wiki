![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Species geographical  distribution.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p142.png)


## Two ways to represent the Distribution ##

**Option 1: **

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)

> # GeographicEntity #

> Name of the geographic entity. A controlled vocabulary --as specified in the <b>Catalogue</b> element-- is recommended.

> <b>e.g.</b> Spain; Aguascalientas; Alabama; Ambon

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> #Catalogue#

> A listing of geographic entities

> <img src='http://img52.imageshack.us/img52/2777/elementkw.jpg' width='26' height='24' />

> <b>e.g. </b>
> Countries ccording to [ISO 3166](https://www.iso.org/obp/ui/#search); World geographical scheme for recording plant distributions (https://github.com/tdwg/prior-standards/tree/master/world-geographical-scheme-for-recording-plant-distributions)

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

<BR />

**Option 2:**

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # country #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> The name of the country or major administrative unit in which the Location occurs. It is recommended to use a <b>controlled vocabulary</b> such as the Getty Thesaurus of Geographic Names.

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/country

> # stateProvince #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The name of the next smaller administrative region than country (state, province, canton, department, region, etc.) in which the Location occurs.

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/stateProvince

> # county #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The full, unabbreviated name of the next smaller administrative region than stateProvince (county, shire, department, etc.) in which the Location occurs.

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/county

> # municipality #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The full, unabbreviated name of the next smaller administrative region than county (city, municipality, etc.) in which the Location occurs. Do not use this term for a nearby named place that does not contain the actual location.

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/municipality

> # locality #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The specific description of the place. Less specific geographic information can be provided in other geographic terms (higherGeography, continent, country, stateProvince, county, municipality, waterBody, island, islandGroup). This term may contain information modified from the original to correct perceived errors or standardize the description.

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/locality


# AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information for each DistributionAtomized element.

> <b>Class:</b> [AncillaryDataClass] (https://github.com/PlinianCore/Documentation/wiki/AncillaryDataClass)

<BR />

<h3><b>Legend:</b></h3>

|Image|Description|
|:----|:----------|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)|Complex Type|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)|Sequence structure|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)|Choice structure|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)|Obligatory element|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)|Optional element|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)|minOccurs=0 maxOccurs=unbounded|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/uno-infinito.jpg)|minOccurs=1 maxOccurs=unbounded|