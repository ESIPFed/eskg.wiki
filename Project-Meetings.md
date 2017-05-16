# May 16th, 2017

## Attendees
Justin, Lewis

## Apologies
Yongyao, Kejin

## Review of Previous TODO's
  - Lewis to update team on progress of ANY23-304 (complete)
  - Yongyao to update team on progress of xsd2owl bug(s) (TODO)
  - Lewis to pull together a roadmap for the ESKG project completion which will also be used for the Mudrod project. (complete)

## Agenda
1. basic progress update
1. planning for improvements to the codebase
1. previous report out to ESIP
1. future development ideas.

## Minutes
1. Lewis detailed progress of [ISSUE-14 Implement PODAACOntologyMapper.java](https://github.com/ESIPFed/eskg/issues/14) and showed output of PO.DAAC Webservices as present within the [ESIP COR](http://cor.esipfed.org/ont/?uri=http://sweet.jpl.nasa.gov/2.3/reprDataProduct.owl). This accounts for most of the progress to date.
1. Lewis is working on addressing [ISSUE-9 mvn install issue](https://github.com/ESIPFed/eskg/issues/9) and will post a pull request in due course.
1. Lewis suggested that the [OntoUploader](https://github.com/ESIPFed/eskg/blob/master/src/main/java/org/esipfed/eskg/portalservice/OntoUploader.java) should be abstracted into an Interface and individual implementations should be available for both the [ESIP COR](http://cor.esipfed.org/) **AND** [ESIP Semantic Portal](http://semanticportal.esipfed.org/), this ticket is being logged at [ISSUE-15 Refactor OntoUploader into an Interface](https://github.com/ESIPFed/eskg/issues/15)
1. Lewis indicate that once the [NOAA Services](https://github.com/ESIPFed/eskg/issues/13) have been implemented, we should move on to a USGS resource.
1. a LONG TERM goal for ESKG should be to make it in to the [LOD Cloud](http://lod-cloud.net/).

## TODO's
  - N/A

# February 22nd, 2017

## Attendees
Yongyao, Lewis

## Apologies
Justin, Kejin

## Review of Previous TODO's
  - everyone to have a look at phase 1, especially Any23
  - everyone to subscribe to the Apache Any23 mailing lists
  - folks to apply to Apache travel assistance via http://apache.org/travel

## Agenda
1. Update on Source Code
1. Conference platforms for dissemination of the ESKG work

## Minutes
1. Lewis is working on [ANY23-304 Add extractor for OpenIE 1st pass](https://github.com/apache/any23/pull/33) and will notify the team when the pull request is merged into Any23 master.
1. Yongyao is working on the new subproject [xsd2owl](https://github.com/mudrod/xsd2owl) which will enable generated of OWL from the [Directory Interchange Format (DIF) Standard XSD](https://earthdata.nasa.gov/standards/directory-interchange-format-dif-standard). It looks like there is a bug somewhere which is described [here](https://github.com/srdc/ontmalizer/issues/14).

## TODO's
  - Lewis to update team on progress of ANY23-304
  - Yongyao to update team on progress of xsd2owl bug(s)
  - Lewis to pull together a roadmap for the ESKG project completion which will also be used for the Mudrod project. 

# January 24th, 2017

## Attendees
Yongyao, Lewis, Kejin, Justin

## Apologies
N/A

## Review of TODO's
N/A

## Agenda
1. Ice Breaker
1. Phase 1 and Phase 2 strategy including review of existing technologies
1. Conference platforms for dissemination of the ESKG work

## Minutes
1. Round the room took place, we were pleased to have both Justin and Kejin join us today
1. Existing technologies which were covered
  - [Apache Any23](http://any23.apache.org) - a library, a web service and a command line tool that extracts structured data in RDF format from a variety of Web documents.
  - [Apache CommonsRDF](https://commons.apache.org/proper/commons-rdf/) - provides a common library for RDF 1.1 that could be implemented by systems on the Java Virtual Machine.
  - [OpenIE](https://github.com/allenai/openie-standalone) - Open IE runs over sentences and creates extractions that represent relations in text.
  - [ESIP Community Ontology Repository](http://cor.esipfed.org/ont/#/) - one of the two ontology repositories available at ESIP.
  - [ESIP Semantic Portal](http://semanticportal.esipfed.org/ontologies) - one of the two ontology repositories available at ESIP.

1. **Phase 1 strategy**
  - everyone to checkout the [Any23 codebase](https://github.com/apache/any23), compile and install the codebase and attempt to use the [basic-crawler](http://any23.apache.org/getting-started.html#crawler-tool) to extract structured data from the [PO.DAAC dataset landing pages](http://podaac.jpl.nasa.gov/datasetlist)
  - create a Maven project within the [ESKG Github repos](https://github.com/ESIPFed/eskg)
  - document phase 1 strategy at the [ESKG wiki](https://github.com/ESIPFed/eskg/wiki/ESKG-Project-Phase-1)
  - document phase 2 strategy at the [ESKG wiki](https://github.com/ESIPFed/eskg/wiki/ESKG-Project-Phase-2)
  - build storage and persistence code in ESKG project to send extracted data from Any23 to one or more of the ESIP  ontology repositories.
1. **Phase 2 strategy**
  - further investigate use of OpenIE as a mechanism for achieving relationship extraction from the PO.DAAC dataset landing pages.

## TODO's
  - everyone to have a look at phase 1, especially Any23
  - everyone to subscribe to the Apache Any23 mailing lists
  - folks to apply to Apache travel assistance via http://apache.org/travel