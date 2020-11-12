![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Information about invasive exotic species that could threaten native species, their habitats, and negatively impact human health, the economy (i.e. tourism, agriculture), and native ecosystems.

Quick Reference: http://www.cbd.int/doc/legal/cbd-es.pdf.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p169.png)


> # GISIN terms #

> <b>Quick reference:</b> http://ibis-live1.nrel.colostate.edu/cwis438/websites/GISINDirectory/Tech/Model_info.php?ModelID=1&WebSiteID=4

> <b>Type:</b> [ GISIN: SpeciesStatus](http://www.gisin.org/GISIN/SpeciesStatus_4_0_0.xsd)


> # WhatImpact #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)

> An indication of the actual impact as a free text string.

> <b>e.g.</b>
* destroys riparian vegetation
* destroys irrigation systems
*  displaces Arvicola sapidus


> <b> Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)



> # vector #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> By which means a species occupies a new territory

> <b>e.g.</b> fishing boats; dirty boots, cars (Aedes albopictus)

> <b> Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString) 

> # Route #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)

> This is equivalent and probably replaceable by gisin:routewhen the GISIN [ImpactStatus](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Protocol_Home.php?WebSiteID=4) schema be implemented

>  <b>Quick reference:</b> http://ibis-live1.nrel.colostate.edu/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=87&CallingPage=Model_Info.php?ModelID=7

> <b> Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString) 


> # impactTarget #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)

> This is equivalent and replaceable by gisin:target when the GISIN [ImpactStatus](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Protocol_Home.php?WebSiteID=4) schema be implemented 

> <b>Quick reference:</b> http://ibis-live1.nrel.colostate.edu/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=80&CallingPage=Model_Info.php?ModelID=5

> <b> Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)


> # impactMechanism #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)

> Mechanism of introduction or impact to a new location. This is equivalent and replaceable by gisin:mechanism when the GISIN [ImpactStatus](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Protocol_Home.php?WebSiteID=4) schema be implemented

>They clog pipes by forming colonies inside of the pipes.

> <b> Type:</b> [NormalString](https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information for each InvasivenessAtomized element.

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