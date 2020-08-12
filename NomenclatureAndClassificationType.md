![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Information on the taxon's name, synomyms, nomenclatural status, common names, and taxonomic hierarchy; plus misc. details and ancillary data..

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p211.png)


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # TaxonRecordName #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Complete information about the name of the taxon.

> **Type:** [TaxonRecordNameType](https://github.com/tdwg/PlinianCore/wiki/TaxonRecordNameType)

> # Synonyms #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Different names for this taxon.

> <b>Type:</b> [SynonymsType](https://github.com/tdwg/PlinianCore/wiki/SynonymsType)


> # CommonNames #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> A list of common names, in alphabetic order, optionally followed by language and region where it is used. If language or region is omitted, it is assumed to be unknown.

> <b>e.g.</b> name1 (language, region), name2 (language, region). 

> <b>Type:</b> [CommonNamesType](https://github.com/tdwg/PlinianCore/wiki/CommonNamesType)

> # Hierarchy #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Hierarchical categories. Modified from Linnean Core. Option: fill all or principal ranks and optionally provide keys.

> <b>Type:</b> [HierarchyType](https://github.com/tdwg/PlinianCore/wiki/HierarchyType)


> # MiscDetails #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Miscellaneus: notes attached to the taxon information. 

> <b>e.g.</b> Pronunciation, etymology, ...

> <b>Type:</b> [MiscDetailsType](https://github.com/tdwg/PlinianCore/wiki/MiscDetailType) <BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # NomenclatureAndClassificationUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)

> NomenclatureAndClassification element in text block format.

> <b>Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the NomenclatureAndClassificationUnstructured element.

> <b>Type:</b> [AncillaryDataType](https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)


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