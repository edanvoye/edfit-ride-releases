# EDFIT Ride

Indoor cycling with a smart trainer, on Windows, macOS and Android. Follow structured workouts, or ride real roads with their real climbs.

### Download

| | |
|---|---|
| **Windows** 10 or 11 | [**EDFIT-Ride-windows.zip**](../../releases/latest/download/EDFIT-Ride-windows.zip) |
| **macOS** 12 or later (Apple Silicon and Intel) | [**EDFIT-Ride-macos.dmg**](../../releases/latest/download/EDFIT-Ride-macos.dmg) |
| **Android** 13 or later | [**EDFIT-Ride-android.apk**](../../releases/latest/download/EDFIT-Ride-android.apk) |

These links always give the latest version. [How to install](#install) · [What's new and older versions](../../releases)

![Climbing Alpe d'Huez on the 3D road, with power, heart rate, grade and the elevation profile](screenshots/route-ride.png)

## What it does

- **Workouts**: the trainer holds the target power, and the graph shows what comes next.
- **Routes**: loops and famous climbs from real roads and elevation, on a 3D road. The trainer gets harder uphill.
- **3D streets** (Windows and macOS): ride Paris 2024 Montmartre and Paris at Sunset through their real streets. See [below](#3d-streets).
- **Ghosts**: race your own best time.
- **Strava replay**: turn your outdoor rides into routes and race your real effort.
- **History**: totals, power records and medals.
- **Several riders** on one device, each with their own profile, devices and rides.

| | |
|---|---|
| ![A workout, with target and live power](screenshots/workout-ride.png) | ![The main menu](screenshots/menu.png) |
| ![Choosing a route](screenshots/routes.png) | ![Choosing a workout](screenshots/workouts.png) |
| ![The details of a ride](screenshots/ride-details.png) | ![History, power records and medals](screenshots/history.png) |

### 3D streets

![Riding past the Place du Tertre in Montmartre, with its terraces and painters' stalls](screenshots/route-3d-streets.jpg)

On Windows and macOS, routes marked **3D streets** can be ridden through their real surroundings, made from open map data. There are two so far:
- **Paris 2024 Montmartre**, by day, up to the Sacré-Cœur and its cobbled lanes.
- **Paris at Sunset**, 26.6 km past the Champs-Élysées, the Eiffel Tower, the Seine, the Louvre and Notre-Dame.

Open one under **Routes** and press **Download**. Each comes in two versions:
- **Simple 3D** (27 to 32 MB), in flat colours, for most computers.
- **Detailed 3D** (204 MB for Montmartre, 392 MB for Paris at Sunset, with Simple 3D included), as in the picture, for a good graphics card.

The app suggests the one that suits yours. On a Mac with an M1, Simple 3D runs best. You can change it, or go back to the usual road, under **View** on the route's page.

After the ride, the app takes up to five pictures of it: the hardest climb, a lap or power medal, the finish and the sights you passed. They stay on your computer. **Open folder** on the ride's page shows them, with an image of the ride to share.

### On a phone

It works in landscape and upright:

<p>
  <img src="screenshots/phone-route-ride.png" width="31%" alt="A route ride on a phone">
  <img src="screenshots/phone-workout-ride.png" width="31%" alt="A workout on a phone">
  <img src="screenshots/phone-menu.png" width="31%" alt="The main menu on a phone">
</p>

The rider in these pictures, Test Rider, is invented.

## What you need

- A Bluetooth **smart trainer** that supports FTMS, such as a Wahoo KICKR.
- Optional: a Bluetooth **heart rate** strap, or a watch that broadcasts heart rate.
- Optional: a **Zwift Click** (first version) for virtual gears.

No trainer at hand? Choose **Use simulated** on the Devices screen to look around.

## Install

### Windows
1. Download the zip, right-click it and choose **Extract All**.
2. Open **EDFIT Ride** in the new folder.
3. If Windows says it protected your PC, choose **More info**, then **Run anyway**. It says this because the app isn't signed with a paid certificate.

### macOS
1. Open the dmg and drag **EDFIT Ride** to **Applications**.
2. Open it. macOS blocks it the first time, because it isn't registered with Apple. Close the message.
3. Go to **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.
4. Allow **Bluetooth** when asked, or the app can't find your trainer.

### Android
1. Open the download link on the phone, then open the downloaded file.
2. If asked, allow your browser to install apps.
3. Allow **Nearby devices** when asked, or the app can't find your trainer.

### Updating
Download the new version and install it the same way. Your riders and rides are kept.

## First ride

1. Choose **New rider** and fill in your weight and FTP. Not sure of your FTP? Keep the suggested value and adjust it if the workouts feel too easy or too hard.
2. Pedal a few turns to wake the trainer, then connect it on the **Devices** screen. Close other apps that use the trainer.
3. Choose a workout or a route, and ride.

## Privacy

Your profile and rides stay on your device, unless you link the rider to an [edfit.ca](https://edfit.ca) account or connect Strava.

The app also downloads new routes and workouts from edfit.ca, and sends anonymous usage counts without a name or ID. On Windows and macOS it gets the list of 3D streets from GitHub, and the scenery itself when you ask for it. Both can be turned off with **Updates and privacy** on the first screen, which says what is sent. Maps and roads come from Esri and OpenFreeMap, whose servers see which area is shown and your IP address, like any website.

## Licences

EDFIT Ride is free to use. Its source code isn't public. The open-source parts it uses, and their licences, are listed in [THIRD-PARTY-LICENCES.txt](../../releases/latest/download/THIRD-PARTY-LICENCES.txt). Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, Esri, HERE, Garmin; roads from [OpenFreeMap](https://openfreemap.org), © OpenMapTiles. 3D streets of Paris: © Ville de Paris, © OpenStreetMap contributors and © Apur (all ODbL), © IGN (Licence Ouverte).

EDFIT Ride is an independent app. It isn't made or endorsed by Strava, Zwift, Wahoo or Garmin.
