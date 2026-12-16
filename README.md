# onnxruntime-pod-mirror

This repo hosts a copy of Microsoft's `onnxruntime-c` CocoaPods archive. Quill's iOS build uses it while Microsoft's download host does not work.

## Why this repo exists

The `onnxruntime-c` podspec on CocoaPods trunk downloads its archive from `https://download.onnxruntime.ai`. Since about 2026-11-20, that host sends a certificate for `*.azureedge.net`, and the storage behind it returns 404. So `pod install` fails. See [microsoft/onnxruntime#34408](https://github.com/microsoft/onnxruntime/issues/34408).

## The file

| Release | File | SHA-256 |
|---|---|---|
| `v1.30.0` | `pod-archive-onnxruntime-c-1.30.0.zip` | `a4aa409f0980010c9e9c7e16eac81a325b0228f96b3c7faa7dbbdadb1307feb1` |

The file is not changed. CocoaPods downloaded it from `https://download.onnxruntime.ai/pod-archive-onnxruntime-c-1.30.0.zip` in September 2026, before the host broke. We took it from a CocoaPods cache.

Our podspec pins the SHA-256. If the file is different, CocoaPods stops the build.

## License

ONNX Runtime is Copyright (c) Microsoft Corporation and uses the MIT license. See [LICENSE](LICENSE). The archive also contains this license.

## When to remove this repo

When `https://download.onnxruntime.ai/pod-archive-onnxruntime-c-1.30.0.zip` works again, remove the mirror plugin from the iOS app. Then archive this repo.
