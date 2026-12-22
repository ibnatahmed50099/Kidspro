# KidGuard Pro — Google Play Ready Android Parental Control Blueprint

- **Package Name:** `com.kidguard.pro`
- **Architecture:** Dual-mode (Parent Dashboard + Child Companion) multi-module Gradle
- **Tech Stack:** Kotlin 2.0 · Jetpack Compose · Material 3 · Firebase (Auth, RTDB, Firestore, FCM) · WebRTC · CameraX · Play Billing v7 (15-day free trial)
- **Target SDK:** API 35 (Android 15) · Minimum SDK: API 26 (Android 8.0)

---

## 1. AndroidManifest.xml & XML Configs

### `app/src/main/AndroidManifest.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="com.kidguard.pro">

    <!-- 1. Network & Billing -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="com.android.vending.BILLING" />

    <!-- 2. Notifications (Runtime prompt required on Android 13 / API 33+) -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <!-- 3. Live Location & Geofencing -->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <!-- Request separately AFTER foreground location on API 29+ -->
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

    <!-- 4. Hardware Capture (CameraX & AudioRecord for WebRTC) -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />

    <!-- 5. Foreground Service Permissions (Mandatory split types on API 34+) -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_CAMERA" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />

    <!-- 6. App Monitoring, Blocking & Background Stability -->
    <uses-permission
        android:name="android.permission.PACKAGE_USAGE_STATS"
        tools:ignore="ProtectedPermissions" />
    <uses-permission
        android:name="android.permission.QUERY_ALL_PACKAGES"
        tools:ignore="QueryAllPackagesPermission" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />

    <!-- Optional hardware features so app installs on tablets without rear camera -->
    <uses-feature android:name="android.hardware.camera" android:required="false" />
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />
    <uses-feature android:name="android.hardware.location.gps" android:required="false" />

    <application
        android:name=".KidGuardProApplication"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.ParentalControl"
        android:dataExtractionRules="@xml/data_extraction_rules"
        tools:targetApi="35">

        <!-- Single-Activity Compose Entry Point (routes to Parent or Child mode) -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Full-screen lock overlay launched when child opens a blocked app -->
        <activity
            android:name=".feature.child.blocker.AppBlockedLockActivity"
            android:exported="false"
            android:excludeFromRecents="true"
            android:launchMode="singleTask"
            android:taskAffinity="" />

        <!-- Primary Multi-Type Foreground Service (API 34+ strictly validates types) -->
        <service
            android:name=".feature.child.service.GuardianForegroundService"
            android:enabled="true"
            android:exported="false"
            android:foregroundServiceType="location|dataSync|camera|microphone|mediaProjection" />

        <!-- Dedicated Screen Capture Service started only after user consent token -->
        <service
            android:name=".feature.child.mirroring.ScreenCaptureService"
            android:enabled="true"
            android:exported="false"
            android:foregroundServiceType="mediaProjection" />

        <!-- Accessibility Service for App Blocking & Bedtime Schedule Enforcement -->
        <service
            android:name=".feature.child.blocker.AppBlockerAccessibilityService"
            android:enabled="true"
            android:exported="true"
            android:label="@string/accessibility_service_label"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>

        <!-- Notification Listener Service for Parent Notification Mirroring -->
        <service
            android:name=".feature.child.notifications.ChildNotificationListener"
            android:enabled="true"
            android:exported="true"
            android:label="@string/notification_listener_label"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
            <intent-filter>
                <action android:name="android.service.notification.NotificationListenerService" />
            </intent-filter>
        </service>

        <!-- Firebase Cloud Messaging Service (receives remote alerts & parent commands) -->
        <service
            android:name=".core.firebase.GuardianMessagingService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>

        <!-- Geofence Transition Broadcast Receiver -->
        <receiver
            android:name=".feature.child.location.GeofenceBroadcastReceiver"
            android:enabled="true"
            android:exported="false" />

        <!-- Boot Completed Receiver to reschedule WorkManager & Geofences -->
        <receiver
            android:name=".feature.child.service.BootCompletedReceiver"
            android:enabled="true"
            android:exported="true"
            android:directBootAware="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
            </intent-filter>
        </receiver>

        <!-- Google Maps API Key injected safely via local.properties / Secrets Gradle Plugin -->
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="${MAPS_API_KEY}" />

        <!-- Default FCM Notification Channel (API 26+) -->
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_channel_id"
            android:value="geofence_alerts" />

    </application>
</manifest>
```

### `app/src/main/res/xml/accessibility_service_config.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- app/src/main/res/xml/accessibility_service_config.xml -->
<!-- Minimal-scope configuration for KidGuard Pro Play Store compliance -->
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeWindowStateChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagIncludeNotImportantViews"
    android:canRetrieveWindowContent="false"
    android:canPerformGestures="false"
    android:canRequestFilterKeyEvents="false"
    android:description="@string/accessibility_service_description"
    android:notificationTimeout="120"
    android:settingsActivity="android.settings.ACCESSIBILITY_SETTINGS" />
```

### `app/src/main/res/xml/data_extraction_rules.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- app/src/main/res/xml/data_extraction_rules.xml (Android 12+ / API 31+) -->
<!-- Prevents pairing tokens and sensitive session state from leaking to cloud backup -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="guardian_prefs.xml" />
        <exclude domain="database" path="." />
        <exclude domain="file" path="webrtc_cache/" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="guardian_prefs.xml" />
        <exclude domain="database" path="." />
    </device-transfer>
</data-extraction-rules>
```

---

## 2. Firebase Realtime Database Schema (JSON)

```json
{
  "_comment": "Firebase Realtime Database — optimized for low-latency telemetry & WebRTC signaling (KidGuard Pro)",
  "pairing_codes": {
    "849201": {
      "familyId": "fam_92kX1p",
      "parentUid": "uid_parent_01",
      "createdAt": 1766398000000,
      "expiresAt": 1766398600000,
      "used": false
    }
  },
  "device_status": {
    "child_dev_a1": {
      "familyId": "fam_92kX1p",
      "online": true,
      "lastSeenAt": 1766398124000,
      "battery": {
        "level": 78,
        "isCharging": false,
        "temperatureC": 31.4,
        "updatedAt": 1766398120000
      },
      "location": {
        "lat": 23.8103,
        "lng": 90.4125,
        "accuracyMeters": 6.5,
        "speedMps": 0.4,
        "bearing": 142,
        "provider": "fused",
        "zoneState": "INSIDE_SCHOOL",
        "timestamp": 1766398123000
      },
      "permissions": {
        "locationBackground": true,
        "usageStats": true,
        "accessibility": true,
        "notificationListener": true,
        "overlay": true,
        "notifications": true
      }
    }
  },
  "remote_commands": {
    "child_dev_a1": {
      "commandId": "cmd_7421",
      "type": "START_CAMERA_REAR",
      "requestedBy": "uid_parent_01",
      "sessionId": "webrtc_sess_09",
      "status": "PENDING",
      "createdAt": 1766398130000,
      "expiresAt": 1766398190000
    }
  },
  "webrtc_signaling": {
    "webrtc_sess_09": {
      "familyId": "fam_92kX1p",
      "childDeviceId": "child_dev_a1",
      "parentUid": "uid_parent_01",
      "mode": "CAMERA_REAR",
      "state": "NEGOTIATING",
      "offer": {
        "type": "offer",
        "sdp": "v=0\\r\\no=- 4611731400430051336 2 IN IP4 127.0.0.1..."
      },
      "answer": {
        "type": "answer",
        "sdp": "v=0\\r\\no=- 8912341200430051336 2 IN IP4 127.0.0.1..."
      },
      "iceCandidates": {
        "fromChild": {
          "pushId_1": {
            "sdpMid": "0",
            "sdpMLineIndex": 0,
            "candidate": "candidate:1 1 UDP 2122252543 192.168.1.4 54321 typ host"
          }
        },
        "fromParent": {
          "pushId_2": {
            "sdpMid": "0",
            "sdpMLineIndex": 0,
            "candidate": "candidate:2 1 UDP 1686052863 203.0.113.12 62140 typ srflx"
          }
        }
      }
    }
  },
  "active_rules_sync": {
    "child_dev_a1": {
      "bedtimeEnabled": true,
      "bedtimeStart": "21:30",
      "bedtimeEnd": "06:30",
      "dailyScreenLimitMinutes": 180,
      "blockedPackages": {
        "com_zhiliaoapp_musically": true,
        "com_roblox_client": true
      },
      "namespace": "com_kidguard_pro"
    }
  }
}
```

## 3. Cloud Firestore Document Schema

```json
{
  "_comment": "Cloud Firestore — structured records, queries, historical logs & billing (KidGuard Pro)",
  "users": {
    "uid_parent_01": {
      "uid": "uid_parent_01",
      "email": "parent@example.com",
      "displayName": "Farhana Rahman",
      "role": "PARENT",
      "familyId": "fam_92kX1p",
      "fcmTokens": [
        "fcm_tok_parent_pixel8..."
      ],
      "subscription": {
        "status": "TRIALING",
        "productId": "family_annual_plan",
        "trialEndsAt": "2027-01-06T09:00:00Z",
        "purchaseTokenHash": "sha256_verified_server_side",
        "maxChildDevices": 5
      },
      "createdAt": "2026-12-22T09:00:00Z"
    }
  },
  "families": {
    "fam_92kX1p": {
      "ownerUid": "uid_parent_01",
      "memberUids": [
        "uid_parent_01",
        "uid_child_a1"
      ],
      "name": "KidGuard Pro Family",
      "createdAt": "2026-12-22T09:00:00Z",
      "devices": {
        "child_dev_a1": {
          "deviceId": "child_dev_a1",
          "ownerUid": "uid_child_a1",
          "displayName": "Ayaan — Galaxy A55",
          "role": "CHILD",
          "androidSdk": 35,
          "appVersion": "1.0.0",
          "pairedAt": "2026-12-22T09:12:00Z"
        }
      },
      "geofences": {
        "zone_home": {
          "id": "zone_home",
          "name": "Home",
          "lat": 23.7925,
          "lng": 90.4078,
          "radiusMeters": 150,
          "notifyOnEnter": true,
          "notifyOnExit": true,
          "active": true
        },
        "zone_school": {
          "id": "zone_school",
          "name": "International School",
          "lat": 23.8103,
          "lng": 90.4125,
          "radiusMeters": 200,
          "notifyOnEnter": true,
          "notifyOnExit": true,
          "active": true
        }
      },
      "usageDaily": {
        "child_dev_a1_2026-12-22": {
          "deviceId": "child_dev_a1",
          "date": "2026-12-22",
          "totalMinutes": 142,
          "apps": {
            "com.google.android.youtube": {
              "appName": "YouTube",
              "minutes": 58,
              "dailyLimitMinutes": 45,
              "blocked": false
            },
            "com.zhiliaoapp.musically": {
              "appName": "TikTok",
              "minutes": 0,
              "dailyLimitMinutes": 0,
              "blocked": true
            },
            "com.whatsapp": {
              "appName": "WhatsApp",
              "minutes": 24,
              "dailyLimitMinutes": 60,
              "blocked": false
            }
          }
        }
      },
      "notifications": {
        "notif_001": {
          "deviceId": "child_dev_a1",
          "packageName": "com.whatsapp",
          "appName": "WhatsApp",
          "title": "School Bus Group",
          "text": "Bus #4 left the main gate at 3:15 PM",
          "postedAt": "2026-12-22T09:15:00Z",
          "sensitiveFiltered": false
        }
      },
      "geofenceEvents": {
        "evt_001": {
          "deviceId": "child_dev_a1",
          "zoneId": "zone_school",
          "zoneName": "International School",
          "transition": "ENTER",
          "lat": 23.8103,
          "lng": 90.4125,
          "occurredAt": "2026-12-22T08:02:00Z"
        }
      }
    }
  }
}
```

## 4. Realtime Database Security Rules

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "pairing_codes": {
      "$code": {
        ".read": "auth != null",
        ".write": "auth != null && (!data.exists() || data.child(\"parentUid\").val() === auth.uid || data.child(\"used\").val() === false)"
      }
    },
    "device_status": {
      "$deviceId": {
        ".read": "auth != null && (data.child(\"familyId\").val() === auth.token.familyId || root.child(\"device_status/\" + $deviceId + \"/childUid\").val() === auth.uid)",
        ".write": "auth != null && (newData.child(\"childUid\").val() === auth.uid || data.child(\"childUid\").val() === auth.uid)"
      }
    },
    "remote_commands": {
      "$deviceId": {
        ".read": "auth != null && data.child(\"familyId\").val() === auth.token.familyId",
        ".write": "auth != null && auth.token.role === \"PARENT\" && newData.child(\"familyId\").val() === auth.token.familyId"
      }
    },
    "webrtc_signaling": {
      "$sessionId": {
        ".read": "auth != null && data.child(\"familyId\").val() === auth.token.familyId",
        ".write": "auth != null && newData.child(\"familyId\").val() === auth.token.familyId"
      }
    },
    "active_rules_sync": {
      "$deviceId": {
        ".read": "auth != null",
        ".write": "auth != null && auth.token.role === \"PARENT\""
      }
    }
  }
}
```

