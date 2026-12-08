import { device } from "@shared/device";
import manifest from "./appmeta/manifest.json";

const APP = manifest.id;
const TICK_MS = 1000;
const WEATHER_REFRESH_MS = 15 * 60 * 1000;

let locationName = localStorage.getItem("atmos-location-name") || "LEXINGTON";
let locationLatitude = Number(localStorage.getItem("atmos-latitude") || "38.04639");
let locationLongitude = Number(localStorage.getItem("atmos-longitude") || "-84.49694");
let locationTimezone = localStorage.getItem("atmos-timezone") || "America/New_York";

function weatherUrl(): string {
  return "https://api.open-meteo.com/v1/forecast" +
    "?latitude=" + locationLatitude +
    "&longitude=" + locationLongitude +
    "&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,weather_code,wind_speed_10m" +
    "&daily=temperature_2m_max,temperature_2m_min" +
    "&temperature_unit=fahrenheit&wind_speed_unit=mph" +
    "&timezone=" + encodeURIComponent(locationTimezone) +
    "&forecast_days=1";
}

const LETTERS = " ABCDEFGHIJKLMNOPQRSTUVWXYZ,-";
let locationMode = false;
let locationQuery = "";
let letterIndex = 1;
let locationResults: any[] = [];
let locationResultIndex = 0;
let locationSearching = false;

type WeatherData = {
  temp: number;
  feels: number;
  humidity: number;
  wind: number;
  code: number;
  high: number;
  low: number;
  isDay: number;
};

const faces = [
  { name: "CLASSIC", font: "large" },
  { name: "TALL", font: "extra_large" },
  { name: "BOLD", font: "bold" },
  { name: "COMPACT", font: "condensed" },
  { name: "STANDARD", font: "normal" }
];

let page = 0;
let face = 0;
let drawing = false;
let stopped = false;
let transitionPending = false;
let slideDirection = 1;
let lastElements: any[] = [];
let weatherData: WeatherData | null = null;
let weatherFailed = false;

let weatherBusy = false;

async function searchLocations(): Promise<void> {
  if (locationSearching || !locationQuery.trim()) return;

  locationSearching = true;
  locationResults = [];
  await draw();

  try {
    const url = "https://geocoding-api.open-meteo.com/v1/search?name=" +
      encodeURIComponent(locationQuery.trim()) +
      "&count=8&language=en&format=json";
    const response = await fetch(url);
    if (!response.ok) throw new Error("City search HTTP " + response.status);

    const data: any = await response.json();
    locationResults = data.results || [];
    locationResultIndex = 0;
  } catch (error) {
    console.error(APP + ": city search failed: " + String(error));
  } finally {
    locationSearching = false;
    await draw();
  }
}

async function chooseLocation(): Promise<void> {
  const city = locationResults[locationResultIndex];
  if (!city) return;

  locationName = String(city.name).toUpperCase();
  locationLatitude = city.latitude;
  locationLongitude = city.longitude;
  locationTimezone = city.timezone || "America/New_York";

  localStorage.setItem("atmos-location-name", locationName);
  localStorage.setItem("atmos-latitude", String(locationLatitude));
  localStorage.setItem("atmos-longitude", String(locationLongitude));
  localStorage.setItem("atmos-timezone", locationTimezone);

  locationMode = false;
  locationQuery = "";
  locationResults = [];
  weatherData = null;
  weatherFailed = false;

  await draw();
  void refreshWeather();
}


function clockInfo() {
  const now = new Date();
  const h = now.getHours();

  const hours = String(h % 12 || 12);
  const minutes = String(now.getMinutes()).padStart(2, "0");

  const days = ["SUN", "MON", "TUE", "WED", "THU", "FRI", "SAT"];
  const months = [
    "JAN", "FEB", "MAR", "APR", "MAY", "JUN",
    "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"
  ];

  return {
    now,
    hours,
    minutes,
    time: hours + ":" + minutes,
    period: h >= 12 ? "PM" : "AM",
    shortDate: days[now.getDay()] + " " +
      String(now.getDate()).padStart(2, "0"),
    date: days[now.getDay()] + " " +
      months[now.getMonth()] + " " +
      String(now.getDate()).padStart(2, "0")
  };
}

function weatherKind(code: number): string {
  if (code === 0) return "clear";
  if (code === 1 || code === 2) return "partly";
  if (code === 3) return "cloudy";
  if (code === 45 || code === 48) return "fog";
  if (code >= 51 && code <= 57) return "drizzle";
  if (code >= 61 && code <= 67) return "rain";
  if (code >= 71 && code <= 77) return "snow";
  if (code >= 80 && code <= 82) return "rain";
  if (code === 85 || code === 86) return "snow";
  if (code >= 95 && code <= 99) return "storm";
  return "unknown";
}

