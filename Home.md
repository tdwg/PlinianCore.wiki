<h1><b>Plinian Core 3</b></h1> Plinian Core is a standard oriented to share species level information. Its hierarchical schema allows to develop species data sheets that can be shown in websites.


> [About Plinian Core] (https://github.com/PlinianCore/Documentation/wiki/About)

> <b>Stable Abstract Model release (during the next 18 months):</b> [Abstract Model v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/abstract%20models/stable%20version/PlinianCore_AbstractModel_v3.2.1.xsd)

> <b>Application profiles already defined:</b>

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


Each element is of a kind of data or Class. So, in each definition in Plinian Core 3, you can see: the name, the properties, the definition, class and, if the element belongs to other standard, a Quick Reference to the source standard.

<b>e.g:</b>

The first thing that we can see it's the properties of the elements. In this case these properties are Complex element and Sequence. We can see the legend to know the different terms that we can see in this section and what is their definitions:

<B>Name:</B> Medatada

<B>Properties:</B>
> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/Multiple.jpg) ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/images/sequence.jpg)

<B>Quick Reference:</B>
If the element belongs to other scheme, we'll see the section Quick Reference, with the link to the web in which we can read the definition of the element in his own repository.

After that, we can read the definition of the element.

<B>Definition:</B>
> Information about the collections of records.

<B>Class:</B>
Each element could be a complex element, in this case, the element defines a new structure:
> **Class:** [MetadataClass] (https://github.com/PlinianCore/Documentation/wiki/MetadataClass)

<B>Image:</B>
Below we see the structure of the element in the scheme:

> ![](https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index_p79.png)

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

<h2><b>- List of classes:</b></h2>

In this structure you can see all the classes that are defined in Plinian Core 3:

  * [Plinian Core Classes](PlinianCore_Classes.md)
    * [Metadata Class](MetadataClass.md)
    * [Version Class](VersionClass.md)
    * [Revision Class](RevisionClass.md)
    * [NomenclatureAndClassification Class](NomenclatureAndClassificationClass.md)
      * [Synonyms Class](SynonymsClass.md)
        * [SynonymsAtomized Class](SynonymsAtomizedClass.md)
      * [CommonNames Class](CommonNamesClass.md)
        * [CommonNamesAtomized Class](CommonNamesAtomizedClass.md)
      * [Hierarchy Class](HierarchyClass.md)
      * [MiscDetails Class](MiscDetailClass.md)
        * [Detail Class](DetailClass.md)
    * [TaxonomicalDescription Class](TaxonomicalDescriptionClass.md)
      * [BriefDescription](http://code.google.com/p/pliniancore/wiki/TaxonomicalDescriptionClass#Brief_Description)
      * [FullDescription Class](FullDescriptionClass.md)
      * [Identification Keys](http://code.google.com/p/pliniancore/wiki/TaxonomicalDescriptionClass#Identification_Keys)
    * [NaturalHistory Class](NaturalHistoryClass.md)
      * [LifeForm Class](LifeFormClass.md)
      * [LifeCycle Class](LifeCycleClass.md)
      * [Reproduction Class](ReproductionClass.md)
      * [AnnualCycles Class](AnnualCyclesClass.md)
        * [AnnualCyclesAtomized Class](AnnualCyclesAtomizedClass.md)
      * [Feeding Class](FeedingClass.md)
        * [FeedingAtomized Class](FeedingAtomizedClass.md)
      * [Dispersal Class](DispersalClass.md)
        * [DispersalAtomized Class](DispersalAtomizedClass.md)
      * [Behavior Class](BehaviorClass.md)
      * [Interactions Class](InteractionsClass.md)
        * [InteractionAtomized Class](InteractionAtomizedClass.md)
      * [MolecularData Class](MolecularDataClass.md)
        * [MolecularDataAtomized Class](MolecularDataAtomizedClass.md)
      * [Migratory Class](MigratoryClass.md)
        * [MigratoryAtomized Class](MigratoryAtomizedClass.md)
      * [EcologicalSignificance Class](EcologicalSignificanceClass.md)
      * [MiscDetails Class](MiscDetailClass.md)
        * [Detail Class](DetailClass.md)
      * [EnvironmentalEnvelope Class](EnvironmentalEnvelopeClass.md)
    * [Invasiveness Class](InvasivenessClass.md)
      * [InvasivenessAtomized Class](InvasivenessAtomizedClass.md)
    * [HabitatAndDistribution Class](HabitatAndDistributionClass.md)
      * [Habitats Class](HabitatsClass.md)
      * [Distribution Class](DistributionClass.md)
        * [DistributionAtomized Class](DistributionAtomizedClass.md)
      * [Endemic Class](EndemicClass.md)
        * [EndemicAtomized Class](EndemicAtomizedClass.md)
    * [DemographyAndThreat Class](DemographyAndThreatClass.md)
      * [Territory Class](TerritoryClass.md)
        * [TerritoryAtomized Class](TerritoryAtomizedClass.md)
      * [PopulationBiology Class](PopulationBiologyClass.md)
        * [PopulationBiologyAtomized Class](PopulationBiologyAtomizedClass.md)
      * [ThreatStatus](http://code.google.com/p/pliniancore/wiki/DemographyAndThreatClass#Threat_Status)
      * [Legislation Class](LegislationClass.md)
      * [DirectThreats](http://code.google.com/p/pliniancore/wiki/DemographyAndThreatClass#Direct_Threats)
        * [LegislationAtomized Class](LegislationAtomizedClass.md)
    * [UsesManagementAndConservation Class](UsesManagementAndConservationClass.md)
      * [Uses Class](UsesClass.md)
        * [UsesAtomized Class](UsesAtomizedClass.md)
      * [ManagementAndConservation Class](ManagementAndConservationClass.md)
        * [ManagementAtomized Class](ManagementAtomizedClass.md)
    * [AncillaryData Class](AncillaryDataClass.md)