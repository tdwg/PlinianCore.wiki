![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

The kind of distribution it is presented.
A controlled vocabulary is recommended, e.g.: SD: Species Distribution, THD: ThreatStatus Distribution, LED: Legislation Distribution." examples='"SD", "THD", "LED"'

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p144.png)



> # DistributionScope #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)
 ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

>> <h2>Type</h2>

>> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

>> Categorization of scope qualifying the distribution presented in time (e.g. "prior 1900", "current", "projected", "winter"), in space (e.g. "in the Canary Islands", "Boreal"), by biological activity (e.g., "foraging distribution", "reproductive area"), or any other criteria . A controled vocabulary is recommended.

>> A <b>controlled vocabulary</b> is recommended.

>> <b>e.g.</b> Historical, Current, Restricted and Wide.

>> <b>Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)

>> <h2>Ancillary Data</h2>

>> <img src='http://img19.imageshack.us/img19/4356/infinitol.jpg' width='26' height='24' />

>> Ancillary information.

>> <b>Type:</b> [AncillaryDataType](https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)



> # TemporalCoverage #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> This field specifies temporal coverage, and allows coverages to be a single point in time, multiple points in time, or a range of dates. Dates can be expressed in terms of both calendar dates and geologic dating systems.

> <b>Quick Reference:</b> http://knb.ecoinformatics.org/software/eml/eml-2.1.1/eml-coverage.html#temporalCoverage


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # DistributionAtomized #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/uno-infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Distribution element in structured format.

> <b>Type:</b> [DistributionAtomizedType] (https://github.com/tdwg/PlinianCore/wiki/DistributionAtomizedType)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the DistributionAtomized element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # DistributionUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) 

> Comment about the distribution of the species based on information from the collection sites of the studied specimens. A a text block.

>Primarily in Turkey and far E Greece, secondarily in the Crimea, Caucasus coast, Azerbaijan, Iran, Iraq, Syria, Lebanon, Crete and Cyprus; primarily near coasts, in areas with a strongly Mediterranean climate.


> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the DistributionUnstructured element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

<h3><b>Legend:</b></h3>

|Image|Description|
|:----|:----------|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)|Complex Type|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)|Sequence structure|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/choice.jpg)|Choice structure|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)|Obligatory element|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)|Optional element|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)|minOccurs=0 maxOccurs=unbounded|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/uno-infinito.jpg)|minOccurs=1 maxOccurs=unbounded|