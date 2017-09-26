This Zome provides a set of functions that can roughly be thought of as something like global application variables. But unlike global application variables in non-distributed environments, with anchors, the developer must consider and write appropriate validation rules for each anchor since they are actually stored as entries on the chain.

## Function Documentation:
### set({ anchor: *name-of-anchor*, value: *new-value* [, entryType: *entry-type* ] })
* This method is used to create or update the value of an anchor. 
* Since the value is stored as an entry on the chain, the optional entryType specifies the Zome type of that value. This is the same entryType you would use on a call to the commit function. If unspecified, "anchorGeneric" will be used.
* Returns: The hash of the new anchor.

### get({ anchor: *name-of-anchor* OR anchorHash: *hash-of-anchor* })
* This method is used to retrieve the value of an anchor.
* Returns: The anchor value.

### addToList({ anchor: [anchor name], value: [new value] })
* This method is used to add a new entry . 
* Returns: The hash of the new anchor.



### anchor_create(new_anchor)
* This method is used to hang things off the anchors that you just created using the anchor_type_create() in genesis.
* Here to create a new anchor we would pass a JSON variable new_anchor.
* **Format** : {Anchor_Type:"anchor_type",Anchor_Text:"new_anchor"};
* **Example** : {Anchor_Type:"HashTags",Anchor_Text:"#codeOfTheDay"};
### anchor_type_list()
* This anchor will let you get the links to all the Anchor Type that you created.  
### anchor_text_list(anchor_type)
* This method will let you get the list of all the anchors that you have created to in a anchor type.
* The anchor type can be passed in a string format.
 * **Example** : anchor_text_list(HashTags)
* See the test cases to understand it better
### anchor_update()
* (to be done)

