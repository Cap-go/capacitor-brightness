# @capgo/capacitor-brightness

Read and set screen brightness from your Capacitor app, for example to brighten the screen while a QR code or ticket is shown. On Android you can also control system brightness and its automatic mode.

<a href="https://capgo.app/?ref=plugin_brightness"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-brightness" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_brightness">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_brightness) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-brightness` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-brightness to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_brightness) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_brightness)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-brightness/main/assets/github-social-preview.png" alt="@capgo/capacitor-brightness for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **App brightness**: `getBrightness()` and `setBrightness()` for the current screen on iOS and Android.
- **System brightness**: `getSystemBrightness()` and `setSystemBrightness()` on Android.
- **Brightness mode**: `getSystemBrightnessMode()` and `setSystemBrightnessMode()` switch between automatic and manual on Android.
- **Restore**: `restoreSystemBrightness()` hands control back to the system, `isUsingSystemBrightness()` checks the current state.
- **Permissions**: `checkPermissions()` and `requestPermissions()` for Android system settings access.
- **Platforms**: iOS and Android. System brightness and mode are Android only. Not available on web.

## Why Capacitor Brightness?

The only Capacitor plugin providing **complete brightness control** for both iOS and Android:

- **App-level brightness** - Control brightness for your activity without affecting system settings
- **System-level brightness** - Modify the global device brightness (Android)
- **Auto/Manual mode** - Switch between automatic and manual brightness modes (Android)
- **Permission handling** - Built-in support for WRITE_SETTINGS permission flow
- **Cross-platform** - Consistent API across iOS and Android

Essential for reading apps, video players, camera apps, and any app needing screen brightness control.

## Documentation

Full documentation available at: https://capgo.app/docs/plugins/brightness/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-brightness` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-brightness@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-brightness` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-brightness
npx cap sync
```

## Android Configuration

For Android, if you want to modify the system brightness (not just the app brightness), you need to add the `WRITE_SETTINGS` permission to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.WRITE_SETTINGS" />
```

Note: This permission requires user confirmation through system settings on Android 6.0+.

## Requirements

- iOS: iOS 15+ (uses UIScreen.brightness)
- Android: API 24+ (uses WindowManager for app brightness, Settings.System for system brightness)

## API

<docgen-index>

* [`getBrightness()`](#getbrightness)
* [`setBrightness(...)`](#setbrightness)
* [`getSystemBrightness()`](#getsystembrightness)
* [`setSystemBrightness(...)`](#setsystembrightness)
* [`getSystemBrightnessMode()`](#getsystembrightnessmode)
* [`setSystemBrightnessMode(...)`](#setsystembrightnessmode)
* [`isUsingSystemBrightness()`](#isusingsystembrightness)
* [`restoreSystemBrightness()`](#restoresystembrightness)
* [`isAvailable()`](#isavailable)
* [`checkPermissions()`](#checkpermissions)
* [`requestPermissions()`](#requestpermissions)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### getBrightness()

```typescript
getBrightness() => Promise<GetBrightnessResult>
```

Get the current brightness level of the device's main screen.

**Returns:** <code>Promise&lt;<a href="#getbrightnessresult">GetBrightnessResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### setBrightness(...)

```typescript
setBrightness(options: SetBrightnessOptions) => Promise<void>
```

Set the brightness level of the device's main screen.

On iOS, the brightness will persist until the device is locked.
On Android, the brightness only applies to the current activity.

| Param         | Type                                                                  | Description               |
| ------------- | --------------------------------------------------------------------- | ------------------------- |
| **`options`** | <code><a href="#setbrightnessoptions">SetBrightnessOptions</a></code> | - The brightness options. |

**Since:** 8.0.0

--------------------


### getSystemBrightness()

```typescript
getSystemBrightness() => Promise<GetBrightnessResult>
```

Get the system-wide screen brightness.

**Returns:** <code>Promise&lt;<a href="#getbrightnessresult">GetBrightnessResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### setSystemBrightness(...)

```typescript
setSystemBrightness(options: SetBrightnessOptions) => Promise<void>
```

Set the system-wide screen brightness.
Requires WRITE_SETTINGS permission on Android.
This also changes the brightness mode to MANUAL.

| Param         | Type                                                                  | Description               |
| ------------- | --------------------------------------------------------------------- | ------------------------- |
| **`options`** | <code><a href="#setbrightnessoptions">SetBrightnessOptions</a></code> | - The brightness options. |

**Since:** 8.0.0

--------------------


### getSystemBrightnessMode()

```typescript
getSystemBrightnessMode() => Promise<GetBrightnessModeResult>
```

Get the current system brightness mode (automatic or manual).
Requires WRITE_SETTINGS permission on Android.

**Returns:** <code>Promise&lt;<a href="#getbrightnessmoderesult">GetBrightnessModeResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### setSystemBrightnessMode(...)

```typescript
setSystemBrightnessMode(options: SetBrightnessModeOptions) => Promise<void>
```

Set the system brightness mode (automatic or manual).
Requires WRITE_SETTINGS permission on Android.

| Param         | Type                                                                          | Description                    |
| ------------- | ----------------------------------------------------------------------------- | ------------------------------ |
| **`options`** | <code><a href="#setbrightnessmodeoptions">SetBrightnessModeOptions</a></code> | - The brightness mode options. |

**Since:** 8.0.0

--------------------


### isUsingSystemBrightness()

```typescript
isUsingSystemBrightness() => Promise<IsUsingSystemBrightnessResult>
```

Check if the current activity is using the system-wide brightness value.

**Returns:** <code>Promise&lt;<a href="#isusingsystembrightnessresult">IsUsingSystemBrightnessResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### restoreSystemBrightness()

```typescript
restoreSystemBrightness() => Promise<void>
```

Reset the brightness setting of the current activity to use the system-wide value.

**Since:** 8.0.0

--------------------


### isAvailable()

```typescript
isAvailable() => Promise<IsAvailableResult>
```

Check if the Brightness API is available on the current device.

**Returns:** <code>Promise&lt;<a href="#isavailableresult">IsAvailableResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### checkPermissions()

```typescript
checkPermissions() => Promise<PermissionStatus>
```

Check user's permissions for accessing system brightness.

**Returns:** <code>Promise&lt;<a href="#permissionstatus">PermissionStatus</a>&gt;</code>

**Since:** 8.0.0

--------------------


### requestPermissions()

```typescript
requestPermissions() => Promise<PermissionStatus>
```

Request permissions for accessing system brightness.
On Android, this opens the system settings to grant WRITE_SETTINGS permission.

**Returns:** <code>Promise&lt;<a href="#permissionstatus">PermissionStatus</a>&gt;</code>

**Since:** 8.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<GetPluginVersionResult>
```

