CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

## How to use it in preferences.xml file

`<com.aliceapps.custompreferences.listPreference.CustomTimePreference`<br/>
`app:defaultValue="600"`<br/>
`app:key="time"`<br/>
`android:title="Some title"`<br/>
`android:layout="@layout/settings_info"`<br/>
`app:picker_dialog_theme="@style/TimePickerTheme"`<br/>
`app:useSimpleSummaryProvider="true" />`

**android:title** - preference title, visible on the preference screen<br/>
**android:layout** - layout used for preference on preference screen<br/>
**app:picker_dialog_theme** - theme that will be used in TimePicker dialog

## Layout requirements
### Preference layout:
Preference layout has the same structure as ListPreference layout, must contain:
* TextView @android:id/title - will be used to show title
* TextView @android:id/summary - will be used to show summary

## TimePicker theme example
`<style name="TimePicker" parent="Theme.AppCompat.Light.Dialog">`<br/>
        `<item name="colorAccent">@color/colorAccent</item>`<br/>
        `<item name="colorControlActivated">@color/colorAccent</item>`<br/>
        `<item name="android:textColorPrimary">@color/colorPrimaryDark</item>`<br/>
        `<item name="android:textColorSecondary">@color/colorPrimary</item>`<br/>
        `<item name="android:buttonBarNegativeButtonStyle">@style/ButtonTheme</item>`<br/>
        `<item name="android:buttonBarPositiveButtonStyle">@style/ButtonTheme</item>`<br/>
        `<item name="android:textColorHint">@color/colorHint</item>`<br/>
    `</style>`