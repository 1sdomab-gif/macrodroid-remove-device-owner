Remove Device Owner from MacroDroid

The problem

If you accidentally set MacroDroid as Device Owner using Shizuku and dJizuku, Android may prevent you from uninstalling the application.

This guide describes a method that worked on my device.

Solution

1. Open MacroDroid.
2. Create a new macro.
3. Add the action Java Code.
4. Insert this code:

android.app.admin.DevicePolicyManager dpm =
    (android.app.admin.DevicePolicyManager)
    appContext.getSystemService(
        android.content.Context.DEVICE_POLICY_SERVICE
    );

String packageName = "com.arlosoft.macrodroid";

dpm.clearDeviceOwnerApp(packageName);

5. Save and run the macro.

How it works

The Android API method "clearDeviceOwnerApp()" removes the Device Owner status from the specified application package.

Official Android documentation:

https://developer.android.com/reference/android/app/admin/DevicePolicyManager

Important

- Tested successfully on my device.
- Results may vary depending on Android version and MacroDroid version.
- This removes Device Owner status, not necessarily every other device administrator permission.
- Back up important data before experimenting.

Credits

Solution discovered and tested by a MacroDroid user.
