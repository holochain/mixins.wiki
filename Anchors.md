This Zome provides a set of functions that can be thought of as something like global application variables. But unlike global application variables in non-distributed environments, with anchors, the developer must consider and write appropriate validation rules for each anchor since they are actually stored as entries on the chain.

## Function Reference:

### `set([parameters])`
This method is used to create or update the value of an anchor.

#### Required Parameters

   __anchor:__
  `<string>` The name of the anchor.

   __value:__
  `<object>` The new value.

#### Optional Parameters
  
__entryType:__ `string` Default Value: "\_anchor_generic\_". Since the value is stored as an entry on the chain, entryType specifies the Zome type of that value. This is the same entryType you would use on a call to the commit function. If unspecified, "\_anchor_generic\_" will be used. 

__preserveOldValueEntry:__ `bool` Default Value: false. Since each value you store with anchors is actually stored as both it's own entry, and as a link with the anchor entry as base, the anchor library will delete the value entry by default when you remove an entry from an anchor list or change the value in a simple anchor, there may be circumstances when the value entry on the chain needs to be preserved. Set this parameter to true when that is the case.

#### Returns
The hash of the anchor entry.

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