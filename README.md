# DualDownloader 2.0

Android download manager with a dark professional interface.

## Features
- Download from direct HTTP/HTTPS file URLs.
- Uses Wi-Fi and mobile data concurrently when both networks are available and the server supports HTTP byte-range requests.
- Automatically falls back to a regular single-network download when a server does not support split/range downloads.
- Live download progress and per-network transferred data.
- Speed test with an animated-style speedometer gauge.
- Local download history, profile and settings pages.
- Bottom navigation with slide transitions.

## Build
Open this project in Android Studio or use the included GitHub Actions workflow. The workflow builds `app/build/outputs/apk/debug/app-debug.apk`.

Note: Split downloading depends on server support for HTTP Range requests. Some websites require cookies, authentication, or a browser session and cannot be downloaded using a plain direct URL.
