# Horizonte RF for SDR#

**[Download the latest Horizonte RF + RTL-SDR driver](https://github.com/py2ada/Horizonte-RF-SDRSharp/releases/latest)** · [Report an issue](https://github.com/py2ada/Horizonte-RF-SDRSharp/issues) · [PY2ADA Experiments](https://py2ada.blogspot.com/)

Horizonte RF helps you reduce noise and isolate interference while listening to shortwave stations in SDR# Studio. Learn the noise on a nearby empty channel, return to the station and switch processing on and off to hear the difference.

## Fresh install · RTL-SDR Blog V4L

1. Download [SDR# x64](https://airspy.com/download/) and extract it. Leave SDR# closed.
2. Connect the V4L. Run [Zadig](https://zadig.akeo.ie/) as administrator. Select **Options → List All Devices**. Choose the V4L **Bulk-In, Interface (Interface 0)** and verify **0BDA 2838 00**. If unsure, stop and check the [official guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/). Choose **WinUSB** and click **Install Driver** or **Replace Driver**. Skip this change if WinUSB is already on the left.
3. [Download the latest Horizonte RF + RTL-SDR driver](https://github.com/py2ada/Horizonte-RF-SDRSharp/releases/latest). Under **Assets**, select **Horizonte-RF-…-x64.zip**. Skip the source archives. Extract once. Open the extracted folder and copy the two DLLs as shown below. Create the subfolder if needed.
4. Connect the antenna. Open SDR#, select **RTL-SDR USB → Quadrature sampling**, start reception and open **Horizonte RF** from the panels menu.

| File | Where to copy it |
| --- | --- |
| `rtlsdr.dll` | Next to `SDRSharp.dotnet8.exe` |
| `SDRSharp.HorizonteRF.dll` | Inside `Plugins\HorizonteRF` in the SDR# folder |

> [!IMPORTANT]
> **Receiver compatibility in HF**
>
> - **RTL-SDR Blog V4L** — Tested with SDR# Studio 1921 x64. The included driver 1.2 RC2 supports manual IF gain.
> - **RTL-SDR Blog V4** — I have not tested this receiver. Support remains experimental. If SDR# already works with the [official driver](https://www.rtl-sdr.com/V4/), keep it.
> - **RTL-SDR Blog V3 with Nooelec Ham It Up** — Tested in quadrature mode with manual IF gain. In a separate V3 test using direct sampling (Q branch), SDR# received samples but I could not receive the intended station.

RTL-SDR driver 1.2 RC2. [Driver source and license (GPL-2.0-or-later)](https://github.com/py2ada/Horizonte-RF-SDRSharp/releases/download/v0.9.0/RTL-SDR-1.2-RC2-source.zip) · [Official V4L page](https://www.rtl-sdr.com/rtl-sdr-blog-v4l-lite-now-available-for-purchase/)

## Requirements and compatibility

| Component | Tested configuration |
| --- | --- |
| Operating system | Windows 10, 64-bit |
| Host | SDR# Studio build 1921, x64, running on .NET 8 |
| Receiver | A working SDR# receiver and driver. Tested with the RTL-SDR Blog V4L. |
| Storage | Write access to the SDR# folder for local diagnostic logs |
| Modes | AM, USB, LSB and CW. NFM and WFM are unsupported in this release. |

Written in **C#** using **.NET 8** and **Windows Forms**. This repository distributes the compiled x64 plugin. No compiler or .NET SDK is needed to install it.

Other SDR# builds and 32-bit editions are untested.

## Two stages of processing

**Before demodulation · Channel I/Q**

- Learn a noise profile, reduce background noise and enhance the wanted signal. The reduction and boost controls set ceilings. Actual levels depend on the signal.
- Click an interferer on the waterfall or drag across a fixed frequency range. View the processed channel in the spectrum and waterfall.
- In AM, reconstruct a damaged section using the opposite sideband. A notch attenuates a frequency range. Reconstruction uses information from the other sideband to fill that range. It needs a stable carrier and a usable opposite sideband. If either is missing, the target may only be attenuated.

**After demodulation · AM audio**

- Learn harmonic hum on an empty channel. Review the detected frequencies and apply narrow cuts to reduce hum while limiting the effect on nearby speech frequencies. This stage affects audio only, so use an audio recording to evaluate it.

The **Recording** tab saves audio or tuned-channel I/Q. The **RF Noise Blanker** panel offers SDR# Native and Horizonte Adaptive. Both the blanker and the SDR# **AGC** operate independently of Horizonte's **Active** switch.

## First listening test

1. Find an empty channel within 200 kHz of your station. Keep the mode, bandwidth, sample rate and receiver gain unchanged.
2. With reception running and **Monitor channel I/Q** enabled, open **Learning** and click **Learn original**. Wait 10 seconds and check the profile status.
3. Return to the station. Enable **Reduce learned noise** and leave **Enhance signal** off for this comparison.
4. Toggle **Active** in **Reception**. It starts off. Keep the volume, AGC and RF Noise Blanker settings steady. Listen for background hiss during pauses and check that consonants remain clear.

## Troubleshooting and feedback

If the panel is missing, check the folder path, SDR# build and duplicate DLLs. When reporting an issue, include your SDR# build, plugin version, receiver, mode, bandwidth and steps to reproduce the problem. Remove personal details from any logs before sharing.

Developed by **PY2ADA · Brazil**.
