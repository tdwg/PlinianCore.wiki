![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

List of areas structured and categorized by territories in which the endemic species appears (EndemicTo) in relation to a wider area (EndemicIn) given as geographical context.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p147.png)

> # EndemicTo #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)

> A territory in which an endemic species appear. A controlled vocabulary is recommended. The term may go from local to above-country levels. 

> <b>e.g.</b>

> -	Giant panda (Ailuropoda melanoleuca (David, 1869) endemic to China.

> -	Quetzal Resplendent (Pharomachrus mocinno de la Llave, 1832) endemic to Mexico, Guatemala, Honduras, El Salvador, Nicaragua, Costa Rica and Panama

> <b>Type:</b> [NormalString](https://github.com/mcubillos/pliniancore/blob/wiki/NormalString)


> # EndemicIn #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> The area that works as a context for specifying endemic areas of a species.  A controlled vocabulary is recommended. The term may go from local to above-country levels. 
>
> If not specified, the Earth as a whole is assumed as the geographical context (EndemicIn). 

> <b>e.g.</b>:

> - Vicuña (Vicugna vicugna Molina, 1782) endemic to the Andean region **in South America**.

> - Manzanilla Real (Artemisia granatensis Boiss.) endemic in the peaks of Sierra Nevada (**Spain**).

> <b>Type:</b> [NormalString](https://github.com/mcubillos/pliniancore/blob/wiki/NormalString)






> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information for each EndemicAtomized element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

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