# Tables #

Here are the main groups of table that your data and metadata reside. This is useful to know when you are trying to set up your own queries, or modify the data.

## Metadata tables ##

  * `FishInfo` - table with information about individual tagged fish, such as species, body length
  * `TagInfo` - table with Tag Summary Information, including the unique `TagCode` for each tag, deploy and popoff information
  * `TagInfo_Extra` - table with other metadata for a tag
  * `SpeciesInfo` - table with species standardized name and [TSN identifier listings](http://www.itis.gov/)
  * `WC_BinInfo` - table with Wildlife Computers Tag Bin classification scheme data
  * `WC_BinUnits` - table with Wildlife Computers Tag Bin classification scheme data, in a friendly, informative format i.e. with units, notes
  * `AnalysisInfo` - table with metadata that describe an analysis you carry out


## Archival tag data tables ##

  * `Proc_Archival_TempLight` - table with fully processed depth, temperature and light time series data
  * `Proc_Archival_Location` - table with fully processed WC light-based geolocation data (older tag models)
  * `Proc_WC_Locations` - table with fully processed WC light-based geolocation data (newer tag models)
  * `Proc_LTD_DayLog` - table with Lotek `DayLog` data (daily summary of positions, sst and others)
  * `Proc_LTD_MissionDate` - table with Lotek data that matches up mission day (day at liberty) with a Date (mission date)


## Microwave Telemetry PAT ##

  * `MT_ObservationTypes` - contains description of ID fields used in Microwave Telemetry Processed Depth Temperature table, `Proc_MT_DepthTemp`
  * `Proc_MT_DepthTemp` - table with fully processed Microwave Telemetry Pressure & Depth Data
  * `Proc_MT_GPSdata` - table with fully processed Microwave Telemetry Argos Data
  * `Proc_MT_Location` - table with fully processed Microwave Telemetry manufacturer light-based geolocation data


## Wildlife Computers ##

  * `Proc_WC_FrequencyData` - table with fully processed Wildlife Computers Time-at-Depth, Time-at-Temperature, Dive Duration, Max. Dive Depth binned data. Used in combination with `WC_BinInfo` and `WC_BinUnits`
  * `Proc_WC_Locations` - table with fully processed Wildlife Computers light-based geolocation data
  * `Proc_WC_LocationsLight` - table with fully processed Wildlife Computers manufacturer light data in the `<Locations>` worksheet or processed WC-GPE2 exported results into `LightLoc.csv`
  * `Proc_WC_PDT` - table with fully processed Wildlife Computers PDT Data
  * `Proc_WC_Status` - table with fully processed Wildlife Computers Argos data from the Status worksheet
  * `Proc_WC_GPS` - table with fully processed Wildlife Computers DAP Fastloc data
  * `Proc_WC_Argos` - table with fully processed Wildlife Computers DAP Argos (shared by PAT and SPOT) data
  * `Proc_WC_SeriesRange` - table with precision/accuracy information for Wildlife Computers transmitted archival time series. The time series itself resides in `Proc_Archival_TempLight`. Usually available from MiniPAT models
  * `Proc_WC_Observations` - a normalized table to hold various pieces of Wildlife Computers DAP information. Used in conjunction with `WC_ObservationTypes`
  * `WC_ObservationTypes` - contains description of ID fields used in Wildlife Computers DAP output csv e.g `MinMaxTemp`; `LightLocs`. Extra fields that are not in WC-AMP
  * `InterpolatedTimes` - contains interpolated Wildlife Computers location solar event times
 
```
Tips -
WC DAP software output many pieces of information that may not be routinely
used by most users. They are stored by Tagbase in the table, Proc_WC_Observations. 
Refer to the table, WC_ObservationTypes to see what
are being stored.
```

## Desert Star ##

  * `Proc_DS_Daily` - contains daily summary of tag measurements and status
  * `Proc_DS_FrequencyData` - table with depth histogram data. DS does not collect temperature histograms
  * `Proc_DS_Location` - table with geolocation data used in SeaTrack 
  * `Proc_DS_TimeSeriesHRA` - table with time series data for acceleration 
  * `Proc_DS_Observations` - table with normalized table to hold various pieces of Desert Star SeaTag observations
  * `DS_ObservationTypes` - table with description of ID fields used in Desert Star SeaTag. Mainly HRA data    
  * `DS_MeasurementRates` - table with measurement rates of different SeaTag packets, depending on sampling rate of data acquistion 
 

## Support tables ##
  * `SpotArgosAccuracyDefinition` - contains location class information
  * `Analysis_ParameterTypes` - contain listings of parameter types for analyses
  * `Moon` - contains fraction of the Moon Illuminated at UTC Midnight (from [US Navy](http://www.usno.navy.mil/USNO/astronomical-applications/data-services/frac-moon-ill))
  * `OdvHeader` - contains header information for export to Ocean Data View, see [Web Resources](WebResources.md) for more info.
  * `ErddapImage` - for mapping, contains metadata for images downloaded from ERDDAP
  * `ErddapInfo` - for mapping, contains metadata for ERDDAP griddap products
  * `MapInfo` - for mapping, holds data from mouse selection from the map window
  * `DbConnection` - table with ODBC connection strings for MS SQL Server, see [Setting up SQL Server](ArticleSqlServer.md) for details
  * `Web` - table with useful URLs that **Tagbase** uses


### If you want to know the details about any of the above tables, you can select that table and click **Design** ###

![](https://github.com/tagbase/tagbase/wiki/images/TablesDesign.jpg)

And a detailed list of fields with their descriptions will be shown


# Relationships #

Relationships are a key feature of database systems and allow us to specify how data fields are related to each other among various tables. In Tagbase, there are two key relationships that link up all data:

  1. **`FishInfo`** table <- -> **`TagInfo`** table
  1. **`TagInfo`** table <- -> All downstream data tables

## 1. **`FishInfo`** table <- -> **`TagInfo`** table ##

These two tables are linked by the `FishID` field, which any individual fish you have imported data for should have a unique `FishID` (a long integer). For each `FishID`, i.e. a distinctive individual, you can one or multiple tags, as represented by a unique `TagID`. For example, you can have a fish, `FishID` = 5, carrying two tags, `TagID` = 10 and 11.

This way, metadata can be added to the **`FishInfo`** table or new tables that are linked to the **`FishInfo`** table; while, tag data are related back to an individual fish through **`TagInfo`**.

![](https://github.com/tagbase/tagbase/wiki/images/TablesRelate1.jpg)

### Example Case: Modify the species information of a newly imported fish ###

_Scenario_
When you have imported a new tag from a new fish using the _Batch\_Import\_TagData_ form (see [Importing data](ArticleImport.md)), this new fish will be assigned a new `FishID` (= 8, in this example) in the **`FishInfo`** table. If you did not provide a `FAOspeciesCode` (see [Preparing for import](ArticlePrepareImport.md)), Tagbase has no idea which species this new fish is, this fish will be associated with a `SpeciesTSN` = -999 (null value) in the same **`FishInfo`** table.

This `SpeciesTSN` corresponds to a record in the **`SpeciesInfo`** table. Open the table and you can find a record for `SpeciesTSN` = -999. Obviously, you may want to describe your species better than "Generic fish". So you can add a new record in this table, such as the below example.

![](https://github.com/tagbase/tagbase/wiki/images/TablesRelate2.jpg)

Now, go back to the **`FishInfo`** table, and enter the new `SpeciesTSN` with a value, 159903 for `FishID` = 8, and your fish will be associated with "White Shark" instead. That's it!

![](https://github.com/tagbase/tagbase/wiki/images/TablesRelate3.jpg)


## 2. **`TagInfo`** table <- -> All downstream data tables ##

Data from a tag file are stored in multiple tables, for example, for an archival tag, the depth-temperature-light time series data are stored in one table, while the location estimates are stored in another. **`TagInfo`** table connects all these data tables together through the `TagID` field. Every individual tag you import will have a unique `TagID` (a number), and all the data for that particular tag will be associated with the unique `TagID`. In this way, data that belong to one tag can be obtained from different data tables using its `TagID`.

![](https://github.com/tagbase/tagbase/wiki/images/TablesRelate4.jpg)

### If you want to know all the relationships in Tagbase, you can bring up the Relationships diagram by using the toolbar button, as shown below: ###

![](https://github.com/tagbase/tagbase/wiki/images/TablesRelate5.jpg)

For more recent versions of Access, you can get that from:

  * the **Database Tools** tab, in the **Show/Hide** group, click **Relationships**