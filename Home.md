
# API benchmark
Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#login)

  </dd>
  <dd>2. Pull calls

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#first-pull-starts-after-the-login)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Example

  [Link](https://github.com/EyeSeeTea/dhis2-android-datacapture/wiki#Example)

</dd>
</dl>



# Login:

https://play.dhis2.org/android-previous1/api/me/user-account

# First pull (starts after the login):

https://play.dhis2.org/android-previous1/api/system/info/

Pull organisation units and dataset list:

https://play.dhis2.org/android-previous1/api/me/assignedDataSets

Loop the datasets (reemplace pBOMPrpg1QX by the current dataset uid):

https://play.dhis2.org/android-previous1/api/dataSets/pBOMPrpg1QX?fields=fieldCombinationRequired,compulsoryDataElementOperands[categoryOptionCombo,dataElement[id]],categoryCombo[id,categoryOptionCombos],dataSetElements[dataElement,categoryCombo[id,categoryOptionCombos]],sections[name,categoryCombos[categoryOptionCombos]]

Pull optionsets

https://play.dhis2.org/android-previous1/api/optionSets/SokRAajDrRz?fields=id,name,created,lastUpdated,externalAccess,version,options[id,name,code,created,lastUpdated]

 https://play.dhis2.org/android-previous1/api/system/info/