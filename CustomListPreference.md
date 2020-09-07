## CustomListPreference

CustomListPreference works the same way as ListPreference, but shows custom dialog with custom layout.

How to use it in preferences.xml file:<br/>
`    <com.aliceapps.custompreferences.listPreference.CustomListPreference
        xmlns:aliceapps="http://schemas.android.com/apk/res/com.aliceapps.custompreferences"
        android:layout_width="match_parent"
        android:dialogTitle="Test other"
        android:negativeButtonText="Negative"
        android:textAlignment="viewStart"
        app:defaultValue="reply"
        app:entries="@array/reply_entries"
        app:entryValues="@array/reply_values"
        app:key="locale_override"
        android:title="Test title"
        aliceapps:list_item_layout="@layout/settings_list_item_layout"
        aliceapps:list_dialog_animation="0"
        app:useSimpleSummaryProvider="true" />`