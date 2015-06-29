![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Basic information to identify the record.


![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p120.png)


> # TaxonRecordID #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> A unique identifier inside the database, for the species record.

> <b>e.g:</b>

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # taxonConceptID #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> <b>Quick Reference:</b> http://rs.tdwg.org/dwc/terms/taxonConceptID

> An identifier for the taxonomic concept to which the record refers - not for the nomenclatural details of a taxon.

> <b>Class:</b> http://rs.tdwg.org/dwc/terms/Taxon

> # Global Unique Identifier #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> According to Darwin Core: An Uniform Resource Name (URN) used as an unique identifier of the taxon record.

> <b>e.g:</b> urn:lsid:ubio.org:namebank:11815

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # Abstract #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> General description of the taxon. This concept could point out any information about the taxon.  Its main goal is summarize the most relevant  or attractive characteristics of this taxon to the general public.

> <b>e.g:</b>

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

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