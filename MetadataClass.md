![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Information about the collections of records.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p195.png)


> # Dataset_ID #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> An identifier for the dataset.

> <b>e.g.</b> 1, 8fa58e08-08de-4ac1-b69c-1235340b7001

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # dateStamp #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> <b>Quick Reference:</b> http://www.w3.org/TR/xmlschema-2/#date

> The date the metadata document was created or modified.

> <b>e.g.</b> 2002-10-10+13:00 

> <b>Class:</b> xs:date.

> # citation #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> A single citation for use when citing the dataset.

> <b>e.g.</b> http://www.researchgate.net/publication/28271701_Sobre_la_presencia_de_Callithamnion_sepositum_%28Ceramiales_Rhodophyta%29_en_las_costas_de_la_Pennsula_Ibrica

> <b>Class:</b> xs:anyURY. A URI, DOI or other persistent identifier for the  citation.


> # eml-dataset #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> The dataset element is a wrapper for all other elements relating to a single dataset.

> <b>Class:</b> [eml:DatasetType](https://knb.ecoinformatics.org/#external//emlparser/docs/eml-2.1.1/./././eml-dataset.html#DatasetType).


> # resourceLogoUrl #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> <b>Quick Reference:</b> http://www.w3.org/TR/xmlschema-2/#anyURI

> The URI of an icon/logo symbolizing the project.

> <b>e.g.</b> http://www.unex.es/theme/nuevo_tema/common/images/logo_60.png

> <b>Class:</b> xs:anyURY

> # References #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> This element is from the EOL standard.

> <b>Class:</b> [ReferencesClass](https://github.com/PlinianCore/Documentation/wiki/ReferencesClass) EOL.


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