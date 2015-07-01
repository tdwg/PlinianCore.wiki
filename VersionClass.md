![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

Number and date of the current version.

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p277.png)


> # Major #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The major version number ('1' in 1.2) as defined by the content creators.

> <b>Class:</b> xs:nonNegativeInteger.


> # Minor #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)


> An optional minor version number ('2' in 1.2)

> <b>Class:</b> xs:nonNegativeInteger.


> # Modifier #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Unconstrained text specifying status + optional number.

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> <b>e. g:</b> 'beta', 'alpha', 'rc/release candidate', 'internal'. If missing, release status is assumed.


> # Date Issued #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)

> Source for Dublin-Core standard element Date.Issued: Citable 'publication date' of the current version (comp. Revision\_Data/Date\_Created and Date\_Modified for version- independent dates). This date should be missing if the current version is not yet published!.

> <b>Quick Reference:</b> http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=terms#terms-issued.


> # Preferred Flag #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> TRUE to indicate current version when providers serve more than one record per taxon.

> # dc:created #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> <b>Quick Reference:</b> http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=terms#terms-created


---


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