If it seems like the project is dead, it's not. I'm simply working on a branch, or if I'm not adding code, I'm still maintaining https://github.com/adriabama06/FFmpeg-Builds-Archive where I add new Ffmpeg builds.  

TODO (Not necessarily in order):
- [ ] You helping ;D https://github.com/adriabama06/ffmpeg-version-manager/issues
- [ ] Support other envs that not are bash, like fish or zsh
- [ ] Support Mac

# FFmpeg Version Manager

A command-line tool to manage multiple versions of FFmpeg, enabling seamless switching between different versions for development and testing.

## Download
Downloads are available at [releases](https://github.com/adriabama06/ffmpeg-version-manager/releases) page.

## Features

- Switch between pre-defined FFmpeg versions
- Pre-built binaries available for download (see [Releases](https://github.com/adriabama06/ffmpeg-version-manager/releases))
- Build from source for custom versions
- Cross-platform support (Linux, Windows)

*Note: On Linux only works if you are using bash & ~/.bashrc, help me to improve this to more envs*

*Note: In runtime requires $HOME for bash or %USERPROFILE% for Windows (it is usually always available; this is only to advise if you are using scripts or any other env)*


## Installation

### Pre-built Binaries
Download the latest release from [GitHub Releases](https://github.com/adriabama06/ffmpeg-version-manager/releases) matching your OS.

### Building from Source
1. Clone the repository:
   ```bash
   git clone https://github.com/adriabama06/ffmpeg-version-manager.git
   cd ffmpeg-version-manager
   ```
2. Build for Linux:
   ```bash
   ./build_linux.sh
   ```
3. Build for Windows (using MSYS2 or similar):
   ```bash
   ./build_windows.sh
   ```

## Usage

After installation, use the `./ffmpeg-version-manager` command. Or on windows execute `ffmpeg-version-manager.exe`

### Example: `--help`

```text
ffmpeg-version-manager v0.2.0
Arguments:
   -h/--help              -> Print this screen.
   -u/--uninstall         -> Uninstall the current ffmpeg-vm installed and the current env.
   -i/--install <version> -> Install the version requested and creates the env. Also you can pass "latest" and it will automatically pick the last build for your os.
   -l/--list              -> Display the versions availables for your platform.
   --tui                  -> Force run terminal user interface, ignoring the rest of the arguments. -h or -l have priority, so the first argument will be the one who decides the action.

Environment variables:
   - FFMPEGVM_PATH        -> Change where ffmpeg is installed, by default is installed in $HOME/ffmpeg-vm
   - FFMPEGVM_URL         -> Change where ffmpeg versions are fetched, by default is https://raw.githubusercontent.com/adriabama06/FFmpeg-Builds-Archive/refs/heads/main/ffmpeg-list.json

Thanks for using my program ;D - https://github.com/adriabama06/ffmpeg-version-manager
```

### Example: `-l`

```text
Fetching versions from 'https://raw.githubusercontent.com/adriabama06/FFmpeg-Builds-Archive/refs/heads/main/ffmpeg-list.json'...
16 loaded for this platform
Available versions:
- 9.1
- 9.0.2 (Current)
- 9.0.1
- 9.0-psy
- 8.1.3
- 8.1.2
- 8.1
- 8.0
- 7.1.5
- 7.1.1
- 7.1
- 6.1.3
- 6.1.2
- 6.0
- 5.1.3
- 4.4.4
```

### Example: TUI

Running the program without arguments (or with `--tui`) opens the terminal user interface. Use the arrow keys to navigate and `Enter` to select an option.

```text
┌ffmpeg-version-manager v0.2.0─────────────────────────────────────────┐
│ Install      │ 9.1                                                   │
│ Uninstall    │ 9.0.2 (Current)                                       │
│ Exit         │ 9.0.1                                                 │
│              │ 9.0-psy                                               │
│              │ 8.1.3                                                 │
│              │ 8.1.2                                                 │
│              │ 8.1                                                   │
│              │ 8.0                                                   │
│              │ 7.1.5                                                 │
│              │ 7.1.1                                                 │
│              │ 7.1                                                   │
│              │ 6.1.3                                                 │
│              │ 6.1.2                                                 │
│              │ 6.0                                                   │
│              │ 5.1.3                                                 │
│              │ 4.4.4                                                 │
└──────────────┴───────────────────────────────────────────────────────┘
```

## Contributing

Contributions are welcome! Open an issue or submit a pull request.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Why in C++ and not in Go/Rust/Python/...
It's written in C++ because I wanted to practice C++ and also wanted to try writing a complete program in C++. I'm trying out several programming languages; it's good to focus on one, but you also need to be proficient with others.

## Thanks

This project uses the following libraries:

- [ftxui](https://github.com/arthursonzogni/ftxui.git)
- [nlohmann_json](https://github.com/nlohmann/json.git)
- [libcurl](https://github.com/curl/curl.git)
- [zlib](https://github.com/madler/zlib.git)
- [bzip2](https://github.com/commontk/bzip2.git)
- [xz](https://github.com/tukaani-project/xz.git)
- [libarchive](https://github.com/libarchive/libarchive.git)

And the builds from:
- https://github.com/BtbN/FFmpeg-Builds/releases stored in https://github.com/adriabama06/FFmpeg-Builds-Archive
