![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

The sequence of life stages that an organisms undergoes from  birth to reproduction ending with the generation of the offspring, or stages through which an organism passes. 

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p185.png)


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # LifeCycleAtomized #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/uno-infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> LifeCycle element in structured format. 

> A <b>controlled vocabulary</b> is recommended

> <b>e.g.</b>

|MeasurementType|MeasurementValue|MeasurementRemarks|
|:----|:----------|:-----------------|
|Stage|Spore|haploid; stage 1|
|Stage|Amoeba|diploid; stage 2|
|Stage|Plasmodium|diploid; stage 3|
|Stage|Fruit Body|spore formation process, meiosis occurs; stage 4|


> <b>Type:</b> [DetailType] (https://github.com/tdwg/PlinianCore/wiki/DetailType)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the LifeCycleAtomized element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # LifeCycleUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) 

> Life history of a living organism: The course of developmental changes in an organism from fertilized zygote to maturity or stages through which an organism passes. In block text format.


> <b>e.g.</b> "The fungus fruit body is the spore-producing stage of the life cycle. The spores produced by fruit bodies are usually the result of sexual reproduction. The fruit body is supported by and develops from an extensive network of thread-like filaments called hyphae. Hyphae are often collectively termed the mycelium; the food-absorbing part of the fungus. When conditions are favorable, and the mycelium is at the proper stage of development, fruit bodies are produced by the fungus. The spores produced by a fruit body are released  initiate the life cycle anew."

> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the LifeCycleUnstructured element.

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