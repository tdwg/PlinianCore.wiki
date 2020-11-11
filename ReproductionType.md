![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> All data related to the generation of offspring.


![] (https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p235.png)


##Atomized branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)



> # ReproductionAtomized #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)

> Reproduction element in structured format.

> <b>e.g.</b> 

|MeasurementType|MeasurementValue|
|:--------------|:----------|
|Reproductive strategy|semelparous|
|Reproduction sexual/asexual|sexual|
|Reproductive strategy (2)|R-selection|


> <b>Type:</b> [DetailType] (https://github.com/tdwg/PlinianCore/wiki/DetailType)


> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the ReproductionAtomized element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)

<BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

> # ReproductionUnstructured #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg) 

> All data related to the production of offspring as a block of text.

It has both sexual and asexual reproduction (fragmentation), although sexual reproduction is little known and its expansion is mainly due to the dispersion of fragments in coastal marine areas of low depth (up to 30 meters deep) where it finds the ecological conditions suitable for their settlement and proliferation.

> <b>Type:</b> [NormalString] (https://github.com/tdwg/PlinianCore/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)

> Ancillary information of the ReproductionUnstructured element.

> <b>Type:</b> [AncillaryDataType] (https://github.com/tdwg/PlinianCore/wiki/AncillaryDataType)


---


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