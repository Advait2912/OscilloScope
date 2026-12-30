# Contributing to OscilloScope

Thanks for helping improve the hardware and software prototype.

## Pick a change

The project needs reproducible hardware documentation, protocol tests, Flutter UI improvements and measured performance results. Check existing issues before starting a large change. If proposing a wiring or firmware change, include your exact board and relevant component details; don't assume all boards share the same pinout.

## Develop and verify

- Fork the repository and create a branch.
- For the Flutter app, open `App/ocilloscope_app`, run `flutter pub get`, then `flutter analyze` and available tests.
- For firmware, use the checked-in `adn_protocol.ioc` and matching STM32 toolchain. Document the version and hardware used.
- Test only with safe low-voltage signals and a verified test setup. Do not infer input ratings from software configuration or connect the prototype to mains.
- Capture measured timing, waveform or transfer output when proposing performance improvements. Mark untested circuitry or code clearly.

## Pull requests

Describe the change, reproduction or build instructions, test hardware or emulator, validation results and limitations. Keep changes scoped and preserve third-party driver licenses and generated-code boundaries. Avoid committing Wi-Fi credentials, tokens or local environment configuration.
