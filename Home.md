# glib
Custom view and utilities for Android apps


Glib provide custom view for TextView, Button, EditText, Expand GridView, Expand ListView, ScrollListView, Touch ImageView, and Loading Dialog

Utilities on this lib is:
- HttpClient post with json, form, or multipart body.
- Location to get current position and also translated to city, province, etc
- Telephony info to get IMEI or sim card operator name
- Other utils

### Installation
Add this depencencies on your app build.gradle
```
dependencies {
  implementation 'net.gulbers.glib:1.0'
}
```
### Features
#### Custom View
For XML view usage:
- net.gulbers.glib.view.GTextView 
- net.gulbers.glib.view.GEditText
- net.gulbers.glib.view.GExpandGridView
- net.gulbers.glib.view.GExpandListView
- net.gulbers.glib.view.GScrollListView
- net.gulbers.glib.view.GButton
- net.gulbers.glib.view.GTouchImageView
For loading dialog:
- net.gulbers.glib.view.GLoadingDialog

#### Utilities
- net.gulbers.glib.utils.Debug
- net.gulbers.glib.utils.HttpHelper
- net.gulbers.glib.utils.LocationTracker
- net.gulbers.glib.utils.TelephonyInfo
- net.gulbers.glib.utils.MUtils