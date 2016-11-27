![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Management: actions aimed at conserving or recovering species / Conservation: undertaken interventions designed to preserve species.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p187.png)


# Type #

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Type of management.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

>A <b>controlled vocabulary</b> is recommended. 

> <b>e.g.</b> Conservation, Management, Restoration, Eradication...


> # Objectives #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Specific purposes of the management actions. Each objective must be separated by ;

> <b>e.g.</b> (a) Within the framework of the National Environmental Management Act, to provide for;(i) The management and conservation of biological diversity within the Republic and of the components of such biological diversity;(iA) the need to protect the ecosystem as a whole, including species which are not targeted for exploitation.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

>> # ManagementPlan #

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

>> A plan guiding the overall management project.

>> <b>e.g.</b> Bioregional plan contains measures for the effective management of biodiversity and the components of biodiversity in the region...

>> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 

>> # Actions #

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/uno-infinito.jpg)

>> Individual tasks in which a management project can be atomized. Each action must be separated by ;

>> <b>e.g.</b> The Minister may determine a region as a bioregion and publish a bioregional plan for that region either.; The MEC for environmental affairs may determine a region as a bioregion and publish a bioregional plan for that region only with the concurrence of the Minister.

>> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString) 

>>> # ActionsTypeAttribute #

>>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

>>> A <b>controlled vocabulary</b> defining the Action types (Term Type). Each action must have one type. In the case that one action doesn't have type then put blank. e.g: IUCN Conservation Actions Classification Scheme. Each level must be separated by '-' and each type must be separated by ';'

>>> <b>e.g.</b> 5 Law and policy - 5.4 Compliance and enforcement - 5.4.2 National level; 4 Education and awareness-4.1 Formal education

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