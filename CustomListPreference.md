CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

## How to use it in preferences.xml file:<br/>

`<com.aliceapps.custompreferences.listPreference.CustomListPreference`<br/>
`android:dialogTitle="Some Dialog Title"`<br/>
`android:negativeButtonText="Negative button"`<br/>
`app:defaultValue="reply"`<br/>
`app:entries="@array/reply_entries"`<br/>
`app:entryValues="@array/reply_values"`<br/>
`app:key="locale_override"`<br/>
`android:title="Some title"`<br/>
`android:layout="@layout/settings_info"`<br/>
`android:dialogLayout="@layout/settings_list_dialog"`<br/>
`app:list_item_layout="@layout/settings_list_item_layout"`<br/>
`app:list_dialog_animation="@style/SomeAnimation"`<br/>
`app:useSimpleSummaryProvider="true" />`

**android:title** - preference title, visible on the preference screen<br/>
**android:dialogTitle** - dialog preference title<br/>
**app:list_item_layout** - Recycler View item layout<br/>
**app:list_dialog_animation** - animation that will be used for showing/hiding dialog<br/>
**android:layout** - layout used for preference on preference screen<br/>
**android:dialogLayout** - layout used in preference dialog

## Layout requirements:
### Preference layout:
Preference layout has the same structure as ListPreference layout, must contain:
 * TextView @android:id/title - will be used to show title
 * TextView @android:id/summary - will be used to show summary
### Dialog layout
Custom dialog layout must contain the following views:
 * TextView R.id.settings_list_dialog_title - will be used to show title
 * RecyclerView R.id.settings_list_dialog_recycler_view - will be used to show list of items
 * Button R.id.settings_list_dialog_negative_button - negative (Cancel) button
### Recycler view item layout
Custom list item layout must contain the following views:
 * CheckedTextView R.id.settings_list_item - checkbox with text