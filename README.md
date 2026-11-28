# SMHI Weather Radar

[HACS custom repository](https://hacs.xyz/docs/faq/custom_repositories)

SMHI Weather Radar brings the SMHI Sweden composite radar into Home Assistant. See precipitation on a national or local map, check how close it is, and get an estimate of when it might reach your location. The integration also shows precipitation type, thunder probability and relevant SMHI weather warnings.

## Requirements

- Home Assistant **2025.12.0 or newer**.
- A location inside the SMHI Sweden composite extent and internet access to SMHI's open-data services.

## Installation

### HACS

1. In HACS, open the menu in the top right and select **Custom repositories**.
2. Add [swetoast/smhi_weather_radar](https://github.com/swetoast/smhi_weather_radar) as an **Integration**.
3. Find **SMHI Weather Radar**, download it and restart Home Assistant.
4. Go to **Settings → Devices & services → Add integration** and select **SMHI Weather Radar**.

### Manual

1. Copy the repository's `custom_components/smhi_radar` folder, including its assets, into `custom_components` in your Home Assistant configuration directory. The resulting path is `custom_components/smhi_radar/` relative to that directory.
2. Restart Home Assistant, then add **SMHI Weather Radar** from **Settings → Devices & services → Add integration**.

If the Home Assistant location is outside the composite extent, initial setup reports a coverage error. Use a location inside the extent.

## Configuration

Setup uses your Home Assistant location and requires no fields. The integration supports one configuration entry. To change the location or map settings, select **Configure** on the integration. Saving reloads the entry.

| Option | Default | What it controls |
|---|---|---|
| Update interval | 5 min | How often to check for a radar frame (5–60 min). |
| Data freshness threshold | 15 min | Maximum frame age before **Radar data current** turns off (5–180 min). |
| Local map radius | 100 km | Distance from the centre to an edge of the local map (25–300 km). Also sets the search distance for the nearest precipitation sensors. |
| Nearby radius | 10 km | Area checked for **Precipitation nearby** and **Highest intensity nearby** (1–50 km). Marked with a dashed ring on the local map. |
| People on the map | None | Optional `person` entities. People with coordinates can appear on either map when in view. |
| Animate the last hour | Off | Loops the available frames from the last hour in both images as animated PNGs. |
| Use Home Assistant location | On | Turn off to pick a custom location in the next step. Locations outside the composite extent are rejected. |

The maps use a dark basemap with borders, no city labels, and timestamps in Home Assistant's local time. A home marker identifies the configured location, including when you pick a custom point. The images show the SMHI radar layer, not the forecast or estimates used to fill radar gaps. Add either image entity to your dashboard to see it there.

## Entities

| Entity | Type | What it shows |
|---|---|---|
| Weather radar | Image | The full Sweden composite on a map. |
| Local weather radar | Image | A map centred on the configured location. |
| Precipitation intensity | Sensor | Current precipitation rate at the configured point, in mm/h. May use an estimate or forecast where radar coverage is missing. |
| Reflectivity | Sensor | Measured radar reflectivity at the point, in dBZ. Disabled by default. |
| Observation time | Sensor | Timestamp of the newest radar frame in use. |
| Highest intensity nearby | Sensor | Highest known rate within the nearby radius, in mm/h. Not supplied by the point forecast. |
| Nearest precipitation distance | Sensor | Distance to the closest precipitation found within the local map radius, in km. |
| Nearest precipitation direction | Sensor | Compass direction to the same precipitation, with `bearing` in degrees. |
| Precipitation expected in | Sensor | Minutes until an estimated arrival. Updates once a minute and shows `0` once the estimate is due. |
| Highest intensity next hour | Sensor | Peak rate in mm/h. Uses the radar projection within roughly 3 km, from the newest frame, or falls back to the highest SMHI forecast interval rate overlapping the next hour. |
| Precipitation type | Sensor | Estimated type when conditions at the point or nearby indicate precipitation. Uses the SMHI point forecast, not the radar colours. A wet reading nearby does not mean precipitation has reached your exact location. |
| Thunder probability | Sensor | Thunderstorm probability for the current forecast interval, in percent. This is not lightning detection. |
| Precipitation next 24 hours | Sensor | Expected precipitation over the next 24 hours, in mm, from the forecast ensemble mean. |
| Weather warning | Sensor | Highest matching SMHI level for rain, snow or thunder: `none`, `message`, `yellow`, `orange` or `red`. Includes current and upcoming warnings whose area contains the configured point; ended warnings are excluded. |
| Radar coverage | Sensor | `full`, `filled` or `gap`, based on radar stations' latest deliveries. Unknown if station status is missing or too old. |
| Radar data current | Binary sensor | On when the radar frame is no older than the configured freshness threshold. |
| Precipitation nearby | Binary sensor | On when precipitation is detected or estimated within the nearby radius. If radar cannot answer, it may instead reflect likely precipitation at the forecast point. |

### Useful attributes

- **Precipitation expected in:** `source` distinguishes `radar` from `forecast`; `arrival` is the estimated timestamp. `status` describes the radar calculation (`ok`, `no_rain`, `uncertain` or `insufficient_history`), even when the arrival comes from the forecast. `radar_time` and `radar_horizon_minutes` indicate the frame and, when available, how far the estimate could follow the precipitation. `motion_pairs`, `motion_speed_kmh`, `motion_heading` and `motion_heading_direction` describe the estimated motion. `forecast` contains radar intensity samples at five-minute steps from the frame time and can be empty or contain unknown values. `forecast_probability` and `forecast_amount` describe the SMHI interval if it supplied the arrival; `expected_type` uses the forecast at the estimated arrival time.
- **Precipitation type:** `forecast_type` is the type reported by SMHI, while `frozen_part` gives the forecast frozen fraction when supplied. When precipitation is indicated but SMHI does not specify a type, the integration can estimate it using frozen precipitation probability or air temperature.
- **Thunder probability:** `max_next_6h` and `max_next_6h_at` show the peak probability in the next six hours and its time.
- **Precipitation next 24 hours:** `min`, `max` and `max_probability` show the forecast amount range and highest probability when available.
- **Radar coverage:** `offline_radars` lists sites not delivering recently. `radars` lists sites nearest first, with `name`, `distance_km`, `online` and `last_data`.
- **Weather warning:** `warnings` contains each matching area's event, level, description, area name, start and end. Descriptions use Swedish for Swedish Home Assistant installations and English otherwise, with Swedish as a fallback.

## How the radar and forecast work together

The integration keeps up to an hour of radar frames and tries to fetch recent frames at startup. To estimate motion it compares pairs from the most recent 30 minutes, using frames 10 to 30 minutes apart. It accepts movement only when enough pairs agree. It then checks the projected precipitation minute by minute, up to 60 minutes from the newest frame, in an area roughly 3 km around the configured point. This area is separate from the configurable nearby radius. A radar gap can shorten the usable horizon.

If the radar provides no arrival but can look ahead confidently, the integration checks the SMHI point forecast from the end of the usable radar horizon. If radar motion is uncertain or there is not enough history, the forecast search can start now. The fallback looks for the first qualifying interval in the next 24 hours with at least a 50% probability and a positive expected amount. The countdown is unknown if neither source provides an arrival. A value of `0` means the estimate is due or past due; it is not proof of precipitation at the exact point. Forecast timing is interval-based, and radar extrapolation cannot predict a shower that has not formed yet.

## Radar coverage and data sources

A transparent radar pixel can mean either no precipitation was detected or no radar was measuring there. When station status is available, the integration treats a site as online if it delivered data within the last 30 minutes. **Radar coverage** is `full` if the closest radar is online, `filled` if it is offline but an online neighbour is within about 140 km, and `gap` otherwise. This status describes the station-based coverage estimate, not a guarantee that every pixel has data.

In a known gap, the integration can trace precipitation from covered areas using observations up to 30 minutes old when it has a usable motion estimate. The point forecast can fill in some sensor values, but cannot supply a direction, distance or nearby maximum. Reflectivity is never extrapolated. When station status is unavailable, the integration still analyses the composite, but cannot identify outages using station status.

| `source` | Meaning |
|---|---|
| `measured` | Derived from radar observations. Precipitation rates are calculated from reflectivity. |
| `extrapolated` | The reading uses radar observations traced into a coverage gap, or the nearby area includes such estimates. |
| `radar` | A short-term radar estimate used for arrival or the next-hour peak. |
| `forecast` | From SMHI's point forecast. For **Precipitation nearby**, this means likely precipitation at the configured point, not a detection within the radius. |

## Updates and troubleshooting

- **The map looks clear but a sensor expects precipitation:** Check `source` and **Radar coverage**. Estimated gap data and the point forecast are not painted onto the maps.
- **The image is not changing:** Check **Observation time** and **Radar data current**. If a radar request fails after a successful update, the integration keeps the last successful data rather than clearing the maps.
- **The countdown is unknown:** Check the radar `status`. The integration may not have enough history or a reliable motion estimate, and the point forecast may not contain a qualifying interval.
- **Forecast or warning data is missing:** On successful radar update cycles, the integration checks the SMHI `snow1g` point forecast when due (30 min) and radar status and warnings when due (10 min each). Failed requests can leave the last successful responses in use. On a successful radar cycle, cached forecasts older than three hours, warnings older than two hours and station status older than one hour are no longer used. When radar updates themselves fail, the integration retains the previous data; check freshness before relying on it.
- **Reporting a problem:** Download diagnostics from the integration's entry in Home Assistant. The export redacts configured coordinates, pixel positions and selected person entities. Review the download before sharing it and open an issue in the [issue tracker](https://github.com/swetoast/smhi_weather_radar/issues).

## Data and credits

- Radar imagery, station status, point forecast and warnings: [SMHI Open Data](https://www.smhi.se/data), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Radar site positions: WMO and OPERA radar databases.
- Basemap: [Natural Earth](https://www.naturalearthdata.com/) 1:10m, public domain.
- Marker glyphs: [Material Design Icons](https://pictogrammers.com/library/mdi/) by Pictogrammers, Pictogrammers Free License.
- Timestamp font: [Roboto](https://github.com/googlefonts/roboto), Apache License 2.0.

This project is not affiliated with SMHI.

## Development

From the repository root, in a development checkout with the test suite:

```bash
python -m pip install -r requirements_test.txt
python -m pytest
```

## License

[MIT](LICENSE).
