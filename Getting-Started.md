# Contents

1. [Background](#Background)
2. [Database Elements](#DB-Elements)
3. [Setting up the Database](#Setting-up)

# Background<a name="Background"></a>
Within the WaDE framework, data are not transferred to a central repository, but instead remain within their state’s home IT environment or on a “cloud” application. 

[[https://github.com/wadewswc/wade-mssql/blob/master/wiki/System%20Architecture.PNG]]

**Figure 1. Generalized System Architecture Diagram for States' In-House WaDE Applications**

[[https://github.com/wadewswc/wade-mssql/blob/master/wiki/System%20Architecture%20Cloud.PNG]]

**Figure 2. Generalized System Architecture Diagram for States' Cloud-based WaDE Applications**


A listing of the data housed by each state is provided via a “Central Catalog.” Once the desired dataset is identified, the data are retrieved using web services and returned to the user in tables and charts, or the underlying XML can be automatically downloaded or pulled into models and spreadsheets.

# Data Elements<a name="DB-Elements"></a>
For a full list of data elements and the definitions for the data elements that will be exchanged as part of WaDE v0.2, click [here](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_Data_Dictionary_Printable_2016_Update-1.pdf).

# Data Exchange Template for WaDE Data Schema<a name="WaDE_Data_Schema_Template"></a>
This descriptive [document](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_DET_v0.2_Oct2015.xlsx) provides detailed information for each data element, the order in which the data element falls within the schema, expected formats, and the XML name for each element.

***
# Setting up the Database<a name="Setting-up"></a>
To deploy the WaDE infrastructure, you may find the documentation and guide at the [WaDE Deployment Documentation](http://www.westernstateswater.org/wade-deployment-documentation/) page. This guide is password-protected. (A password may be obtained from Sara Larsen at WSWC at saralarsen{@}wswc.utah.gov).
***