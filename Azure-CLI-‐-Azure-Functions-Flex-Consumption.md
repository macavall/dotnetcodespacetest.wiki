# Create Azure Function on Flex Consumption using Azure CLI

   - 
   - `az group create -l "south central us" -n "MyFlexFuncRG"`
   - `az storage account create -n "myflexfuncstorage" -l "south central us" --sku Standard_LRS --kind StorageV2`
   - `az functionapp create -n myflexfuncfa -g MyFlexFuncRG -l "south central us" -s myflexfuncstorage --functions-version 4 -f "south central us" --os-type Linux --runtime "dotnet-isolated" --runtime-version 8`

Batch File

```
@echo off
set location="south central us"
set groupName="MyFlexFuncRG"
set storage="myflexfuncstorage"
set runtime="dotnet-isolated"
set functionName="myflexfuncfa"

az group create -l %location% -n %groupName%
az storage account create -n %storage% -g %groupName% -l %location% --sku Standard_LRS --kind StorageV2
az functionapp create -n %functionName% -g %groupName% -l %location% -s %storage% --functions-version 4 --os-type Linux --runtime %runtime% --runtime-version 8

```