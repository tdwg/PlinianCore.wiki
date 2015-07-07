![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Description of Taxon: Brief description, Full description, Identification keys and Ancillary Data.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p243.png)

##Atomized branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # BriefDescription #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Brief description, presented in a simple technical language, to distinguish the species from other close or similar ones.

> <b>Class:</b> [NormalString] (https://github.com/pliniancore/documentation/wiki/NormalString)

> # FullDescription #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Complete and detailed account of the taxonomic and systematic characters, i.e. those that define and allow to recognize an organism.

> <b>Class:</b> [FullDescriptionClass] (https://github.com/pliniancore/documentation/wiki/FullDescriptionClass)

> # IdentificationKeys #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Tool for the identification of organisms, comprising a series of steps, each of which represents a question about one or more characters of the organism. Each step offers multiple alternatives, choosing one of them will lead us to the next step until reaching, finally, the name of the organism. Most of the keys only offer two alternatives, the so called dichotomous keys. A taxon can include an identification key for the subordinate taxa.

> <b>e.g.</b> The register of a genre will include the keys of the species shown in this genre, and the register of a species will include the keys of infraspecific ranks (in the case of plants: subspecies, variety, forms...).

> <b>Class:</b> [IdentificationKeysClass](https://github.com/pliniancore/documentation/wiki/IdentificationKeysClass)

##Unstructured branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # TaxonomicDescriptionUnstructured #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> TaxonomicDescription element in text block format.

> <b>Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)



> # Ancillary Data #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information of the TaxonomicDescriptionUnstructured element.

> <b>Class:</b> [AncillaryDataClass] (https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)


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