# Atmos

**A clock and weather app for the BUSY Bar.**

Atmos combines large, readable clock layouts with local weather information, including temperature, humidity, wind, conditions, and the daily high and low.

## Features

- Five clock layouts
- Temperature, weather conditions, wind, humidity, and daily high/low
- Search for a city and save the selected location
- Automatic weather refresh every 15 minutes
- Display artwork that adapts between day and night
- Persistent location and preferences

## Controls

| Control | Action |
| --- | --- |
| OK or Start, short press | Change view |
| Encoder | Change clock style while on the clock view |
| Start, long press | Open location search |
| Back, short press | Delete a character, clear search results, exit location search, or stop the app |

In location search mode, turn the encoder to select a letter or search result. Press OK to add a character or select a city. Press Start to search.

## Requirements

- A BUSY Bar
- A network connection for weather and city search
- Node.js 24 for development

## Install

```sh
npm install
npm run build
npm run app:install
npm run app:run
```

The app is named **Atmos**, while the existing installed app ID remains `app.cartertaylor.my-app` for compatibility with earlier releases.

To build from a different machine or pass a custom device address:

```sh
npm run build
npm run app:install -- --addr <host>
pm run app:run -- --addr <host>
```

You may also need `--password <password>` for a secured Wi-Fi connection.

## Development

Node.js 24 is the supported development runtime. Node 26 is not supported.

```sh
nvm use
npm ci
npm run typecheck
npm run build
```

For emulator or device workflows, the repository also provides `npx busy-cli` commands. See `AGENTS.md` for the BUSY Bar-specific development conventions.

## Weather and location

Weather and geocoding use Open-Meteo services. Weather refreshes every 15 minutes. If the network or API is unavailable, Atmos keeps a previously downloaded weather value while it is available and otherwise shows an updating or no-data state.

The default location is Lexington, Kentucky. Use the location search after a long Start press to choose another city. The selected location is stored on the device.

## Troubleshooting

- **The app does not install:** confirm that the BUSY Bar is connected over USB or that `--addr` points to the correct device.
- **Weather remains unavailable:** verify the device’s network connection and try refreshing later.
- **The build fails:** run `nvm use`, then `npm ci`, `npm run typecheck`, and `npm run build`.
- **The wrong location appears:** open location search with a long Start press and select the correct city.

## License

MIT — see [LICENSE](LICENSE).
