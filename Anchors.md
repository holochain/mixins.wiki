This zome will create its own anchor to the DHT and it provided its own methods to link your new_anchors(i.e the anchor that you want to for your application).

### anchor_type_create(anchor_type)
* This method will be used of create you anchors which we call anchor_types. 
* This should be called in the genesis.
* To create this we will pass the variable anchor_type which is a string.
* So if you want your anchor to be HashTags you can pass anchor_type as "HashTags".
### anchor_create(new_anchor)
* This method is used to hang things off the anchors that you just created using the anchor_type_create() in genesis.
* Here to create a new anchor we would pass a JSON variable new_anchor.
* **Format** : {Anchor_Type:"anchor_type",Anchor_Text:"new_anchor"};
* **Example** : {Anchor_Type:"HashTags",Anchor_Text:"#codeOfTheDay"};
### anchor_type_list()
* This anchor will let you get the links to all the Anchor Type that you created.  
### anchor_update()
* (to be done)
### anchor_updatelink()
* (to be done)
