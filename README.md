<p align="center"><br><img src="https://user-images.githubusercontent.com/236501/85893648-1c92e880-b7a8-11ea-926d-95355b8175c7.png" width="128" height="128" /></p>
<h3 align="center">App Icon</h3>
<p align="center"><strong><code>@capacitor-community/app-icon</code></strong></p>
<p align="center">
  Capacitor community plugin for managing an app's icon. The main feature being that you can programmatically change the app icon.
</p>

<p align="center">
  <img src="https://img.shields.io/maintenance/yes/2026?style=flat-square" />
  <a href="https://www.npmjs.com/package/@capacitor-community/app-icon"><img src="https://img.shields.io/npm/l/@capacitor-community/app-icon?style=flat-square" /></a>
<br>
  <a href="https://www.npmjs.com/package/@capacitor-community/app-icon"><img src="https://img.shields.io/npm/dw/@capacitor-community/app-icon?style=flat-square" /></a>
  <a href="https://www.npmjs.com/package/@capacitor-community/app-icon"><img src="https://img.shields.io/npm/v/@capacitor-community/app-icon?style=flat-square" /></a>
  <a href="https://www.npmjs.com/package/@capacitor-community/app-icon"><img src="https://img.shields.io/badge/all_contributors-2-orange.svg?style=flat-square" /></a>
</p>

<p align="center"><img src="https://github.com/capacitor-community/app-icon/blob/main/media/appicon_demo.gif" width="278px" height="650px" /> <img src="https://github.com/capacitor-community/app-icon/blob/main/media/appicon_demo_android.gif" width="250px" height="650px" /></p>

## Maintainers

