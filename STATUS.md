# Status

## Test `testing` on the boards before the merge into `main` (open, 2026-12-08)

`testing` changes the host setup (uv instead of `requirements.txt`) and the
README. It also brings: the clock starts without the parts it cannot use
(`src/main.py`, `src/wlan_util.py`), and `src/main_Sensirion_SHT40.py`
reports a missing sensor or bus and stops cleanly. Also new: the notebook
`board_test.ipynb` and its kernel `ipykernel` in the dev dependencies. ty and
ruff are the only checkers; basedpyright is gone, and
`Hub75clock_MicroPythonESP.code-workspace` switches Pylance off (Mad,
2026-12-08). It needs the library change in `../Hub75_MicroPython` (test that
repo first).

Checked on the host (2026-12-08): ty and ruff pass. A run with
fake MicroPython modules (ESP32, ESP32-S3, ESP8266, nothing connected) no
longer stops; before the change it stopped on every chip (ESP32: `IndexError`
at the I2C scan). Not yet checked: real boards.

Not changed: the experiments `main_HUB75_*.py`, `main_asyncio.py`,
`main_wlan+syncNTP.py`, `main_Hub75MicroPython.py`. `main_HUB75_bitbanging.py`
uses fixed ESP32 pins and stops with `ValueError: invalid pin` on an ESP32-S3
or ESP8266.

The steps and their checks are in `board_test.ipynb`: run it cell by cell
(how to use: its first cell). Its last cell lists the results; paste them
into the chat.

### After the test

Report the results (the summary of the notebook). Then Claude fixes what
failed and opens the pull request `testing` → `main`.
