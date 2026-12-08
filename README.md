# No Map Launcher 🚗
<img width="1280" height="720" alt="unnamed" src="https://github.com/user-attachments/assets/dc7b5b8f-2bee-45db-bba8-86c2c38c3bd4" />

### Your car display. Your information. Your choice.

**No Map Launcher** is an dashboard experience for Android Auto that replaces the traditional map interface with a customizable, automotive-style information dashboard.

Not everyone needs a map on their car's screen all the time. Sometimes, you'd rather see the information that actually matters to you: the weather, time, calendar events, notifications, and traffic conditions.

That's exactly why this project exists.

## ✨ Features

### 🕒 Smart Clock
- Large, minimalist digital clock.
- Current date.
- Sunrise and sunset times.
- Daylight progress indicator.
- UV index.

### 🌤 Weather
- Current weather conditions.
- Temperature and feels-like temperature.
- Wind information.
- Upcoming hourly forecast.
- Weather data powered by [Open-Meteo](https://open-meteo.com/).

### 🔔 Notifications
- Displays notification icons instead of constantly showing message content.
- Groups notifications by application.
- Tap an application icon to reveal notification details.
- Automatically collapses expanded notifications.

### 📅 Calendar & Reminders
- Displays upcoming calendar events.
- Expand events to see additional details.
- Reads calendar information from your phone.

### 🚦 Traffic
- Traffic congestion indicator.
- Traffic score calculated using TomTom Traffic API.
- Designed to provide a quick overview rather than a full navigation experience.

### 🎨 Customization

Make the dashboard yours:

- Day mode.
- Night mode.
- Automatic theme switching.
- Automatic switching based on Android Auto's day/night mode or sunrise and sunset.
- Adaptive background that changes according to the time of day and weather.
- Choose between two or three dashboard widgets.
- Assign different widgets to individual screen slots.

### 🖥 Automotive-inspired interface

The interface takes inspiration from modern design language:

- Dark graphite surfaces.
- Subtle blue accents.
- Soft blurred backgrounds.
- Clean typography.
- Large, readable information.
- Interactive widgets.

The goal is simple: make the dashboard look like it belongs in a modern car, not like a phone application stretched across a screen.

## ⚙️ How it works

No Map Launcher uses the Android for Cars App Library and its navigation app category to present a custom information interface inside Android Auto.

Instead of rendering a traditional map, the application displays its own dashboard.

It is not intended to provide turn-by-turn navigation.

## 🔐 Privacy

The project is designed around local device information and external weather/traffic data providers.

- Calendar information is accessed through Android permissions.
- Notifications require explicit notification access permission.
- Location access is required for relevant weather and traffic information.
- Weather data is provided by Open-Meteo.
- Traffic information uses TomTom services.

Review the source code and provider privacy policies before enabling these permissions.

## 🚧 Project status

No Map Launcher is an experimental independent project.

Features and compatibility may vary depending on:
- Android version.
- Android Auto version.
- Vehicle head unit.
- Screen resolution and layout.
- Available permissions and API access.

## 🤝 Contributions

Ideas, bug reports, feature requests, and contributions are welcome!

If you have an idea for a useful automotive widget, feel free to open an issue or start a discussion.

## 💡 The idea behind the project

Your car already has a navigation system.

But does it really need to show a map every second of every journey?

**No Map Launcher — less map, more information.**

## ⚙️ Install
1. Download .apk
2. Use the UnknownAuto (https://github.com/GitMag/UnknownAuto/) + ADB (by Shizuku and etc.), install the app.
3. Open your phone's Settings and find Android Auto and enable Developer settings, next allow Unknown sources
4. Open the No Map Launcher and grant the application permissions at your discretion
5. On the Android Auto screen, select No Map Launcher (The autostart feature works until you select an app for viewing maps.)
