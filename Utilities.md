### Debug
Just like android.util.Log, this class also method to debug, with additional first parameter is option for debug.

`import net.gulbers.glib.utils.Debug;`
```
boolean isDebug = true;
Debug.e(isDebug, "TAG", "my error message');
Debug.i(isDebug, "TAG", "my info message');
Debug.d(isDebug, "TAG", "my debug message');
Debug.w(isDebug, "TAG", "my warn message');
```

### HttpHelper
This class use OkHttp for android

`net.gulbers.glib.utils.HttpHelper`
```
String url; // http url to post or get
JSONObject jsonObject; // put your json object here !

new HttpHelper(new HttpHelper.HttpListener() {
    @Override
    public void onResponse(String response) {
        // you cannot update view here, use handler().post() instead.
        new Handler(Looper.getMainLooper()).post(new Runnable() {
            @Override
            public void run() {
                // here is where you can update the view
            }
        });
    }

    @Override
    public void onFailed(String msg) {
    }
}).run(url, HttpHelper.POST, jsonObject);
```
To upload image with multipart form body, you can pass the array for image file:
```
String url; // http url to post or get
JSONObject jsonObject = new JSONObject();
try {
    jsonObject.put("name", "Sony");
    jsonObject.put("age", "30");

    JSONArray files = new JSONArray();

    JSONObject file = new JSONObject();
    file.put("filename", "path/to/file.jpg");
    files.put(file);

    new HttpHelper(httpListener).run(url, HttpHelper.POST, jsonObject, files);
} catch (JSONException e) {
    e.printStackTrace();
}
```
You can also post using FORM
```
FormBody.Builder formBuilder = new FormBody.Builder();
formBuilder.add("name", "Sony Gultom");
formBuilder.add("location", "Jakarta, Indonesia");
new HttpHelper(httpListener).run(url, formBuilder.build());
```
To download file from url, you can use download() method:

`new HttpHelper(httpListener).download(url, targetPath, fileName)`

There is also option to show log and set timeout:
```
HttpHelper mHelper = new HttpHelper(httpListener);
mHelper.setDebug(true);
mHelper.setTimeout(30); // in second
```

### LocationTracker
Get location using GPS/Network provider.
#### How to use
```
import net.gulbers.glib.utils.LocationTracker;

LocationTracker mTracker = new LocationTracker(this);
String latlon = mTracker.getLatitude() + "," + mTracker.getLongitude();
mTracker .stopUsingGPS();
```
Other method on this class is:
```
mTracker.setDebug(true); // set debug
boolean gpsStatus = mTracker.getIsGPSTrackingEnabled();
mTracker.showSettingsAlert(); // show setting activity to allow permission
List<Address> adress = mTracker.getGeocoderAddress(this);
String addressLine = mTracker.getAddressLine(this);
String locality = mTracker.getLocality(this);
String province = mTracker.getProvince(this);
String postCode = mTracker.getPostalCode(this);
String countryName = mTracker.getCountryName(this);
```

### TelephonyInfo
`import net.gulbers.glib.utils.TelephonyInfo;`
#### How to use
```
boolean allowDebug = true;
TelephonyInfo telInfo = TelephonyInfo.getInstance(this, allowDebug);
String imei1 = telInfo.getImeiSIM1();
String imei2 = telInfo.getImeiSIM2();
String operator1 = telInfo.getOperatorSim1();
String operator2 = telInfo.getOperatorSim2();
boolean dualSimStatus = telInfo.isDualSIM();
```

### MUtils
Other utilities
`import net.gulbers.glib.utils.MUtils;`
#### Available method
```
MUtils.getTimestamps();
MUtils.inRupiah(intValue);
MUtils.getDeviceManufacture();
MUtils.getUUID(sharedPreferences, prefUUID);
MUtils.getDeviceModel();
MUtils.getAppVersionCode(this);
MUtils.getAppVersionName(this);
MUtils.getScreenWidth(this);
MUtils.resizeImageByWidth(bitmapSrc, destWidth);
MUtils.getCssStyle(htmlString);
MUtils.fromHtml(htmlString);
MUtils.createOrUpdateAlarm(this, alarmId, millisWakeup, intentReceiver);
```