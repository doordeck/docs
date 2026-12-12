# Install the SDK into your project

Easily integrate the Sentry Interactive SDK into your project by following the platform-specific instructions below.

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
<TabItem value="kmp" label="KMP">

The Kotlin Multiplatform artifacts are available on [Maven Central](https://central.sonatype.com/artifact/com.doordeck.headless.sdk/doordeck-sdk).

```kotlin showLineNumbers title="build.gradle.kts"
// Add Maven Central repository
repositories {
  mavenCentral()
}

// Import the package in the common source set
implementation("com.doordeck.headless.sdk:doordeck-sdk:[SDK_VERSION]")
```

:::info[Requirements]
* Supported Platforms: JVM, Android, jsNode, jsBrowser, iOS (ARM64, simulator ARM64), macOS (ARM64), watchOS (ARM64, device ARM64, simulator ARM64) and mingW (x64).
* Java SDK 1.8 or higher.
:::

</TabItem>
<TabItem value="jvm" label="JVM">

The JVM artifacts are available on [Maven Central](https://central.sonatype.com/artifact/com.doordeck.headless.sdk/doordeck-sdk-jvm).

```kotlin showLineNumbers title="build.gradle.kts"
// Add Maven Central repository
repositories {
  mavenCentral()
}

// Import the JVM package
implementation("com.doordeck.headless.sdk:doordeck-sdk-jvm:[SDK_VERSION]")
```
:::info[Requirements]
* Java SDK 1.8 or higher.
:::

</TabItem>
<TabItem value="android" label="Android">

The Android artifacts are available on [Maven Central](https://central.sonatype.com/artifact/com.doordeck.headless.sdk/doordeck-sdk-android).

```kotlin showLineNumbers title="build.gradle.kts"
// Add Maven Central repository
repositories {
  mavenCentral()
}

// Import the Android package
implementation("com.doordeck.headless.sdk:doordeck-sdk-android:[SDK_VERSION]")
```
:::info[Requirements]
* Android SDK 26 or higher.
:::

</TabItem>
<TabItem value="swift" label="Swift">

The iOS, macOS and watchOS packages are available via [Swift Package Manager (SPM)](https://github.com/doordeck/doordeck-headless-sdk-spm).

1. In Xcode, select **File > Add Package Dependencies...**.
2. Enter the URL: [https://github.com/doordeck/doordeck-headless-sdk-spm](https://github.com/doordeck/doordeck-headless-sdk-spm).
3. Choose **Up to next major version** from the dependency rule dropdown, and click **Add Package**.

:::info[Requirements]
* macOS 14 or higher.
* iOS 14 or higher.
* watchOS 11 or higher.
:::

</TabItem>
<TabItem value="js" label="JavaScript">

The JavaScript artifacts are available on [NPM](https://www.npmjs.com/package/@doordeck/doordeck-headless-sdk).

```shell title="Shell"
npm install @doordeck/doordeck-headless-sdk --save
```

</TabItem>
<TabItem value="csharp" label="C#">

The Windows artifacts for C# are available on [NuGet](https://www.nuget.org/packages/Doordeck.Headless.Sdk).

```shell title="Shell"
dotnet add package Doordeck.Headless.Sdk
```

The package contains a managed wrapper together with the native `Doordeck.Headless.Sdk.dll`, which is deployed
automatically next to your application.

:::info[Requirements]
* .NET 10 or higher.
* Windows x64.
:::

</TabItem>
<TabItem value="python" label="Python">

The Windows artifacts for Python are available on [PyPi](https://pypi.org/project/doordeck-headless-sdk/).

```shell title="Shell"
pip install doordeck-headless-sdk
```

The package is pure Python: it loads the bundled native `Doordeck.Headless.Sdk.dll` through `ctypes`, so it does
not depend on a specific CPython build and needs no compiler. To load the native library from another location,
set the `DOORDECK_SDK_LIBRARY` environment variable to its path.

:::info[Requirements]
* Python 3.10 or higher.
* Windows x64.
:::

</TabItem>
</Tabs>

