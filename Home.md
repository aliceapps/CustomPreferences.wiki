### Current version: 1.0.1
**CustomPreferences** library contains custom Preference classes for Android.


### Currently existing preferences

**[CustomListPreference](https://github.com/aliceapps/CustomPreferences/wiki/CustomListPreference)** extends ListPreference and offers the same functionality with custom Dialog layout.<br/>
**[CustomTimePreference](https://github.com/aliceapps/CustomPreferences/wiki/CustomTimePreference)** stores time values in "minutes from midnight" format and uses TimePicker dialog for time selection.

## How to implement

To apply custom preferences add them to your preferences.xml file (see examples on preference pages) and override _**onDisplayPreferenceDialog(Preference preference)**_ method in your Preference fragment.

Use the following code:<br/>
`  @Override`<br/>
    `public void onDisplayPreferenceDialog(Preference preference) {`<br/>
        `boolean result = CustomPreferenceManager.showCustomDialog(preference, this);`<br/>
       `if (!result)`<br/>
            `super.onDisplayPreferenceDialog(preference);`<br/>
    `}`
## How to install the library
Add the dependency<br/>
`dependencies {`<br/>
	        `implementation 'io.github.aliceapps:custom-preferences:Tag'`<br/>
	`}`