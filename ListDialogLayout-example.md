`<?xml version="1.0" encoding="utf-8"?>`<br/>
`<androidx.constraintlayout.widget.ConstraintLayout `<br/>
`xmlns:android="http://schemas.android.com/apk/res/android"`<br/>
    `xmlns:app="http://schemas.android.com/apk/res-auto"`<br/>
    `xmlns:tools="http://schemas.android.com/tools"`<br/>
    `android:id="@+id/languageListLayout"`<br/>
    `android:layout_width="match_parent"`<br/>
    `android:layout_height="wrap_content"`<br/>
    `android:background="@drawable/background_dialog">`<br/>

    `<TextView`<br/>
        `android:id="@+id/settings_list_dialog_title"`<br/>
        `style="@style/DialogWindowTitle_Custom"`<br/>
        `android:layout_width="0dp"`<br/>
        `android:layout_height="wrap_content"`<br/>
        `android:layout_marginStart="@dimen/activity_vertical_margin"`<br/>
        `android:layout_marginTop="@dimen/title_margin_top"`<br/>
        `android:layout_marginBottom="@dimen/title_margin_top"`<br/>
        `android:text="@string/title_select_language"`<br/>
        `app:layout_constraintBottom_toTopOf="@+id/settings_list_dialog_recycler_view"`<br/>
        `app:layout_constraintEnd_toEndOf="parent"`<br/>
        `app:layout_constraintStart_toStartOf="parent"`<br/>
        `app:layout_constraintTop_toTopOf="parent" />`<br/>

    `<androidx.recyclerview.widget.RecyclerView`<br/>
        `android:id="@+id/settings_list_dialog_recycler_view"`<br/>
        `android:layout_width="match_parent"`<br/>
        `android:layout_height="wrap_content"`<br/>
        `android:layout_marginTop="@dimen/field_margins"`<br/>
        `android:layout_marginBottom="@dimen/field_margins"`<br/>
        `app:layout_constraintBottom_toTopOf="@+id/settings_list_dialog_negative_button"`<br/>
        `app:layout_constraintLeft_toLeftOf="parent"`<br/>
        `app:layout_constraintRight_toRightOf="parent"`<br/>
        `app:layout_constraintTop_toBottomOf="@+id/settings_list_dialog_title" />`<br/>

    `<Button`<br/>
        `android:id="@+id/settings_list_dialog_negative_button"`<br/>
        `style="@style/ButtonTheme"`<br/>
        `android:layout_width="0dp"`<br/>
        `android:layout_height="wrap_content"`<br/>
        `android:layout_marginStart="200dp"`<br/>
        `android:layout_marginTop="@dimen/field_margins"`<br/>
        `android:text="@string/button_cancel"`<br/>
        `app:layout_constraintBottom_toBottomOf="parent"`<br/>
        `app:layout_constraintEnd_toEndOf="parent"`<br/>
        `app:layout_constraintStart_toStartOf="parent"`<br/>
        `app:layout_constraintTop_toBottomOf="@+id/settings_list_dialog_recycler_view" />`<br/>

`</androidx.constraintlayout.widget.ConstraintLayout>`