## 5. Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }

    function isFamilyMember(familyId) {
      return isSignedIn() &&
        request.auth.uid in get(/databases/$(database)/documents/families/$(familyId)).data.memberUids;
    }

    function isParent(familyId) {
      return isSignedIn() &&
        get(/databases/$(database)/documents/families/$(familyId)).data.ownerUid == request.auth.uid;
    }

    match /users/{uid} {
      allow read, create, update: if isSignedIn() && request.auth.uid == uid;
      allow delete: if false;
    }

    match /families/{familyId} {
      allow read: if isFamilyMember(familyId);
      allow create: if isSignedIn() && request.resource.data.ownerUid == request.auth.uid;
      allow update: if isParent(familyId);

      // Geofences: parents manage, paired children read
      match /geofences/{zoneId} {
        allow read: if isFamilyMember(familyId);
        allow write: if isParent(familyId);
      }

      // Daily usage & notification logs: children append, parents read
      match /usageDaily/{docId} {
        allow read: if isFamilyMember(familyId);
        allow create, update: if isFamilyMember(familyId);
      }

      match /notifications/{notifId} {
        allow read: if isParent(familyId);
        allow create: if isFamilyMember(familyId);
        allow delete: if isParent(familyId);
      }

      match /geofenceEvents/{eventId} {
        allow read: if isParent(familyId);
        allow create: if isFamilyMember(familyId);
      }
    }
  }
}
```

---

## 6. Google Play Store Release & .aab Build Files

### `settings.gradle.kts`
```kotlin
pluginManagement {
    repositories {
        google {
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "KidGuardPro"

include(":app")
include(":core:common")
include(":core:firebase")
include(":core:webrtc")
include(":feature:pairing")
include(":feature:parent")
include(":feature:child")
include(":feature:billing")
```

### `build.gradle.kts` (Project root)
```kotlin
// Top-level build.gradle.kts (Project root)
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.android.library) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.hilt.android) apply false
    alias(libs.plugins.google.services) apply false
    alias(libs.plugins.firebase.crashlytics) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.secrets.gradle) apply false
}
```

### `gradle/libs.versions.toml`
```toml
[versions]
agp = "8.7.3"
kotlin = "2.0.21"
ksp = "2.0.21-1.0.28"
composeBom = "2024.11.00"
activityCompose = "1.9.3"
navigationCompose = "2.8.4"
lifecycle = "2.8.7"
hilt = "2.52"
hiltWork = "1.2.0"
firebaseBom = "33.6.0"
googleServices = "4.4.2"
crashlyticsPlugin = "3.0.2"
secretsGradle = "2.0.1"
playServicesLocation = "21.3.0"
mapsCompose = "6.2.1"
camerax = "1.4.0"
mlkitBarcode = "17.3.0"
webrtc = "125.6422.06"
billing = "7.1.1"
workManager = "2.10.0"
coreKtx = "1.15.0"
coroutines = "1.9.0"

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
androidx-lifecycle-runtime = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycle" }
androidx-lifecycle-viewmodel = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
kotlinx-coroutines-play = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-play-services", version.ref = "coroutines" }

# Jetpack Compose & Material 3
compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
compose-ui = { group = "androidx.compose.ui", name = "ui" }
compose-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
compose-material3 = { group = "androidx.compose.material3", name = "material3" }
compose-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }

# Firebase
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-auth = { group = "com.google.firebase", name = "firebase-auth" }
firebase-database = { group = "com.google.firebase", name = "firebase-database" }
firebase-firestore = { group = "com.google.firebase", name = "firebase-firestore" }
firebase-messaging = { group = "com.google.firebase", name = "firebase-messaging" }
firebase-crashlytics = { group = "com.google.firebase", name = "firebase-crashlytics" }

# Location, Maps, CameraX, Barcode
gms-location = { group = "com.google.android.gms", name = "play-services-location", version.ref = "playServicesLocation" }
maps-compose = { group = "com.google.maps.android", name = "maps-compose", version.ref = "mapsCompose" }
camerax-core = { group = "androidx.camera", name = "camera-core", version.ref = "camerax" }
camerax-camera2 = { group = "androidx.camera", name = "camera-camera2", version.ref = "camerax" }
camerax-lifecycle = { group = "androidx.camera", name = "camera-lifecycle", version.ref = "camerax" }
mlkit-barcode = { group = "com.google.mlkit", name = "barcode-scanning", version.ref = "mlkitBarcode" }

# WebRTC, Play Billing v7, WorkManager, Hilt
webrtc-android = { group = "io.getstream", name = "stream-webrtc-android", version.ref = "webrtc" }
play-billing = { group = "com.android.billingclient", name = "billing-ktx", version.ref = "billing" }
work-runtime = { group = "androidx.work", name = "work-runtime-ktx", version.ref = "workManager" }
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
hilt-work = { group = "androidx.hilt", name = "hilt-work", version.ref = "hiltWork" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
hilt-android = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
firebase-crashlytics = { id = "com.google.firebase.crashlytics", version.ref = "crashlyticsPlugin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
secrets-gradle = { id = "com.google.android.libraries.mapsplatform.secrets-gradle-plugin", version.ref = "secretsGradle" }
```

### `app/build.gradle.kts`
```kotlin
import java.io.FileInputStream
import java.util.Properties

plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.hilt.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.google.services)
    alias(libs.plugins.firebase.crashlytics)
    alias(libs.plugins.secrets.gradle)
}

// Load signing secrets safely from keystore.properties (gitignored!)
val keystorePropsFile = rootProject.file("keystore.properties")
val keystoreProps = Properties().apply {
    if (keystorePropsFile.exists()) {
        FileInputStream(keystorePropsFile).use { load(it) }
    }
}

android {
    namespace = "com.kidguard.pro"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.kidguard.pro"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        resValue("string", "app_name", "KidGuard Pro")

        // Keep only necessary language packs to shrink .aab download size
        resourceConfigurations += listOf("en", "bn")
    }

    // Play App Signing & Release Keystore Configuration
    signingConfigs {
        create("release") {
            val storePath = keystoreProps.getProperty("storeFile")
                ?: System.getenv("KEYSTORE_PATH")
            if (!storePath.isNullOrBlank()) {
                storeFile = file(storePath)
                storePassword = keystoreProps.getProperty("storePassword")
                    ?: System.getenv("KEYSTORE_PASSWORD")
                keyAlias = keystoreProps.getProperty("keyAlias")
                    ?: System.getenv("KEY_ALIAS")
                keyPassword = keystoreProps.getProperty("keyPassword")
                    ?: System.getenv("KEY_PASSWORD")
            }
        }
    }

    buildTypes {
        debug {
            isMinifyEnabled = false
            applicationIdSuffix = ".debug"
            versionNameSuffix = "-debug"
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
    }

    // Dual-mode flavors: compile separate Parent and Child .aab bundles
    // ./gradlew bundleParentRelease   or   ./gradlew bundleChildRelease
    flavorDimensions += "mode"
    productFlavors {
        create("parent") {
            dimension = "mode"
            applicationIdSuffix = ".parent"
            resValue("string", "app_name", "KidGuard Pro")
            buildConfigField("String", "APP_ROLE", "\"PARENT\"")
        }
        create("child") {
            dimension = "mode"
            applicationIdSuffix = ".child"
            resValue("string", "app_name", "KidGuard Pro Kids")
            buildConfigField("String", "APP_ROLE", "\"CHILD\"")
        }
    }

    // Optimized Android App Bundle (.aab) splits for Google Play delivery
    bundle {
        language { enableSplit = true }
        density { enableSplit = true }
        abi { enableSplit = true }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
        isCoreLibraryDesugaringEnabled = false
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }

    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}

