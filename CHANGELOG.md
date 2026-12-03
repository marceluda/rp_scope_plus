# Devbuild  changes

## v1.1.4
  - FIXED icon of the App in the App menu of Red Pitaya OS 2.07: the menu loads `<App>/info/icon/128.png` (2.04 read
    `info/icon.png`), so the App was shown without its icon. ADDED `scope++/info/icon/128.png`, `256.png` and `512.png`,
    rendered from `resources/logo.svg` with Inkscape (`--export-area-page`); `info/icon.png` kept for OS 2.04 and older.
    Only the icon and the version changed. Checked in the App menu of RP2 (OS 2.07).

## v1.1.3
  - FIXED upload of an arbitrary waveform (signal type *From file*, button *Upload* of OUT1 / OUT2) on Red Pitaya OS
    2.07: the OS removed the global `/upload_gen_ch1` / `/upload_gen_ch2` of its nginx.conf and the upload failed. The
    App now declares its own `POST /scope++/upload_gen_ch1|2` in `nginx.conf`: same result as the global ones of OS
    2.04 (body to `/tmp/gen_chN.csv` without its first 4 lines and its last line, done in Lua, no shell). The page uses
    the global location if the App one answers 404 / 405 (nginx not restarted after installing the App on 2.04).
    After installing, restart nginx (`systemctl restart redpitaya_nginx`; the global installer does it).
  - Version in the page title (it still said 1.1.2)
  - Tested on RP2 (OS 2.07): 404 of the global location, App location OK, output file byte-equal to the one of the
    OS 2.04 location, 16384 samples (139 kB); upload from the page and *From file* on OUT1 seen on the other board.

## v1.1.2
  - FIXED calibration of the board (port of lock_in+pid 2.2.17, same `src/calib.c` / `src/calib.h`): the EEPROM is
    decoded by its format, as the official library (read only, never written)
    - formats 5 / 6 ("universal": OS 2.x and every STEMlab 125-14 Gen2) and 1 / no header (2013 layout). Before, the
      App always read the 2013 layout: on a Gen2 board IN1 / IN2 showed nonsense volts and the generator a wrong
      amplitude / offset
    - user zone; if not valid the factory zone; else nominal values (1 V / 20 V, offsets 0). Warning next to the page
      title when it is not the user zone (read-only param `calib_status`: 0 user, 1 factory, 2 nominal) and one line
      `Calibration: ...` in the log of the App
    - ADC offset subtracted as the official library (it was added) and the LV offset in LV (the HV one was used in both
      ranges); channel B of long acquisitions took the offset of IN1
    - Gen2 boards (hw_rev `..._v2.0`): DAC full scale 2 V, so the generator gives the amplitude / offset typed
    - Gen1 format 1 (RP2): full scales and DAC unchanged; LV offsets +210 / -20 counts
  - Raw Mode = plain integers everywhere
    - Measure without the calibration correction (it added it); units `int` / `intpp`
    - trigger level in ADC counts (field, slider, drag; `counts`); it was taken as volts by the controller and
      limited to +-1 count by the page. Converted when Raw Mode is switched
    - Y axis of Reset Zoom / first plot +-8192 counts, Y range label in counts, title `Voltage [ int ]`; the AUTO Y
      range in counts is no longer clipped to +-1000; Raw Mode reaches the controller at once
  - AUTO: trigger level and Y range with the real full scale (they assumed 1 V) and the exact raw threshold
  - Level field in volts rounded to the step of one count (display only)
  - `format_oom()`: no exponential notation (bug 11 of the lock-in Apps; not used by this page at present)
  - `osc_fpga_cnv_cnt_to_v()` keeps the 14 ADC bits (a sign-extended sample is read right)
  - Tests (new `scope++/test/`): `calib_test.c` 38/38, `trig_level_test.c`, `raw_trigger_sim.js` 51/51
  - No FPGA of its own (factory v0.94, unchanged)

## v1.1.1
  - ADDED support for ecosystem 2.0 of RedPitaya
    - fpga.sh loads the factory v0.94 bitstream with /opt/redpitaya/sbin/overlay.sh (no FPGA of its own; fpga.conf kept for 0.9x)
    - nginx.conf with no-cache for index.html
  - ADDED root Makefile (builds the App and the zip/tar.gz packages in archive/); App Makefile rewritten
    (target/ with nginx.conf, fpga.conf and fpga.sh 755, packages in archive/, robust clean, upload with all the files)
  - settings.sh uses the Linaro 2015.02 toolchain
  - Ecosystem 2.0 web fixes, ported from rp_dummy_simulator v0.1.1 / rp_lock-in_pid_h_hf v0.3.8
    - FIXED E3: parameters are sent in chunks of at most 600 B (only changed and finite values, with retries)
    - App status is probed safely before polling /data (with cautious mode); the App is started robustly (with retries and verification)
    - ADDED "took control" detection when another client claims the board
    - ADDED save and restore of the App state in the browser (PIDs are restored disabled)
    - FIXED Config -> load (read-only keys are no longer sent)
    - FIXED second of two quick consecutive changes being lost while a POST was in flight
    - FIXED Enter in a field (Enter is prevented, forms use novalidate)
  - FIXED main.c: GUI xmin/xmax are taken from rp_main_params (partial POSTs); controller linked with -lm -lpthread
  - FIXED frozen oscilloscope with the v0.94 FPGA of ecosystem 2.0: the trigger lock is cleared (write 1 to 0x94) before arming
    and the end of the acquisition is detected with conf bit 4; still compatible with 0.9x
  - FIXED time scale after Restart (the scale is saved in seconds and restored with the server time units)
  - FIXED X axis after a restore (the plot starts with the server time window)
  - FIXED quick time scale clicks during a POST: they are queued and only the last one runs with the server units
  - FIXED Raw Mode button state: it is loaded from the server
  - Removed a debug console.log

## scope++-1.1.0-3-devbuild
  - Added features:
    - Save Config
    - Raw Mode

## scope++-1.1.0-0-devbuild
  - This is the starting point
