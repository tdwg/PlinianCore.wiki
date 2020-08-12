![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)


![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p124.png)


> # Name #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)

> The name of the common name.

> <b>e.g.</b> Polar Bear

> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)


> # Language #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> Language used to write the species information, ISO 639-2 according to GBIF Metadata Profile.

> <b>Reference Guide:</b> http://links.gbif.org/gbif_metadata_profile_guide_en_v1.

> <b>e.g.</b> spa, eng,...

> # UsedIn #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> Location where de common name is used.

> <b>Type:</b> [DistributionType](https://github.com/tdwg/PlinianCore/wiki/DistributionType)

> # UsedBy #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> Sometimes names used by one group of people are adopted by another.

> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information for each CommonNamesAtomized element.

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