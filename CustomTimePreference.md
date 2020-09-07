## CustomTimePreference

CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

How to use it in preferences.xml file:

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

android:title - preference title, visible on the preference screen
android:dialogTitle - dialog preference title
app:list_item_layout - Recycler View item layout
app:list_dialog_animation - animation that will be used for showing/hiding dialog
android:layout - layout used for preference on preference screen
android:dialogLayout - layout used in preference dialog