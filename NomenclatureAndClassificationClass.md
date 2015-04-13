![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Standard information for every known taxon.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p210.png)


> # Taxon Record Name #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> Complete information about the name of the taxon.

>><h2>Scientific Name</h2>

>>![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

>><b>Quick Reference:</b> <a href='http://www.tdwg.org/schemas/tcs/1.01'>http://www.tdwg.org/schemas/tcs/1.01</a>

>>Canonical name enforcing strict inclusion of only nomenclatural information - <i>not</i> taxonomic information. The name entered here must comply with rules and recommendations of the international nomenclatural code pertaining to the organisms (Zoological, Botanical, of Cultivated Pants, or Bacteriological).

>><b>Class:</b> <a href='http://www.tdwg.org/uploads/media/v101.xsd'>http://www.tdwg.org/uploads/media/v101.xsd</a> (tcs: Scientific Name)<br />


>><h2>Ancillary Data</h2>

>>![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

>>Ancillary Data.

>><b>Class:</b> [AncillaryData](https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)

> # Synonyms #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)  ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> Different names for this taxon. This concept is a placeholder field.

> <b>Class:</b> [Synonyms](https://github.com/pliniancore/documentation/wiki/SynonymsClass)


> # Common Names #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)  ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> A list of common names, in alphabetic order, optionally followed by language and region where it is used. For example, name1 (language, region), name2 (language, region). If language or region is omitted, it is assumed to be unknown.

> <b>Class:</b> [CommonNames](https://github.com/pliniancore/documentation/wiki/CommonNamesClass)

> # Hierarchy #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> Hierarchical categories. Modified from Linnean Core. Option: fill all or principal ranks and optionally provide keys.

> <b>Class:</b> [Hierarchy](https://github.com/pliniancore/documentation/wiki/HierarchyClass)


> # Misc Details #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)  <img src='http://img6.imageshack.us/img6/1315/sequencej.jpg' width='26' height='24' />

> Miscellaneus: notes attached to the taxon information. E.g. Pronunciation, etymology, ...

> <b>Class:</b> [MiscDetails](https://github.com/pliniancore/documentation/wiki/MiscDetailClass) <BR />

***


> # Nomenclature and Classification unstructured #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> Nomenclature and Classification in block text format.

> <b>Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # Ancillary Data #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information of the unstructured nomenclature and classification element.

> <b>Class:</b> [AncillaryData](https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)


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
