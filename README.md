# rp_scope_plus
Extended Scope app for the Red Pitaya enviroment.

Based in [Scope App v0.95](https://github.com/RedPitaya/RedPitaya/tree/release-v0.95/apps-free/scope)
of community applications for Red Pitaya Project.

## Calibration (v1.1.2)

Volts are computed with the calibration of the board read from its EEPROM (old 2013 layout and the universal formats
5 / 6 of the OS 2.x and of the STEMlab 125-14 Gen2 boards; read only). If the user calibration is not valid the factory
one is used, else nominal values, and a warning is shown next to the page title (the line `Calibration: ...` of
`/var/log/redpitaya_nginx/debug.log` says what was read). Raw Mode shows the plain integers of the FPGA everywhere
(traces, Measure, trigger level in counts).

Host tests: `cd scope++ && gcc -Wall -Werror -Isrc -o /tmp/calib_test test/calib_test.c src/calib.c src/fpga.c -lm &&
/tmp/calib_test`, the same for `test/trig_level_test.c` (without `src/calib.c`), and `node test/raw_trigger_sim.js`.
