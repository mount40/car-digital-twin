# car-digital-twin

A small backend for a car "digital twin": a phone (or a simulator standing in
for one) streams OBD-II readings over a WebSocket, the server stores them,
checks each reading against normal operating ranges and pushes a warning back
the moment something drifts out of range. A Streamlit dashboard shows the live
state of the car and the history of out-of-range events.

## Pieces

| File | Role |
| --- | --- |
| `car_digital_twin_ws_daemon.py` | Async WebSocket server on `ws://localhost:8765`. Validates the sender, stores every reading in SQLite, compares eight metrics against per-metric norm ranges, logs violations and sends a warning back on the same socket. |
| `car_digital_twin_mobile_app_signals_simulator.py` | Stands in for the phone app: generates realistic OBD-II readings (battery voltage, engine load, RPM, coolant temperature, throttle, fuel level, intake pressure, MAF) and occasionally injects out-of-range values. |
| `car_digital_twin_streamlit_app.py` | Login-protected dashboard (bcrypt-hashed passwords): latest readings, charts and the out-of-range log. |
| `alternator_related_metrics_*.py` | A narrower experiment that simulates and plots only the charging-system signals. |
| `car_digital_twin_app.py` | Earlier all-in-one version, kept for reference. |

## Data model (SQLite)

- `users`: accounts for the dashboard and for authorising senders
- `obd_data`: one row per reading, per user
- `norm_ranges`: min/max per metric, seeded with sensible defaults
- `out_of_norm_logs`: every violation with its value and timestamp

## Running it

```bash
pip install -r requirements.txt
export CDT_ADMIN_PASSWORD='choose-one'          # used once to create the admin account
python car_digital_twin_ws_daemon.py            # terminal 1: the server
python car_digital_twin_mobile_app_signals_simulator.py   # terminal 2: fake car
streamlit run car_digital_twin_streamlit_app.py # terminal 3: dashboard
```

The database (`obd_data.db`) is created on first start and is not tracked.