function weatherDescription(code: number): string {
  if (code === 0) return "CLEAR SKY";
  if (code === 1) return "MOSTLY CLEAR";
  if (code === 2) return "PARTLY CLOUDY";
  if (code === 3) return "OVERCAST";
  if (code === 45 || code === 48) return "FOG";
  if (code >= 51 && code <= 57) return "DRIZZLE";
  if (code >= 61 && code <= 67) return "RAIN";
  if (code >= 71 && code <= 77) return "SNOW";
  if (code >= 80 && code <= 82) return "RAIN SHOWERS";
  if (code === 85 || code === 86) return "SNOW SHOWERS";
  if (code >= 95 && code <= 99) return "THUNDERSTORM";
  return "CONDITIONS UNKNOWN";
}

function temperature(): string {
  return weatherData ? Math.round(weatherData.temp) + "°" : "--°";
}

function highLow(): string {
  if (!weatherData) return "HIGH --°   LOW --°";
  return "HIGH " + Math.round(weatherData.high) +
    "°   LOW " + Math.round(weatherData.low) + "°";
}

function txt(
  id: string,
  value: string,
  x: number,
  y: number,
  font: string,
  color: string,
  display?: string
): any {
  return {
    id,
    type: "text",
    text: value,
    x,
    y,
    font,
    color,
    ...(display ? { display } : {})
  };
}

function box(
  id: string,
  x: number,
  y: number,
  width: number,
  height: number,
  color: string,
  display?: string,
  z = 0
): any {
  return {
    id,
    type: "rectangle",
    x,
    y,
    width,
    height,
    fill: "solid",
    fill_colors: [color],
    border_width: 0,
    z_index: z,
    ...(display ? { display } : {})
  };
}

function wait(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}

/** Draws condition-specific weather artwork with stable element IDs. */

function renderElements(clock: any, night: boolean): any[] {
  const white = night ? "#FF3838FF" : "#FFFFFFFF";
  const accent = night ? "#B52B2BFF" : "#FFD166FF";

  const kind = weatherData
    ? weatherKind(weatherData.code)
    : "unknown";

  const description = weatherData
    ? weatherDescription(weatherData.code)
    : weatherFailed ? "NO DATA" : "UPDATING";

  const shortDescription = description
    .replace("THUNDERSTORM", "STORM")
    .replace("MOSTLY CLEAR", "MOSTLY CLEAR")
    .replace("PARTLY CLOUDY", "PARTLY CLOUDY")
    .replace("RAIN SHOWERS", "SHOWERS")
    .replace("SNOW SHOWERS", "SNOW");

  const temp = temperature();
  const isDay = weatherData ? weatherData.isDay === 1 : !night;

  const frontCondition =
    kind === "clear" ? (isDay ? "CLEAR" : "NIGHT") :
    kind === "partly" ? "PARTLY" :
    kind === "cloudy" ? "CLOUDY" :
    kind === "fog" ? "FOG" :
    kind === "drizzle" ? "DRIZZLE" :
    kind === "rain" ? "RAIN" :
    kind === "snow" ? "SNOW" :
    kind === "storm" ? "STORM" :
    weatherFailed ? "NO DATA" : "UPDATING";


  const elements: any[] = [];

  if (locationMode) {
    const city = locationResults[locationResultIndex];
    const cityLabel = city
      ? String(city.name) + (city.admin1 ? ", " + city.admin1 : "") +
        (city.country ? ", " + city.country : "")
      : "";

    return [
      txt("front-main", "FIND CITY", 1, 3, "small", "#FFFFFFFF"),
      txt("front-extra", "SEARCH", 45, 5, "tiny", "#FFD166FF"),
      txt("back-header", "ATMOS  /  LOCATION", 9, 7, "tiny", "#CCCCCCFF", "back"),
      txt("back-main",
        locationSearching ? "SEARCHING..." :
        city ? cityLabel : (locationQuery || "ADD CITY NAME"),
        9, 22, "normal", "#FFFFFFFF", "back"),
      txt("back-secondary",
        city ? "RESULT " + (locationResultIndex + 1) + "/" + locationResults.length :
        "WHEEL: LETTER   OK: ADD",
        9, 47, "tiny", "#FFD166FF", "back"),
      txt("back-tertiary",
        city ? "OK: SELECT   START: SEARCH" :
        "BACK: DELETE   START: SEARCH",
        9, 68, "tiny", "#AAAAAAFF", "back")
    ];
  }

  // FRONT DISPLAY: one clean line on the 72x16 panel.
  if (page === 0) {
    elements.push(txt(
      "front-main", clock.time, 1, 1,
      faces[face].font, white
    ));
    elements.push(txt(
      "front-extra", clock.period, 55, 5,
      "tiny", accent
    ));
  } else if (page === 1) {
    elements.push(txt(
      "front-main", temp, 1, 1,
      "large", white
    ));
    elements.push(txt(
      "front-extra", frontCondition, 37, 5,
      "tiny", accent
    ));
  } else {
    elements.push(txt(
      "front-main", clock.time, 1, 1,
      "normal", white
    ));
    elements.push(txt(
      "front-extra", temp, 47, 4,
      "small", accent
    ));
  }

  // BACK DISPLAY: five elements shared between all views.
  elements.push(txt(
    "back-header",
    locationName + "  " + clock.shortDate,
    9, 7, "tiny", "#CCCCCCFF", "back"
  ));

  if (page === 0) {
    elements.push(txt(
      "back-main", clock.time + " " + clock.period,
      9, 23, "large", "#FFFFFFFF", "back"
    ));
    elements.push(txt(
      "back-secondary", temp + "  " + shortDescription,
      9, 47, "small", "#DDDDDDFF", "back"
    ));
    elements.push(txt(
      "back-tertiary", highLow() + "  W" +
        (weatherData ? Math.round(weatherData.wind) : "--") + "MPH",
      9, 68, "tiny", "#AAAAAAFF", "back"
    ));
  } else if (page === 1) {
    elements.push(txt(
      "back-main", temp, 9, 20,
      "extra_large", "#FFFFFFFF", "back"
    ));
    elements.push(txt(
      "back-secondary", shortDescription +
        (weatherData
          ? "  FEELS " + Math.round(weatherData.feels) + "°"
          : ""),
      9, 47, "small", "#DDDDDDFF", "back"
    ));
    elements.push(txt(
      "back-tertiary",
      highLow() + "  RH " +
        (weatherData ? weatherData.humidity : "--") + "%",
      9, 68, "tiny", "#AAAAAAFF", "back"
    ));
  } else {
    elements.push(txt(
      "back-main", clock.time + " " + clock.period,
      9, 23, "large", "#FFFFFFFF", "back"
    ));
    elements.push(txt(
      "back-secondary", temp + "  " + shortDescription,
      9, 47, "small", "#DDDDDDFF", "back"
    ));
    elements.push(txt(
      "back-tertiary", highLow(),
      9, 68, "tiny", "#AAAAAAFF", "back"
    ));
  }

  elements.push(
    box("back-divider", 9, 43, 126, 1,
      "#555555FF", "back")
  );

  return elements;
}

