Awesome MDM Developer
<img alt="vendors" src="https://img.shields.io/badge/Vendors-Apple%20%7C%20Google%20%7C%20Microsoft-blueviolet?style=for-the-badge"/>
<img alt="License" src="https://img.shields.io/github/license/petarov/google-app-ids?style=for-the-badge">
=========================

Mobile Device Management `MDM` developer resources: guides, documentation, communities and open-source software.

⚠️ Please do not open pull requests with links to non-open-source software!

# Contents

- [Apple (iOS/iPadOS/macOS/tvOS)](#apple-iosipadosmacostvos)
  - [Resources :bookmark_tabs:](#resources-bookmark_tabs)
  - [People & Communities :loudspeaker:](#people--communities-loudspeaker)
  - [Tools :hammer_and_wrench:](#tools-hammer_and_wrench)
- [Google (Android)](#google-android)
  - [Resources :bookmark_tabs:](#resources-bookmark_tabs-1)
  - [People & Communities :loudspeaker:](#people--communities-loudspeaker-1)
  - [Tools :hammer_and_wrench:](#tools-hammer_and_wrench-1)
- [Microsoft (Windows)](#microsoft-windows)
  - [Resources :bookmark_tabs:](#resources-bookmark_tabs-2)
  - [People & Communities :loudspeaker:](#people--communities-loudspeaker-2)
  - [Tools :hammer_and_wrench:](#tools-hammer_and_wrench-2)
- [Multiplatform](#multiplatform)
  - [People & Communities :loudspeaker:](#people--communities-loudspeaker-3)
  - [Tools](#tools)
- [License](#license)

# Apple (iOS/iPadOS/macOS/tvOS)
## Resources :bookmark_tabs:

  * [Deployment Reference for iPhone and iPad](https://support.apple.com/guide/deployment-reference-ios/welcome/web)
  * [Deployment Reference for Mac](https://support.apple.com/guide/deployment-reference-macos/welcome/web)
  * [Over-the-Air Profile Delivery](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/iPhoneOTAConfiguration/OTASecurity/OTASecurity.html#//apple_ref/doc/uid/TP40009505-CH3-SW1) - OTA enrollment and configuration documentation
  * [Device management](https://developer.apple.com/documentation/devicemanagement) - Apple's device management APIs documentation. Also covers Automated Device Enrollment and the Apps and Books cloud APIs.
  * [Mobile Device Management Settings](https://support.apple.com/guide/mdm/welcome/web) - MDM settings information for IT administrators
  * [Apple Seed](https://appleseed.apple.com/sp/welcome) - Test pre-release software products (*Requires an Apple developer account*)
  * [Developer downloads](http://developer.apple.com/download/) (*Requires an Apple developer account*)

## People & Communities :loudspeaker:
  
  * [WWDC Device management videos](https://developer.apple.com/videos/all-videos/?q=mdm) - Videos covering all MDM features Apple releases each year
  * [WWDC Enterprise topic videos](https://developer.apple.com/videos/education-enterprise) - Covers the full set of enterprise features Apple releases each year
  * [Open Feedback Assistant](https://github.com/feedback-assistant/reports) - Similar to Open Radar, but easier for filing reports, and hosted on GitHub with better search
  * [Open Radar](https://openradar.appspot.com) - `legacy` A non-Apple-run public database of user-submitted issues, including many MDM-related ones
  * [Apple Developer RSS Feed](https://developer.apple.com/news/releases/rss/releases.rss) - Includes info about firmware releases
  * [Mac Admins Slack](https://www.macadmins.org) - A community for discussing issues with Apple devices
  * [Mac Admins Podcast](https://podcast.macadmins.org)

## Tools :hammer_and_wrench:
  
  * [Apple Configurator](https://support.apple.com/apple-configurator) - Configure and deploy payloads and profiles to Apple devices
  * [apple/device-management](http://github.com/apple/device-management) - Apple Device Management Client Schema: YAML files on GitHub from which Apple's MDM docs are built
  * [NanoMDM](https://github.com/micromdm/nanomdm) - A minimalist open source Apple MDM server heavily inspired by MicroMDM
  * [MicroMDM](https://github.com/micromdm/micromdm) - An open source Mobile Device Management server for Apple Devices. Features-frozen and now in maintenance mode; use NanoMDM.
  * [petarov/apple-bundle-ids](https://github.com/petarov/apple-bundle-ids) - List of Apple native app bundle IDs which updates automatically on changes from Apple
  * [petarov/appstore-web-search](https://vexelon.net/asws/) - Search iTunes apps by name or id
  * [petarov/apns-push-cmd](https://github.com/petarov/apns-push-cmd) - Command line tool for sending app and MDM push notifications
  * [ProfileCreator](https://github.com/ProfileCreator/ProfileCreator) - macOS app to create standard or customized configuration profiles
  * [clo4/apple_device_identifiers](https://github.com/clo4/apple_device_identifiers) - A best-effort compilation of Apple's device identifiers
  * [m1stadev/AppleReleases](https://github.com/m1stadev/AppleReleases) - Get notifications in your Discord server of any software releases from Apple
  * [github.com/macadmins/sofa](https://github.com/macadmins/sofa) - SOFA: Simple Organized Feed for Apple Software Updates
  * [CMiller-cli/apple-tv-mdm-fleet-kit](https://github.com/CMiller-cli/apple-tv-mdm-fleet-kit) - MIT-licensed Apple TV MDM deployment templates (Jamf Pro, Mosyle, Kandji, Intune, DDM) with a Python plist validator and cross-VLAN firewall reference

# Google (Android)
## Resources :bookmark_tabs:
  
  * [Android Enterprise guide](https://developers.google.com/android/work) 
  * [Android enterprise features](https://developer.android.com/about/versions/12/work) - Overview of the latest enterprise features
  * [Android Management API](https://developers.google.com/android/management) - Google API for enrolling and managing Android enterprises and devices
  * [Google Play EMM API](https://developers.google.com/android/work/play/emm-api) - `deprecated` Google API for enrolling and managing Android enterprises and devices

## People & Communities :loudspeaker:

  * [Android Enterprise Customer Community](https://www.androidenterprise.community/) - A place to learn and discuss for everyone setting up, managing and using Android for work
  * [Android Enterprise EMM Provider community](https://emm.androidenterprise.dev) - A technical integration community for developers of enterprise mobility management solutions
  * [Jason Bayton](https://bayton.org)'s blog - Accredited Enterprise Mobility (MDM) and validated Android Enterprise Expert
  * [#android-management-api](https://stackoverflow.com/questions/tagged/android-management-api) on stack overflow
  * [#android-enterprise](https://stackoverflow.com/questions/tagged/android-enterprise) on stack overflow
  * [#emm](https://stackoverflow.com/questions/tagged/emm) on stack overflow
  * [petarov/amapi-feed](http://github.com/petarov/amapi-feed) - Android Management API release notes RSS feed

## Tools :hammer_and_wrench:

  * [Kiosk App Generator](https://gen.bayton.org/kiosk/) - Bayton's Kiosk App Generator
  * [Web App Generator](https://gen.bayton.org/webapp/) - Wrap any URL in a signed Android app, ready to deploy via your EMM
  * [petarov/google-android-app-ids](https://github.com/petarov/google-android-app-ids) - A list of package names, links, and genres for Android apps made by Google on the Play Store
  * [googlesamples/android-testdpc](https://github.com/googlesamples/android-testdpc) - Test DPC is an app designed to help test applications and platforms in an Android work profile
  * [Headwind MDM](https://h-mdm.com/open-source/) - Headwind MDM is a Mobile Device Management platform for Android devices, designed for corporate app developers and IT managers.

# Microsoft (Windows)
## Resources :bookmark_tabs:

  * [Mobile Device Management overview](https://learn.microsoft.com/en-us/windows/client-management/mdm-overview) - Starting point to Microsoft's MDM documentation
  * [Mobile device enrollment](https://docs.microsoft.com/en-us/windows/client-management/mdm/mobile-device-enrollment) - Enrollment protocol breakdown
  * [Configuration service provider reference](https://docs.microsoft.com/en-us/windows/client-management/mdm/configuration-service-provider-reference) - CSPs allow for read, set, modify, or delete of configuration settings on the enrolled device.

## People & Communities :loudspeaker:

  * [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/) - Get help on technical topics
  * [/r/Intune](https://www.reddit.com/r/Intune) - A Reddit community about Intune: Mobile Device Management service, part of Microsoft's Enterprise Mobility

## Tools :hammer_and_wrench:

  * [microsoftgraph](https://github.com/microsoftgraph) - Development tools and libs: Unified endpoint for accessing data, relationships and insights coming from the Microsoft cloud

# Multiplatform

Applicable to multiple platforms.

## People & Communities :loudspeaker:

  * [Mobile Pros](https://mobilepros.org) - A Discord community of enterprise mobility industry professionals
  * [#mdm](https://stackoverflow.com/questions/tagged/mdm) on stack overflow
  * [#device-management](https://stackoverflow.com/questions/tagged/device-management) on stack overflow
  * [/r/mdm](https://reddit.com/r/mdm) - Reddit *All Things MDM* community (not active)
  * [/r/Intune](https://www.reddit.com/r/Intune) - Reddit Microsoft Intune community (active)

## Tools

  * [micromdm/scep](https://github.com/micromdm/scep) - A SCEP server written in Go
  * [IntergalacticPenguin/mobile-toolkit](https://github.com/IntergalacticPenguin/mobile-toolkit) - Command line tool for Android & iOS device management
  * [Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral) - With MeshCentral, you can run your own web server and use it to remotely manage and control computers on a local network or anywhere on the internet.

# License

[MIT](LICENSE)
