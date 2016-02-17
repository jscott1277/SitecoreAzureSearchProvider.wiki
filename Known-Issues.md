There are known issues that are listed on the Issues tab, however, following is a current list of known issues:

* The Azure Search API requires Newtonsoft.Json v7, whereas Sitecore 8.1 relies on v6.  This module requires you to replace the current version with v7, which could cause issues.
* The FacetOn() and GetFacets() methods are not yet supported
* Range queries are not yet supported in Azure Search via the Lucene query sytanx, so the current logic that creates these queries needs to be updated to use the Azure Search filter parameter.  A current workaround, is to use .Filter instead of .Where, which currently handles Between.  Other range queries still need to be created.
* Only the first OrderBy clause is being honored.
* Potentially an issue with Sitecore item update/deletes and updating the index.