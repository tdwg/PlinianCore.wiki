<h1><b>Plinian Core 3</b></h1> Plinian Core is a standard oriented to share species level information. Its hierarchical schema allows to develop species data sheets that can be shown in websites.


> [About Plinian Core] (https://github.com/PlinianCore/Documentation/wiki/About)

> <b>Stable Abstract Model release (during the next 18 months):</b> [Abstract Model v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/abstract%20models/stable%20version/PlinianCore_AbstractModel_v3.2.1.xsd)<BR />
> if we want to validate the Abstract Model schema we are going to have to download all the files, that are located in this link: [xsd abstract-model stable-version](https://github.com/PlinianCore/Sources/tree/master/xsd/abstract%20models/stable%20version)

> <b>Application profiles already defined:</b>

> It's important know how we can deploy an Application Profile. If we want to check an AP, we have to download in the same folder that we have our AP, all the files that are located in this link: [xsd abstract-model stable-version](https://github.com/PlinianCore/Sources/tree/master/xsd/abstract%20models/stable%20version). Then, when we open the AP in the editor, e.g: Altova, This one will validate the AP correctly.

> <b>- <a href='http://www.sibcolombia.net/'>SIB_COLOMBIA</a>:</b>
[AP_SIB-COLOMBIA_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version//PliC3.2.1_AP_SIB-COLOMBIA.xsd) 

> <b>- <a href='http://www.conabio.gob.mx/'>CONABIO</a>:</b> [AP_CONABIO_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version/PliC3.2.1_AP_CONABIO.xsd)

> <b>- <a href='http://www.magrama.gob.es/es/'>MAGRAMA</a>:</b>  [AP_MAGRAMA_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version/PliC3.2.1_AP_MAGRAMA.xsd)

> <b>Documentation AM v3.2.1: </b>[Flat format] (http://htmlpreview.github.io/?https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index.html) 

> <b>Poster:</b> [posterTDWG2013] (http://purl.org/pliniancore/posterTDWG2013)

Below, you can see a structure that can  be used it to look at the elements that make up Plinian Core 3.
Plinian core is made up for a group of elements that you can see below:

<h2><b>- List of elements:</b></h2>
>  * [Plinian Core Elements](PlinianCore_Elements)
>    * [Dataset](DataSet)
>      * [Metadata](Metadata)
         * [Dataset_ID](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#dataset_id)
         * [dateStamp](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#dateStamp)<br/>
         * [citation](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#citation)<br/>
         * [dataset](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#dataset)<br/>
         * [resourceLogoUrl](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#respurceLogoUrl)<br/>
         * [References](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#References)<br/>
       * [TaxonRecord](TaxonRecord)
         * [RecordMetadata](RecordMetadata)
         * [BaseElements](BaseElements)
         * [NomenclatureAndClassification](NomenclatureAndClassification)
         * [TaxonomicalDescription](TaxonomicalDescription)
         * [NaturalHistory](NaturalHistory)
         * [Invasiveness](Invasiveness)
         * [HabitatAndDistribution](HabitatAndDistribution)
         * [DemographyAndConservation](DemographyAndConservation)
         * [UsesManagementAndConservation](UsesManagementAndConservation)
         * [associatedParty](associatedParty)
         * [References](References)
         * [AncillaryData](AncillaryData)
       * [AncillaryData](AncillaryData)



<BR />

Each element is of a kind of data or Class. 

<h2><b>- List of classes:</b></h2>

In this structure you can see all the classes that are defined in Plinian Core 3:

>  * [Plinian Core Classes](PlinianCore_Classes)
    * [Metadata Class](MetadataClass)
       * [eml:DatasetType](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#dataset)
    * [BaseElementsClass](BaseElementsClass)
    * [RecordMetadataClass](RecordMetadataClass)
        * [VersionClass](VersionClass)
        * [Revision Class](RevisionClass)
    * [NomenclatureAndClassification Class](NomenclatureAndClassificationClass)
      * [Synonyms Class](SynonymsClass)
        * [SynonymsAtomized Class](SynonymsAtomizedClass)
      * [CommonNames Class](CommonNamesClass)
        * [CommonNamesAtomized Class](CommonNamesAtomizedClass)
      * [Hierarchy Class](HierarchyClass)
      * [MiscDetails Class](MiscDetailClass)
        * [DetailAtomized Class](DetailClass)
    * [TaxonomicalDescription Class](TaxonomicalDescriptionClass)
      * [BriefDescription](https://github.com/PlinianCore/Documentation/wiki/TaxonomicalDescriptionClass#brief-description)
      * [FullDescription Class](FullDescriptionClass)
      * [Identification Keys](https://github.com/PlinianCore/Documentation/wiki/TaxonomicalDescriptionClass#identification-keys)
    * [NaturalHistory Class](NaturalHistoryClass)
      * [LifeForm Class](LifeFormClass)
         * [Detail Class](DetailsClass)
      * [LifeCycle Class](LifeCycleClass)
         * [Detail Class](DetailsClass)
      * [Reproduction Class](ReproductionClass)
         * [Detail Class](DetailsClass)
      * [AnnualCycles Class](AnnualCyclesClass)
        * [AnnualCyclesAtomized Class](AnnualCyclesAtomizedClass)
      * [Feeding Class](FeedingClass)
        * [FeedingAtomized Class](FeedingAtomizedClass)
      * [Dispersal Class](DispersalClass)
        * [DispersalAtomized Class](DispersalAtomizedClass)
      * [Behavior Class](BehaviorClass)
         * [Detail Class](DetailsClass)
      * [Interactions Class](InteractionsClass)
        * [InteractionAtomized Class](InteractionAtomizedClass)
      * [MolecularData Class](MolecularDataClass)
        * [MolecularDataAtomized Class](MolecularDataAtomizedClass)
      * [Migratory Class](MigratoryClass)
        * [MigratoryAtomized Class](MigratoryAtomizedClass)
      * [EcologicalSignificance Class](EcologicalSignificanceClass)
         * [Detail Class](DetailsClass)
      * [MiscDetails Class](MiscDetailClass)
         * [Detail Class](DetailClass)
      * [EnvironmentalEnvelope Class](EnvironmentalEnvelopeClass)
         * [Detail Class](DetailsClass)
    * [Invasiveness Class](InvasivenessClass)
      * [InvasivenessAtomized Class](InvasivenessAtomizedClass)
    * [HabitatAndDistribution Class](HabitatAndDistributionClass)
      * [Habitats Class](HabitatsClass)
         * [Detail Class](DetailsClass)
      * [Distribution Class](DistributionClass)
        * [DistributionAtomized Class](DistributionAtomizedClass)
      * [Endemic Class](EndemicClass)
        * [EndemicAtomized Class](EndemicAtomizedClass)
    * [DemographyAndThreat Class](DemographyAndThreatClass)
      * [Territory Class](TerritoryClass)
        * [TerritoryAtomized Class](TerritoryAtomizedClass)
      * [PopulationBiology Class](PopulationBiologyClass)
        * [PopulationBiologyAtomized Class](PopulationBiologyAtomizedClass)
      * [ThreatStatusClass](ThreatStatusClass)
         * [ThreatStatusAtomized Class](ThreatStatusAtomizedClass)
      * [DirectThreats Class](DirectThreatsClass)
         * [Detail Class](DetailsClass)
      * [Legislation Class](LegislationClass)
        * [LegislationAtomized Class](LegislationAtomizedClass)
    * [UsesManagementAndConservation Class](UsesManagementAndConservationClass)
      * [Uses Class](UsesClass)
        * [UsesAtomized Class](UsesAtomizedClass)
      * [ManagementAndConservation Class](ManagementAndConservationClass)
        * [ManagementAndConservationAtomized Class](ManagementAndConservationAtomizedClass)
    * [eml:AgentWithRoleType](https://knb.ecoinformatics.org/#external//emlparser/docs/eml-2.1.1/././eml-party.html#ResponsibleParty)
    * [eol:referenceType](http://eol.org/info/148)
    * [AncillaryData Class](AncillaryDataClass)

<BR />

<h2><b>- Element Definition:</b></h2>

So, in each definition in Plinian Core 3, you can see: the name, the properties, the definition, class and, if the element belongs to other standard, a Quick Reference to the source standard.


>The first thing that we can see it's the properties of the elements. In this case these properties are Complex element and Sequence. We can see the legend to know the different terms that we can see in this section and what is their definitions:

><B>Name:</B> 
>>Metadata

><B>Properties:</B>
>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

>>|Image|Description|
|:----|:----------|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg)|Complex Type|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)|Sequence structure|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/choice.jpg)|Choice structure|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/element.jpg)|Obligatory element|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/optional.jpg)|Optional element|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/infinito.jpg)|minOccurs=0 maxOccurs=unbounded|
|![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/uno-infinito.jpg)|minOccurs=1 maxOccurs=unbounded|

><B>Quick Reference:</B>
>>If the element belongs to other scheme, we'll see the section Quick Reference, with the link to the web in which we can read the definition of the element in his own repository.

>After that, we can read the definition of the element.

><B>Definition:</B>
>> Information about the collections of records.

><B>Class:</B> Each element could be a complex element, in this case, the element defines a new structure:
>> **Class:** [MetadataClass] (https://github.com/PlinianCore/Documentation/wiki/MetadataClass)

><B>Image:</B>
>Below we see the structure of the element in the scheme:

>> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p79.png)
