![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Information on the taxon's name, synomyms, nomenclatural status, common names, and taxonomic hierarchy; plus misc. details and ancillary data..

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p211.png)


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # TaxonRecordName #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Complete information about the name of the taxon.

> **Class:** [TaxonRecordNameClass](https://github.com/tdwg/PlinianCore/wiki/TaxonRecordNameClass)

> # Synonyms #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Different names for this taxon.

> <b>Class:</b> [SynonymsClass](https://github.com/tdwg/PlinianCore/wiki/SynonymsClass)


> # CommonNames #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> A list of common names, in alphabetic order, optionally followed by language and region where it is used. If language or region is omitted, it is assumed to be unknown.

> <b>e.g.</b> name1 (language, region), name2 (language, region). 

> <b>Class:</b> [CommonNamesClass](https://github.com/tdwg/PlinianCore/wiki/CommonNamesClass)

> # Hierarchy #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Hierarchical categories. Modified from Linnean Core. Option: fill all or principal ranks and optionally provide keys.

> <b>Class:</b> [HierarchyClass](https://github.com/tdwg/PlinianCore/wiki/HierarchyClass)


> # MiscDetails #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Miscellaneus: notes attached to the taxon information. 

> <b>e.g.</b> Pronunciation, etymology, ...

> <b>Class:</b> [MiscDetailsClass](https://github.com/tdwg/PlinianCore/wiki/MiscDetailClass) <BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # NomenclatureAndClassificationUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)

> NomenclatureAndClassification element in text block format.

> <b>Class:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the NomenclatureAndClassificationUnstructured element.

> <b>Class:</b> [AncillaryDataClass](https://github.com/tdwg/PlinianCore/wiki/AncillaryDataClass)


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