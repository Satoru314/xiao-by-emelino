emelinoでタイマー使ってLEDチカチカした

# xiao-by-emelino

Emelino application for Raspberry Pi Pico (`raspberry-pi-pico`).

## Build

```sh
emelino build
```

The first build reports missing tools or SDKs and prints commands for the bundled
Ubuntu / WSL setup scripts. Run those commands and load `.local/env.sh` in each
new terminal before building. You can reuse an existing toolchain with `ARM_GCC`
and the board SDK environment variables; see the
[setup guide](https://github.com/aoi-netai/emelino/blob/main/docs/setup.md).

Generate C without Python, a cross compiler or an SDK:

```sh
emelino build --emit c
```

`src/main.emel` turns on the onboard LED. `pub fn main() -> Int` is the entry;
Emelino selects its C export automatically. Add modules anywhere under `src/`;
they are collected automatically. Build settings live in `Emelino.toml`.

Generated C, headers and replay inputs are under
`target/emelino/raspberry-pi-pico/generated/`. Firmware and build logs are under the adjacent
`firmware/` directory. A successful firmware build publishes `firmware.json`.
Writing the firmware to a physical board is a separate step.

## Editor

Use the Emela VS Code extension with the absolute path to this CLI:

```json
{
  "emela.serverPath": "/absolute/path/to/emelino"
}
```

The extension starts `emelino lsp`. Completion, diagnostics, hover and go to
definition work without an SDK. See the [language server guide](https://github.com/aoi-netai/emelino/blob/main/docs/lsp.md).
