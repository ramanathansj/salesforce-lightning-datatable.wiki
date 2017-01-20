**Lightning Datatable**

Lightning datatable is simple table UI component available for Salesforce developers/admins to quickly build a read/write dynamic tables based on SOQL query in . Though there are several Javascript frameworks available to solve UX part of the problem, my motivation is to build a controller backed component native to Salesforce Lightning framework which anyone use to quickly solve moderately complex problem which power of simple SOQL Query.

Lets consider a simple scenario where developers can solve a problem of showing Opportunities with Accounts of direct, channel customers data in Salesforce, since this problem can be expressed using SOQL query by configuring components field like below

`<c:DataTableV2 columnfields="Id, Name, LeadSource, Amount, CloseDate, Description, Account.Owner.Name" 
                       object="Opportunity"  
                       whereclause="accountId IN (Select Id From Account where Type IN ('Customer - Direct', 'Customer - Channel'))" 
                       pagelimit="10" sortField="Name"/>`
        
             
which will result in a nice table below,

![datatable view](https://github.com/ramanathansj/salesforce-lightning-datatable/blob/master/images/datatableview.PNG)
        
**Mass editing** records supported by default

![datatable edit](https://github.com/ramanathansj/salesforce-lightning-datatable/blob/master/images/datatableedit.PNG)        

**App builder configuration**

It makes no sense if this components is simply meant for developers with out considering army of Salesforce administrators.
Administrators can drag and drop datatable lightning component anywhere you want in your UI and configure components properties though app builder UI

![app builder config](https://github.com/ramanathansj/salesforce-lightning-datatable/blob/master/images/appbuilderconfig.PNG)

**Related List Mass Edit**

You can use the component as related list as well and be more creative with your SOQL query to support filtering which not possible with out of the box component when you provide your “where calause” query like below,
Example - Show related accounts in Contact page

Id IN (Select AccountId From Contact Where Id ={recordId})

Note - recordId will be dynamically populated by the datatable component based on the record page. Test your where clause SOQL before copy pasting in configuration.


**Visualforce**

Since its a lightning component, you can include it in Visualforce pages as well, refer github url for example

**Lighting Community**

You can use daatatble component in your lightning communities if you have uses cases to show/bulk edit CRM data with simple configuration similar to app builder

**Limitations**

* The initial release does not any transform/aggregate functions
* Sub-queries are supported in where clause only (predicate filtering).
* Edit functionality support only base object fields not any relationship field in current release.
* Multi-pick list edit not supported

To get started in your org, install the unmanaged package below or get the code from github
https://login.salesforce.com/packaging/installPackage.apexp?p0=04t0B000000kfOu
