# Context: CoreView for IP Cameras

<img src="assets/coreview-icon.png" alt="CoreView app icon" width="96" align="right">

**Your cameras, together on your Apple devices. At home or away.**

[CoreView](https://coreview.acgao.com/) is a native camera viewer for Mac, iPhone, iPad, Apple TV, and Apple Vision Pro.
Combine ONVIF, RTSP, UniFi Protect, and Rhombus cameras in one app. Open individual cameras or build a live camera wall.

This repository is CoreView's public issue tracker. Report bugs, request features, and follow known issues here.
For questions, setup help, and conversation with other users, use the [CoreView forum](https://forum.acgao.com/forums/coreview).

**[Visit the CoreView website](https://coreview.acgao.com/) · [Join the forum](https://forum.acgao.com/forums/coreview) · [Browse issues](https://github.com/acgao-tech/CoreView/issues) · [Report an issue](https://github.com/acgao-tech/CoreView/issues/new)**

![CoreView on Mac showing camera groups, preview layouts, and folders for several properties.](assets/library.jpg)

## What CoreView does

CoreView brings cameras from different systems into a single library, with live views and controls for supported cameras.

- **Connect your cameras.** Discover ONVIF cameras, add RTSP or RTSPS streams, or connect to UniFi Protect and Rhombus. Built-in, USB, and Continuity cameras work too.
- **Arrange your views.** Organize cameras into Spaces, folders, and groups. Use automatic grids or custom layouts, with H.264, HEVC, and AV1 playback.
- **Use your Mac displays.** Open each camera or group in its own window, place windows across monitors, and keep favorite cameras in the menu bar.
- **Capture and control.** Save snapshots and clips to Photos. Use audio and supported pan, tilt, zoom, and presets.
- **Respond to events.** Automations, currently in beta, connect supported camera events to snapshots, clips, web requests, or spoken messages. Each eligible running device can execute the rules independently.
- **Share more sources.** View an attached camera from another device in the Space. A Mac can also share a display after screen-recording permission.

Keep your existing recorder for continuous recording. Camera compatibility depends on the connections your model provides; cloud-only models may not connect.

## Shared Spaces and remote viewing

A Space holds a camera setup. Optional Cloud Sync keeps its cameras, groups, folders, saved passwords, and automation configuration together across member devices.

Add household devices by code or QR approval, including Apple TV. Admin devices manage the setup and membership; non-admin devices view without changing them.
Every member receives the saved camera passwords. Viewing preferences and activity history stay on each device.

For remote viewing, leave a member device awake and running where it can reach the cameras.
Other members can view through it without router port forwarding. Video, audio, and controls are encrypted between devices; a relay cannot read them.
A Mac can share with its windows closed. Other Apple devices share while CoreView is open on screen.

Local viewing needs no account. Shared Spaces and Remote Access require sign-in.
See the [home guide](https://coreview.acgao.com/personal#spaces) and [remote access setup](https://coreview.acgao.com/personal#remote-access) for details.

## Screenshots

These official website images show a camera wall and an individual camera view.

<table>
  <tr>
    <th>Camera wall</th>
    <th>Single camera</th>
  </tr>
  <tr>
    <td><img src="assets/live.jpg" alt="CoreView camera wall showing entrances, outdoor areas, and indoor rooms together." width="480"></td>
    <td><img src="assets/detail.jpg" alt="CoreView single-camera view of a front entrance." width="480"></td>
  </tr>
</table>

The app icon and images come from the [official CoreView website](https://coreview.acgao.com/).

## Get CoreView

Download CoreView and try your cameras before buying a license.

- [Get CoreView on the App Store](https://apps.apple.com/us/app/coreview-for-ip-cameras/id6767356494).
- [Download CoreView for Mac](https://acgao.com/content/files/coreview/downloads/CoreView-Latest.zip).
- [Join the TestFlight beta](https://testflight.apple.com/join/dkujmNW6).

| Device | Minimum operating system |
| --- | --- |
| iPhone | iOS 18.2 |
| iPad | iPadOS 18.2 |
| Mac | macOS 15 |
| Apple TV | tvOS 18 |
| Apple Vision Pro | visionOS 26 |

A [home license](https://coreview.acgao.com/personal) costs **US$15 once per device**, is transferable, and has no subscription.
Unlicensed streams run for five minutes at a time and can restart. Licensed devices can work offline for up to 30 days.

[Schools and businesses](https://coreview.acgao.com/enterprise) use annual per-screen licensing, with deployment export and configuration through Jamf or other device management tools.
Managed displays use a separate, read-only Space. Shared Spaces and Remote Access are not available to managed deployments in this release.

## Ask a question

The [CoreView forum](https://forum.acgao.com/forums/coreview) is the place for questions, camera setup help, and feedback.
Post there if you are not sure whether a problem is a bug.

## Report a bug or request a feature

[Search existing issues](https://github.com/acgao-tech/CoreView/issues) before [opening a new issue](https://github.com/acgao-tech/CoreView/issues/new).

For a bug report, include:

- Your CoreView version, device model, and operating system version.
- The steps to reproduce the problem, what you expected, and what happened.
- Your camera model, connection type, and whether you use local, remote, or managed viewing.
- Relevant screenshots or logs, with camera passwords, access tokens, and personal information removed.

For a feature request, describe what you want to do and how the feature would help.
For private support and diagnostic attachments, use **Settings > Support** in CoreView or the [support website](https://support.acgao.com/).

## Guides and updates

Use these pages for camera setup, deployment guidance, and current product news.

- [View RTSP and ONVIF cameras on a Mac](https://coreview.acgao.com/guides/rtsp-onvif-cameras-on-mac).
- [Watch IP cameras on Apple TV](https://coreview.acgao.com/guides/ip-cameras-on-apple-tv).
- [Use UniFi Protect on a Mac](https://coreview.acgao.com/unifi-protect-mac).
- [Plan camera walls for schools and offices](https://coreview.acgao.com/school-camera-video-wall).
- [Read the release notes](https://acgao.com/coreview-release-notes/).
- [Explore CoreView articles](https://acgao.com/tag/coreview/).
