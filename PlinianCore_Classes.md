To understand how it's the Plinian Core standard built, we must to know how the elements are structured that make up the standard.

In most cases, each element is defined as a complex type, in this context we are talking about classes. Those classes have two branch. The first branch is used to represent the information in the Atomized or Structured way and the second branch is used to represent the information in the Unstructured way. To see this easier way, we are going to see that with one example. For example, in the [Distribution element] (DistributionClass) of Plinian Core we have these two branches:

For both branches, we can fill the Ancillary information, that is related per each branch: images, references, rights, ... Now we have to select what branch is the most appropriate to use for our case, and obviously taking into account the information that we have about the distribution of our species. Then If we have a block of text that explains what is the distribution of my species I have to use the unstructured branch, but if we have the information of distribution in structured way or we can build this information in this way, i mean, we can recognize the catalogue of geographicEntity element, and the country or the stateProvince or county or municipality or the locality then we can use this branch.

The schema of Plinian Core allows us use both branches and this characteristic is very important to can support the interoperability between the different applications profiles.

List of the classes that makes up the standard of Plinian Core:

##Generic classes:##
   - [Metadata] (MetadataClass)
   - [BaseElements] (BaseElementsClass)
   - [RecordMetadata] (RecordMetadataClass)
   - [NomenclatureAndClassification] (NomenclatureAndClassificationClass)
   - [TaxonomicalDescription] (TaxonomicalDescriptionClass)
   - [NaturalHistory] (NaturalHistoryClass)
   - [Invasiveness] (InvasivenessClass)
   - [HabitatAndDistribution] (HabitatAndDistributionClass)
   - [DemographyAndThreat] (DemographyAndThreatClass)
   - [UsesManagementAndConservation] (UsesManagementAndConservationClass)
   - [associatedParty] (associatedPartyClass)
   - [References] (ReferencesClass)
   - [AncillaryData] (AncillaryDataClass)


##Specific classes:##
   - [AnnualCycles Class] (AnnualCyclesClass)
   - [Behavior Class] (BehaviorClass)
   - [CommonNames Class] (CommonNamesClass)
   - [DemographyAndThreat Class] (DemographyAndThreatClass)
   - [Dispersal Class] (DispersalClass)
   - [Distribution Class] (DistributionClass)
   - [DirectThreats Class] (DirectThreatsClass)
   - [Endemic Class] (EndemicClass)
   - [EcologicalSignificance Class] (EcologicalSignificanceClass)
   - [EnvironmentalEnvelope Class] (EnviromentalEnvelopeClass)
   - [Feeding Class] (FeedingClass)
   - [FullDescription Class] (FullDescriptionClass)
   - [HabitatsAndDistribution Class] (HabitatsAndDistributionClass)
   - [Habitats Class] (HabitatsClass)
   - [Hierarchy Class] (HierarchyClass)
   - [Interactions Class] (InteractionsClass)
   - [Invasiveness Class] (InvasivenessClass)
   - [Legislations Class] (LegislationsClass)
   - [LyfeCycle Class] (LyfeCycleClass)
   - [LifeForm Class] (LifeFormClass)
   - [ManagementAndConservation Class] (ManagementAndConservationClass)     
   - [MeasurementOrFact Class] (MeasurementOrFactClass)
   - [Metadata Class] (MetadataClass)
   - [Migratory Class] (MigratoryClass)
   - [MiscDetail Class] (MiscDetailClass)
   - [MolecularDataClass] (MolecularData Class)
   - [NaturalHistory Class] (NaturalHistoryClass)
   - [NomenclatureAndClassification Class] (NomenclatureAndClassificationClass)
   - [PopulationBiology Class] (PopulationBiologyClass)
   - [ResourceRelationship Class] (ResourceRelationshipClass)
   - [Revision Class] (RevisionClass)
   - [Synonyms Class] (SynonymsClass)
   - [TaxonomicalDescription Class] (TaxonomicalDescriptionClass)
   - [Territory Class] (TerritoryClass)
   - [UsesManagementAndConservation Class] (UsesManagementAndConservationClass)
   - [Uses Class] (UsesClass)
   - [Version Class] (VersionClass)

##Atomized classes:##
   - [AnnualCyclesAtomized Class] (AnnualCyclesAtomizedClass)
   - [BehaviorAtomized Class] (BehaviorAtomizedClass)
   - [CommonNamesAtomized Class] (CommonNamesAtomizedClass)
   - [DetailAtomized Class] (DetailAtomizedClass)
   - [DispersalAtomized Class] (DispersalAtomizedClass)
   - [DistributionAtomized Class] (DistributionAtomizedClass)
   - [DirectThreats AtomizedClass] (DirectThreatsAtomizedClass)
   - [EndemicAtomized Class] (EndemicAtomizedClass)
   - [EcologicalSignificanceAtomized Class] (EcologicalSignificanceAtomizedClass)
   - [EnvironmentalEnvelopeAtomized Class] (EnviromentalEnvelopeAtomizedClass)
   - [FeedingAtomized Class] (FeedingAtomizedClass)
   - [FullDescriptionAtomized Class] (FullDescriptionAtomizedClass)
   - [Habitats Class] (HabitatsClass)
   - [Interactions Class] (InteractionsClass)
   - [InvasivenessAtomized Class] (InvasivenessAtomizedClass)
   - [LegislationsAtomized Class] (LegislationsAtomizedClass)
   - [LyfeCycleAtomized Class] (LyfeCycleAtomizedClass)
   - [LifeFormAtomized Class] (LifeFormAtomizedClass)
   - [ManagementAndConservationAtomized Class] (ManagementAndConservationAtomizedClass)     
   - [MigratoryAtomized Class] (MigratoryAtomizedClass)
   - [MolecularDataAtomized Class] (MolecularDataAtomizedClass)
   - [PopulationBiologyAtomized Class] (PopulationBiologyAtomizedClass)
   - [SynonymsAtomized Class] (SynonymsAtomizedClass)
   - [TerritoryAtomized Class] (TerritoryAtomizedClass)
   - [UsesAtomized Class] (UsesAtomizedClass)


##Simplex classes:##
   - [NormalString] (NormalString)
   - [NormalDate] (NormalDate)