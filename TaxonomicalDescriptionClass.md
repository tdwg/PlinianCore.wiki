![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)


![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p240.png)


> # Brief Description #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Brief description, presented in a simple technical language, to distinguish the species from other close or similar ones.

> <b>Class:</b> [NormalString] (https://github.com/pliniancore/documentation/wiki/NormalString)

> # Full Description #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)

> Complete and detailed account of the taxonomic and systematic characters, i.e. those that define and allow to recognize an organism.

> <b>Class:</b> [FullDescription] (https://github.com/pliniancore/documentation/wiki/FullDescriptionClass)

> # Identification Keys #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> Tool for the identification of organisms, comprising a series of steps, each of which represents a question about one or more characters of the organism. Each step offers multiple alternatives, choosing one of them will lead us to the next step until ending, finally, in the name of the organism. Most printed keys have only two alternatives, so called dichotomous keys.                                                      A taxon includes a key or an identification of key  in the subordinate taxons.
> For example:
> If we are in a register of a genre, this register would include the keys of the species that this register includes, and if it´s one specie, then it would include the key of the infraspecific rank (For plants: subspecies, variety forms)

>><h2>Keys</h2>

>>![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

>>Dichotomic or multientrance keys.

>><b>Class:</b> [NormalString](hhttps://github.com/pliniancore/documentation/wiki/NormalString)

>><h2>Ancillary Data</h2>

>>![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

>>Ancillary Data.

>><b>Class:</b> [AncillaryData](https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)

***

> # Taxonomical Description Unstructured #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Taxonomical description in block text format.

> <b>Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)



> # Ancillary Data #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary Data.

> <b>Class:</b> [AncillaryData] (https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)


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