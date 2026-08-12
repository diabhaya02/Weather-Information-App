# Weather Information App

## Overview
I built this Weather Information App in Java Swing for a quick, no-frills desktop tool to check the weather (Eck, 2022). It talks to the OpenWeatherMap API and pulls live data for whatever city you type in: temperature, humidity, wind speed, and general conditions. Instead of just dumping numbers on the screen, I wanted it to feel a bit more finished, so I added a few extra pieces: hand-drawn weather icons (no image files, just Graphics2D shapes), a metric/imperial toggle, a rough short-term forecast, a running search log, and a background that changes color depending on the time of day.

## Key Features
* **Live API Connection:** Sends an HTTP GET request to OpenWeatherMap and parses the JSON response manually, without any external JSON library (Eck, 2022).
* **Graphical User Interface:** Built with plain Java Swing components (`JFrame`, `JPanel`, `JLabel`, etc.) for a simple, readable layout (M.G.A., 2022).
* **Custom Weather Icons:** Icons for sun, clouds, rain, and thunderstorms are all drawn at runtime using `Graphics2D`, no image assets involved. There's even a small helper method just for drawing the cloud shape since it gets reused across a few of the icons.
* **Unit Toggling:** A dropdown lets you flip the displayed temperature and wind speed between Metric (°C, m/s) and Imperial (°F, mph) after the fact, without re-fetching data.
* **Short-Term Forecast & Logging:** Generates short-term predictions and logs previous search queries with timestamps.
* **Dynamic Time Themes:** Automatically shifts background color palettes according to the system's local time (Day, Sunset, Night).

## How to Run the Application
1. Make sure JDK 8 or later is installed (Eck, 2022).
2. Open the project in your IDE of choice such as Eclipse.
3. Add your own OpenWeatherMap API key to the `API_KEY` variable in `WeatherApp.java`.
4. Compile and run `WeatherApp.java`.
5. Type a city into the search box and hit "Search Weather."

## Understanding the System Inputs and Outputs

### 1. Application Inputs
* **City Name Input:** Typed into a `JTextField`, trimmed and checked so an empty search doesn't go through (M.G.A., 2022).
* **Unit Dropdown Selection:** A `JComboBox` with two options, Metric or Imperial.
* **Button Action Event:** Clicking "Search Weather" triggers the API call through an action listener (Eck, 2022).
* **API Response Data:** Raw JSON text from OpenWeatherMap, which gets picked apart manually by a small `extractJsonValue` helper looking for specific keys like temp, humidity, and speed.
* **System Clock Input:** `LocalTime.now()` is checked both when the app loads and after every search, to decide which background color applies.

### 2. Application Outputs
* **Formatted Weather Metrics:** Temperature, humidity, and wind speed shown through `JLabel`s, updated after each successful search.
* **Custom Weather Icons:** A `BufferedImage` gets built on the fly depending on the returned condition (Clear, Rain, Clouds, Thunderstorm, or a fallback "sun behind cloud" for anything else) and displayed as an `ImageIcon` (Eck, 2022).
* **Short-Term Forecast Display:** A read-only `JTextArea` showing two quick estimates: temperature in a few hours and a rough guess for tomorrow.
* **Search History Log:** Every successful search gets appended to a second `JTextArea`, with a `[HH:mm:ss]` timestamp and the recorded temperature.
* **Dynamic Background Colors:** The main panel's background switches between light blue for day time, peach for evening, and dark slate for night based on the current hour.
* **Error Popups:** A `JOptionPane` alert shows up if the city field is left blank or if the API call fails for any reason (M.G.A., 2022).

## References
* Eck, D. J. (2022). *Introduction to programming using java version 9, JavaFX edition*. Licensed under CC 4.0. https://math.hws.edu/javanotes/
* M.G.A. (2022, November 20). *Java GUI programming: An overview for beginners*. Entri Blog. https://entri.app/blog/java-gui-programming-an-overview-for-beginners/
