# Create Azure Function on Flex Consumption using Azure CLI

   - 
   - `az group create -l "south central us" -n "MyFlexFuncRG"`
   - `az storage account create -n "myflexfuncstorage" -l "south central us" --sku Standard_LRS --kind StorageV2`
   - `az functionapp create -n myflexfuncfa -g MyFlexFuncRG -l "south central us" -s myflexfuncstorage --functions-version 4 -f "south central us" --os-type Linux --runtime "dotnet-isolated" --runtime-version 8`