dependencies {
    implementation(project(":core:common"))
    implementation(project(":core:firebase"))
    implementation(project(":core:webrtc"))
    implementation(project(":feature:pairing"))
    implementation(project(":feature:parent"))
    implementation(project(":feature:child"))
    implementation(project(":feature:billing"))

    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.navigation.compose)
    implementation(libs.androidx.lifecycle.runtime)
    implementation(libs.androidx.lifecycle.viewmodel)

    implementation(platform(libs.compose.bom))
    implementation(libs.compose.ui)
    implementation(libs.compose.material3)
    implementation(libs.compose.icons.extended)
    debugImplementation(libs.compose.ui.tooling.preview)

    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)
    implementation(libs.firebase.database)
    implementation(libs.firebase.firestore)
    implementation(libs.firebase.messaging)
    implementation(libs.firebase.crashlytics)

    implementation(libs.gms.location)
    implementation(libs.maps.compose)
    implementation(libs.camerax.core)
    implementation(libs.camerax.camera2)
    implementation(libs.camerax.lifecycle)
    implementation(libs.mlkit.barcode)
    implementation(libs.webrtc.android)
    implementation(libs.play.billing)
    implementation(libs.work.runtime)

    implementation(libs.hilt.android)
    implementation(libs.hilt.work)
    ksp(libs.hilt.compiler)
}
```

### `app/proguard-rules.pro`
```proguard
# ============================================================================
# ProGuard / R8 Rules for KidGuard Pro (com.kidguard.pro)
# Preserves Firebase serialization models, WebRTC JNI bindings, Play Billing,
# and Hilt/WorkManager entry points when isMinifyEnabled = true.
# ============================================================================

# Keep line numbers & source filenames for readable Crashlytics stack traces
-keepattributes SourceFile,LineNumberTable
-keepattributes *Annotation*,Signature,InnerClasses,EnclosingMethod
-renamesourcefileattribute SourceFile

# 1. Firebase Realtime Database & Firestore POJO/data classes
-keep class com.kidguard.pro.**.model.** { *; }
-keep class com.kidguard.pro.core.common.** { *; }
-keepclassmembers class com.kidguard.pro.** {
    @com.google.firebase.database.PropertyName <fields>;
    @com.google.firebase.database.PropertyName <methods>;
    @com.google.firebase.firestore.PropertyName <fields>;
    @com.google.firebase.firestore.PropertyName <methods>;
}
-keep class com.google.firebase.** { *; }
-dontwarn com.google.firebase.**

# 2. WebRTC (native JNI callbacks crash if obfuscated or stripped!)
-keep class org.webrtc.** { *; }
-keep interface org.webrtc.** { *; }
-keep class io.getstream.webrtc.** { *; }
-dontwarn org.webrtc.**

# 3. Google Play Billing Library v7
-keep class com.android.billingclient.api.** { *; }
-keep class com.google.android.gms.common.** { *; }
-keep class com.google.android.gms.location.** { *; }

# 4. CameraX & ML Kit Barcode Scanning
-keep class androidx.camera.** { *; }
-keep class com.google.mlkit.** { *; }
-dontwarn com.google.mlkit.**

# 5. Kotlin Coroutines & Serialization
-keepnames class kotlinx.coroutines.internal.MainDispatcherFactory {}
-keepnames class kotlinx.coroutines.CoroutineExceptionHandler {}
-dontwarn kotlinx.coroutines.**

# 6. Android Accessibility, Notification & WorkManager entry points
-keep public class * extends android.accessibilityservice.AccessibilityService
-keep public class * extends android.service.notification.NotificationListenerService
-keep public class * extends androidx.work.ListenableWorker {
    public <init>(android.content.Context, androidx.work.WorkerParameters);
}

# 7. Strip verbose debug logs in signed release .aab builds
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
    public static int i(...);
}
```

### `keystore.properties`
```properties
# NEVER commit this file to Git! Add keystore.properties & *.jks to .gitignore.
storeFile=../keystore/kidguardpro-release.jks
storePassword=REPLACE_WITH_STRONG_STORE_PASSWORD
keyAlias=kidguardpro_upload
keyPassword=REPLACE_WITH_STRONG_KEY_PASSWORD
```

### Keytool & Signed `.aab` Build Commands
```bash
# 1. Generate a secure 2048-bit RSA Upload Keystore (valid ~27 years)
mkdir -p keystore
keytool -genkeypair -v \
  -keystore keystore/kidguardpro-release.jks \
  -alias kidguardpro_upload \
  -keyalg RSA -keysize 2048 -validity 10000

# 2. (Optional) Print SHA-1 & SHA-256 fingerprints for Firebase Auth & Google Maps
keytool -list -v \
  -keystore keystore/kidguardpro-release.jks \
  -alias kidguardpro_upload

# 3. Verify keystore.properties exists in project root, then build signed .aab bundles:
./gradlew clean bundleParentRelease
./gradlew bundleChildRelease

# Output paths:
# app/build/outputs/bundle/parentRelease/app-parent-release.aab
# app/build/outputs/bundle/childRelease/app-child-release.aab

# 4. (Optional) Build universal APK locally for direct side-loading tests using bundletool:
bundletool build-apks \
  --bundle=app/build/outputs/bundle/parentRelease/app-parent-release.aab \
  --output=kidguardpro-parent.apks \
  --mode=universal \
  --ks=keystore/kidguardpro-release.jks \
  --ks-key-alias=kidguardpro_upload
```

### `.github/workflows/build-aab.yml`
```yaml
# .github/workflows/build-aab.yml
# Builds signed Parent & Child Android App Bundles (.aab) + test APKs in GitHub Cloud
# Required Repository Secrets:
#   KEYSTORE_BASE64     -> base64 -w0 keystore/kidguardpro-release.jks
#   KEYSTORE_PASSWORD   -> Your keystore password
#   KEY_ALIAS           -> kidguardpro_upload
#   KEY_PASSWORD        -> Your key password
#   GOOGLE_SERVICES_JSON-> Contents of app/google-services.json
#   MAPS_API_KEY        -> Restricted Google Maps SDK key

name: Build Signed AAB & APK (KidGuard Pro)

on:
  push:
    branches: [ "main" ]
    tags: [ "v*" ]
  workflow_dispatch:

