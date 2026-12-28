# Caldera for Windows, Radeon RX 9070 series

An unofficial Windows build of [Caldera](https://github.com/yassinsolim/caldera), packed so that it runs with only AMD's display driver.
ROCm, Python and the Visual C++ runtime do not have to be installed.

Caldera is the work of its authors, under the MIT licence. Nothing in it was changed for this build. Please report problems with this
package here, not to them.

## What it runs on

- Windows 11, 64-bit
- A card with the `gfx1201` architecture: Radeon RX 9070, RX 9070 XT or RX 9070 GRE. It has been tried on an RX 9070 XT only.
- A current AMD display driver, which brings `amdhip64_7.dll`

## Use

Download the zip from [Releases](https://github.com/safwyls/caldera-windows/releases), compare its SHA-256 with the one in the release notes,
and unpack it. Models are not included; there are some at
[yassinsolim/Qwen4-35B-A3B-Caldera](https://huggingface.co/yassinsolim/Qwen4-35B-A3B-Caldera). Then see Caldera's own documentation, which is
in the `docs` folder of the package. The program is `bin\basalt.exe`. It is not signed.

## What is in it

| | Licence |
|---|---|
| Caldera, built with the HIP backend for `gfx1201` | MIT, `LICENSE` and `THIRD_PARTY_LICENSES` |
| hipBLAS, hipBLASLt and rocBLAS from AMD's HIP SDK 7.2, with the kernels for `gfx1201` only | MIT, `licenses` |
| CPython 3.12 and the packages in Caldera's `requirements.txt` | their own, in `.venv\Scripts` |
| Microsoft's Visual C++ runtime | Microsoft's terms for redistributable files |

AMD's HIP runtime is not in it, as that comes with the display driver.
