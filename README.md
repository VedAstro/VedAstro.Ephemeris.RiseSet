# 🌅 Sunrise, Sunset & Twilight · VedAstro Ephemeris

![A timeline of civil dawn, sunrise, and solar noon in Dallas](./docs/example.png)

Plan a dawn hike, a sunset photo, or a daytime observation. Find sunrise, sunset, twilight, and solar noon.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Sunrise-Sunset-Twilight-Times-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## When does a usable observing window begin?

Sunset and the end of twilight answer different questions. Civil, nautical and astronomical twilight end in the evening when the Sun’s center reaches 6°, 12° and 18° below the horizon respectively. An observer planning to see faint objects may need a later start than a photographer planning a twilight exposure. [U.S. Naval Observatory definitions of rise, set and twilight](https://aa.usno.navy.mil/faq/RST_defs).

### Planning one night at one site

Request evening astronomical twilight for the Sun, then request the target’s set time at the same site. Compare the UTC dates as well as the clock times when the window crosses midnight. At high latitudes the Sun may never reach the selected depression during the search.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py dawn-hike
```

**Node.js 22+**

```sh
npm ci
node run.cjs dawn-hike
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **When is sunrise in Dallas on the chosen day?**
   Run `dawn-hike`. Read the event time in UTC and convert it to local time for the trip.

2. **When did the Sun set in Dallas on April 8?**
   Run `evening-photo`. The UTC date may be April 9. Convert the event to Dallas local time when planning an outing.

3. **When does civil twilight start before sunrise?**
   Run `civil-dawn`. Compare its event time with the dawn-hike result.

4. **When is sunrise in London on the same date?**
   Run `london-sunrise`. Compare the UTC event with Dallas. Convert to local time before making a plan.

5. **When does the Sun cross the local meridian in Dallas?**
   Run `dallas-solar-noon`. An upper transit marks solar noon. Compare it with the wall-clock time.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**When is sunrise in Dallas on the chosen day?**

Read the event time in UTC and convert it to local time for the trip. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "eventType": "Rise",
  "event": {
    "utc": {
      "year": 2024,
      "month": 4,
      "day": 8,
      "hour": 12,
      "minute": 5,
      "second": 29.4549
    }
  }
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisRiseSet` with these inputs.

```json
{
  "time": "2024-04-08T00:00:00Z",
  "objectName": "Sun",
  "latitude": 32.78,
  "longitude": -96.8,
  "eventType": "Rise",
  "convention": "Apparent"
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java dawn-hike
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . dawn-hike
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart dawn-hike
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php dawn-hike
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
