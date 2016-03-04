![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Management: actions aimed at conserving or recovering species / Conservation: undertaken interventions designed to preserve species.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p187.png)


# Type #

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Type of management.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

>A <b>controlled vocabulary</b> is recommended. 

> <b>e.g.</b> Conservation, management, restoration, eradication...


> # Objectives #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Specific purposes of the management actions

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

>> # ManagementPlan #

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

>> A plan guiding the overall management project

>> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 

>> # Actions #

> Individual tasks in which a management project can be atomized

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/uno-infinito.jpg)

>> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 

>>> # TypeAttribute #

>>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

>>> A <b>controlled vocabulary</b> defining the Action types (Term Type). 


>>> <b>e.g.</b> IUCN Conservation Actions Classification Scheme

>>> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # HumanAndEnvironmentalrelevance #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Impact or value an species has either on the environment or on humans, and that justify management measures.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)


> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information for each ManagementAndConservationAtomized element.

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