jobs:
  build-release:
    runs-on: ubuntu-latest
    timeout-minutes: 25

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17 (Temurin)
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
          cache: gradle

      - name: Decode Firebase google-services.json
        env:
          GOOGLE_SERVICES_JSON: ${{ secrets.GOOGLE_SERVICES_JSON }}
        run: echo "$GOOGLE_SERVICES_JSON" > app/google-services.json

      - name: Configure Maps API key in local.properties
        env:
          MAPS_API_KEY: ${{ secrets.MAPS_API_KEY }}
        run: echo "MAPS_API_KEY=$MAPS_API_KEY" >> local.properties

      - name: Decode release upload keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: |
          mkdir -p keystore
          echo "$KEYSTORE_BASE64" | base64 --decode > keystore/release.jks

      - name: Grant execute permission to gradlew
        run: chmod +x gradlew

      - name: Build Signed Parent & Child .aab bundles
        env:
          KEYSTORE_PATH: ../keystore/release.jks
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: |
          ./gradlew bundleParentRelease bundleChildRelease --stacktrace --no-daemon

      - name: Upload Parent .aab artifact
        uses: actions/upload-artifact@v4
        with:
          name: kidguardpro-parent-release-aab
          path: app/build/outputs/bundle/parentRelease/*.aab
          retention-days: 30

      - name: Upload Child .aab artifact
        uses: actions/upload-artifact@v4
        with:
          name: kidguardpro-child-release-aab
          path: app/build/outputs/bundle/childRelease/*.aab
          retention-days: 30

      - name: Cleanup keystore from runner
        if: always()
        run: rm -f keystore/release.jks app/google-services.json
```

---

## 7. Step-by-Step Kotlin Starter Code

### Step 01: Pairing & Firebase Authentication

Email/Password auth plus atomic 6-digit binding code and QR pairing between Parent Dashboard and Child Companion.

- Generate codes with SecureRandom (never Random.nextInt) and enforce a 10-minute expiration timestamp.
- Use an atomic Firebase transaction when redeeming a code so two child devices cannot claim the same code.
- Store QR scan payload as a compact URI: safenest://pair?code=849201&fam=fam_92kX1p using CameraX + ML Kit Barcode Scanning.
- On Android 13+, request POST_NOTIFICATIONS right after login before linking the device.

#### `feature/pairing/src/main/kotlin/PairingRepository.kt`

```kotlin
package com.kidguard.pro.feature.pairing

import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.database.DataSnapshot
import com.google.firebase.database.DatabaseError
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.database.MutableData
import com.google.firebase.database.Transaction
import com.google.firebase.firestore.FieldValue
import com.google.firebase.firestore.FirebaseFirestore
import kotlinx.coroutines.tasks.await
import java.security.SecureRandom
import java.util.UUID
import javax.inject.Inject
import javax.inject.Singleton

data class PairingCode(
    val code: String = "",
    val familyId: String = "",
    val parentUid: String = "",
    val createdAt: Long = 0L,
    val expiresAt: Long = 0L,
    val used: Boolean = false
)

sealed interface PairResult {
    data class Linked(val familyId: String, val childDeviceId: String) : PairResult
    data class Error(val message: String) : PairResult
}

@Singleton
class PairingRepository @Inject constructor(
    private val auth: FirebaseAuth,
    private val rtdb: FirebaseDatabase,
    private val firestore: FirebaseFirestore
) {
    private val secureRandom = SecureRandom()

    /** Parent mode: Generates a unique 6-digit code valid for 10 minutes. */
    suspend fun generatePairingCode(familyId: String): Result<PairingCode> = runCatching {
        val parentUid = auth.currentUser?.uid
            ?: error("Parent must sign in before generating a code.")

        val code = "%06d".format(secureRandom.nextInt(1_000_000))
        val now = System.currentTimeMillis()
        val payload = PairingCode(
            code = code,
            familyId = familyId,
            parentUid = parentUid,
            createdAt = now,
            expiresAt = now + 10 * 60 * 1000L,
            used = false
        )

        rtdb.getReference("pairing_codes").child(code).setValue(payload).await()
        payload
    }

    /** Child mode: Redeems a 6-digit code atomically inside an RTDB transaction. */
    suspend fun linkChildDevice(rawCode: String, deviceName: String): PairResult {
        val code = rawCode.filter(Char::isDigit)
        if (code.length != 6) return PairResult.Error("Enter a valid 6-digit binding code.")

        val childUid = auth.currentUser?.uid
            ?: return PairResult.Error("Sign in (or anonymous child auth) required.")

        val codeRef = rtdb.getReference("pairing_codes").child(code)
        val snapshot = codeRef.get().await()
        val record = snapshot.getValue(PairingCode::class.java)
            ?: return PairResult.Error("Pairing code not found.")

        if (record.used) return PairResult.Error("This code has already been used.")
        if (System.currentTimeMillis() > record.expiresAt) {
            return PairResult.Error("This code has expired. Generate a new one on the parent phone.")
        }

        // Claim the code atomically to prevent race conditions
        var claimed = false
        val txDeferred = kotlinx.coroutines.CompletableDeferred<Boolean>()
        codeRef.runTransaction(object : Transaction.Handler {
            override fun doTransaction(current: MutableData): Transaction.Result {
                val isUsed = current.child("used").getValue(Boolean::class.java) ?: true
                if (isUsed) return Transaction.abort()
                current.child("used").value = true
                return Transaction.success(current)
            }

            override fun onComplete(error: DatabaseError?, committed: Boolean, snap: DataSnapshot?) {
                claimed = error == null && committed
                txDeferred.complete(claimed)
            }
        })

        if (!txDeferred.await()) return PairResult.Error("Could not claim code. Please retry.")

        val childDeviceId = "child_${UUID.randomUUID().toString().take(8)}"

        // Register child device in Firestore family record
        firestore.collection("families").document(record.familyId).update(
            mapOf(
                "memberUids" to FieldValue.arrayUnion(childUid),
                "devices.$childDeviceId" to mapOf(
                    "deviceId" to childDeviceId,
                    "ownerUid" to childUid,
                    "displayName" to deviceName,
                    "role" to "CHILD",
                    "androidSdk" to android.os.Build.VERSION.SDK_INT,
                    "pairedAt" to FieldValue.serverTimestamp()
                )
            )
        ).await()

        // Seed initial RTDB presence node for low-latency status updates
        rtdb.getReference("device_status").child(childDeviceId).setValue(
            mapOf(
                "familyId" to record.familyId,
                "childUid" to childUid,
                "online" to true,
                "lastSeenAt" to System.currentTimeMillis()
            )
        ).await()

        return PairResult.Linked(record.familyId, childDeviceId)
    }

    /** Encodes a compact QR payload to display in Parent Dashboard using ZXing. */
    fun buildQrPayload(pairingCode: PairingCode): String =
        "kidguardpro://pair?code=${pairingCode.code}&fam=${pairingCode.familyId}"
}
```

#### `feature/pairing/src/main/kotlin/ChildPairingScreen.kt`

```kotlin
package com.kidguard.pro.feature.pairing

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp

@Composable
fun ChildPairingScreen(
    isLoading: Boolean,
    errorMessage: String?,
    onSubmitCode: (String) -> Unit,
    onOpenQrScanner: () -> Unit
) {
    var code by remember { mutableStateOf("") }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Link to Parent Device",
            style = MaterialTheme.typography.headlineSmall,
            fontWeight = FontWeight.SemiBold
        )
        Spacer(Modifier.height(8.dp))
        Text(
            text = "Enter the 6-digit code shown inside KidGuard Pro on your parent phone, or scan its QR code.",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
        Spacer(Modifier.height(24.dp))

        OutlinedTextField(
            value = code,
            onValueChange = { input ->
                code = input.filter(Char::isDigit).take(6)
            },
            label = { Text("6-digit binding code") },
            singleLine = true,
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.NumberPassword),
            modifier = Modifier.fillMaxWidth()
        )

        if (errorMessage != null) {
            Spacer(Modifier.height(8.dp))
            Text(
                text = errorMessage,
                color = MaterialTheme.colorScheme.error,
                style = MaterialTheme.typography.bodySmall
            )
        }

        Spacer(Modifier.height(20.dp))
        Button(
            onClick = { onSubmitCode(code) },
            enabled = code.length == 6 && !isLoading,
            modifier = Modifier.fillMaxWidth().height(50.dp)
        ) {
            if (isLoading) {
                CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp)
            } else {
                Text("Link This Device")
            }
        }

        Spacer(Modifier.height(12.dp))
        OutlinedButton(
            onClick = onOpenQrScanner,
            modifier = Modifier.fillMaxWidth().height(50.dp)
        ) {
            Text("Scan QR Code Instead")
        }
    }
}
```

### Step 02: Foreground Stability Service (API 34+)

Resilient background service managing location, battery monitoring, remote command listening, and API 34+ typed foreground service transitions.

- On Android 14 (API 34+), startForeground() must declare an exact bitmask matching permissions already granted by the user.
- Never pass FOREGROUND_SERVICE_TYPE_CAMERA or MICROPHONE unless the user already granted CAMERA/RECORD_AUDIO runtime permissions.
- Android 15 (API 35+) blocks launching mediaProjection or dataSync FGS directly from BOOT_COMPLETED — use WorkManager to re-arm geofences safely.
- Keep notification channels low-importance for steady monitoring and high-importance for geofence/SOS alerts.

#### `feature/child/service/src/main/kotlin/GuardianForegroundService.kt`

```kotlin
package com.kidguard.pro.feature.child.service

import android.Manifest
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.content.pm.ServiceInfo
import android.os.Build
import android.os.IBinder
import androidx.core.app.NotificationCompat
import androidx.core.app.ServiceCompat
import androidx.core.content.ContextCompat
import com.kidguard.pro.feature.child.location.LocationTrackingManager
import dagger.hilt.android.AndroidEntryPoint
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.launch
import javax.inject.Inject

@AndroidEntryPoint
class GuardianForegroundService : Service() {

    @Inject lateinit var locationTracker: LocationTrackingManager

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onCreate() {
        super.onCreate()
        createNotificationChannels()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val childDeviceId = intent?.getStringExtra(EXTRA_DEVICE_ID) ?: return START_NOT_STICKY

        // 1. Always promote to Foreground within 5 seconds of startForegroundService()
        promoteWithSafeServiceTypes(
            contentText = "KidGuard Pro protection is active"
        )

        // 2. Start high-efficiency location updates only if permission is granted
        if (hasLocationPermission()) {
            serviceScope.launch {
                locationTracker.startUpdates(childDeviceId)
            }
        }

        return START_STICKY
    }

    /**
     * API 34+ strictly checks that every declared foregroundServiceType has
     * its corresponding runtime permission granted BEFORE calling startForeground().
     */
    private fun promoteWithSafeServiceTypes(contentText: String) {
        val notification = buildMonitoringNotification(contentText)

        val fgsType = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
            var types = ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
            if (hasLocationPermission()) {
                types = types or ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION
            }
            types
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION
        } else {
            0
        }

        ServiceCompat.startForeground(this, NOTIFICATION_ID, notification, fgsType)
    }

    private fun buildMonitoringNotification(text: String): Notification =
        NotificationCompat.Builder(this, CHANNEL_MONITORING)
            .setContentTitle("KidGuard Pro Companion")
            .setContentText(text)
            .setSmallIcon(android.R.drawable.ic_menu_mylocation)
            .setOngoing(true)
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .setCategory(NotificationCompat.CATEGORY_SERVICE)
            .build()

    private fun hasLocationPermission(): Boolean {
        val fine = ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
        return fine == PackageManager.PERMISSION_GRANTED
    }

    private fun createNotificationChannels() {
        val manager = getSystemService(NotificationManager::class.java)
        manager.createNotificationChannel(
            NotificationChannel(
                CHANNEL_MONITORING,
                "Background Safety Protection",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "Persistent status while location and rules are synced."
            }
        )
        manager.createNotificationChannel(
            NotificationChannel(
                CHANNEL_ALERTS,
                "Geofence & Safety Alerts",
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "Instant notifications for safe zone enter/exit events."
            }
        )
    }

    override fun onDestroy() {
        locationTracker.stopUpdates()
        serviceScope.cancel()
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null

    companion object {
        const val CHANNEL_MONITORING = "guardian_monitoring"
        const val CHANNEL_ALERTS = "geofence_alerts"
        private const val NOTIFICATION_ID = 1001
        const val EXTRA_DEVICE_ID = "extra_child_device_id"

        fun start(context: Context, childDeviceId: String) {
            val intent = Intent(context, GuardianForegroundService::class.java)
                .putExtra(EXTRA_DEVICE_ID, childDeviceId)
            ContextCompat.startForegroundService(context, intent)
        }
    }
}
```

#### `feature/child/service/src/main/kotlin/BootCompletedReceiver.kt`

```kotlin
package com.kidguard.pro.feature.child.service

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.WorkManager

class BootCompletedReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val action = intent.action ?: return
        if (action == Intent.ACTION_BOOT_COMPLETED || action == Intent.ACTION_MY_PACKAGE_REPLACED) {
            // API 35 forbids starting dataSync/mediaProjection FGS directly from BOOT_COMPLETED.
            // Schedule a resilient WorkManager job to re-register geofences and sync device state.
            val restoreRequest = OneTimeWorkRequestBuilder<RestoreMonitoringWorker>().build()
            WorkManager.getInstance(context).enqueue(restoreRequest)
        }
    }
}
```

#### `feature/child/service/src/main/kotlin/RestoreMonitoringWorker.kt`

```kotlin
package com.kidguard.pro.feature.child.service

