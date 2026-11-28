# Flutter Android app scaffold
This directory is the Android Flutter companion scaffold. The current screen is UI-only: the add button queues a URL, and Browser opens entered URLs externally. It is not yet a production download engine.

For a production build, implement downloads with Dio and persist the queue; Android background downloads require a foreground service/notification (e.g. a maintained downloader plugin), and segmented downloading must validate HTTP `Accept-Ranges: bytes`, merge segment files safely, and handle servers that ignore Range. WebView is Android/iOS only; browser build should use a web navigation alternative.

Generate platform files: `flutter create . --platforms android,web`, then `flutter pub get`. Test on real devices before release.