function slideElements(
  elements: any[],
  frontOffset: number,
  backOffset: number,
  prefix: string
): any[] {
  return elements.map(element => {
    const copy = { ...element };
    copy.id = prefix ? prefix + "-" + element.id : element.id;

    if (typeof element.x === "number") {
      copy.x = element.x +
        (element.display === "back" ? backOffset : frontOffset);
    }

    return copy;
  });
}

async function draw(): Promise<void> {
  if (drawing || stopped) return;

  drawing = true;

  const clock = clockInfo();
  const night =
    clock.now.getHours() >= 22 ||
    clock.now.getHours() < 7;

  const animate = transitionPending;
  transitionPending = false;

  try {
    const elements = renderElements(clock, night);

    if (!animate || lastElements.length === 0) {
      await device.DisplayDraw({
        application_name: APP,
        priority: 50,
        elements
      });
      lastElements = elements;
      return;
    }

    const previous = lastElements;
    const steps = 8;

    for (let step = 0; step <= steps; step++) {
      const progress = step / steps;

      const outgoingFront =
        -Math.round(72 * progress) * slideDirection;
      const incomingFront =
        Math.round(72 * (1 - progress)) * slideDirection;

      const outgoingBack =
        -Math.round(148 * progress) * slideDirection;
      const incomingBack =
        Math.round(148 * (1 - progress)) * slideDirection;

      const frame = [
        ...slideElements(
          previous, outgoingFront, outgoingBack, ""
        ),
        ...slideElements(
          elements, incomingFront, incomingBack, "incoming"
        )
      ];

      await device.DisplayDraw({
        application_name: APP,
        priority: 50,
        elements: frame
      });

      if (step < steps) await wait(35);
    }

    // Commit the new view, then remove temporary and obsolete elements.
    await device.DisplayDraw({
      application_name: APP,
      priority: 50,
      elements
    });

    const obsoleteIds = previous
      .filter(old => !elements.some(current => current.id === old.id))
      .map(old => old.id);

    const temporaryIds = elements.map(
      element => "incoming-" + element.id
    );

    const removeIds = [...obsoleteIds, ...temporaryIds];

    if (removeIds.length > 0) {
      await device.DisplayClear({
        application_name: APP,
        element_ids: removeIds
      });
    }

    lastElements = elements;
  } finally {
    drawing = false;
  }
}

