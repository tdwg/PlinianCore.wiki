![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Mutual or reciprocal actions or influences.  For example, predation, parasitism, mutualism, etc.  Relations with products grown and stored by man (plagues) are also included.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p165.png)



> # InteractionSpecies #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Information category concerning relations between resources (instances or records, such as Occurrences, Taxa, Locations, Events,...).

> <b>e.g.</b>
	* "Apis mellifera polinates Cistus ladanifer"
	* relationshipOfResource: polinator
	* resourceID: [the id of the taxon of the record] ("Apis mellifera")
	* relatedResourceID: [identifier for a related resource] ("Cistus ladanifer")
>

> <b> Class:</b> [ResourceRelationShipClass](https://github.com/pliniancore/documentation/wiki/ResourceRelationShipClass)

> # InteractionSpeciesType #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> VC. String with the interaction type. 

> A <b>controlled vocabulary</b> is recommended.

> <b>e.g.</b>

* InteractionSpeciesType:  "ecological role" . Others could be "food chain" and associate terms: feeds on, patasites, decomposes,…) 
>

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information for each InteractionAtomized element.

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