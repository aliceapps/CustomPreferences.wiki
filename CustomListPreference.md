CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

## How to use it in preferences.xml file<br/>

    <com.aliceapps.custompreferences.listPreference.CustomListPreference
        android:dialogTitle="Some Dialog Title"
        android:negativeButtonText="Negative button"
        app:defaultValue="reply"
        app:entries="@array/reply_entries"
        app:entryValues="@array/reply_values"
        app:key="locale_override"
        android:title="Some title"
        android:layout="@layout/settings_info"
        android:dialogLayout="@layout/settings_list_dialog"
        app:list_item_layout="@layout/settings_list_item_layout"
        app:list_dialog_animation="@style/SomeAnimation"
        app:useSimpleSummaryProvider="true" />

**`android:title`** - preference title, visible on the preference screen<br/>
**`android:dialogTitle`** - dialog preference title<br/>
**`app:list_item_layout`** - Recycler View item layout<br/>
**`app:list_dialog_animation`** - animation that will be used for showing/hiding dialog<br/>
**`android:layout`** - layout used for preference on preference screen<br/>
**`android:dialogLayout`** - layout used in preference dialog

## Layout requirements
### Preference layout:
Preference layout has the same structure as ListPreference layout, must contain:
 * TextView `@android:id/title` - will be used to show title
 * TextView `@android:id/summary` - will be used to show summary
### Dialog layout
Custom dialog layout must contain the following views:
 * TextView `R.id.settings_list_dialog_title` - will be used to show title
 * RecyclerView `R.id.settings_list_dialog_recycler_view` - will be used to show list of items
 * Button `R.id.settings_list_dialog_negative_button` - negative (Cancel) button
### Recycler view item layout
Custom list item layout must contain the following views:
 * CheckedTextView `R.id.settings_list_item` - checkbox with text