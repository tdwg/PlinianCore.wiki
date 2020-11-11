![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Description of Taxon: Brief description, Full description, Identification keys and Ancillary Data.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p243.png)

##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # BriefDescription #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> Brief description, presented in a simple technical language, to distinguish the species from other close or similar ones.

Cap 8–20(30)cm, brown often with a whitish bloom at first gradually lost on expanding leaving a white line at the margin, smooth and dry initially becoming greasy, in wet weather slightly viscid and polished. Stem 30–230 x 30–70(110)mm, robust, pallid with white net. Flesh white, unchanging, flushed dirty straw-colour or vinaceous in cap.
> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # FullDescription #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Complete and detailed account of the taxonomic and systematic characters, i.e. those that define and allow to recognize an organism.

> <b>Type:</b> [FullDescriptionType] (https://github.com/tdwg/PlinianCore/wiki/FullDescriptionType)

> # IdentificationKeys #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Tool for the identification of organisms, comprising a series of steps, each of which represents a question about one or more characters of the organism. Each step offers multiple alternatives, choosing one of them will lead us to the next step until reaching, finally, the name of the organism. Most of the keys only offer two alternatives, the so called dichotomous keys. A taxon can include an identification key for the subordinate taxa.

> <b>e.g.</b> The register of a genre will include the keys of the species shown in this genre, and the register of a species will include the keys of infraspecific ranks (in the case of plants: subspecies, variety, forms...).

> <b>Type:</b> [IdentificationKeysType](https://github.com/tdwg/PlinianCore/wiki/IdentificationKeysType)

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # TaxonomicDescriptionUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> TaxonomicDescription element in text block format.

> <b>Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)



> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the TaxonomicDescriptionUnstructured element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)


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