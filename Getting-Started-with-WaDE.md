# Contents

1. [Background](#Background)
2. [Data Elements and XML Schema](#DB-Elements)

# Background<a name="Background"></a>
Within the WaDE framework, data are not transferred to a central repository, but instead remain within their state’s home IT environment or on a “cloud” application. 

<p align="center">
</img>
[[https://github.com/wadewswc/wade-mssql/blob/master/wiki/System%20Architecture.PNG]]
</p>
<p align="center"><b>
Figure 1. Generalized System Architecture Diagram for States' In-House WaDE Applications
</b></p>
<p align="center">
</img>
[[https://github.com/wadewswc/wade-mssql/blob/master/wiki/System%20Architecture%20Cloud.PNG]]
</p>
<p align="center"><b>
Figure 2. Generalized System Architecture Diagram for States' Cloud-based WaDE Applications
</b></p>

A listing of the data housed by each state is provided via a “Central Catalog.” Once the desired dataset is identified, the data are retrieved using web services and returned to the user in tables and charts, or the underlying XML can be automatically downloaded or pulled into models and spreadsheets.

# Data Elements and XML Schema for WaDE<a name="DB-Elements"></a>

## Data Elements
For a full list of data elements and the definitions for the data elements that will be exchanged as part of WaDE v0.2, click [here](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_Data_Dictionary_Printable_2016_Update-1.pdf).

## Data Exchange Template for WaDE Data Schema
This [document](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_DET_v0.2_Oct2015.xlsx) provides detailed information for each data element, in the order in which the data element falls within the schema, expected formats, and the XML name for each element.

### Data Exchange Template for GetCatalog
This [document](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_GetCatalog_DET_v0.2_Oct2015.xlsx) provides detailed information for each data element in the GetCatalog web service, in the order in which the data element falls within the GetCatalog schema, and the XML name for each element.

### Data Exchange Template for GetMethod
This [document](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_GetMethods_DET_v0.2.xlsx) provides detailed information for each data element in the GetMethod web service, in the order in which the data element falls within the GetCatalog schema, and the XML name for each element.

### Current Water Data Exchange XML Schema Definition
This is an [.xsd (schema) file](http://www.westernstateswater.org/wp-content/uploads/2012/10/CreatedSchema_Oct2015.zip) that defines the expected format of this XML data exchange. The schema is the XML representation of the WaDE DET template. This file requires an XML viewer, such as XMLpad which is available for free download [here](http://download.cnet.com/XmlPad/3000-7241_4-10252051.html).

