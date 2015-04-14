![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p235.png)


This element includes the information about the Version, Revision,the language and target audiences of the Taxon Record.

> # Language #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Language used to write the species information, ISO 639-2 according to GBIF Metadata Profile, Reference Guide http://links.gbif.org/gbif_metadata_profile_guide_en_v1.


> # Target Audiences #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)

> Users to which the information is addressed. The defined audiences are: Biodiversity researchers, teachers and students, decision makers, professionals from another areas and general public.


>> ## Audience ##

>> <img src='http://img198.imageshack.us/img198/6134/unoinfinito.jpg' width='26' height='24' />

>> Repetitive concept where the target audiences are written one by one.

>> The recommended controlled vocabulary list includes:
|01. Expert (High).|
|02. Knowledgeable (Medium).|
|03. General (Low).|

>> ## Audiences Unstructured ##

>> List audience codes separated by means of comma or /.

>> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)


> # Version #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Number and date of the current version.

> <b>Class:</b> [VersionClass] (https://github.com/PlinianCore/Documentation/wiki/VersionClass)

> # Revision #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) 
>  Creators, revision status and dates of the entire data collection.


> <b>Class:</b> [RevisionClass](https://github.com/PlinianCore/Documentation/wiki/RevisionClass)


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