import android.content.Context
import androidx.hilt.work.HiltWorker
import androidx.work.CoroutineWorker
import androidx.work.WorkerParameters
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.firestore.FirebaseFirestore
import com.kidguard.pro.feature.child.location.LocationTrackingManager
import com.kidguard.pro.feature.child.location.SafeZone
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject
import kotlinx.coroutines.tasks.await

@HiltWorker
class RestoreMonitoringWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted workerParams: WorkerParameters,
    private val locationTracker: LocationTrackingManager,
    private val firestore: FirebaseFirestore,
    private val rtdb: FirebaseDatabase
) : CoroutineWorker(appContext, workerParams) {

    override suspend fun doWork(): Result = runCatching {
        val prefs = applicationContext.getSharedPreferences("guardian_prefs", Context.MODE_PRIVATE)
        val familyId = prefs.getString("family_id", null) ?: return Result.success()
        val deviceId = prefs.getString("child_device_id", null) ?: return Result.success()

        // 1. Update presence timestamp immediately after reboot
        rtdb.getReference("device_status")
            .child(deviceId)
            .updateChildren(
                mapOf(
                    "online" to true,
                    "lastSeenAt" to System.currentTimeMillis()
                )
            ).await()

        // 2. Reload active geofences from Firestore and re-register with Play Services
        val zonesSnap = firestore.collection("families")
            .document(familyId)
            .collection("geofences")
            .whereEqualTo("active", true)
            .get()
            .await()

        val zones = zonesSnap.documents.mapNotNull { doc ->
            val lat = doc.getDouble("lat") ?: return@mapNotNull null
            val lng = doc.getDouble("lng") ?: return@mapNotNull null
            val radius = (doc.getDouble("radiusMeters") ?: 150.0).toFloat()
            SafeZone(
                id = doc.id,
                name = doc.getString("name") ?: "Safe Zone",
                lat = lat,
                lng = lng,
                radiusMeters = radius
            )
        }

        if (zones.isNotEmpty()) {
            locationTracker.registerSafeZones(zones, deviceId)
        }

        Result.success()
    }.getOrElse {
        Result.retry()
    }
}
```

### Step 03: Live Location Tracking & Geofencing

FusedLocationProviderClient real-time sync to Firebase RTDB plus GeofencingClient safe zones with FCM alert triggers.

- Request ACCESS_FINE_LOCATION first; only trigger ACCESS_BACKGROUND_LOCATION after an explicit disclosure screen.
- Use Priority.PRIORITY_BALANCED_POWER_ACCURACY normally and switch to HIGH_ACCURACY when parent opens the live map.
- Always pass PendingIntent.FLAG_MUTABLE on Android 12+ (API 31+) when registering GeofencingClient PendingIntents so the system can attach transition extras.

#### `feature/child/location/src/main/kotlin/LocationTrackingManager.kt`

```kotlin
package com.kidguard.pro.feature.child.location

import android.annotation.SuppressLint
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Looper
import com.google.android.gms.location.*
import com.google.firebase.database.FirebaseDatabase
import dagger.hilt.android.qualifiers.ApplicationContext
import javax.inject.Inject
import javax.inject.Singleton

data class SafeZone(
    val id: String,
    val name: String,
    val lat: Double,
    val lng: Double,
    val radiusMeters: Float
)

@Singleton
class LocationTrackingManager @Inject constructor(
    @ApplicationContext private val context: Context,
    private val rtdb: FirebaseDatabase
) {
    private val fusedClient = LocationServices.getFusedLocationProviderClient(context)
    private val geofencingClient = LocationServices.getGeofencingClient(context)
    private var activeCallback: LocationCallback? = null

    @SuppressLint("MissingPermission")
    fun startUpdates(childDeviceId: String, highAccuracy: Boolean = false) {
        stopUpdates()

        val request = LocationRequest.Builder(
            if (highAccuracy) Priority.PRIORITY_HIGH_ACCURACY
            else Priority.PRIORITY_BALANCED_POWER_ACCURACY,
            if (highAccuracy) 5_000L else 30_000L
        )
            .setMinUpdateDistanceMeters(if (highAccuracy) 5f else 25f)
            .setWaitForAccurateLocation(false)
            .build()

        activeCallback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                val loc = result.lastLocation ?: return
                val payload = mapOf(
                    "lat" to loc.latitude,
                    "lng" to loc.longitude,
                    "accuracyMeters" to loc.accuracy,
                    "speedMps" to loc.speed,
                    "bearing" to loc.bearing,
                    "provider" to (loc.provider ?: "fused"),
                    "timestamp" to System.currentTimeMillis()
                )
                rtdb.getReference("device_status")
                    .child(childDeviceId)
                    .child("location")
                    .updateChildren(payload)
            }
        }

        fusedClient.requestLocationUpdates(
            request,
            activeCallback!!,
            Looper.getMainLooper()
        )
    }

    @SuppressLint("MissingPermission")
    fun registerSafeZones(zones: List<SafeZone>, childDeviceId: String) {
        if (zones.isEmpty()) return

        val geofences = zones.map { zone ->
            Geofence.Builder()
                .setRequestId("${childDeviceId}:${zone.id}")
                .setCircularRegion(zone.lat, zone.lng, zone.radiusMeters)
                .setExpirationDuration(Geofence.NEVER_EXPIRE)
                .setTransitionTypes(
                    Geofence.GEOFENCE_TRANSITION_ENTER or Geofence.GEOFENCE_TRANSITION_EXIT
                )
                .setLoiteringDelay(60_000)
                .build()
        }

        val geofenceRequest = GeofencingRequest.Builder()
            .setInitialTrigger(GeofencingRequest.INITIAL_TRIGGER_ENTER)
            .addGeofences(geofences)
            .build()

        // FLAG_MUTABLE is required on API 31+ so Play Services can populate transition extras
        val flags = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE
        } else {
            PendingIntent.FLAG_UPDATE_CURRENT
        }

        val pendingIntent = PendingIntent.getBroadcast(
            context,
            401,
            Intent(context, GeofenceBroadcastReceiver::class.java),
            flags
        )

        geofencingClient.removeGeofences(pendingIntent).addOnCompleteListener {
            geofencingClient.addGeofences(geofenceRequest, pendingIntent)
        }
    }

    fun stopUpdates() {
        activeCallback?.let { fusedClient.removeLocationUpdates(it) }
        activeCallback = null
    }
}
```

#### `feature/child/location/src/main/kotlin/GeofenceBroadcastReceiver.kt`

```kotlin
package com.kidguard.pro.feature.child.location

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import com.google.android.gms.location.Geofence
import com.google.android.gms.location.GeofencingEvent
import com.google.firebase.firestore.FieldValue
import com.google.firebase.firestore.FirebaseFirestore

class GeofenceBroadcastReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val event = GeofencingEvent.fromIntent(intent) ?: return
        if (event.hasError()) return

        val transitionType = when (event.geofenceTransition) {
            Geofence.GEOFENCE_TRANSITION_ENTER -> "ENTER"
            Geofence.GEOFENCE_TRANSITION_EXIT -> "EXIT"
            else -> return
        }

        val triggeringLocation = event.triggeringLocation
        val prefs = context.getSharedPreferences("guardian_prefs", Context.MODE_PRIVATE)
        val familyId = prefs.getString("family_id", null) ?: return

        val firestore = FirebaseFirestore.getInstance()
        event.triggeringGeofences?.forEach { geofence ->
            val parts = geofence.requestId.split(":")
            val deviceId = parts.getOrNull(0) ?: return@forEach
            val zoneId = parts.getOrNull(1) ?: return@forEach

            // Writing to geofenceEvents triggers a Firebase Cloud Function that sends
            // a high-priority FCM push notification to every Parent FCM token in this family.
            firestore.collection("families")
                .document(familyId)
                .collection("geofenceEvents")
                .add(
                    mapOf(
                        "deviceId" to deviceId,
                        "zoneId" to zoneId,
                        "transition" to transitionType,
                        "lat" to triggeringLocation?.latitude,
                        "lng" to triggeringLocation?.longitude,
                        "occurredAt" to FieldValue.serverTimestamp()
                    )
                )
        }
    }
}
```

### Step 04: Live Screen Mirroring (MediaProjection + WebRTC)

Captures child screen frames using Android MediaProjection API inside a dedicated foreground service and streams via WebRTC peer connection.

- Android 14+ forbids reusing a cached MediaProjection consent Intent — always request a fresh consent token per session.
- Call startForeground() with FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION BEFORE invoking getMediaProjection(resultCode, data).
- Use TURN relay servers (e.g. coturn) in addition to STUN so streaming succeeds across strict mobile carrier NATs.

#### `feature/child/mirroring/src/main/kotlin/ScreenCaptureService.kt`

```kotlin
package com.kidguard.pro.feature.child.mirroring

import android.app.Activity
import android.app.Service
import android.content.Intent
import android.content.pm.ServiceInfo
import android.media.projection.MediaProjection
import android.os.Build
import android.os.IBinder
import androidx.core.app.NotificationCompat
import androidx.core.app.ServiceCompat
import com.kidguard.pro.core.webrtc.WebRtcSignalingClient
import com.kidguard.pro.feature.child.service.GuardianForegroundService
import org.webrtc.*

class ScreenCaptureService : Service() {

