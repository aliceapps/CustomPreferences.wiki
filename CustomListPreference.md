## CustomListPreference

CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

How to use it in preferences.xml file:
` <com.aliceapps.custompreferences.listPreference.CustomListPreference
 xmlns:aliceapps="http://schemas.android.com/apk/res/com.aliceapps.custompreferences"
 android:title="Preference title" - Title visible on the preference screen
 android:dialogTitle="Dialog title" - Title visible in the dialog
 android:negativeButtonText="Negative button"
 app:defaultValue="reply"
 app:entries="@array/reply_entries"
 app:entryValues="@array/reply_values"
 app:key="locale_override"
 android:layout="@layout/preference_layout"
 android:dialogLayout="@layout/settings_dialog_layout" - layout inflated in dialog
 aliceapps:list_item_layout="@layout/settings_list_item_layout" - layout inflated in recycler view adapter
 aliceapps:list_dialog_animation="@anim/customDialogAnimation" - dialog animation
 app:useSimpleSummaryProvider="true" />`