# Getting Started 🚀

This package helps convert, format, and parse digital sizes and data rates with a clean Dart API.

## Install

Add to pubspec.yaml:

```yaml
dependencies:
  byte_converter: ^2.3.1
```

Then run `dart pub get`.

## Import

```dart
import 'package:byte_converter/byte_converter.dart';

// Optional: for locale-aware formatting (NEW in 2.3.0)
import 'package:byte_converter/byte_converter_intl.dart';
```

## First steps

```dart
final img = ByteConverter.fromMegaBytes(5.5);
print(img.toHumanReadable(SizeUnit.MB)); // "5.5 MB"
print(img.toHumanReadableAuto());        // auto-scale, e.g., "5.5 MB"

final big = BigByteConverter.fromYottaBytes(BigInt.from(2));
print(big.toHumanReadable(BigSizeUnit.YB)); // "2 YB"

final rate = DataRate.megaBitsPerSecond(100);
print(rate.toHumanReadableAuto()); // "100 Mb/s"
```

## Standards

- SI (decimal): KB, MB, GB, TB… (1000 multiplier)
- IEC (binary): KiB, MiB, GiB, TiB… (1024 multiplier)
- JEDEC (binary with KB/MB/GB symbols)

Use `ByteStandard.si | iec | jedec` for parsing/formatting choices.
