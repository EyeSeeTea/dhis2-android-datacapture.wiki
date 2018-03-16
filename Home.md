
# API benchmark
Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#login)

  </dd>
  <dd>2. Pull

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#pull-organisation-units-and-dataset-list)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Open new dataset

  Blocking level: High(app shown a progressbar, number of calls:5)

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#open-new-dataset)

</dd>
  <dd>* Save and push dataset

  Blocking level: None

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#save-and-push-dataset)

</dd>
</dd>
  <dd>* First click or sync profile

  Blocking level: High(app shown a progressbar, number of calls:1)

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#first-click-on-profile-or-click-on-profile-sync-button)

</dd>
</dd>
  <dd>* Save profile


  Blocking level: High(app shown a progressbar, number of calls:1)


  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#save-profile)

</dd>
</dd>
  <dd>* Sync dashboard

  Blocking level: None, but the fragment is restarted on finish (app shown a progressbar,
 number of calls:3 + one for each dataset)

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#sync-dashboard)

</dd>
</dd>
  <dd>* Reopen app

  Blocking level: None, but the fragment is restarted on finish (app shown a progressbar,
 number of calls:3 + one for each dataset)

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#reopen-app)

</dd>
</dd>
  <dd>* Post offline datasets:


  Blocking level: None<, but the fragment is restarted on finish (app shown a progressbar,
 number of calls:3 + one for each dataset)

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#post-offline-datasets)

</dd>
</dl>



# Login:

https://play.dhis2.org/android-previous1/api/me/user-account

https://play.dhis2.org/android-previous1/api/system/info/

# Pull organisation units and dataset list:

https://play.dhis2.org/android-previous1/api/me/assignedDataSets

for each datasets (replace pBOMPrpg1QX by the current dataset uid):

https://play.dhis2.org/android-previous1/api/dataSets/pBOMPrpg1QX?fields=fieldCombinationRequired,compulsoryDataElementOperands[categoryOptionCombo,dataElement[id]],categoryCombo[id,categoryOptionCombos],dataSetElements[dataElement,categoryCombo[id,categoryOptionCombos]],sections[name,categoryCombos[categoryOptionCombos]]

Pull optionsets

Example optionSet uid: SokRAajDrRz 
 

https://play.dhis2.org/android-previous1/api/optionSets/SokRAajDrRz?fields=id,name,created,lastUpdated,externalAccess,version,options[id,name,code,created,lastUpdated]

 https://play.dhis2.org/android-previous1/api/system/info/



# Open new dataset: 

Example Dataset uid: BfMAe6Itzgt

Example orgunit uid: O6uvpzGd5pu

Example period: 201706 

https://play.dhis2.org/android-previous1/api/dataSets/BfMAe6Itzgt/form?ou=O6uvpzGd5pu&pe=201706

Pull dataset metadata: 

Example Dataset uid: BfMAe6Itzgt 

 https://play.dhis2.org/android-previous1/api/dataSets/BfMAe6Itzgt?fields=fieldCombinationRequired,compulsoryDataElementOperands[categoryOptionCombo,dataElement[id]],categoryCombo[id,categoryOptionCombos],dataSetElements[dataElement,categoryCombo[id,categoryOptionCombos]],sections[name,categoryCombos[categoryOptionCombos]]

 https://play.dhis2.org/android-previous1/api/system/info/

# Save and push dataset.

Method: post

Url: https://play.dhis2.org/android-previous1/api/dataValueSets

The body is the dataset with all the data values, includes the empty or not edited data values.

