# VedAstro Ephemeris · Rise, Set, Transit & Twilight Times

Find the next sunrise, sunset, transit, or solar twilight from an observer's coordinates. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Sunrise-Sunset-Twilight-Times-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `dawn-hike` | When is sunrise in Dallas on the chosen day? | Read the event time in UTC and convert it to local time for the trip. |
| `evening-photo` | When does the Sun set for an evening photo? | Use event to find the sunset after the given starting time. |
| `civil-dawn` | When does civil twilight start before sunrise? | Compare its event time with the dawn-hike result. |

For the first scenario, the SDK calls `EphemerisRiseSet` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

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

## Run it with an SDK

Run the commands from this repository. Replace `dawn-hike` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py dawn-hike
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs dawn-hike
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java dawn-hike
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . dawn-hike
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart dawn-hike
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php dawn-hike
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
