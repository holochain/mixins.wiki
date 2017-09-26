This Zome provides a set of functions that can roughly be thought of as something like global application variables. But unlike global application variables in non-distributed environments, with anchors, the developer must consider and write appropriate validation rules for each anchor since they are actually stored as entries on the chain.

## Function Reference:

### `set([parameters])`
This method is used to create or update the value of an anchor.

#### Required Parameters

   __anchor:__
  `<string>` The name of the anchor.

   __value:__
  `<object>` The new value.

#### Optional Parameters
  
__entryType:__ `string` Since the value is stored as an entry on the chain, entryType specifies the Zome type of that value. This is the same entryType you would use on a call to the commit function. If unspecified, "anchorGeneric" will be used. 

#### Returns
The hash of the anchor.

#### Examples

``` javascript
set({ anchor: "systemDownForMaintenance", value: true });
```
``` javascript
set({   anchor: "systemMaintenanceInfo", 
        entryType: "systemMaintenanceInfo", 
        value: { 
            reason: "upgrade", 
            maintenanceMessage: "We will return after the upgrade is complete!"
        } 
     });
```