    private var peerConnectionFactory: PeerConnectionFactory? = null
    private var videoCapturer: VideoCapturer? = null
    private var peerConnection: PeerConnection? = null
    private var signalingClient: WebRtcSignalingClient? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val resultCode = intent?.getIntExtra(EXTRA_RESULT_CODE, Activity.RESULT_CANCELED)
            ?: return START_NOT_STICKY
        val data = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            intent.getParcelableExtra(EXTRA_PROJECTION_DATA, Intent::class.java)
        } else {
            @Suppress("DEPRECATION")
            intent.getParcelableExtra(EXTRA_PROJECTION_DATA)
        } ?: return START_NOT_STICKY

        val sessionId = intent.getStringExtra(EXTRA_SESSION_ID) ?: return START_NOT_STICKY

        // REQUIRED API 34+: startForeground MUST run before getMediaProjection()
        val notification = NotificationCompat.Builder(this, GuardianForegroundService.CHANNEL_MONITORING)
            .setContentTitle("Screen sharing active")
            .setContentText("Your screen is being viewed by your parent in KidGuard Pro.")
            .setSmallIcon(android.R.drawable.presence_video_online)
            .setOngoing(true)
            .build()

        val fgsType = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION
        } else 0

        ServiceCompat.startForeground(this, 2002, notification, fgsType)
        startWebRtcScreenStream(resultCode, data, sessionId)

        return START_NOT_STICKY
    }

    private fun startWebRtcScreenStream(resultCode: Int, data: Intent, sessionId: String) {
        val eglBase = EglBase.create()
        val factoryOptions = PeerConnectionFactory.Options()
        peerConnectionFactory = PeerConnectionFactory.builder()
            .setOptions(factoryOptions)
            .setVideoEncoderFactory(DefaultVideoEncoderFactory(eglBase.eglBaseContext, true, true))
            .setVideoDecoderFactory(DefaultVideoDecoderFactory(eglBase.eglBaseContext))
            .createPeerConnectionFactory()

        videoCapturer = ScreenCapturerAndroid(data, object : MediaProjection.Callback() {
            override fun onStop() {
                stopSelf()
            }
        })

        val surfaceHelper = SurfaceTextureHelper.create("ScreenCaptureThread", eglBase.eglBaseContext)
        val videoSource = peerConnectionFactory!!.createVideoSource(videoCapturer!!.isScreencast)
        videoCapturer!!.initialize(surfaceHelper, this, videoSource.capturerObserver)
        videoCapturer!!.startCapture(720, 1280, 15) // Battery-friendly 720p @ 15fps

        val videoTrack = peerConnectionFactory!!.createVideoTrack("CHILD_SCREEN", videoSource)
        signalingClient = WebRtcSignalingClient(sessionId)
        peerConnection = signalingClient?.createAndSendOffer(
            factory = peerConnectionFactory!!,
            videoTrack = videoTrack,
            audioTrack = null
        )
    }

    override fun onDestroy() {
        runCatching { videoCapturer?.stopCapture() }
        videoCapturer?.dispose()
        peerConnection?.close()
        signalingClient?.cleanup()
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null

    companion object {
        const val EXTRA_RESULT_CODE = "result_code"
        const val EXTRA_PROJECTION_DATA = "projection_data"
        const val EXTRA_SESSION_ID = "session_id"
    }
}
```

#### `core/webrtc/src/main/kotlin/WebRtcSignalingClient.kt`

```kotlin
package com.kidguard.pro.core.webrtc

import com.google.firebase.database.ChildEventListener
import com.google.firebase.database.DataSnapshot
import com.google.firebase.database.DatabaseError
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.database.ValueEventListener
import org.webrtc.*

class WebRtcSignalingClient(private val sessionId: String) {
    private val sessionRef = FirebaseDatabase.getInstance()
        .getReference("webrtc_signaling")
        .child(sessionId)

    private var answerListener: ValueEventListener? = null
    private var iceListener: ChildEventListener? = null

    fun createAndSendOffer(
        factory: PeerConnectionFactory,
        videoTrack: VideoTrack?,
        audioTrack: AudioTrack?
    ): PeerConnection? {
        val iceServers = listOf(
            PeerConnection.IceServer.builder("stun:stun.l.google.com:19302").createIceServer(),
            // Replace with your production coturn relay server credentials
            PeerConnection.IceServer.builder("turn:turn.yourdomain.com:3478")
                .setUsername("turn_user")
                .setPassword("turn_secret")
                .createIceServer()
        )

        val config = PeerConnection.RTCConfiguration(iceServers).apply {
            sdpSemantics = PeerConnection.SdpSemantics.UNIFIED_PLAN
            continualGatheringPolicy = PeerConnection.ContinualGatheringPolicy.GATHER_CONTINUALLY
        }

        val pc = factory.createPeerConnection(config, object : PeerConnection.Observer {
            override fun onIceCandidate(candidate: IceCandidate) {
                sessionRef.child("iceCandidates/fromChild").push().setValue(
                    mapOf(
                        "sdpMid" to candidate.sdpMid,
                        "sdpMLineIndex" to candidate.sdpMLineIndex,
                        "candidate" to candidate.sdp
                    )
                )
            }
            override fun onIceConnectionChange(state: PeerConnection.IceConnectionState?) {
                sessionRef.child("state").setValue(state?.name ?: "UNKNOWN")
            }
            override fun onSignalingChange(state: PeerConnection.SignalingState?) = Unit
            override fun onIceConnectionReceivingChange(receiving: Boolean) = Unit
            override fun onIceGatheringChange(state: PeerConnection.IceGatheringState?) = Unit
            override fun onIceCandidatesRemoved(candidates: Array<out IceCandidate>?) = Unit
            override fun onAddStream(stream: MediaStream?) = Unit
            override fun onRemoveStream(stream: MediaStream?) = Unit
            override fun onDataChannel(channel: DataChannel?) = Unit
            override fun onRenegotiationNeeded() = Unit
        }) ?: return null

        videoTrack?.let { pc.addTrack(it, listOf("child_stream")) }
        audioTrack?.let { pc.addTrack(it, listOf("child_stream")) }

        // Listen for remote SDP Answer and trickle ICE candidates from Parent
        observeRemoteAnswer(pc)
        observeRemoteIceCandidates(pc, node = "fromParent")

        pc.createOffer(object : SdpObserver by EmptySdpObserver {
            override fun onCreateSuccess(desc: SessionDescription) {
                pc.setLocalDescription(EmptySdpObserver, desc)
                sessionRef.child("offer").setValue(
                    mapOf("type" to "offer", "sdp" to desc.description)
                )
            }
        }, MediaConstraints())

        return pc
    }

    private fun observeRemoteAnswer(pc: PeerConnection) {
        answerListener = object : ValueEventListener {
            override fun onDataChange(snapshot: DataSnapshot) {
                val sdp = snapshot.child("sdp").getValue(String::class.java) ?: return
                if (pc.remoteDescription != null) return
                val remoteDesc = SessionDescription(SessionDescription.Type.ANSWER, sdp)
                pc.setRemoteDescription(EmptySdpObserver, remoteDesc)
            }
            override fun onCancelled(error: DatabaseError) = Unit
        }
        sessionRef.child("answer").addValueEventListener(answerListener!!)
    }

    private fun observeRemoteIceCandidates(pc: PeerConnection, node: String) {
        iceListener = object : ChildEventListener {
            override fun onChildAdded(snapshot: DataSnapshot, previousChildName: String?) {
                val sdpMid = snapshot.child("sdpMid").getValue(String::class.java) ?: return
                val idx = snapshot.child("sdpMLineIndex").getValue(Int::class.java) ?: return
                val candidate = snapshot.child("candidate").getValue(String::class.java) ?: return
                pc.addIceCandidate(IceCandidate(sdpMid, idx, candidate))
            }
            override fun onChildChanged(snapshot: DataSnapshot, prev: String?) = Unit
            override fun onChildRemoved(snapshot: DataSnapshot) = Unit
            override fun onChildMoved(snapshot: DataSnapshot, prev: String?) = Unit
            override fun onCancelled(error: DatabaseError) = Unit
        }
        sessionRef.child("iceCandidates").child(node).addChildEventListener(iceListener!!)
    }

    fun cleanup() {
        answerListener?.let { sessionRef.child("answer").removeEventListener(it) }
        iceListener?.let { sessionRef.child("iceCandidates/fromParent").removeEventListener(it) }
        sessionRef.child("state").setValue("CLOSED")
    }

    private object EmptySdpObserver : SdpObserver {
        override fun onCreateSuccess(desc: SessionDescription?) = Unit
        override fun onSetSuccess() = Unit
        override fun onCreateFailure(error: String?) = Unit
        override fun onSetFailure(error: String?) = Unit
    }
}
```

### Step 05: Remote Camera & One-Way Audio

Secure Firebase signaling triggers CameraX front/rear capture or AudioRecord microphone streaming over WebRTC.

- Always respect Android 12+ hardware privacy indicators (green camera / mic dot) — never attempt to bypass system indicators.
- Android 14+ prevents starting camera/microphone foreground services from pure background unless triggered via an active visible workflow or approved exemption.
- Set explicit session timeouts (e.g. 5 minutes max) to protect child battery life and mobile data.

#### `feature/child/media/src/main/kotlin/RemoteMediaController.kt`

```kotlin
package com.kidguard.pro.feature.child.media

import android.content.Context
import com.google.firebase.database.DataSnapshot
import com.google.firebase.database.DatabaseError
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.database.ValueEventListener
import org.webrtc.*

