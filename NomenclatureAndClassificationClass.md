![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Standard information for every known taxon.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p211.png)


##Atomized branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # TaxonRecordName #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Complete information about the name of the taxon.

> **Class:** [TaxonRecordNameClass](https://github.com/pliniancore/documentation/wiki/TaxonRecordNameClass)

> # Synonyms #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Different names for this taxon. This concept is a placeholder field.

> <b>Class:</b> [SynonymsClass](https://github.com/pliniancore/documentation/wiki/SynonymsClass)


> # CommonNames #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> A list of common names, in alphabetic order, optionally followed by language and region where it is used. If language or region is omitted, it is assumed to be unknown.

> <b>e.g.</b> name1 (language, region), name2 (language, region). 

> <b>Class:</b> [CommonNamesClass](https://github.com/pliniancore/documentation/wiki/CommonNamesClass)

> # Hierarchy #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Hierarchical categories. Modified from Linnean Core. Option: fill all or principal ranks and optionally provide keys.

> <b>Class:</b> [HierarchyClass](https://github.com/pliniancore/documentation/wiki/HierarchyClass)


> # MiscDetails #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Miscellaneus: notes attached to the taxon information. 

> <b>e.g.</b> Pronunciation, etymology, ...

> <b>Class:</b> [MiscDetailsClass](https://github.com/pliniancore/documentation/wiki/MiscDetailClass) <BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # NomenclatureAndClassificationUnstructured #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> NomenclatureAndClassification element in text block format.

> <b>Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information of the UnstructuredNomenclatureAndClassification element.

> <b>Class:</b> [AncillaryDataClass](https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)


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