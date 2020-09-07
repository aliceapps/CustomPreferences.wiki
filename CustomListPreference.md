## CustomListPreference

CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

How to use it in preferences.xml file:<br/>
` <com.aliceapps.custompreferences.listPreference.CustomListPreference<br/>
 xmlns:aliceapps="http://schemas.android.com/apk/res/com.aliceapps.custompreferences"<br/>
 android:title="Preference title" - Title visible on the preference screen<br/>
 android:dialogTitle="Dialog title" - Title visible in the dialog<br/>
 android:negativeButtonText="Negative button"<br/>
 app:defaultValue="reply"<br/>
 app:entries="@array/reply_entries"<br/>
 app:entryValues="@array/reply_values"<br/>
 app:key="locale_override"<br/>
 android:layout="@layout/preference_layout"<br/>
 android:dialogLayout="@layout/settings_dialog_layout" - layout inflated in dialog<br/>
 aliceapps:list_item_layout="@layout/settings_list_item_layout" - layout inflated in recycler view adapter<br/>
 aliceapps:list_dialog_animation="@anim/customDialogAnimation" - dialog animation<br/>
 app:useSimpleSummaryProvider="true" />`<br/>