Loop Multiple API Queries

For ``apiquery``, create a list as below.

    apiquery = ['AlertDetails','ArtifactDetails','ModuleDetails','ProcessDetails']``

Loop:

    >>> for i in apiquery:
         icdata = ic.query(cname=cname, apikey=apikey, apiquery=i)
         print(icdata.head())
         # Export to .xlsx or .db file