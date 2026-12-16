<p align="center">
  <h1 align="center">EVVA Abrevva SDK for Android</h1>
</p>

<p align="center">
  <a href="https://central.sonatype.com/artifact/com.evva.xesar/abrevva-sdk-android"><img alt="Maven Central Version" src="https://img.shields.io/maven-central/v/com.evva.xesar/abrevva-sdk-android"></a>
  <a href="LICENSE"><img alt="EVVA License" src="https://img.shields.io/badge/license-EVVA%20License-fce500"></a>
</p>

The EVVA Abrevva Android SDK provides tools for discovering and communicating with EVVA access components over Bluetooth Low Energy (BLE), and for coding identification media with an EVVA coding station.

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Permissions](#permissions)
- [Examples](#examples)

## Features

- Scan for EVVA components over BLE and inspect their advertisements.
- Localize and disengage components.
- Connect to components to read and write data over BLE.
- Write or update access data on EVVA identification media with a coding station.

## Requirements

- Android 11 or later (API 30+).
- The SDK is built with Kotlin 2.x.

## Installation

Add the SDK to your app module's Gradle dependencies:

```kotlin
dependencies {
  implementation("com.evva.xesar:abrevva-sdk-android:5.0.0")
}
```

## Permissions

Declare the permissions needed by the features your app uses. On Android 12+ (API 31+), request `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` at runtime for BLE operations. On Android 11 (API 30), request `ACCESS_FINE_LOCATION` at runtime before scanning. The SDK does not add these permissions to your app manifest.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <!-- Android 12+ (API 31+). -->
  <uses-permission android:name="android.permission.BLUETOOTH_SCAN"
                   android:usesPermissionFlags="neverForLocation"/>
  <uses-permission android:name="android.permission.BLUETOOTH_CONNECT"/>

  <!-- Android 11 (API 30). -->
  <uses-permission android:name="android.permission.BLUETOOTH"
                   android:maxSdkVersion="30"/>
  <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
                   android:maxSdkVersion="30"/>
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"
                   android:maxSdkVersion="30"/>

  <!-- Required when using Xesar authentication and a coding station. -->
  <uses-permission android:name="android.permission.INTERNET"/>
</manifest>
```

`neverForLocation` is appropriate when your app does not derive physical location from BLE scans. If it does, remove that flag and follow Android's location-permission requirements.

## Examples

### Scan for EVVA components

Create a `BleManager` with an Android `Context`, then use its callbacks to receive scan results. `BleManager` keeps a canonical `BleDevice` for each discovered peripheral; the latest advertisement is available on that device.

```kotlin
import android.content.Context
import com.evva.xesar.abrevva.ble.BleDevice
import com.evva.xesar.abrevva.ble.BleManager

class ComponentScanner(context: Context) {
  private val bleManager = BleManager(context.applicationContext)
  private val devices = mutableMapOf<String, BleDevice>()

  fun scan() {
    bleManager.startScan(
      onScanResult = { device ->
        devices[device.address] = device
        println("Found EVVA component: ${device.address}")
      },
      onScanStart = { success -> println("Scan started: $success") },
      timeout = 10_000,
    )
  }

  fun stopScan() = bleManager.stopScan()
}
```

### Read advertisement data

The advertisement contains signal strength, connectability, and optional parsed EVVA manufacturer data.

```kotlin
val advertisement = device.advertisementData
println("RSSI: ${advertisement?.rssi}")
println("Connectable: ${advertisement?.isConnectable}")
println("Battery status: ${advertisement?.manufacturerData?.batteryStatus}")
println("Online: ${advertisement?.manufacturerData?.isOnline}")
println("Office mode active: ${advertisement?.manufacturerData?.officeModeActive}")
```

### Localize a component

`signalize` connects to the component temporarily, requests its localization signal, and disconnects after the operation.

```kotlin
bleManager.signalize(device) { success ->
  println("Signalization succeeded: $success")
}
```

### Disengage a component

Use access data from the relevant Xesar medium data. The current `disengageWithXvnResponse` API accepts the raw `xsMobileId` value and hashes it internally. The other values shown below are hexadecimal strings from the medium data.

```kotlin
val mobileId = ""             // Raw xsMobileId.
val mobileDeviceKey = ""      // xsMOBDK, hexadecimal.
val mobileGroupId = ""        // xsMOBGID, hexadecimal.
val mediumAccessData = ""     // mediumDataFrame, hexadecimal.
val isPermanentRelease = false

bleManager.disengageWithXvnResponse(
  device,
  mobileId,
  mobileDeviceKey,
  mobileGroupId,
  mediumAccessData,
  isPermanentRelease,
) { status, xvnData ->
  println("Status: $status; XVN response: ${xvnData?.contentToString()}")
}
```

The callback reports a `DisengageStatusType` and optional XVN response bytes. The legacy `disengage` overload is deprecated and requires a SHA-256-hex-encoded `mobileId`.

### Code an identification medium

`AuthManager.getMqttConfigForXS` retrieves coding-station TLS options from a Xesar 3.x instance. It performs blocking HTTP requests, so call it off the main thread. After connecting, start the NFC tag reader and forward technology-discovered intents to `CodingStation.onHandleIntent`.

```kotlin
import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.evva.xesar.abrevva.auth.AuthManager
import com.evva.xesar.abrevva.cs.CodingStation
import java.net.URL
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

class MainActivity : AppCompatActivity() {
  private lateinit var codingStation: CodingStation

  override fun onCreate(savedInstanceState: android.os.Bundle?) {
    super.onCreate(savedInstanceState)
    codingStation = CodingStation(applicationContext)
  }

  fun writeMedium() {
    lifecycleScope.launch {
      val options = withContext(Dispatchers.IO) {
        AuthManager.getMqttConfigForXS(
          URL("https://xesar.example"),
          "<coding-station-id>",
          "<username>",
          "<password>",
        )
      }

      codingStation.connect(options)
      val success = codingStation.startTagReader(this@MainActivity, timeout = 5_000)
      println("Medium write succeeded: $success")
    }
  }

  override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    codingStation.onHandleIntent(intent)
  }

  override fun onDestroy() {
    codingStation.disconnect()
    super.onDestroy()
  }
}
```
