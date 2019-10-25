`GenericAdditionalMenus.MenuClicked += GenericAdditionalMenus_MenuClicked;`

`DictionaryRoot gp = new DictionaryRoot(0, false);`
`Guid eventTag1 = gp.Forms["RM_Customer_Maintenance"].GenericAdditonalMenu("Test 123", null);`
`Guid eventTag2 = GenericAdditionalMenus.Register(0, "IV_Transaction_Entry", "Test 456", null);`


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