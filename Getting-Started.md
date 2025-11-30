# Getting Started 🚀

This package helps convert, format, and parse digital sizes and data rates with a clean Dart API.

## Install

Add to pubspec.yaml:

```yaml
dependencies:
  byte_converter: ^2.5.0
```

Then run `dart pub get`.

## Import Options

```dart
// Core functionality (most use cases)
import 'package:byte_converter/byte_converter.dart';

// Full library: statistics, streaming, interop adapters
import 'package:byte_converter/byte_converter_full.dart';

// Localization with intl package
import 'package:byte_converter/byte_converter_intl.dart';

// Lightweight (no intl dependency)
import 'package:byte_converter/byte_converter_lite.dart';
```

### What's in each import?

| Import | Contents |
|--------|----------|
| `byte_converter.dart` | `ByteConverter`, `DataRate`, `BigByteConverter`, namespaces, extensions, `TransferPlan`, `StorageProfile` |
| `byte_converter_full.dart` | Everything above + `ByteStats`, `TDigest`, `StreamInstrumentation`, `InteropAdapters`, `FormatterSnapshot` |
| `byte_converter_intl.dart` | Full i18n with `intl` package number formatting |
| `byte_converter_lite.dart` | Core features without `intl` dependency |

## First steps

```dart
final img = ByteConverter.fromMegaBytes(5.5);

// Namespace API (recommended)
print(img.display.auto());               // "5.5 MB"
print(img.display.inUnit(SizeUnit.MB));  // "5.5 MB"

// BigInt for massive values
final big = BigByteConverter.fromYottaBytes(BigInt.from(2));
print(big.toHumanReadable(BigSizeUnit.YB)); // "2 YB"

// Data rates
final rate = DataRate.megaBitsPerSecond(100);
print(rate.toHumanReadableAuto()); // "100 Mb/s"
```

## Namespace APIs

Access extended functionality through dedicated namespaces:

```dart
final size = ByteConverter.fromMegaBytes(1536); // 1.5 GB

// Display formats
print(size.display.auto());       // "1.5 GB"
print(size.display.fuzzy());      // "about 1.5 GB"
print(size.display.scientific()); // "1.5 × 10⁹ B"
print(size.display.gnu());          // "1.5G"

// Storage alignment
print(size.storage.sectors);      // disk sectors
print(size.storage.blocks);       // 4KB blocks
print(size.storage.roundToBlock()); // aligned to block boundary

// Rate calculations
print(size.rate.bitsPerSecond);   // as bits/second
final rate = DataRate.megaBitsPerSecond(100);
print(size.rate.transferTime(rate)); // Duration

// Comparisons
final total = ByteConverter.fromGigaBytes(10);
print(size.compare.percentOf(total));     // 15.0
print(size.compare.percentageBar(total)); // "███░░░░░░░"

// Structured output
print(size.output.asMap);    // {'value': 1.5, 'unit': 'GB', ...}
print(size.output.asJson()); // JSON string

// Accessibility
print(size.accessibility.screenReader()); // "one point five gigabytes"
```

## Standards

- SI (decimal): KB, MB, GB, TB… (1000 multiplier)
- IEC (binary): KiB, MiB, GiB, TiB… (1024 multiplier)
- JEDEC (binary with KB/MB/GB symbols)

Use `ByteStandard.si | iec | jedec` for parsing/formatting choices.

## Next steps

- [[Usage]] - Full usage examples
- [[Formatting]] - Formatting options
- [[Parsing]] - String parsing
- [[Utilities]] - Display, comparison, accessibility utilities
- [[Extensions]] - Fluent extensions on int/double/BigInt
