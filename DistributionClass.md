![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Information about the distribution of the species based on the studied specimens collection sites data.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p144.png)



> # DistributionScope #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)
 ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

>> <h2>Type</h2>

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

>> List of regions structured and categorized.

>> A <b>controlled vocabulary</b> is recommended.

>> <b>e.g.</b> Historical, Current, Restricted and Wide.

>> <b>Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

>> <h2>Ancillary Data</h2>

>> <img src='http://img19.imageshack.us/img19/4356/infinitol.jpg' width='26' height='24' />

>> Ancillary information.

>> <b>Class:</b> [AncillaryDataClass](https://github.com/pliniancore/documentation/wiki/AncillaryDataClass)



> # TemporalCoverage #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> This field specifies temporal coverage, and allows coverages to be a single point in time, multiple points in time, or a range of dates. Dates can be expressed in terms of both calendar dates and geologic dating systems.

> <b>Quick Reference:</b> http://knb.ecoinformatics.org/software/eml/eml-2.1.1/eml-coverage.html#temporalCoverage


##Atomized branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # DistributionAtomized #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/uno-infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Distribution element in structured format.

> <b>Class:</b> [DistributionAtomizedClass] (https://github.com/PlinianCore/Documentation/wiki/DistributionAtomizedClass)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information of the DistributionAtomized element.

> <b>Class:</b> [AncillaryDataClass] (https://github.com/PlinianCore/Documentation/wiki/AncillaryDataClass)

<BR />

##Unstructured branch##

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

> # DistributionUnstructured #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg) 

> Distribution element in text block format.

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # AncillaryData #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)

> Ancillary information of the DistributionUnstructured element.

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