**CustomPreferences** library contains custom Preference classes for Android.


### Currently existing classes

**[CustomListPreference](https://github.com/aliceapps/CustomPreferences/wiki/CustomListPreference)** extends ListPreference and offers the same functionality with custom Dialog layout.<br/>
**[CustomTimePreference](https://github.com/aliceapps/CustomPreferences/wiki/CustomTimePreference)** stores time values in "minutes from midnight" format and uses TimePicker dialog for time selection.

### How to implement

To apply custom preferences add them to your preferences.xml file (see examples on preference pages) and override _onDisplayPreferenceDialog(Preference preference)_ method in your Preference fragment.

Use the following code:<br/>
`  @Override`<br/>
    `public void onDisplayPreferenceDialog(Preference preference) {`<br/>
        `boolean result = CustomPreferenceManager.showCustomDialog(preference, this);`<br/>
       `if (!result)`<br/>
            `super.onDisplayPreferenceDialog(preference);`<br/>
    `}`
### How to install the library
Add the JitPack repository to your root build.gradle file<br/>
`allprojects {`<br/>
		`repositories {`<br>
			`...`<br/>
			`maven { url 'https://jitpack.io' }`<br/>
		`}`<br/>
	`}`<br/>
Add the dependency<br/>
`dependencies {`<br/>
	        `implementation 'com.github.aliceapps:CustomPreferences:Tag'`<br/>
	`}`