# Piko Cam

Piko Cam is intended to receive a VDO.Ninja video stream on Windows and expose it as a virtual webcam device.

## Current milestone

The repository currently contains the Windows CI workflow for building the DirectShow virtual-camera driver base:

- Workflow: [Build Piko Cam Driver](.github/workflows/build-driver.yml)
- Upstream filter: [UnityCapture](https://github.com/schellingb/UnityCapture)
- Target OS: Windows 10/11
- Architectures: x64 and x86

The driver package is only the virtual-camera component. It does **not** yet include the Piko Cam desktop receiver, VDO.Ninja/WebRTC decoding, or the frame bridge that feeds received video into the driver. Therefore this milestone is not the finished Piko Cam application and must not be described as a ready-to-use VDO.Ninja webcam.

## Build the driver package

1. Open the Actions tab.
2. Select the Build Piko Cam Driver workflow.
3. Click Run workflow.
4. When the run completes, download the PikoCam-Driver-Windows artifact.

The package contains the DirectShow filter DLLs and upstream registration scripts. Registration requires administrator privileges.

## Licensing

The DirectShow filter source is provided by the UnityCapture project. Its filter component is MIT-licensed. See the upstream README for details and the separate license of its Unity plugin.
