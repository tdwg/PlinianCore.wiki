###  Term index:

>This quick guide provides a list of all current terms of the Plinian core. The terms are organized by categories (in bold) in the index. The categories correspond to Plinian Core elements that are classes (elemetns that have other elements to describe them). The elements that describe a given class (the class properties) appear in the list immediately below the name of the category in the index. The index provides links to the term descriptions in the table below the index.


  <h3><a href="#BaseElements">Base Elements</a></h3>
  > <a href="#TaxonRecordID">TaxonRecordID</a> | <a href="#taxonConceptID">taxonConceptID</a> | <a href="#GlobalUniqueIdentifier">GlobalUniqueIdentifier</a> | <a href="#Abstract">Abstract</a><br>

  <h3><a href="#RecordMetadata">Record Metadata</a></h3>
  > <a href="#Language">Language</a><br>
  > (<a href="#TargetAudiences">TargetAudiences</a>) > <a href="#Audience">Audience</a> | <a href="#AudiencesUnstructured">AudiencesUnstructured</a> <br>
  > (<a href="#Version">Version</a>) > <a href="#Major">Major</a> | <a href="#Minor">Minor</a> | <a href="#Modifier">Modifier</a> | <a href="#DateIssued">Dateissued</a> | <a href="#PreferredFlag">PreferredFlag</a> <br>
  > (<a href="#Revision">Revision</a>) > <a href="#associatedParty">associatedParty</a> | <a href="#pubDate">pubDate</a> | <a href="#created">created</a> <br>


  <h3><a href="#NomenclarureAndClassification">Nomenclature and Classification</a></h3>
  > (<a href="#TaxonRecordName">TaxonRecordName</a>) > <a href="#ScientificName">ScientificName</a><br>
  > (<a href="#Synonyms">Synonyms</a>) > <a href="#SynonymName">SynonymName</a> | <a href="#SynonymStatus">SynonymStatus</a> | <a href="#SynonymsUnstructured">SynonymUnstructured</a> <br>
  > (<a href="#CommonNames">CommonNames</a>) > <a href="#Name">Name</a> | <a href="#Language">Language</a> | <a href="#UsedIn">UsedIn</a> | <a href="#UsedBy">UsedBy</a> | <a href="#CommonNamesUnstructured">CommonNamesUnstructured</a><br>
  > (<a href="#Hiererchy">Hiererchy</a>) > <a href="#kingdom">kingdom</a> | <a href="#phylum">phylum</a> | <a href="#class">class</a> | <a href="#order">order</a> | <a href="#family">family</a> | <a href="#genus">genus</a> | <a href="#subgenus">subgenus</a> | <a href="#taxonRank">taxonRank</a> | <a href="#specificEpithet">specificEpithet</a> | <a href="#infraspecificEpithet">infraspecificEpithet</a> | <a href="#higherClassification">higherClassification</a> | <a href="#ParentTaxon">ParentTaxon</a><br>
  > (<a href="#MiscDetails">MiscDetails</a>) > <a href="#MeassurementOrFact">MeassurementOrFact</a> | <a href="#DetailUnstructured">DetailUnstructured</a><br>
  > <a href="#NomenclatureAndClassification">NomenclatureAndClassificationUnstructured</a>

  <h3><a href="#TaxonomicalDescription">Taxonomical Description</a></h3>
  > <a href="#BriefDescription">BriefDescription</a><br>
  > (<a href="#FullDescription">FullDescription</a>) > <a href="#MeassurementOrFact">MeassurementOrFact</a> | <a href="#FullDescriptionUnstructured">FullDescriptionUnstructured</a><br>
  > (<a href="#IdentificationKeys">IdentificationKeys</a>) > <a href="#Keys">Keys</a><br>  
  > <a href="#TaxonomicalDescriptionUnstructured">TaxonomicalDescriptionUnstructured</a><br>

<table cellspacing="0" class="border">
    <tbody>
<!-- Begin Terms Table -->

