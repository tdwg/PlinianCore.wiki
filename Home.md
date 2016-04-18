<h1><b>Plinian Core 3</b></h1> Plinian Core is a standard oriented to share species level information. Its hierarchical schema allows to develop species data sheets that can be shown in websites.


> [About Plinian Core] (https://github.com/PlinianCore/Documentation/wiki/About)

 <b>Abstract Model [Abstract Model v3.2.1 ] to be kept stable until Oct. 2016 </b>

> (https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/abstract%20models/stable%20version/PlinianCore_AbstractModel_v3.2.1.xsd)<BR />
> In order to validate the Abstract Model schema, some additional schemas are needed. These are available at: [xsd abstract-model stable-version](https://github.com/PlinianCore/Sources/tree/master/xsd/abstract%20models/stable%20version)

<b>Application profiles already defined:</b>

> It's important to know how we can deploy an Application Profile. If we want to check an AP, we have to download, in the same folder where we have our AP, all the files that are located in this link: [xsd abstract-model stable-version](https://github.com/PlinianCore/Sources/tree/master/xsd/abstract%20models/stable%20version). Then, when we open the AP in the editor, e.g: Altova, this one will validate the AP correctly.

> <b>- <a href='http://www.sibcolombia.net/'>SIB_COLOMBIA</a>:</b>
[AP_SIB-COLOMBIA_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version//PliC3.2.1_AP_SIB-COLOMBIA.xsd) 

> <b>- <a href='http://www.conabio.gob.mx/'>CONABIO</a>:</b> [AP_CONABIO_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version/PliC3.2.1_AP_CONABIO.xsd)

> <b>- <a href='http://www.magrama.gob.es/es/'>MAGRAMA</a>:</b>  [AP_MAGRAMA_v3.2.1](https://raw.githubusercontent.com/PlinianCore/Sources/master/xsd/application%20profiles/stable%20version/PliC3.2.1_AP_MAGRAMA.xsd)

> <b>Documentation AM v3.2.1: </b>[Flat format] (http://htmlpreview.github.io/?https://raw.githubusercontent.com/PlinianCore/Sources/master/doc/index.html) 

> <b>Poster:</b> [posterTDWG2013] (http://purl.org/pliniancore/posterTDWG2013)

Below, you can see a structure that can be used to look at the elements that make up Plinian Core 3.
Plinian core is made up for a group of elements that you can see below:

<h2><b>- List of terms:</b></h2>

> This quick guide provides a list of all current elements of the Plinian core. The elements are organized by categories (in bold) in the index. The categories correspond to Plinian Core classes (elements that have other elements to describe them). Elements describing any given class (the class properties) appear in the list immediately below the name of the category in the index. The index provides links to the element descriptions in the table below the index. This list is divided in two List:

  * The first list contains the next temrs: 
     - [List 1](https://github.com/PlinianCore/Documentation/wiki/PlinianCore_Terms_1)
  * The second list contais the next terms: [Invasiveness](https://github.com/PlinianCore/Documentation/wiki/PlinianCore_Terms_2#Invasiveness), Habitat and Distribution, Habitat and Distribution, Uses, Management and Conservation, associatedParty, MeasurementOrFact, References and AncillaryData 
     - [List 2](https://github.com/PlinianCore/Documentation/wiki/PlinianCore_Terms_2)



<BR />

Each term is of a kind of data or Class. 

<h2><b>- List of classes:</b></h2>

>  * [Plinian Core Classes](PlinianCore_Classes)
    * [Metadata Class](MetadataClass)
       * [eml-dataset](https://github.com/PlinianCore/Documentation/wiki/MetadataClass#eml-dataset)
    * [TaxonRecordClass](TaxonRecordClass)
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
          * [MiscDetail Class](MiscDetailClass)
            * [Detail Class](DetailClass)
       * [TaxonomicDescription Class](TaxonomicDescriptionClass)
          * [FullDescription Class](FullDescriptionClass)
          * [IdentificationKeys Class](IdentificationKeysClass)
       * [NaturalHistory Class](NaturalHistoryClass)
          * [LifeForm Class](LifeFormClass)
            * [Detail Class](DetailClass)
          * [LifeCycle Class](LifeCycleClass)
            * [Detail Class](DetailClass)
          * [Reproduction Class](ReproductionClass)
            * [Detail Class](DetailClass)
          * [AnnualCycles Class](AnnualCyclesClass)
            * [AnnualCyclesAtomized Class](AnnualCyclesAtomizedClass)
          * [Feeding Class](FeedingClass)
            * [FeedingAtomized Class](FeedingAtomizedClass)
          * [Dispersal Class](DispersalClass)
            * [DispersalAtomized Class](DispersalAtomizedClass)
          * [Behavior Class](BehaviorClass)
            * [Detail Class](DetailClass)
          * [Interactions Class](InteractionsClass)
            * [InteractionAtomized Class](InteractionAtomizedClass)
          * [MolecularData Class](MolecularDataClass)
            * [MolecularDataAtomized Class](MolecularDataAtomizedClass)
          * [Migratory Class](MigratoryClass)
            * [MigratoryAtomized Class](MigratoryAtomizedClass)
          * [EcologicalSignificance Class](EcologicalSignificanceClass)
              * [Detail Class](DetailClass)
          * [MiscDetail Class](MiscDetailClass)
              * [Detail Class](DetailClass)
          * [EnvironmentalEnvelope Class](EnvironmentalEnvelopeClass)
              * [Detail Class](DetailClass)
       * [Invasiveness Class](InvasivenessClass)
          * [InvasivenessAtomized Class](InvasivenessAtomizedClass)
       * [HabitatAndDistribution Class](HabitatAndDistributionClass)
          * [Habitats Class](HabitatsClass)
              * [Detail Class](DetailClass)
          * [Distribution Class](DistributionClass)
              * [DistributionAtomized Class](DistributionAtomizedClass)
          * [Endemic Class](EndemicClass)
              * [EndemicAtomized Class](EndemicAtomizedClass)
       * [DemographyAndThreat Class](DemographyAndThreatClass)
          * [Territory Class](TerritoryClass)
              * [TerritoryAtomized Class](TerritoryAtomizedClass)
          * [PopulationBiology Class](PopulationBiologyClass)
              * [PopulationBiologyAtomized Class](PopulationBiologyAtomizedClass)
          * [ThreatStatus Class](ThreatStatusClass)
              * [ThreatStatusAtomized Class](ThreatStatusAtomizedClass)
          * [DirectThreats Class](DirectThreatsClass)
              * [Detail Class](DetailClass)
          * [Legislation Class](LegislationClass)
              * [LegislationAtomized Class](LegislationAtomizedClass)
       * [UsesManagementAndConservation Class](UsesManagementAndConservationClass)
          * [Uses Class](UsesClass)
              * [UsesAtomized Class](UsesAtomizedClass)
          * [ManagementAndConservation Class](ManagementAndConservationClass)
              * [ManagementAndConservationAtomized Class](ManagementAndConservationAtomizedClass)
       * [associatedParty Class](associatedPartyClass)
       * [References Class](https://github.com/PlinianCore/Documentation/wiki/ReferencesClass)
       * [AncillaryData Class](AncillaryDataClass)

<BR />