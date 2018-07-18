Use this on your xml view
```
<net.gulbers.glib.view.GTextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GEditText
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GExpandGridView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GExpandListView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GScrollListView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GButton
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
<net.gulbers.glib.view.GTouchImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
```
To use loading dialog, use this on your java code
```
new GLoadingDialog(this, R.drawable.g_loading_logo).show();
```