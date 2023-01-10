**oa-wallet-android** app uses the following android [intent filter](https://developer.android.com/guide/components/intents-filters) to associate .oa files to the app:
```
// AndroidManifest.xml

<intent-filter>
    <action android:name="android.intent.action.VIEW" />

    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <category android:name="android.intent.category.OPENABLE" />

    <data
    android:mimeType="application/octet-stream"
    android:scheme="content" />
</intent-filter>
```
On the Android system, as `.oa` files do not have an official MIME type, they are classified as `application/octet-stream`.
This means the oa-wallet-android app will be an option whenever a file of MIME type `application/octet-stream` is opened/shared from other apps. You will have to add extra logic into your app to check for the file extension before further processing.
