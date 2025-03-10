# Sat Telemetry API Data Model

This section briefly describes the structure of the main data models used in the project. Each model is described with its respective fields and data types.

## 1. **Position**
Describes the geographic location of the satellite.

| Field          | Type      | Description                           |
|----------------|-----------|---------------------------------------|
| `height`       | `float`   | Satellite altitude (km)               |
| `latitude`     | `float`   | Geographic latitude (degrees)         |
| `longitude`    | `float`   | Geographic longitude (degrees)        |
| `last_updated` | `datetime`| Date and time of the last update      |

---

## 2. **PowerStatus**
Describes the power status of the satellite.

| Field                  | Type       | Description                                     |
|------------------------|------------|-------------------------------------------------|
| `power_status`         | `str`      | Power status ("ON", "OFF")                     |
| `last_power_status_at` | `datetime` | Date and time of the last power status update  |

---

## 3. **LastEvent**
Describes the last event recorded for the satellite.

| Field              | Type       | Description                                     |
|--------------------|------------|-------------------------------------------------|
| `last_event`       | `str`      | Event description (e.g., "Communication")       |
| `last_event_at`    | `datetime` | Date and time of the last event                 |

---

## 4. **Telemetry**
Represents the satellite's telemetry, including speed, temperature, power status, event, and position.

| Field             | Type         | Description                                      |
|-------------------|--------------|--------------------------------------------------|
| `id`              | `str`        | Unique identifier for the telemetry              |
| `velocity_kms`    | `float`      | Satellite speed (km/s)                           |
| `temperature_c`   | `float`      | Satellite temperature (°C)                       |
| `power_status`    | `PowerStatus`| **PowerStatus** object                           |
| `last_event`      | `LastEvent`  | **LastEvent** object                             |
| `position`        | `Position`   | **Position** object                              |
| `signal`          | `Signal`     | **Signal** object containing the signal data    |

---

## 5. **Satellite**
Describes the satellite, including its status and telemetry.

| Field         | Type        | Description                                           |
|---------------|-------------|-------------------------------------------------------|
| `id`          | `str`       | Unique identifier for the satellite                   |
| `norad_id`    | `int`       | NORAD ID of the satellite                             |
| `orbit`       | `str`       | Geocentric orbit classifications of the satellite     |
| `name`        | `str`       | Name of the satellite                                 |
| `status`      | `str`       | Operational status ("operational", "not operational") |
| `telemetry`   | `Telemetry` | **Telemetry** object containing satellite data       |

---

## 6. **Alert**
Describes an alert associated with the satellite.

| Field            | Type     | Description                                         |
|------------------|----------|-----------------------------------------------------|
| `id`             | `str`    | Unique identifier for the alert                     |
| `satellite_id`   | `str`    | ID of the satellite associated with the alert       |
| `issue`          | `str`    | Issue description (e.g., "Power supply issue")      |
| `severity`       | `str`    | Severity of the issue ("high", "medium", "low")     |

---

## 7. **AlertResponse**
API response for managing alerts.

| Field         | Type       | Description                                           |
|---------------|------------|-------------------------------------------------------|
| `message`     | `str`      | Status message related to the alert                   |
| `data`        | `Alert`    | **Alert** object containing the details of the alert |

---

## 8. **Signal**
Describes the signal data for the satellite, including power, noise ratio, and frequency.

| Field               | Type        | Description                                             |
|---------------------|-------------|---------------------------------------------------------|
| `signal_power`      | `float`     | Signal power in dB (dB units, e.g., 25.0)                |
| `signal_noise_ratio`| `float`     | Signal-to-noise ratio (SNR) in dB (e.g., 15.2)          |
| `frequency_mhz`     | `float`     | Signal frequency in MHz (e.g., 14500.0)                 |
| `last_signal_update`| `datetime`  | Date and time of the last signal update                 |

---

## 9. **Signal History**
Contains the history of the last 10 signal measurements.

| Field               | Type        | Description                                             |
|---------------------|-------------|---------------------------------------------------------|
| `signal_power`      | `float`     | Signal power in dB (dB units, e.g., 25.0)               |
| `signal_noise_ratio`| `float`     | Signal-to-noise ratio (SNR) in dB (e.g., 15.2)          |
| `frequency_mhz`     | `float`     | Signal frequency in MHz (e.g., 14500.0)                 |
| `timestamp`         | `datetime`  | Date and time when the signal measurement was recorded  |

