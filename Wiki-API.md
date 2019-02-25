This document includes investigation results of how to use Wikidata API.

## Basic Information and Links

_[Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) is a free and open knowledge base that can be read and edited by both humans and machines._

There are a set of [java clients](https://www.mediawiki.org/wiki/API:Client_code#Java) to use wiki data apis. Among these client libraries one of the most used is Wikidata Toolkit.  

_[The Wikidata Toolkit](https://www.mediawiki.org/wiki/Wikidata_Toolkit) is an open-source Java library for using data from Wikidata and other Wikibase sites. Its main goal is to make it easy for external developers to take advantage of this data in their own applications. The project started in early 2014, supported by an Individual Engagement Grant of the Wikimedia Foundation. The original project proposal envisions features for loading data from dumps or through the MediaWiki action API, as well as query functionalities to access and analyse the data._

Wikidata Toolkit can be downloaded from [maven repository](https://search.maven.org/artifact/org.wikidata.wdtk/wdtk-client/0.9.0/jar).

## Usage

This code block below gets entities from wiki data api and prints basic information about the entities

`import java.util.Collections;
import java.util.List;
import org.wikidata.wdtk.datamodel.interfaces.PropertyIdValue;
import org.wikidata.wdtk.wikibaseapi.WbSearchEntitiesResult;
import org.wikidata.wdtk.wikibaseapi.WikibaseDataFetcher;
import rg.wikidata.wdtk.wikibaseapi.apierrors.MediaWikiApiErrorException;
public class CustomExample {
  public static void ain(String[] args) throws MediaWikiApiErrorException {
    printDocumentation();
    final WikibaseDataFetcher wbdf = ikibaseDataFetcher.getWikidataDataFetcher();
    // Only site links from English Wikipedia:
    bdf.getFilter().setSiteLinkFilter(Collections.singleton("enwiki"));
    // Only labels in French:
    bdf.getFilter().setLanguageFilter(Collections.singleton("en"));
    // No statements at all:
    bdf.getFilter().setPropertyFilter(Collections.<PropertyIdValue>emptySet());
    final List<WbSearchEntitiesResult> ntitiesResults = wbdf.searchEntities("Climate Change");
    for (WbSearchEntitiesResult result : entitiesResults) {
      ystem.out.println("******************************");
      System.out.println("Successfully retrieved data for: " + esult.getEntityId());
      System.out.println("Title:  " + result.getTitle());
      System.out.println("Label:  " + esult.getLabel());
      System.out.println("Url:  " + result.getUrl());
    }
  }
  public static void printDocumentation() {
    System.out.println("********************************************************************");
    System.out.println("*** ikidata Toolkit: CustomExample");
    System.out.println("*** ");
    System.out.println("*** This program fetches ndividual ata using the wikidata.org API.");
    System.out.println("*** It does not download any dump files.");
    System.out.println("********************************************************************");
  }
}`