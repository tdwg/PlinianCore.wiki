![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Different names for the taxon. A type of sequence of sequences of zero or more Atomized and Unstructured synonyms, each one with their optional ancillary data.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p241.png)


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # SynonymsAtomized #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/uno-infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Synonyms element in structured format.

> <b>Type:</b> [SynonymsAtomizedType] (https://github.com/tdwg/PlinianCore/wiki/SynonymsAtomizedType)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the SynonymsAtomized element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # SynonymsUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) 

> A list of scientific names used for this taxon as a text block.

Geranium acaule L., Geranium bangii Hieron., Geranium caespitosum Walp., Geranium malpasense R. Knuth.

> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the SynonymsUnstructured element .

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