![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

The AncillaryData element contains information that could be an image, an audio, a list of references, a list of agents, rights, licenses...related with the element that belongs. It`s a redefinition of DataObject element from EOL scheme.

**Quick reference:** [eol:dataObjectbaseType](http://eol.org/info/148)

![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p2.png)

> # dc:identifier #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> It is recommended to use a globally unique identifier to unambiguously refer to the resource.

> <b>Quick Reference:</b> <a href="http://dublincore.org/documents/dcmi-terms/#terms-identifier">dc:identifier</a>

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # DataType #

> <img src='http://img52.imageshack.us/img52/2777/elementkw.jpg' width='26' height='24' />

> Required. Describes the nature of the resource using the DCMI Type vocabulary: http://purl.org/dc/dcmitype/MovingImage, http://purl.org/dc/dcmitype/Sound, http://purl.org/dc/dcmitype/StillImage and http://purl.org/dc/dcmitype/Text.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # MimeType #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Describes the file format of the resource. Recommended for use in media resources, but not needed for text descriptions.

> <b>e.g.</b> application/pdf, audio/mpeg, audio/x-ms-wma, audio/x-pn-realaudio, audio/x-realaudio, audio/x-wav, image/bmp, image/gif, image/jpeg, image/png, image/svg+xml, image/tiff, text/html, text/plain, text/richtext, text/rtf, text/xml, video/mp4, video/mpeg, video/quicktime, video/x-flv, video/x-ms-wmv. 

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)     

> # agent #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> Examples of an agent include a person, organization, and software agent which has contributed to the creation of the resource. Strongly recommended to include the role the agent played in the creation of the resource.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

> # dcterms:created #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Date on which the resource was created.

> <b>Quick Reference:</b> <a href="http://dublincore.org/documents/dcmi-terms/#terms-created">dc:created</a>

> # dcterms:modified #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) 

> Date on which the resource was changed.

> <b>Quick reference:</b> [dcterms:modified] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:modified)

> # dc:title #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) 

> A name given to the resource. Recommended for use in all text descriptions as well as sound and video media. Detailed captions for media should be included in the description element below.

> <b>Quick reference:</b> [dcterms:title] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:title)

> # license #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> License under which the resource is provided. To the greatest extent possible, the Encyclopedia of Life promotes an open-source, open-access approach.

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # dc:rights #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Statement of rights associated with the resource. Creative Commons licenses require the resource to be attributed "in the manner specified by the author or licensor", and this is where that should be specified.

> <b>Quick reference:</b> [dcterms:rights] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:rights)

> # dcterms:rightsHolder #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> A person or organization owning or managing rights over the resource.

> <b>Quick reference:</b> [dcterms:rightsHolder] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:rightsHolder) 


> # dcterms:bibliographicCitation #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> A bibliographic reference for the resource. Sufficient bibliographic details should be included to identify the resources as unambiguously as possible.

> <b>Quick reference:</b> [dcterms:biliographicCitation] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:bibliographicCitation) 


> # audience #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> A class of entity for whom the resource is intended or useful. Controlled vocabulary: Expert users, General public and Children.

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # dc:source #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> The URL of a web page which describes the resource.

> <b>Quick reference:</b> [dcterms:source] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:source) 

> # subject #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> The topic of the resource. Controlled vocabulary: [subjectTypes] (http://eol.org/info/toc_subjects)

> <b>Class: </b> [xsd:anyURY] (http://www.w3.org/TR/xmlschema-2/#anyURI)

> # dc:description #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> An account of the resource. For text descriptions, the entire account should be located here. For media resources, captions should be included here. Recommended to remove all embedded HTML tags and include only plain text.

> <b>Quick reference:</b> [dcterms:description] (http://rs.tdwg.org/dwc/terms/index.htm#dcterms:description ) 

> # mediaURL #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> A URL reference directly to the media resource.

> <b>Class:</b> [xsd:anyURY] (http://www.w3.org/TR/xmlschema-2/#anyURI)

> # thumbnailURL #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> An URL reference directly to a thumbnail image associated with the media resource.

> <b>Class:</b> [xsd:anyURY] (http://www.w3.org/TR/xmlschema-2/#anyURI)

> # location #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Natural language description of the locality where the resource was collected or created. Not recommended for use int text descriptions.

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # geo:Point #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Location of the entity in decimal WGS84 latitude and longitude (and optional altitude) as defined by the W3C Basic Geo Vocabulary. 

> <b>Quick Reference:</b> See http://www.w3.org/2003/01/geo/ for more information on this standard.

> # reference #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)

> A related resource that is referenced, cited, or otherwise pointed to by the described resource. Recommended to use well-formed bibliographic citations. Strongly recommended to include identifiers which unambiguously refer to the specified resource when available. 

> <b>e.g.</b> bici, coden, doi, eissn, handle, isbn, issn, lsid, oclc, sici, url and urn. 

> <b>Class:</b> [NormalString] (https://github.com/PlinianCore/Documentation/wiki/NormalString)

> # additionalInformation #

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)

> Anything can be put in here. Use only when necessary as information in this element may be ignored by consumers.

> <b> Class:</b> [NormalString](https://github.com/pliniancore/documentation/wiki/NormalString)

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