class RemoteMediaController(
    private val context: Context,
    private val childDeviceId: String,
    private val factory: PeerConnectionFactory,
    private val eglContext: EglBase.Context
) {
    private val commandRef = FirebaseDatabase.getInstance()
        .getReference("remote_commands")
        .child(childDeviceId)

    private var activeCapturer: CameraVideoCapturer? = null
    private var listener: ValueEventListener? = null

    fun observeParentCommands(
        onStartVideo: (VideoTrack, AudioTrack?) -> Unit,
        onStop: () -> Unit
    ) {
        listener = object : ValueEventListener {
            override fun onDataChange(snapshot: DataSnapshot) {
                val type = snapshot.child("type").getValue(String::class.java) ?: return
                val expiresAt = snapshot.child("expiresAt").getValue(Long::class.java) ?: 0L
                if (System.currentTimeMillis() > expiresAt) return

                when (type) {
                    "START_CAMERA_REAR" -> {
                        val video = createCameraTrack(frontFacing = false)
                        val audio = createOneWayAudioTrack()
                        if (video != null) onStartVideo(video, audio)
                    }
                    "START_CAMERA_FRONT" -> {
                        val video = createCameraTrack(frontFacing = true)
                        val audio = createOneWayAudioTrack()
                        if (video != null) onStartVideo(video, audio)
                    }
                    "START_ONE_WAY_AUDIO" -> {
                        val audio = createOneWayAudioTrack()
                        // Audio-only peer connection (no video track attached)
                        if (audio != null) commandRef.child("status").setValue("ACTIVE_AUDIO")
                    }
                    "STOP_REMOTE_STREAM" -> {
                        stopAll()
                        onStop()
                    }
                }
            }

            override fun onCancelled(error: DatabaseError) = Unit
        }
        commandRef.addValueEventListener(listener!!)
    }

    private fun createCameraTrack(frontFacing: Boolean): VideoTrack? {
        val enumerator = Camera2Enumerator(context)
        val deviceName = enumerator.deviceNames.firstOrNull { name ->
            if (frontFacing) enumerator.isFrontFacing(name) else enumerator.isBackFacing(name)
        } ?: return null

        val capturer = enumerator.createCapturer(deviceName, null) ?: return null
        activeCapturer = capturer

        val surfaceHelper = SurfaceTextureHelper.create("RemoteCamThread", eglContext)
        val source = factory.createVideoSource(false)
        capturer.initialize(surfaceHelper, context, source.capturerObserver)
        capturer.startCapture(640, 480, 15)
        return factory.createVideoTrack("CHILD_CAM", source)
    }

    private fun createOneWayAudioTrack(): AudioTrack? {
        val constraints = MediaConstraints().apply {
            mandatory.add(MediaConstraints.KeyValuePair("googEchoCancellation", "true"))
            mandatory.add(MediaConstraints.KeyValuePair("googNoiseSuppression", "true"))
        }
        val audioSource = factory.createAudioSource(constraints)
        return factory.createAudioTrack("CHILD_MIC", audioSource)
    }

    fun stopAll() {
        runCatching { activeCapturer?.stopCapture() }
        activeCapturer?.dispose()
        activeCapturer = null
        listener?.let { commandRef.removeEventListener(it) }
    }
}
```

### Step 06: App Blocking, Usage Limits & Battery Sync

Tracks daily screen time with UsageStatsManager, enforces blocks and bedtime schedules via AccessibilityService, and syncs live battery metrics.

- UsageStatsManager.queryUsageStats() requires the user to toggle Usage Access in system Settings.
- AccessibilityService must include a prominent disclosure screen describing why window events are observed before enabling.
- Register ACTION_BATTERY_CHANGED dynamically in your Foreground Service (it cannot be declared statically in the Manifest).

#### `feature/child/blocker/src/main/kotlin/AppBlockerAccessibilityService.kt`

```kotlin
package com.kidguard.pro.feature.child.blocker

import android.accessibilityservice.AccessibilityService
import android.content.Intent
import android.view.accessibility.AccessibilityEvent
import com.google.firebase.database.DataSnapshot
import com.google.firebase.database.DatabaseError
import com.google.firebase.database.FirebaseDatabase
import com.google.firebase.database.ValueEventListener
import java.time.LocalTime

class AppBlockerAccessibilityService : AccessibilityService() {

    private val blockedPackages = mutableSetOf<String>()
    private var bedtimeEnabled = false
    private var bedtimeStart = LocalTime.of(21, 30)
    private var bedtimeEnd = LocalTime.of(6, 30)
    private var rulesListener: ValueEventListener? = null

    private val systemAllowList = setOf(
        "com.android.systemui",
        "com.android.settings",
        "com.google.android.dialer" // Always allow emergency phone calls
    )

    override fun onServiceConnected() {
        super.onServiceConnected()
        val deviceId = getSharedPreferences("guardian_prefs", MODE_PRIVATE)
            .getString("child_device_id", null) ?: return

        rulesListener = object : ValueEventListener {
            override fun onDataChange(snapshot: DataSnapshot) {
                blockedPackages.clear()
                snapshot.child("blockedPackages").children.forEach { child ->
                    if (child.getValue(Boolean::class.java) == true) {
                        // RTDB keys disallow dots, so restore package separators
                        blockedPackages.add(child.key?.replace('_', '.') ?: return@forEach)
                    }
                }
                bedtimeEnabled = snapshot.child("bedtimeEnabled").getValue(Boolean::class.java) ?: false
                snapshot.child("bedtimeStart").getValue(String::class.java)?.let {
                    bedtimeStart = LocalTime.parse(it)
                }
                snapshot.child("bedtimeEnd").getValue(String::class.java)?.let {
                    bedtimeEnd = LocalTime.parse(it)
                }
            }

            override fun onCancelled(error: DatabaseError) = Unit
        }

        FirebaseDatabase.getInstance()
            .getReference("active_rules_sync")
            .child(deviceId)
            .addValueEventListener(rulesListener!!)
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        if (event?.eventType != AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED) return
        val pkg = event.packageName?.toString() ?: return

        if (pkg == packageName || pkg in systemAllowList) return

        val shouldBlockForBedtime = bedtimeEnabled && isWithinBedtimeWindow(LocalTime.now())
        val shouldBlockApp = pkg in blockedPackages

        if (shouldBlockForBedtime || shouldBlockApp) {
            val reason = if (shouldBlockForBedtime) "BEDTIME" else "BLOCKED_APP"
            val lockIntent = Intent(this, AppBlockedLockActivity::class.java).apply {
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP)
                putExtra("blocked_package", pkg)
                putExtra("block_reason", reason)
            }
            startActivity(lockIntent)
        }
    }

    private fun isWithinBedtimeWindow(now: LocalTime): Boolean {
        return if (bedtimeStart.isAfter(bedtimeEnd)) {
            // Overnight window e.g. 21:30 -> 06:30
            now >= bedtimeStart || now <= bedtimeEnd
        } else {
            now in bedtimeStart..bedtimeEnd
        }
    }

    override fun onInterrupt() = Unit
}
```

#### `feature/child/blocker/src/main/kotlin/UsageAndBatteryMonitor.kt`

```kotlin
package com.kidguard.pro.feature.child.blocker

import android.app.usage.UsageStatsManager
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.os.BatteryManager
import com.google.firebase.database.FirebaseDatabase
import java.util.Calendar

data class AppUsageRecord(
    val packageName: String,
    val minutesToday: Long
)

class UsageAndBatteryMonitor(private val context: Context) {

    fun getTodayAppUsage(): List<AppUsageRecord> {
        val manager = context.getSystemService(Context.USAGE_STATS_SERVICE) as UsageStatsManager
        val cal = Calendar.getInstance().apply {
            set(Calendar.HOUR_OF_DAY, 0)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
        }

        val stats = manager.queryUsageStats(
            UsageStatsManager.INTERVAL_DAILY,
            cal.timeInMillis,
            System.currentTimeMillis()
        ) ?: return emptyList()

        return stats
            .filter { it.totalTimeInForeground >= 60_000L } // Ignore <1 min background blips
            .sortedByDescending { it.totalTimeInForeground }
            .map { stat ->
                AppUsageRecord(
                    packageName = stat.packageName,
                    minutesToday = stat.totalTimeInForeground / 60_000L
                )
            }
    }

    fun registerBatterySync(childDeviceId: String): BroadcastReceiver {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(ctx: Context, intent: Intent) {
                val level = intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1)
                val scale = intent.getIntExtra(BatteryManager.EXTRA_SCALE, 100)
                val status = intent.getIntExtra(BatteryManager.EXTRA_STATUS, -1)
                val tempTenths = intent.getIntExtra(BatteryManager.EXTRA_TEMPERATURE, 0)

                val pct = if (level >= 0 && scale > 0) (level * 100) / scale else 0
                val isCharging = status == BatteryManager.BATTERY_STATUS_CHARGING ||
                    status == BatteryManager.BATTERY_STATUS_FULL

                FirebaseDatabase.getInstance()
                    .getReference("device_status")
                    .child(childDeviceId)
                    .child("battery")
                    .setValue(
                        mapOf(
                            "level" to pct,
                            "isCharging" to isCharging,
                            "temperatureC" to tempTenths / 10.0,
                            "updatedAt" to System.currentTimeMillis()
                        )
                    )
            }
        }
        context.registerReceiver(receiver, IntentFilter(Intent.ACTION_BATTERY_CHANGED))
        return receiver
    }
}
```

#### `feature/child/blocker/src/main/kotlin/AppBlockedLockActivity.kt`

```kotlin
package com.kidguard.pro.feature.child.blocker

import android.content.Intent
import android.net.Uri
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.OnBackPressedCallback
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Bedtime
import androidx.compose.material.icons.rounded.Lock
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp

class AppBlockedLockActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Prevent dismissing the lock screen using the hardware/gesture Back button
        onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
            override fun handleOnBackPressed() {
                navigateHome()
            }
        })

        val blockedPackage = intent.getStringExtra("blocked_package").orEmpty()
        val reason = intent.getStringExtra("block_reason") ?: "BLOCKED_APP"

        setContent {
            MaterialTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    BlockedScreen(
                        isBedtime = reason == "BEDTIME",
                        blockedPackage = blockedPackage,
                        onGoHome = ::navigateHome,
                        onEmergencyCall = {
                            startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:")))
                        }
                    )
                }
            }
        }
    }

    private fun navigateHome() {
        val homeIntent = Intent(Intent.ACTION_MAIN).apply {
            addCategory(Intent.CATEGORY_HOME)
            flags = Intent.FLAG_ACTIVITY_NEW_TASK
        }
        startActivity(homeIntent)
        finish()
    }
}

