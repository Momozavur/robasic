# ROBASIC

<img src="docs/robasic-startup.png" alt="ROBASIC 10.10 startup and training menu running in izApple2" width="520" />

ROBASIC 10.10 is a 1985 program for controlling the Bulgarian ROBKO-01 educational robot from a Pravetz 82. The disk images come from a 2010 AppleWin bundle.

**→ [Watch the project video (in Bulgarian)](https://www.instagram.com/p/DcBTwUxRHLe/)**

<img src="images/robko-01.webp" alt="ROBKO-01 educational robot arm" width="520" />

## Run

Download [ROBASIC.DSK](https://raw.githubusercontent.com/Momozavur/robasic/main/applewin/ROBASIC.DSK) and save it as `ROBASIC.DSK`.

**Windows:** Download and unzip [AppleWin](https://github.com/AppleWin/AppleWin/releases). Run the AppleWin executable, select `ROBASIC.DSK` using the **Drive 1** toolbar button, then click **Run** (or press **F2**) to boot the disk. The [bundled AppleWin 1.18.1](applewin/Applewin.exe) is the archived Windows version.

**macOS:** Download [izapple2-macos-universal.tar.gz](https://github.com/ivanizag/izapple2/releases/download/v2.4.0/izapple2-macos-universal.tar.gz), extract it, and put `ROBASIC.DSK` next to `izapple2`. Open Terminal in that folder and run:

```sh
./izapple2 -model base64a -cpu 6502 ROBASIC.DSK
```

In the emulator, wait for the `]` prompt, then type `BRUN ROBKO1` and press **Enter**.

Enter lowercase `mzk` to type six motor coordinates per point. Coordinate entry and the automatic cycle screen were tested in emulation. The demonstration mode (`mp`) reached the button prompt. Physical input and motor movement remain unverified.

[Original archive files](applewin/) · [Extracted startup listing and binaries](extracted/)

[CC BY 4.0](LICENSE) applies to the documentation only. The archived software retains its existing terms.
