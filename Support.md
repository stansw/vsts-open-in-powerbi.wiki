For support requests please create new [Issues](https://github.com/stansw/vsts-open-in-powerbi/issues).

### FAQ
* **How can I solve the problem of "There are pending changes..." warning?**

  This message is the side effect or Power BI file generation.
  It will disappear after you **save and reopen** the file.

  ![Walkthrough](https://raw.githubusercontent.com/stansw/vsts-open-in-powerbi/master/Doc/pending_changes.png)

* **How can I solve "The field 'picklistId' of the record wasn't found."**
  
  This bug impacts extensions prior to version 2.0.4. If you run into it you can either recreate the query or opening 
  queries in Power BI Desktop and manually replacing `Functions` query with the content of *Functions.VSTS* file. 

  **Important**. Before you make any changes please backup *.pbix file with your reports.

  [Functions.VSTS](https://github.com/stansw/vsts-open-in-powerbi/blob/master/vNext/pq/Functions.VSTS..txt)

  ![picklistId](https://raw.githubusercontent.com/stansw/vsts-open-in-powerbi/master/Doc/picklistId_error.png)