| Maintainer  | GitHub                                      | Social                                        |
| ----------- | ------------------------------------------- | --------------------------------------------- |
| John Borges | [johnborges](https://github.com/johnborges) | [@johnborges](https://twitter.com/johnborges) |

## Before Starting

> Changing the app icon is only allowed when the app is in the foreground (iOS).

On iOS, alternate icons configured as app icon sets are system-wide (Home Screen, Settings, Spotlight, and elsewhere). See [iOS: system-wide icons and App Store guideline 4.6](#ios-system-wide-icons-and-app-store-guideline-46).

## Dependency Updates

This repository uses Dependabot for version update pull requests. Configuration lives in [`.github/dependabot.yml`](.github/dependabot.yml).

- Ecosystems covered: npm (root and example), Gradle (plugin and example app), Swift Package Manager, and GitHub Actions.
- Cadence: weekly for root npm and GitHub Actions, monthly for example app, Gradle, and Swift dependencies.
- Grouping: high-churn dependency families such as `@capacitor/*` are grouped to reduce pull request noise.
- Merge policy: all Dependabot pull requests are reviewed and merged manually.

## Installation

```bash
npm install @capacitor-community/app-icon
npx cap sync
```

### iOS: Swift Package Manager and CocoaPods

Capacitor 9 creates new iOS projects with Swift Package Manager (SPM), and this plugin supports SPM. It also ships a CocoaPods podspec, so CocoaPods projects keep working. In both cases the install steps above are all you need. The plugin requires iOS 16 or later.

This version supports Capacitor 9; minimum iOS 16, Android minSdk 26.

To start a new project on CocoaPods instead of SPM, add the iOS platform with:

```bash
npx cap add ios --packagemanager CocoaPods
```

The podspec ships in the npm package and `npx cap sync` installs it from `node_modules`. The plugin isn't published to CocoaPods trunk, so [trunk becoming read-only](https://blog.cocoapods.org/CocoaPods-Specs-Repo) (planned for December 2, 2026) doesn't affect it.

To move an existing CocoaPods project to SPM, run `npx cap spm-migration-assistant` and follow the two manual Xcode steps in the [Capacitor SPM guide](https://capacitorjs.com/docs/ios/spm).

## Configuration

The alternate icons need to be included within the app bundle and referenced in the project prior to using this plugin. It is not possible to switch to any icon on the fly without adding it to the project first. Below are the configurations steps for each platform.

## Android Configuration

### Add Alternate Icons

Add the alternate icons directly to your android project in `app/src/main/res`.

### Setup ApplicationManifest.xml

Each alternate icon is represented by an [`<activity-alias>`](https://developer.android.com/guide/topics/manifest/activity-alias-element). Add all the alternative icons to the `ApplicationManifest.xml` as child elements under `<application>`. The `name` attribute on `<activity-alias>` must be prefixed with dot `.`.

Exactly one launcher entry may be enabled at install: the default-icon alias gets `android:enabled="true"` and every alternate alias gets `android:enabled="false"`. Otherwise Android shows one launcher icon per alias ([#49](https://github.com/capacitor-community/app-icon/issues/49)).

When calling `change()`, pass every non-selected alias in `disable`.

See [ApplicationManifest.xml](https://github.com/capacitor-community/app-icon/blob/main/example/android/app/src/main/AndroidManifest.xml) for the full example.

```xml
<application>
    <!-- ... -->
    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:launchMode="singleTask"
        android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale|smallestScreenSize|screenLayout|uiMode"
        android:label="@string/title_activity_main"
        android:theme="@style/AppTheme.NoActionBarLaunch">

        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <!-- <category android:name="android.intent.category.LAUNCHER" /> -->
        </intent-filter>

    </activity>
    <activity-alias
        android:label="Stencil"
        android:icon="@drawable/stencil"
        android:roundIcon="@drawable/stencil"
        android:name=".stencil"
        android:enabled="true"
        android:exported="true"
        android:targetActivity=".MainActivity">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity-alias>
    <activity-alias
        android:label="Ionic"
        android:icon="@drawable/ionic"
        android:roundIcon="@drawable/ionic"
        android:name=".ionic"
        android:enabled="false"
        android:exported="true"
        android:targetActivity=".MainActivity">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity-alias>

</application>
```

## iOS Configuration

> Taken from https://www.youtube.com/watch?v=AT89ofYpWTU

### Create the alternate icons in assets catalog

In XCode go to Assets and create the App Icons.  
Then fill with images 1024x1024px

![XCode Assets Alternate Icons](./media/xcode_assets.png)

> The name of the asset should correspond to the name used in the code

### Change build settings

1. Visit Build Settings
2. Search For App icon,
3. Select "yes" for `Include All App Icon Assets`
4. Include a list (in `Alternate App Icon Sets`) with precise names of the app icons in the Assets Catalogue.

![Build Settings XCode](./media/xcode_build_settings.png)

### iOS: system-wide icons and App Store guideline 4.6

An alternate icon is an app icon set in the asset catalog. Fill the set with one 1024×1024 image (Single Size) or with an image per size (All Sizes). [Apple’s asset catalog guide](https://developer.apple.com/documentation/xcode/configuring-your-app-icon) generates every system size from that single 1024×1024 image, and those sizes are what the Home Screen, Settings, and search use. Apple’s [alternate app icons](https://developer.apple.com/documentation/xcode/configuring-your-app-to-use-alternate-app-icons) sample says the selected icon appears on the Home Screen, in Spotlight, and elsewhere in the system. `change()` changes the icon the system displays for the app.

`Include All App Icon Assets` (`ASSETCATALOG_COMPILER_INCLUDE_ALL_APPICON_ASSETS`) and `Alternate App Icon Sets` (`ASSETCATALOG_COMPILER_ALTERNATE_APPICON_NAMES`) are the settings that include the sets. Xcode writes `CFBundleAlternateIcons` from them. The hand-written `CFBundleAlternateIcons` / `CFBundleIconFiles` entry and the separate `icon`, `icon@2x`, and `icon@3x` files from the 2021 instructions are obsolete: asset catalogs and the single 1024×1024 image (Xcode 14 and later) replaced them.

`change()` calls [`setAlternateIconName(_:completionHandler:)`](<https://developer.apple.com/documentation/uikit/uiapplication/setalternateiconname(_:completionhandler:)>). `reset()` calls the same method with `nil`, which restores the primary icon. Call `change()` from a user action, such as a tapped settings row, and offer `reset()` so the person can switch back. The example app does this from list rows and a Reset button.

[App Store Review Guideline 4.6](https://developer.apple.com/app-store/review/guidelines/#design) used to require a user-initiated change, a way back to the original icon, and the same artwork in Settings, Notifications, and the Home Screen. The June 10, 2024 guidelines update replaced section 4.6 with "Intentionally omitted." Apple’s [alternate app icons](https://developer.apple.com/documentation/xcode/configuring-your-app-to-use-alternate-app-icons) sample still changes the icon when someone selects it in the app and passes `nil` to restore the primary icon. The Human Interface Guidelines still describe alternate icons as a choice in the app’s settings.

## Usage

```javascript
import { AppIcon } from '@capacitor-community/app-icon';

const changeIcon = async (iconName) => {
  const disable = ['stencil', 'ionic', 'ionitron'].filter(n => n !== iconName); // every non-selected alias
  await AppIcon.change({name: iconName, suppressNotification: true, disable});
}

const getName = async () => {
  const { value } = await AppIcon.getName();
  console.log(value);
}

const resetIcon = async () => {
  const disable: string[] = ['stencil']; // all added aliaces names 
  await AppIcon.reset({ suppressNotification: true, disable });
}
```

## API

<docgen-index>

* [`isSupported()`](#issupported)
* [`getName()`](#getname)
* [`change(...)`](#change)
* [`reset(...)`](#reset)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### isSupported()

```typescript
isSupported() => Promise<{ value: boolean; }>
```

Checks if changing the app icon is supported. (iOS only)

**Returns:** <code>Promise&lt;{ value: boolean; }&gt;</code>

**Since:** 1.0.0

--------------------


### getName()

```typescript
getName() => Promise<{ value: string | null; }>
```

Gets the name of currently set alternate icon. If original icon is set, returns null.

**Returns:** <code>Promise&lt;{ value: string | null; }&gt;</code>

**Since:** 1.0.0

--------------------


### change(...)

```typescript
change(options: IconOptions) => Promise<void>
```

Changes app icon to specified alternate.

| Param         | Type                                                |
| ------------- | --------------------------------------------------- |
| **`options`** | <code><a href="#iconoptions">IconOptions</a></code> |

**Since:** 1.0.0

--------------------


### reset(...)

```typescript
reset(options: ResetOptions) => Promise<void>
```

Reverts app icon to original.

| Param         | Type                                                  |
| ------------- | ----------------------------------------------------- |
| **`options`** | <code><a href="#resetoptions">ResetOptions</a></code> |

**Since:** 1.0.0

--------------------


### Interfaces


#### IconOptions

| Prop                       | Type                  | Description                                                                       | Since |
| -------------------------- | --------------------- | --------------------------------------------------------------------------------- | ----- |
| **`name`**                 | <code>string</code>   | Name of alternate icon to set                                                     |       |
| **`disable`**              | <code>string[]</code> | Name of icons to disable. This is not used for iOS, but required for Android.     | 3.1.0 |
| **`suppressNotification`** | <code>boolean</code>  | Flag controlling the in app notification which shows after icon is changed. (iOS) |       |


#### ResetOptions

| Prop                       | Type                  | Description                                                                       | Since |
| -------------------------- | --------------------- | --------------------------------------------------------------------------------- | ----- |
| **`suppressNotification`** | <code>boolean</code>  | Flag controlling the in app notification which shows after icon is changed (iOS). |       |
| **`disable`**              | <code>string[]</code> | Name of icons to disable. This is not used for iOS, but required for Android.     | 3.1.1 |

</docgen-api>

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="http://johnborg.es"><img src="https://avatars.githubusercontent.com/u/1888122?v=4?s=100" width="100px;" alt="John Borges"/><br /><sub><b>John Borges</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=johnborges" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://www.devdactic.com"><img src="https://avatars.githubusercontent.com/u/2514208?v=4?s=100" width="100px;" alt="Simon Grimm"/><br /><sub><b>Simon Grimm</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=saimon24" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/chvonrohr"><img src="https://avatars.githubusercontent.com/u/1733057?v=4?s=100" width="100px;" alt="Christian von Rohr"/><br /><sub><b>Christian von Rohr</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=chvonrohr" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://qliq.dev"><img src="https://avatars.githubusercontent.com/u/5783161?v=4?s=100" width="100px;" alt="QliQ.dev"/><br /><sub><b>QliQ.dev</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=qliqdev" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://hadouin.com"><img src="https://avatars.githubusercontent.com/u/79368202?v=4?s=100" width="100px;" alt="Hadouin"/><br /><sub><b>Hadouin</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=hadouin" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://harding.dev"><img src="https://avatars.githubusercontent.com/u/2166114?v=4?s=100" width="100px;" alt="Alexander Harding"/><br /><sub><b>Alexander Harding</b></sub></a><br /><a href="https://github.com/capacitor-community/app-icon/commits?author=aeharding" title="Code">💻</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