Body: 
```
{  
   "orgUnit":"DiszpKrYNg8",
   "dataSet":"BfMAe6Itzgt",
   "period":"201706",
   "completeDate":"2017-07-20",
   "dataValues":[  
      {  
         "dataElement":"s46m5MS0hxu",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"42"
      },
      {  
         "dataElement":"s46m5MS0hxu",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"342"
      },
      {  
         "dataElement":"s46m5MS0hxu",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"s46m5MS0hxu",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"UOlfIjgN8X6",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"23"
      },
      {  
         "dataElement":"UOlfIjgN8X6",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"UOlfIjgN8X6",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"2"
      },
      {  
         "dataElement":"UOlfIjgN8X6",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"z7duEFcpApd",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"23"
      },
      {  
         "dataElement":"z7duEFcpApd",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"z7duEFcpApd",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"z7duEFcpApd",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"x3Do5e7g4Qo",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"10"
      },
      {  
         "dataElement":"x3Do5e7g4Qo",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"1"
      },
      {  
         "dataElement":"x3Do5e7g4Qo",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"1"
      },
      {  
         "dataElement":"x3Do5e7g4Qo",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"pikOziyCXbM",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"6"
      },
      {  
         "dataElement":"pikOziyCXbM",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"2"
      },
      {  
         "dataElement":"pikOziyCXbM",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"3"
      },
      {  
         "dataElement":"pikOziyCXbM",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"O05mAByOgAv",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"10"
      },
      {  
         "dataElement":"O05mAByOgAv",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"O05mAByOgAv",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"5"
      },
      {  
         "dataElement":"O05mAByOgAv",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"vI2csg55S9C",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"9"
      },
      {  
         "dataElement":"vI2csg55S9C",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"vI2csg55S9C",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"5"
      },
      {  
         "dataElement":"vI2csg55S9C",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"xc8gmAKfO95",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"xc8gmAKfO95",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"xc8gmAKfO95",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"xc8gmAKfO95",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"11"
      },
      {  
         "dataElement":"mGN1az8Xub6",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"23"
      },
      {  
         "dataElement":"mGN1az8Xub6",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"mGN1az8Xub6",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"mGN1az8Xub6",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"L2kxa2IA2cs",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"L2kxa2IA2cs",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"L2kxa2IA2cs",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"L2kxa2IA2cs",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"fClA2Erf6IO",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"6"
      },
      {  
         "dataElement":"fClA2Erf6IO",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"34"
      },
      {  
         "dataElement":"fClA2Erf6IO",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"3"
      },
      {  
         "dataElement":"fClA2Erf6IO",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"I78gJm4KBo7",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"10"
      },
      {  
         "dataElement":"I78gJm4KBo7",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"I78gJm4KBo7",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"5"
      },
      {  
         "dataElement":"I78gJm4KBo7",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"n6aMJNLdvep",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"9"
      },
      {  
         "dataElement":"n6aMJNLdvep",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"n6aMJNLdvep",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"5"
      },
      {  
         "dataElement":"n6aMJNLdvep",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"l6byfWFUGaP",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"7"
      },
      {  
         "dataElement":"l6byfWFUGaP",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"l6byfWFUGaP",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"l6byfWFUGaP",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"YtbsuPPo010",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"7"
      },
      {  
         "dataElement":"YtbsuPPo010",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"23"
      },
      {  
         "dataElement":"YtbsuPPo010",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"23"
      },
      {  
         "dataElement":"YtbsuPPo010",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"23"
      },
      {  
         "dataElement":"qw2sIef52Fu",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"qw2sIef52Fu",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"qw2sIef52Fu",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"qw2sIef52Fu",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"Y53Jcc9LBYh",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"Y53Jcc9LBYh",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"Y53Jcc9LBYh",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"Y53Jcc9LBYh",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"d5xTg3WR3DP",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"d5xTg3WR3DP",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"DUSpd8Jq3M7",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"11"
      },
      {  
         "dataElement":"DUSpd8Jq3M7",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"dU0GquGkGQr",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"13"
      },
      {  
         "dataElement":"dU0GquGkGQr",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"pEOVd4Z3TAS",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"6"
      },
      {  
         "dataElement":"pEOVd4Z3TAS",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"pEOVd4Z3TAS",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"3"
      },
      {  
         "dataElement":"pEOVd4Z3TAS",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"Rmixc9wJl0G",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"Rmixc9wJl0G",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"Rmixc9wJl0G",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"Rmixc9wJl0G",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"GCGfEY82Wz6",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"6"
      },
      {  
         "dataElement":"GCGfEY82Wz6",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"GCGfEY82Wz6",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"GCGfEY82Wz6",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"ca8lfO062zg",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"8"
      },
      {  
         "dataElement":"ca8lfO062zg",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"tU7GixyHhsv",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"10"
      },
      {  
         "dataElement":"tU7GixyHhsv",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"10"
      },
      {  
         "dataElement":"tU7GixyHhsv",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"tU7GixyHhsv",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"bTcRDVjC66S",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"bTcRDVjC66S",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"bTcRDVjC66S",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"45"
      },
      {  
         "dataElement":"bTcRDVjC66S",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"ldGXl6SEdqf",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"3"
      },
      {  
         "dataElement":"ldGXl6SEdqf",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"10"
      },
      {  
         "dataElement":"ldGXl6SEdqf",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"34"
      },
      {  
         "dataElement":"ldGXl6SEdqf",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"NLnXLV5YpZF",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"75"
      },
      {  
         "dataElement":"NLnXLV5YpZF",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"50"
      },
      {  
         "dataElement":"NLnXLV5YpZF",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"25"
      },
      {  
         "dataElement":"NLnXLV5YpZF",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"10"
      },
      {  
         "dataElement":"pnL2VG8Bn7N",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"3"
      },
      {  
         "dataElement":"pnL2VG8Bn7N",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"10"
      },
      {  
         "dataElement":"pnL2VG8Bn7N",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"pnL2VG8Bn7N",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      },
      {  
         "dataElement":"qPVDd87kS9Z",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":"75"
      },
      {  
         "dataElement":"qPVDd87kS9Z",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":"50"
      },
      {  
         "dataElement":"qPVDd87kS9Z",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":"25"
      },
      {  
         "dataElement":"qPVDd87kS9Z",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":"10"
      },
      {  
         "dataElement":"lVsbKXoF0zX",
         "categoryOptionCombo":"Prlt0C1RF0s",
         "value":""
      },
      {  
         "dataElement":"lVsbKXoF0zX",
         "categoryOptionCombo":"psbwp3CQEhs",
         "value":""
      },
      {  
         "dataElement":"lVsbKXoF0zX",
         "categoryOptionCombo":"V6L425pT3A0",
         "value":""
      },
      {  
         "dataElement":"lVsbKXoF0zX",
         "categoryOptionCombo":"hEFKSsPV5et",
         "value":""
      }
   ]
}
```

 https://play.dhis2.org/android-previous1/api/system/info/