Get the native plugin version.

**Returns:** <code>Promise&lt;<a href="#getpluginversionresult">GetPluginVersionResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### Interfaces


#### GetBrightnessResult

Result of getBrightness or getSystemBrightness.

| Prop             | Type                | Description                                                                                 | Since |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------- | ----- |
| **`brightness`** | <code>number</code> | The brightness value from 0 to 1. 0 is the minimum brightness, 1 is the maximum brightness. | 8.0.0 |


#### SetBrightnessOptions

Options for setBrightness or setSystemBrightness.

| Prop             | Type                | Description                                                                                 | Since |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------- | ----- |
| **`brightness`** | <code>number</code> | The brightness value from 0 to 1. 0 is the minimum brightness, 1 is the maximum brightness. | 8.0.0 |


#### GetBrightnessModeResult

Result of getSystemBrightnessMode.

| Prop       | Type                                                      | Description                  | Since |
| ---------- | --------------------------------------------------------- | ---------------------------- | ----- |
| **`mode`** | <code><a href="#brightnessmode">BrightnessMode</a></code> | The current brightness mode. | 8.0.0 |


#### SetBrightnessModeOptions

Options for setSystemBrightnessMode.

| Prop       | Type                                                      | Description                                           | Since |
| ---------- | --------------------------------------------------------- | ----------------------------------------------------- | ----- |
| **`mode`** | <code><a href="#brightnessmode">BrightnessMode</a></code> | The brightness mode to set. Cannot be set to UNKNOWN. | 8.0.0 |


#### IsUsingSystemBrightnessResult

Result of isUsingSystemBrightness.

| Prop          | Type                 | Description                                                             | Since |
| ------------- | -------------------- | ----------------------------------------------------------------------- | ----- |
| **`isUsing`** | <code>boolean</code> | Whether the current activity is using the system-wide brightness value. | 8.0.0 |


#### IsAvailableResult

Result of isAvailable.

| Prop            | Type                 | Description                                                    | Since |
| --------------- | -------------------- | -------------------------------------------------------------- | ----- |
| **`available`** | <code>boolean</code> | Whether the Brightness API is available on the current device. | 8.0.0 |


#### PermissionStatus

Permission status result.

| Prop             | Type                                                        | Description                                                    | Since |
| ---------------- | ----------------------------------------------------------- | -------------------------------------------------------------- | ----- |
| **`brightness`** | <code><a href="#permissionstate">PermissionState</a></code> | Whether the permission to modify system brightness is granted. | 8.0.0 |


#### GetPluginVersionResult

Result of getPluginVersion.

| Prop          | Type                | Description                | Since |
| ------------- | ------------------- | -------------------------- | ----- |
| **`version`** | <code>string</code> | The native plugin version. | 8.0.0 |


### Type Aliases


#### PermissionState

<code>'prompt' | 'prompt-with-rationale' | 'granted' | 'denied'</code>


### Enums


#### BrightnessMode

| Members         | Value          | Description                                             | Since |
| --------------- | -------------- | ------------------------------------------------------- | ----- |
| **`UNKNOWN`**   | <code>0</code> | The brightness mode is unknown.                         | 8.0.0 |
| **`AUTOMATIC`** | <code>1</code> | The brightness is automatically adjusted by the system. | 8.0.0 |
| **`MANUAL`**    | <code>2</code> | The brightness is manually set by the user.             | 8.0.0 |

</docgen-api>