async function refreshWeather(): Promise<void> {
  if (weatherBusy || stopped) return;

  weatherBusy = true;

  try {
    const response = await fetch(weatherUrl());

    if (!response.ok) {
      throw new Error("Weather HTTP " + response.status);
    }

    const data: any = await response.json();
    const current = data.current;
    const daily = data.daily;

    if (
      !current ||
      !daily ||
      typeof current.temperature_2m !== "number" ||
      typeof current.weather_code !== "number"
    ) {
      throw new Error("Weather response was incomplete");
    }

    const temp = current.temperature_2m;

    weatherData = {
      temp,
      feels: typeof current.apparent_temperature === "number"
        ? current.apparent_temperature : temp,
      humidity: typeof current.relative_humidity_2m === "number"
        ? current.relative_humidity_2m : 0,
      wind: typeof current.wind_speed_10m === "number"
        ? current.wind_speed_10m : 0,
      code: current.weather_code,
      high: daily.temperature_2m_max &&
        typeof daily.temperature_2m_max[0] === "number"
        ? daily.temperature_2m_max[0] : temp,
      low: daily.temperature_2m_min &&
        typeof daily.temperature_2m_min[0] === "number"
        ? daily.temperature_2m_min[0] : temp,
      isDay: current.is_day === 0 ? 0 : 1
    };

    weatherFailed = false;
    console.log(APP + ": " + locationName + " weather updated");
  } catch (error) {
    weatherFailed = weatherData === null;
    console.error(APP + ": weather refresh failed: " + String(error));
  } finally {
    weatherBusy = false;
    void draw().catch(error => console.error(APP + ": " + String(error)));
  }
}

function main(): void {
  const report = (error: unknown) => {
    console.error(APP + ": " + String(error));
  };

  async function start(): Promise<void> {
    // Remove stale graphics from earlier versions of Atmos.
    try {
      await device.DisplayClear({ application_name: APP });
    } catch (error) {
      console.error(APP + ": startup display clear: " + String(error));
    }

    if (stopped) return;

    void draw().catch(report);
    void refreshWeather().catch(report);

    const timer = setInterval(() => {
      void draw().catch(report);
    }, TICK_MS);

    const weatherTimer = setInterval(() => {
      void refreshWeather().catch(report);
    }, WEATHER_REFRESH_MS);

    const unbind = listen("input", event => {
      if (stopped) return;

      if (locationMode) {
        if (
          event.key === "encoder" &&
          (event.action === "clockwise" || event.action === "counterclockwise")
        ) {
          const direction = event.action === "clockwise" ? 1 : -1;
          if (locationResults.length > 0) {
            locationResultIndex =
              (locationResultIndex + direction + locationResults.length) %
              locationResults.length;
          } else {
            letterIndex = (letterIndex + direction + LETTERS.length) %
              LETTERS.length;
          }
          void draw().catch(report);
          return;
        }

        if (event.key === "ok" && event.action === "short") {
          if (locationResults.length > 0) {
            void chooseLocation().catch(report);
          } else if (locationQuery.length < 30) {
            locationQuery += LETTERS.charAt(letterIndex);
            void draw().catch(report);
          }
          return;
        }

        if (event.key === "back" && event.action === "short") {
          if (locationResults.length > 0) {
            locationResults = [];
          } else if (locationQuery.length > 0) {
            locationQuery = locationQuery.slice(0, -1);
          } else {
            locationMode = false;
          }
          void draw().catch(report);
          return;
        }

        if (event.key === "start" && event.action === "short") {
          void searchLocations().catch(report);
          return;
        }
        return;
      }

      if (event.key === "start" && event.action === "long") {
        locationMode = true;
        locationQuery = "";
        locationResults = [];
        letterIndex = 1;
        void draw().catch(report);
        return;
      }

      if (event.key === "back" && event.action === "short") {
        stopped = true;
        clearInterval(timer);
        clearInterval(weatherTimer);
        setTimeout(unbind, 0);
        return;
      }

      if (
        (event.key === "ok" || event.key === "start") &&
        event.action === "short"
      ) {
        page = (page + 1) % 3;
        slideDirection = 1;
        transitionPending = true;
        void draw().catch(report);
        return;
      }

      if (
        page === 0 &&
        event.key === "encoder" &&
        (event.action === "clockwise" ||
         event.action === "counterclockwise")
      ) {
        face = (
          face + (event.action === "clockwise" ? 1 : 4)
        ) % faces.length;

        slideDirection =
          event.action === "clockwise" ? 1 : -1;

        transitionPending = true;
        void draw().catch(report);
      }
    });
  }

  void start().catch(report);
}
main();
