![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Mutual or reciprocal actions or influences.  For example, predation, parasitism, mutualism, etc.  Relations with products grown and stored by man (plagues) are also included.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p165.png)



> # InteractionSpecies #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> Information category concerning relations between resources (instances or records, such as Occurrences, Taxa, Locations, Events,...).

> <b>e.g.</b>
	* "Apis mellifera polinates Cistus ladanifer"
	* relationshipOfResource: polinator
	* resourceID: [the id of the taxon of the record] ("Apis mellifera")
	* relatedResourceID: [identifier for a related resource] ("Cistus ladanifer")


> <b> Class:</b> [ResourceRelationShipClass](https://github.com/tdwg/PlinianCore/wiki/ResourceRelationShipClass)

> # InteractionSpeciesType #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)

> String with the type of interaction. Each element is seperated by comma and each list of elements by. 


> <b>e.g.</b>

* InteractionSpeciesType:  "ecological role" . Others could be "food chain" and associate terms: feeds on, parasites, decomposes,…) 

> A <b>controlled vocabulary</b> is recommended.
>

> <b> Class:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information for each InteractionAtomized element.

> <b>Class:</b> [AncillaryDataClass] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataClass)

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