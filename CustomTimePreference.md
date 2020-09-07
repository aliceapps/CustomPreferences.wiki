CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

## How to use it in preferences.xml file:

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