@Composable
private fun BlockedScreen(
    isBedtime: Boolean,
    blockedPackage: String,
    onGoHome: () -> Unit,
    onEmergencyCall: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(28.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Icon(
            imageVector = if (isBedtime) Icons.Rounded.Bedtime else Icons.Rounded.Lock,
            contentDescription = null,
            tint = MaterialTheme.colorScheme.primary,
            modifier = Modifier.size(56.dp)
        )
        Spacer(Modifier.height(20.dp))
        Text(
            text = if (isBedtime) "Bedtime Schedule Active" else "App Temporarily Paused",
            style = MaterialTheme.typography.headlineSmall,
            fontWeight = FontWeight.SemiBold,
            textAlign = TextAlign.Center
        )
        Spacer(Modifier.height(10.dp))
        Text(
            text = if (isBedtime) {
                "Your device is resting for the night per your KidGuard Pro schedule. Emergency calls are always available."
            } else {
                "Access to $blockedPackage is currently restricted by your parent in KidGuard Pro."
            },
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant,
            textAlign = TextAlign.Center
        )
        Spacer(Modifier.height(28.dp))
        Button(
            onClick = onGoHome,
            modifier = Modifier.fillMaxWidth().height(50.dp)
        ) {
            Text("Back to Home Screen")
        }
        Spacer(Modifier.height(10.dp))
        TextButton(onClick = onEmergencyCall) {
            Text("Emergency Dialer")
        }
    }
}
```

### Step 07: Notification Sync (NotificationListenerService)

Mirrors child alerts from selected apps to the Parent Dashboard while filtering sensitive OTP and banking alerts.

- Always deduplicate using sbn.key + postTime to avoid spamming Firestore with progress-bar updates.
- Redact OTP/verification-code messages and banking packages for responsible privacy-preserving parental monitoring.
- Use Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS to guide parents to enable access during setup.

#### `feature/child/notifications/src/main/kotlin/ChildNotificationListener.kt`

```kotlin
package com.kidguard.pro.feature.child.notifications

import android.app.Notification
import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification
import com.google.firebase.firestore.FieldValue
import com.google.firebase.firestore.FirebaseFirestore

class ChildNotificationListener : NotificationListenerService() {

    private val allowedPackages = setOf(
        "com.whatsapp",
        "com.instagram.android",
        "com.discord",
        "org.telegram.messenger",
        "com.google.android.apps.messaging",
        "com.snapchat.android"
    )

    private var lastSyncedSignature: String? = null

    override fun onNotificationPosted(sbn: StatusBarNotification?) {
        val notification = sbn?.notification ?: return
        val pkg = sbn.packageName ?: return

        // Only mirror configured communication apps & skip ongoing system banners
        if (pkg !in allowedPackages || sbn.isOngoing) return

        val extras = notification.extras
        val title = extras.getCharSequence(Notification.EXTRA_TITLE)?.toString()?.trim().orEmpty()
        val text = extras.getCharSequence(Notification.EXTRA_TEXT)?.toString()?.trim().orEmpty()
        if (title.isEmpty() && text.isEmpty()) return

        // Deduplicate rapid updates for the same conversation thread
        val signature = "$pkg|$title|$text"
        if (signature == lastSyncedSignature) return
        lastSyncedSignature = signature

        // Redact one-time passwords / verification codes
        val containsOtp = Regex("\\b\\d{4,8}\\b").containsMatchIn(text) &&
            (text.contains("code", ignoreCase = true) || text.contains("otp", ignoreCase = true))

        val prefs = getSharedPreferences("guardian_prefs", MODE_PRIVATE)
        val familyId = prefs.getString("family_id", null) ?: return
        val deviceId = prefs.getString("child_device_id", null) ?: return

        FirebaseFirestore.getInstance()
            .collection("families")
            .document(familyId)
            .collection("notifications")
            .add(
                mapOf(
                    "deviceId" to deviceId,
                    "packageName" to pkg,
                    "title" to title.take(120),
                    "text" to if (containsOtp) "[Verification code redacted]" else text.take(280),
                    "sensitiveFiltered" to containsOtp,
                    "postedAt" to FieldValue.serverTimestamp()
                )
            )
    }
}
```

### Step 08: Play Billing v7 & 15-Day Free Trial Paywall

Ready-to-integrate Google Play Billing Library v7 manager with annual/monthly plans, 15-day free trial offer tags, and policy-compliant Material 3 paywall UI.

- Always acknowledge purchases within 3 days via BillingClient.acknowledgePurchase() or Google Play refunds them automatically.
- Validate purchase tokens server-side (Cloud Function + Play Developer API) before updating Firestore subscription status.
- Clearly disclose renewal price, billing cadence, auto-renewal, and exact 15-day free trial duration to comply with Google Play Subscription policy.

#### `feature/billing/src/main/kotlin/BillingManager.kt`

```kotlin
package com.kidguard.pro.feature.billing

import android.app.Activity
import android.content.Context
import com.android.billingclient.api.*
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class BillingManager @Inject constructor(
    @ApplicationContext context: Context
) : PurchasesUpdatedListener {

    private val _availablePlans = MutableStateFlow<List<ProductDetails>>(emptyList())
    val availablePlans: StateFlow<List<ProductDetails>> = _availablePlans

    private val _isSubscribed = MutableStateFlow(false)
    val isSubscribed: StateFlow<Boolean> = _isSubscribed

    private val billingClient: BillingClient = BillingClient.newBuilder(context)
        .setListener(this)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()
        )
        .build()

    fun connect() {
        billingClient.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(result: BillingResult) {
                if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                    querySubscriptions()
                    refreshActivePurchases()
                }
            }
            override fun onBillingServiceDisconnected() = Unit
        })
    }

    private fun querySubscriptions() {
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(
                listOf(
                    QueryProductDetailsParams.Product.newBuilder()
                        .setProductId("family_annual_plan")
                        .setProductType(BillingClient.ProductType.SUBS)
                        .build(),
                    QueryProductDetailsParams.Product.newBuilder()
                        .setProductId("family_monthly_plan")
                        .setProductType(BillingClient.ProductType.SUBS)
                        .build()
                )
            )
            .build()

        billingClient.queryProductDetailsAsync(params) { result, details ->
            if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                _availablePlans.value = details
            }
        }
    }

    fun launchTrialOffer(activity: Activity, product: ProductDetails) {
        val offerToken = product.subscriptionOfferDetails
            ?.firstOrNull { it.offerTags.contains("free-trial-15d") }
            ?.offerToken
            ?: product.subscriptionOfferDetails?.firstOrNull()?.offerToken
            ?: return

        val flowParams = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(
                listOf(
                    BillingFlowParams.ProductDetailsParams.newBuilder()
                        .setProductDetails(product)
                        .setOfferToken(offerToken)
                        .build()
                )
            )
            .build()

        billingClient.launchBillingFlow(activity, flowParams)
    }

    override fun onPurchasesUpdated(result: BillingResult, purchases: MutableList<Purchase>?) {
        if (result.responseCode == BillingClient.BillingResponseCode.OK && purchases != null) {
            purchases.forEach { purchase ->
                if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED && !purchase.isAcknowledged) {
                    val ackParams = AcknowledgePurchaseParams.newBuilder()
                        .setPurchaseToken(purchase.purchaseToken)
                        .build()
                    billingClient.acknowledgePurchase(ackParams) {
                        _isSubscribed.value = true
                        // Send purchaseToken to Cloud Function for server-side verification
                    }
                }
            }
        }
    }

    private fun refreshActivePurchases() {
        val params = QueryPurchasesParams.newBuilder()
            .setProductType(BillingClient.ProductType.SUBS)
            .build()
        billingClient.queryPurchasesAsync(params) { _, purchases ->
            _isSubscribed.value = purchases.any {
                it.purchaseState == Purchase.PurchaseState.PURCHASED
            }
        }
    }
}
```

#### `feature/billing/src/main/kotlin/PaywallScreen.kt`

```kotlin
package com.kidguard.pro.feature.billing

import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp

@Composable
fun PaywallScreen(
    onStartTrial: (isAnnual: Boolean) -> Unit,
    onDismiss: () -> Unit
) {
    var selectedAnnual by remember { mutableStateOf(true) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.SpaceBetween
    ) {
        Column {
            Text(
                text = "Protect up to 5 child devices",
                style = MaterialTheme.typography.headlineSmall,
                fontWeight = FontWeight.SemiBold
            )
            Spacer(Modifier.height(6.dp))
            Text(
                text = "Start your 15-day free trial of KidGuard Pro Family. Cancel anytime in Google Play before Day 15 to avoid charges.",
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )

            Spacer(Modifier.height(24.dp))
            val features = listOf(
                "Live GPS tracking & unlimited safe-zone geofences",
                "Remote screen mirroring, camera & one-way audio",
                "App blocker, bedtime schedules & daily screen limits",
                "Real-time battery & OTP-filtered notification sync"
            )
            features.forEach { line ->
                Text(
                    text = "• $line",
                    style = MaterialTheme.typography.bodyMedium,
                    modifier = Modifier.padding(vertical = 5.dp)
                )
            }

            Spacer(Modifier.height(24.dp))
            PlanOptionCard(
                title = "Annual Plan",
                subtitle = "15 days free, then $49.99 / year (~$4.17/mo) · auto-renews",
                selected = selectedAnnual,
                onClick = { selectedAnnual = true }
            )
            Spacer(Modifier.height(12.dp))
            PlanOptionCard(
                title = "Monthly Plan",
                subtitle = "15 days free, then $6.99 / month · auto-renews",
                selected = !selectedAnnual,
                onClick = { selectedAnnual = false }
            )
        }

        Column {
            Button(
                onClick = { onStartTrial(selectedAnnual) },
                modifier = Modifier.fillMaxWidth().height(52.dp)
            ) {
                Text("Start 15-Day Free Trial")
            }
            Spacer(Modifier.height(6.dp))
            Text(
                text = if (selectedAnnual) {
                    "Renews automatically at $49.99/year after the 15-day trial unless canceled in Google Play Subscriptions."
                } else {
                    "Renews automatically at $6.99/month after the 15-day trial unless canceled in Google Play Subscriptions."
                },
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            TextButton(
                onClick = onDismiss,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text("Continue with limited preview")
            }
        }
    }
}

@Composable
private fun PlanOptionCard(
    title: String,
    subtitle: String,
    selected: Boolean,
    onClick: () -> Unit
) {
    Surface(
        onClick = onClick,
        shape = MaterialTheme.shapes.medium,
        border = BorderStroke(
            width = if (selected) 2.dp else 1.dp,
            color = if (selected) MaterialTheme.colorScheme.primary
            else MaterialTheme.colorScheme.outlineVariant
        ),
        modifier = Modifier.fillMaxWidth()
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(title, style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.SemiBold)
            Spacer(Modifier.height(2.dp))
            Text(subtitle, style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.onSurfaceVariant)
        }
    }
}
```
