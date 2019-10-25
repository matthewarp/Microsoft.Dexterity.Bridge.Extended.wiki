We have the ability to either use an already loaded `DictionaryRoot` object to add a GenericAdditionalMenu Item  
`DictionaryRoot gp = new DictionaryRoot(0, false);`  
`Guid eventTag1 = gp.Forms["RM_Customer_Maintenance"].GenericAdditionalMenu("Test 123", null);`  
Or we can simply register via the productId and the name of the form.  
`Guid eventTag2 = GenericAdditionalMenus.Add(0, "IV_Transaction_Entry", "Test 456", null);`  

***


We can then listen for all GenericAdditonalMenu Item clicks by registering for the MenuClickedEvent
`GenericAdditionalMenus.MenuClicked += GenericAdditionalMenus_MenuClicked;`

....

`/// <summary>`  
`/// This methof will be called anytime a GenericAdditionalMenu Item is clicked`  
`/// </summary>`  
`/// <param name="form">The Form that the menu exists on</param>`  
`/// <param name="eventTag">The eventTag that uniquely identifies the GenericAdditionalMenu Item</param>`  
`private void GenericAdditionalMenus_MenuClicked(DictionaryForm form, Guid eventTag)`  
`{`  
    `//Do Something...`  
`}`  