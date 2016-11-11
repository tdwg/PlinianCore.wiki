![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Information about invasive exotic species that could threaten native species, their habitats, and negatively impact human health, the economy (i.e. tourism, agriculture), and native ecosystems.

Quick Reference: http://www.cbd.int/doc/legal/cbd-es.pdf.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p169.png)


> # GISIN terms #

> <b>Quick reference:</b> http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Model_info.php?ModelID=1&WebSiteID=4

> <b>Class:</b> [ GISIN: SpeciesStatus](http://www.gisin.org/GISIN/SpeciesStatus_4_0_0.xsd)


> # WhatImpact #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> An indication of the actual impact as a free text string.

> <b>e.g.</b>
* destroys riparian vegetation
* destroys irrigation systems
*  displaces Arvicola sapidus


> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)



> # vector #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> By which means a species occupies a new territoriy

> <b>e.g.</b> fishing boats; dirty boots, cars (Aedes albopictus)

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 

> # Route #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> This is equivalent and probably replaceable by gisin:route

>  <b>Quick reference:</b> http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=87&CallingPage=Model_Info.php?ModelID=7

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 


> # impactTarget #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> This is equivalent and probably replaceable by gisin:target

> <b>Quick reference:</b> http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=80&CallingPage=Model_Info.php?ModelID=5

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)


> # impactMechanism #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> Mechanism of introduction or impact to a new location. This is equivalent and probably replaceable by gisin:impactMechanism.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information for each InvasivenessAtomized element.

> <b>Class:</b> [AncillaryDataClass] (https://github.com/PlinianCore/Documentation/wiki/AncillaryDataClass)

<BR />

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