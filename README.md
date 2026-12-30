# OscilloScope

**A wireless oscilloscope prototype using STM32, ESP32 and Flutter.**

OscilloScope explores how a low-cost embedded sampling device can send waveform data to a mobile interface. The goal is an accessible learning instrument for electronics students and hobbyists, not a certified measurement product.

## How it works

```mermaid
flowchart LR
    A["Low-voltage test signal"] --> B["STM32F401 ADC + DMA"]
    B --> C["ADN parallel transfer protocol"]
    C --> D["ESP32 wireless bridge"]
    D --> E["Flutter waveform viewer"]
```

The STM32 firmware samples into a DMA buffer and transfers sample data to the ESP-side client using a custom parallel protocol. A Flutter app provides a mobile interface. This repository includes the firmware and app source; a complete tested hardware build guide and measured bandwidth specification are still needed.

## Repository guide

| Path | Purpose |
| --- | --- |
| [`adn_protocol.ioc`](adn_protocol.ioc) | STM32CubeMX project configuration (STM32F401CCU6) |
| [`Core/`](Core/) and [`Drivers/`](Drivers/) | STM32 firmware and supporting drivers |
| [`ESP Client/adn_protocol/`](ESP%20Client/adn_protocol/) | ESP client firmware |
| [`App/ocilloscope_app/`](App/ocilloscope_app/) | Flutter mobile app |
| [`arduino_test/`](arduino_test/) and [`client.py`](client.py) | Prototype and development utilities |

## Try the app

Install [Flutter](https://docs.flutter.dev/get-started/install), clone the repository and open the mobile project:

```sh
git clone https://github.com/Advait2912/OscilloScope.git
cd OscilloScope/App/ocilloscope_app
flutter pub get
flutter run
```

This starts the app on a supported emulator or connected device. Actual measurements require the compatible hardware and firmware. For embedded development, open the supplied `.ioc` configuration in STM32CubeMX/STM32CubeIDE and inspect the ESP client source.

> **Hardware safety:** This is an experimental, low-voltage prototype. Do not connect it to mains, high voltages or unknown circuitry. A verified schematic, input-protection design, component list and calibration procedure are prerequisites for reproducing the instrument safely.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful next additions are a verified schematic and bill of materials, setup instructions for the wireless client, screenshots of the viewer and repeatable waveform tests.

## License

[MIT](LICENSE). Third-party drivers retain their own applicable notices.