<TR><TH colspan="2"><A name="Occurrence">Term Name: Occurrence</A></TH></TR>	<TR><TD>Identifier:</TD><TD>http://rs.tdwg.org/dwc/terms/Occurrence</TD></TR>	<TR><TD>Class:</TD><TD></TD></TR>	<TR><TD>Definition:</TD><TD>An existence of an Organism (sensu http://rs.tdwg.org/dwc/terms/Organism) at a particular place at a particular time.</TD></TR>	<TR><TD>Comment:</TD><TD>Examples: A wolf pack on the shore of Kluane Lake in 1988. A virus in a plant leaf in a the New York Botanical Garden at 15:29 on 2014-10-23. A fungus in Central Park in the summer of 1929. For discussion see <a href="http://terms.tdwg.org/wiki/dwc:Occurrence">http://terms.tdwg.org/wiki/dwc:Occurrence</a></TD></TR>	<TR><TD>Details:</TD><TD><a href="./history/index.htm#Occurrence-2014-10-23">Occurrence</a></TD>
<TR><TH colspan="2"><A name="Organism">Term Name: Organism</A></TH></TR>	<TR><TD>Identifier:</TD><TD>http://rs.tdwg.org/dwc/terms/Organism</TD></TR>	<TR><TD>Class:</TD><TD></TD></TR>	<TR><TD>Definition:</TD><TD>A particular organism or defined group of organisms considered to be taxonomically homogeneous.</TD></TR>	<TR><TD>Comment:</TD><TD>Instances of the Organism class are intended to facilitate linking of one or more Identification instances to one or more Occurrence instances. Therefore, things that are typically assigned scientific names (such as viruses, hybrids, and lichens) and aggregates whose occurrences are typically recorded (such as packs, clones, and colonies) are included in the scope of this class. For discussion see <a href="http://terms.tdwg.org/wiki/dwc:Organism">http://terms.tdwg.org/wiki/dwc:Organism</a></TD></TR>	<TR><TD>Details:</TD><TD><a href="./history/index.htm#Organism-2014-10-23">Organism</a></TD>
<TR><TH colspan="2"><A name="MaterialSample">Term Name: MaterialSample</A></TH></TR>	<TR><TD>Identifier:</TD><TD>http://rs.tdwg.org/dwc/terms/MaterialSample</TD></TR>	<TR><TD>Class:</TD><TD></TD></TR>	<TR><TD>Definition:</TD><TD>A physical results of a sampling (or subsampling) event. In biological collections, the material sample is typically collected, and either preserved or destructively processed.</TD></TR>	<TR><TD>Comment:</TD><TD>Examples: A whole organism preserved in a collection. A part of an organism isolated for some purpose. A soil sample. A marine microbial sample. For discussion see <a href="http://terms.tdwg.org/wiki/dwc:MaterialSample">http://terms.tdwg.org/wiki/dwc:MaterialSample</a></TD></TR>	<TR><TD>Details:</TD><TD><a href="./history/index.htm#MaterialSample-2014-10-23">MaterialSample</a></TD>
<TR><TH colspan="2"><A name="LivingSpecimen">Term Name: LivingSpecimen</A></TH></TR>	<TR><TD>Identifier:</TD><TD>http://rs.tdwg.org/dwc/terms/LivingSpecimen</TD></TR>	<TR><TD>Class:</TD><TD></TD></TR>	<TR><TD>Definition:</TD><TD>A specimen that is alive.</TD></TR>	<TR><TD>Comment:</TD><TD>For discussion see <a href="http://terms.tdwg.org/wiki/dwc:LivingSpecimen">http://terms.tdwg.org/wiki/dwc:LivingSpecimen</a></TD></TR>	<TR><TD>Details:</TD><TD><a href="./history/index.htm#LivingSpecimen-2014-10-23">LivingSpecimen</a></TD>
<TR><TH colspan="2"><A name="PreservedSpecimen">Term Name: PreservedSpecimen</A></TH></TR>	<TR><TD>Identifier:</TD><TD>http://rs.tdwg.org/dwc/terms/PreservedSpecimen</TD></TR>	<TR><TD>Class:</TD><TD></TD></TR>	<TR><TD>Definition:</TD><TD>A specimen that has been preserved.</TD></TR>	<TR><TD>Comment:</TD><TD>For discussion see <a href="http://terms.tdwg.org/wiki/dwc:PreservedSpecimen">http://terms.tdwg.org/wiki/dwc:PreservedSpecimen</a></TD></TR>	<TR><TD>Details:</TD><TD><a href="./history/index.htm#PreservedSpecimen-2014-10-23">PreservedSpecimen</a></TD>
</tbody>
</table>