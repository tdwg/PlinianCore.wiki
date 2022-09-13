![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)

Hierarchical categories. Modified from Plinean Core. Option: fill all or principal ranks and optionally provide keys.

![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/doc/index_p160.png)



|Name|Type|Description|References|
|:---|:---|:----------|:---------------------------------|
|classification|xs:string|(Ver)||
|recommended|xs:integer|Flag used to know which of all classification is the recommended||
|kingdom|xs:string|Kingdom name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#kingdom|
|phylum|xs:string|Phylum name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#phylum|
|class|xs:string|Class name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#class|
|order|xs:string|Order name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#order|
|family|xs:string|Family name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#family|
|genus|xs:string|Genus name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#genus|
|subgenus|xs:string|Subgenus name|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#subgenus|
|taxonRank|xs:string|The taxonomic rank of the most specific name in the scientificName. Recommended best practice is to use a controlled vocabulary.|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#taxonRank|
|specificEpithet|xs:string|The name of the first or species epithet of the scientificName.|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#specificEpithet|
|infraspecificEpithet|xs:string|The name of the lowest or terminal infraspecific epithet of the scientificName, excluding any rank designation.|http://rs.tdwg.org/dwc/2009-09-23/terms/index.htm#infraspecificEpithet|
|higherClassification|dwc:higherClassification|A list (concatenated and separated) of taxa names terminating at the rank immediately superior to the taxon referenced in the taxon record. Recommended best practice is to order the list starting with the highest rank and separating the names for each rank with a semi-colon (";").|http://rs.tdwg.org/dwc/terms/higherClassification|
|ParentTaxon|xs:string|ID Parent Taxon|  |
|AncillaryData|  |  |[AncillaryDataType](https://github.com/mcubillos/pliniancore/blob/wiki/AncillaryDataType)|

<br>

<h2><b>Legend:</b></h2>

|Image|Description|
|:----|:----------|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/Multiple.jpg)|Complex Type|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/sequence.jpg)|Sequence structure|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/choice.jpg)|Choice structure|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/element.jpg)|Obligatory element|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/optional.jpg)|Optional element|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/infinito.jpg)|minOccurs=0 maxOccurs=unbounded|
|![](https://raw.githubusercontent.com/tdwg/PlinianCore/master/images/uno-infinito.jpg)|minOccurs=1 maxOccurs=unbounded|
