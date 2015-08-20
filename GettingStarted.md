

# Introduction #
<a href='Hidden comment: 
Tagbase is ideal for
* Centralizing tag data within a unified relational model
* Integrating with metadata and auxiliary data
* Querying data efficiently (subset, regroup, summarize)
* Visualizing data rapidly (e.g. forms with MS-Graph)
* Integrating with other tools as a backend database and manage result outputs
'></a>

&lt;wiki:gadget url="http://tagbase.googlecode.com/svn/trunk/docs/presentation.xml" width="410" height="342" /&gt;

# Starting Tagbase #

  * Unzip the latest release compressed archieve (.zip) into a convenient location
> > `C:\Tagbase`
  * You should be able to open the Tagbase MS Access (.mdb) file
  * The following welcome screen should appear. Click on it to close.

![http://tagbase.googlecode.com/svn/trunk/images/screenprint.png](http://tagbase.googlecode.com/svn/trunk/images/screenprint.png)


> ### If you come across any error messages of problems, refer to ###
    1. [How to install plugins](HowToInstallPlugins.md) to set up the additional plugins correctly
    1. [Handling "Missing References" error](ArticleMissingRefs.md) to ensure the correct libraries are referenced

> ### Start using Tagbase right away with our StarterKit ###

> We have created a set of simulated data to illustrate how you can utilize Tagbase for your research.

# Understanding the workflow #

Tagbase is geared towards maintaining post-manufacturer processed data files for display and analysis. By default, most of the hardware status messages will not be assimilated. Examples of hardware messages include the `RawData` worksheet from Wildlife Computer PAT tag files (.xls), `Light too dim` data column for Lotek Wireless Archival tag files (.csv), or, `Wet/Dry State` for Wildlife Computers Archival tag files (.csv).

It is highly recommended that you always adopt the practice of archiving raw files, including files that are downloaded from the tag directly and output files after processing with manufacturer's software suite. Then use Tagbase to maintain data that are quality control and carefully maintained for data visualization and analysis purposes.

# Present limitations #

When you need to deal a large number of archival tags, it will be more efficient to implement Tagbase in a high-end database management system, see ArticleSqlServer for instructions, rather than using the standard Microsoft Access release of Tagbase. Nonetheless, it is a good exercise to familiarize yourself with Tagbase in MS Access first, before setting it up in other systems.

Also check **[here](ArticlePrepareImport#Supported_formats.md)** to see if your data file/ type is supported.