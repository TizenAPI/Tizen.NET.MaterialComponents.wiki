# Summary of Supported Components for each Tizen Profile

Tizen.NET.MaterialCompoment provides almost components introduced in Material Design Guidelines.<br>
The following table lists the components that are supported with minor limitations in this package. <br>
<br>
O - Supported<br>
△ - It works, But It it not appropriate for other form factor except mobile<br>
X - Not Supported, It can be occurs app crash or It won't be shown on the screen<br>
<br>
last updated 2020.11.5
|No.|Components|Material Design Guide|Mobile|F-hub|Watch|TV|Remarks|
|---|---|---|---|---|---|---|---|
|1|MProgressIndicator|[Linear progress indicators](https://material.io/design/components/progress-indicators.html#linear-progress-indicators)|O|O|O|O||
|2|MActivityIndicator|[CircularProgressIndicator](https://material.io/design/components/progress-indicators.html#circular-progress-indicators)|O|O|O|O||
|3|MTabs|[Tabs](https://material.io/design/components/tabs.html)|O|O|X|O||
|4|MButton|[Buttons](https://material.io/design/components/buttons.html)|O|O|O|O||
|5|MCard|[Cards](https://material.io/design/components/cards.html)|O|O|△|O|
|6|MSlider|[Slider](https://material.io/design/components/sliders.html)|O|O|O|O||
|7|MTextField|[TextField](https://material.io/design/components/text-fields.html)|O|O|O|O||
|8|MNavigationView|[NavigationDrawer](https://material.io/design/components/navigation-drawer.html)|O|O|△|O|TV: An controller for triggering tap is required such as mouse.|
|9|MNavigationDrawer|[NavigationDrawer](https://material.io/design/components/navigation-drawer.html)|O|O|△|O|TV: An controller for triggering tap is required such as mouse.|
|10|MBottomAppBar|[App bars : bottom ](https://material.io/design/components/app-bars-top.html)|O|O|X|O|TV: An controller for triggering tap is required such as mouse.|
|11|MTopAppBar|[App bars :top ](https://material.io/design/components/app-bars-top.html)|O|O|X|O|TV: An controller for triggering tap is required such as mouse.|
|12|MBanner|[Banner](https://material.io/design/components/banners.html)|O|O|△|O||
|13|MBottomNavigation|[BottomNavigation](https://material.io/design/components/bottom-navigation.html)|O|O|X|O||
|14|MFloatingActionButton|[Floating Action Button](https://material.io/design/components/buttons-floating-action-button.html)|O|O|O|△||
|15|MAlertDialog|[Dialog](https://material.io/design/components/dialogs.html#alert-dialog)|O|O|X|△||
|16|MSimpleDialog|[Dialog](https://material.io/design/components/dialogs.html#simple-dialog)|O|O|△|△||
|17|MConfirmationDialog|[Dialog](https://material.io/design/components/dialogs.html#confirmation-dialog)|O|O|△|△||
|18|MFullScreenDialog|[Dialog](https://material.io/design/components/dialogs.html#full-screen-dialog)|O|O|X|X||
|19|Dividers|[Dividers](https://material.io/design/components/dividers.html)|O|O|O|O|Supported within MList, MMenu only|
|20|MList|[Lists](https://material.io/design/components/lists.html)|O|O|O|O||
|21|MMenu|[Menus](https://material.io/design/components/menus.html)|O|O|△|X||
|22|MCheckBox|[Selection Controls: CheckBox](https://material.io/design/components/selection-controls.html#checkboxes)|O|O|O|O||
|23|MRadioButton|[Selection Controls: RadioButton](https://material.io/design/components/selection-controls.html#radio-buttons)|O|O|O|O||
|24|MSwitch|[Selection Controls: Switch](https://material.io/design/components/selection-controls.html#switches)|O|O|O|O||
|25|MModalSheets|[Sheets : side/bottom](https://material.io/design/components/sheets-bottom.html)|O|O|X|O|TV: An controller for triggering tap is required such as mouse. <br> known issue <a href="https://github.com/TizenAPI/Tizen.NET.MaterialComponents/issues/59">#59</a>|
|26|MSnackbar|[Snackbar](https://material.io/design/components/snackbars.html)|O|O|△|O|TV: An controller for triggering tap is required such as mouse.|
|27|MToolTips|[ToolTips](https://material.io/design/components/tooltips.html)|O|O|O|X|TV: An controller for triggering tap is required such as mouse.|