# First click on Profile or click on profile sync button

 https://play.dhis2.org/android-previous1/api/me/user-account

 https://play.dhis2.org/android-previous1/api/system/info/


# Save Profile

Method Post.

Url: https://play.dhis2.org/android-previous1/api/me/user-account

Body: 
```
{  
   "firstName":"John",
   "surname":"Barnes",
   "email":"john@hmail.com",
   "phoneNumber":"",
   "introduction":"",
   "jobTitle":"",
   "gender":"",
   "birthday":"",
   "nationality":"",
   "employer":"",
   "education":"",
   "interests":"",
   "languages":""
}
```

 https://play.dhis2.org/android-previous1/api/system/info/

# Sync dashboard:

re-pull orgunits, datasets and optionsets

Repeat this block of calls:
  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#pull-organisation-units-and-dataset-list)

# Reopen app:

re-pull orgunits, datasets and optionsets

Repeat this block of calls:
  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#pull-organisation-units-and-dataset-list)


# Post offline datasets:

The limit of new datasets is the number of orgunit + program + category combinations + periods for each dataset...

When the user creates or edits data sets without a network, these data sets will be published when user connectivity returns.

For each dataset:

Method post:

Url: https://play.dhis2.org/android-previous1/api/dataValueSets

Body example: 
```
{  
   "orgUnit":"DiszpKrYNg8",
   "dataSet":"pBOMPrpg1QX",
   "period":"201710",
   "completeDate":"2017-07-20",
   "dataValues":[  
      {  
         "dataElement":"FTRrcoaog83",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"3"
      },
      {  
         "dataElement":"LjNlMTl9Nq9",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"23"
      },
      {  
         "dataElement":"eY5ehpbEsB7",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"3"
      },
      {  
         "dataElement":"Ix2HsbDMLea",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"NpJtsQkMTm3",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"r6nrJANOqMw",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"34"
      },
      {  
         "dataElement":"f7n9E0hX8qk",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"54"
      },
      {  
         "dataElement":"MSZuQ1mTsia",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"34"
      },
      {  
         "dataElement":"lXolhoWewYH",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"5"
      },
      {  
         "dataElement":"jVDAvs6kIAP",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"Vp12ncSU1Av",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"hM4ya5T2AqX",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"Yy9NtNfwYZJ",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":""
      },
      {  
         "dataElement":"USBq0VHSkZq",
         "categoryOptionCombo":"bRowv6yZOF2",
         "value":"7"
      }
   ]
}
```