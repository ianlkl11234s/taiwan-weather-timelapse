# Taiwan Weather Timelapse

**Play back Taiwan's recent temperature, humidity and air pressure, hour by hour.**

The map colors a grid of squares about 3 km wide, so you can watch heat, moisture and pressure move across the island.

> **There is no working public site right now.** You can run the map on your computer with the steps below. For live weather, open [Mini Taiwan Pulse](https://mini-taiwan-pulse.itsmigu.com/?lang=en).

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/taiwan-weather-timelapse/issues)

## What you can do

- **Switch maps**: temperature, humidity or air pressure.
- **Play the timeline**: go frame by frame, or at 1x to 8x speed.
- **Compare**: put two maps side by side on a computer.
- **Read a value**: point at a square to see its number.
- **Show weather stations**: see where the 835 stations are.

## Before you use the data

- **Humidity and pressure are estimates between stations.** Temperature comes as a finished grid from the weather agency. We work out the other two from station readings.
- **Mountains are less certain.** They have fewer stations.
- **Air pressure is adjusted to sea level.** Without this step, the map would mostly show how high the land is.
- **The files hold only recent days.** A script replaces them about once a day.

Don't use this map for weather warnings. Follow the [Central Weather Administration](https://www.cwa.gov.tw/) instead.

## Run it on your computer

You need Python 3. The history of this repository is very large, so keep `--depth 1` in the command.

```bash
git clone --depth 1 https://github.com/ianlkl11234s/taiwan-weather-timelapse.git
cd taiwan-weather-timelapse/public
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The background map may show an "API key required" message, because its provider, CARTO, now asks for a key. The weather colors come from the files you downloaded.

For the formulas, limits and update scripts, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## Data and license

Weather data comes from the Central Weather Administration. Base maps come from [CARTO](https://carto.com/) and [OpenStreetMap](https://www.openstreetmap.org/).

The code uses the [MIT License](LICENSE). The data follows each source's own terms.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
