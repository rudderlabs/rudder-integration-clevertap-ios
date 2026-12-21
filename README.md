<p align="center">
  <a href="https://rudderstack.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://cdn.rudderlabs.com/brand/logo_watermark_dark.png">
      <img alt="RudderStack" width="512" src="https://cdn.rudderlabs.com/brand/logo_watermark_light.png">
    </picture>
  </a>
</p>

# What is RudderStack?

[RudderStack](https://rudderstack.com/) is a **customer data pipeline** tool for collecting, routing and processing data from your websites, apps, cloud tools, and data warehouse.

More information on RudderStack can be found [here](https://github.com/rudderlabs/rudder-server).

## Integrating CleverTap with RudderStack's iOS SDK

[CleverTap](https://clevertap.com/) s a popular customer engagement and retention platform. Its in-app analytics and marketing capabilities allow you to get real-time insights into your customers and build valuable, long-term relationships with them. With CleverTap, you can easily your users' actions and understand how they are using your product. You can also segment users based on their behavior and run targeted campaigns to boost your user engagement and retention metrics.

1. Add CleverTap as destination from Rudder Dashboard and add the app secret key.

2. Rudder-CleverTap is available through [Swift Package Manager](https://www.swift.org/documentation/package-manager/). In Xcode, go to **File > Add Package Dependencies**, enter `https://github.com/rudderlabs/rudder-integration-clevertap-ios` and add the `Rudder-CleverTap` product. Or add it to your `Package.swift`:

```swift
.package(url: "https://github.com/rudderlabs/rudder-integration-clevertap-ios", from: "1.4.1")
```

> **Note:** CocoaPods trunk is read-only, so Rudder-CleverTap is no longer published to CocoaPods. The versions already published there keep working. New features, fixes and maintenance releases ship only through Swift Package Manager. Use SPM, or move to it, to get the latest updates.

Existing CocoaPods users can keep using:

```ruby
pod 'Rudder-CleverTap'
```

## Initialize ```RudderClient```

Put this code in your ```AppDelegate.m``` file under the method ```didFinishLaunchingWithOptions```
```xcode
RSConfigBuilder *builder = [[RSConfigBuilder alloc] init];
[builder withDataPlaneUrl:<YOUR_DATA_PLANE_URL>];
[builder withFactory:[RudderCleverTapFactory instance]];
[RSClient getInstance:<YOUR_WRITE_KEY> config:[builder build]];
```

## Send Events

Follow the steps from the [RudderStack iOS SDK](https://github.com/rudderlabs/rudder-sdk-ios).

## Contact Us

If you come across any issues while configuring or using this integration, please feel free to start a conversation on our [Slack](https://resources.rudderstack.com/join-rudderstack-slack) channel. We will be happy to help you.
