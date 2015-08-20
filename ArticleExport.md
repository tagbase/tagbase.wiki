# Introduction #

Tagbase supports export to selected [geolocation methods](WebResources#State-space_models_for_geolocation_-_Kalman_filter_suite.md) and [Ocean Data View](WebResources#Ocean_Data_View.md).

# Details #

To export:

  1. From the [Form Navigation Tool](ArticleNavigation.md), select **Export** from Operations, and then **Export\_TagData**
  1. Follow the instructions to export data.
  1. The **required** fields are `TagID` and `Export Type`
  1. and the optional fields are `File Name`, `Folder Path` and `Depth Filter (WC PAT only)`
  1. `Depth Filter` is only used when SST data are coming from **`Proc_WC_PDT`**, instead of **`Proc_WC_Locations`**

![http://tagbase.googlecode.com/svn/trunk/images/PlotForms4.png](http://tagbase.googlecode.com/svn/trunk/images/PlotForms4.png)