# Migration Guide

- **To 3.1:** nothing was removed, but some results change. See "Results that change" in the [changelog](https://github.com/ArunPrakashG/byte_converter/blob/master/CHANGELOG.md).
- **To 3.0:** the methods below marked deprecated are gone. The full old → new table is in the same changelog.
- **From `filesize`:** use `ByteConverter(n).display.auto(standard: ByteStandard.jedec)`, which gives the same KB, MB and GB values.

The rest of this page covers the move to 2.5.

This guide helps you migrate from the old API to the new namespace-based API introduced in v2.5.0.

## Overview

v2.5.0 introduces a cleaner, namespace-based API that groups related functionality together. The old methods still work but are deprecated and will be removed in v3.0.0.

**Why migrate?**

- **Cleaner code**: Related methods grouped logically
- **Better discoverability**: IDE autocomplete shows available options
- **Future-proof**: Deprecated methods will be removed in v3.0.0

## Quick Reference

| Old API (Deprecated)         | New API (Recommended)                               |
| ---------------------------- | --------------------------------------------------- |
| `size.toHumanReadableAuto()` | `size.display.auto()`                               |
| `size.toHumanReadableSI()`   | `size.display.inUnit(unit, standard: Standard.si)`  |
| `size.toHumanReadableIEC()`  | `size.display.inUnit(unit, standard: Standard.iec)` |
| `size.fuzzy`                 | `size.display.fuzzy()`                              |
| `size.sectors`               | `size.storage.sectors`                              |
| `size.blocks`                | `size.storage.blocks`                               |
| `size.pages`                 | `size.storage.pages`                                |
| `size.words`                 | `size.storage.words`                                |
| `size.roundToSector()`       | `size.storage.roundToSector()`                      |
| `size.roundToBlock()`        | `size.storage.roundToBlock()`                       |
| `size.bitsPerSecond`         | `size.rate.bitsPerSecond`                           |
| `size.kiloBitsPerSecond`     | `size.rate.kiloBitsPerSecond`                       |
| `size.megaBitsPerSecond`     | `size.rate.megaBitsPerSecond`                       |
| `size.gigaBitsPerSecond`     | `size.rate.gigaBitsPerSecond`                       |
| `size.bytesPerSecond`        | `size.rate.bytesPerSecond`                          |

## Detailed Migration Examples

### Display Namespace

**Before:**

```dart
final size = ByteConverter.fromGigaBytes(1.5);

// Deprecated methods
print(size.toHumanReadableAuto());           // "1.5 GB"
print(size.toHumanReadableSI());             // "1.5 GB"
print(size.toHumanReadableIEC());            // "1.43 GiB"
print(size.toHumanReadableJEDEC());          // "1.5 GB"
print(size.toScientificNotation());          // "1.5 × 10⁹ B"
print(size.toGnuFormat());                   // "1.5G"
```

**After:**

```dart
final size = ByteConverter.fromGigaBytes(1.5);

// New namespace API
print(size.display.auto());                  // "1.5 GB"
print(size.display.fuzzy());                 // "about 1.5 GB"
print(size.display.scientific());            // "1.5 × 10⁹ B"
print(size.display.gnu());                     // "1.5G"
print(size.display.inUnit(SizeUnit.megaBytes)); // "1536 MB"
print(size.display.compound());              // "1 GB 512 MB"
```

### Storage Namespace

**Before:**

```dart
final size = ByteConverter.fromMegaBytes(100);

// Deprecated properties
print(size.sectors);          // 204800
print(size.blocks);           // 25600
print(size.pages);            // 6400
print(size.words);            // 26214400

// Deprecated methods
final aligned = size.roundToSector();
final blockAligned = size.roundToBlock();
```

**After:**

```dart
final size = ByteConverter.fromMegaBytes(100);

// New storage namespace
print(size.storage.sectors);   // 204800
print(size.storage.blocks);    // 25600
print(size.storage.pages);     // 6400
print(size.storage.words);     // 26214400

// Alignment methods
final aligned = size.storage.roundToSector();
final blockAligned = size.storage.roundToBlock();

// New: Round to storage profile
final ssdAligned = size.storage.roundToProfile(StorageProfile.ssd);
```

### Rate Namespace

**Before:**

```dart
final size = ByteConverter.fromGigaBytes(1);

// Deprecated rate properties
print(size.bitsPerSecond);       // 8589934592.0
print(size.kiloBitsPerSecond);   // 8388608.0
print(size.megaBitsPerSecond);   // 8192.0
print(size.gigaBitsPerSecond);   // 8.0
print(size.bytesPerSecond);      // 1073741824.0
```

**After:**

```dart
final size = ByteConverter.fromGigaBytes(1);

// New rate namespace
print(size.rate.bitsPerSecond);       // 8589934592.0
print(size.rate.kiloBitsPerSecond);   // 8388608.0
print(size.rate.megaBitsPerSecond);   // 8192.0
print(size.rate.gigaBitsPerSecond);   // 8.0
print(size.rate.bytesPerSecond);      // 1073741824.0

// New: Transfer time calculations
final rate = DataRate.megaBitsPerSecond(100);
print(size.rate.transferTime(rate));  // Duration
print(size.rate.downloadTime(rate));  // Duration (alias)
```

### Compare Namespace

The compare namespace remains unchanged from v2.4.x:

```dart
final size = ByteConverter.fromGigaBytes(1.5);
final total = ByteConverter.fromGigaBytes(10);

print(size.compare.percentOf(total));      // 15.0
print(size.compare.percentageBar(total));  // "███░░░░░░░"
print(size.compare.difference(total));     // SizeDelta
```

### Output Namespace

The output namespace remains unchanged from v2.4.x:

```dart
final size = ByteConverter.fromGigaBytes(1.5);

print(size.output.asMap);     // {'bytes': 1610612736, 'unit': 'GB', ...}
print(size.output.asJson());  // JSON string
```

### Accessibility Namespace

The accessibility namespace remains unchanged from v2.4.x:

```dart
final size = ByteConverter.fromGigaBytes(1.5);

print(size.accessibility.screenReader());  // "one point five gigabytes"
```

## Imports

v2.5.0 introduces a tiered export structure:

### Core Import (most use cases)

```dart
import 'package:byte_converter/byte_converter.dart';
```

Includes: `ByteConverter`, `DataRate`, `BigByteConverter`, `BigDataRate`, namespaces, extensions, `TransferPlan`, `StorageProfile`, `ByteRange`, `SizeDelta`, `CompoundFormatOptions`.

### Full Import (advanced features)

```dart
import 'package:byte_converter/byte_converter_full.dart';
```

Adds: `ByteStats`, `TDigest`, `StreamInstrumentation`, `FormatterSnapshot`, `InteropAdapters`, `OSParsingModes`, unified parse functions, localization registration.

### Localization Import

```dart
import 'package:byte_converter/byte_converter_intl.dart';
```

Full i18n support with `intl` package number formatting.

### Lightweight Import

```dart
import 'package:byte_converter/byte_converter_lite.dart';
```

Core features without `intl` dependency.

### Migration Table

| Feature                             | Old Import                 | New Import                             |
| ----------------------------------- | -------------------------- | -------------------------------------- |
| `ByteConverter`, `DataRate`         | `byte_converter.dart`      | `byte_converter.dart`                  |
| `BigByteConverter`, `BigDataRate`   | `byte_converter.dart`      | `byte_converter.dart`                  |
| `ByteStats`, `TDigest`              | `byte_converter.dart`      | `byte_converter_full.dart`             |
| `StreamInstrumentation`             | `byte_converter.dart`      | `byte_converter_full.dart`             |
| `FormatterSnapshot`                 | `byte_converter.dart`      | `byte_converter_full.dart`             |
| `InteropAdapters`, `OSParsingModes` | `byte_converter.dart`      | `byte_converter_full.dart`             |
| `enableByteConverterIntl()`         | `byte_converter_intl.dart` | `byte_converter_intl.dart` (unchanged) |

## Timeline

| Version | Status                                    |
| ------- | ----------------------------------------- |
| v2.5.0  | Old methods deprecated with warnings      |
| v2.x.x  | Both APIs available, deprecation warnings |
| v3.0.0  | Deprecated methods removed                |

## IDE Support

If you're using VS Code or IntelliJ, deprecated methods will show with strikethrough styling. The IDE will also suggest the replacement when you hover over deprecated code.

## Questions?

If you have questions about migrating, please [open an issue](https://github.com/ArunPrakashG/byte_converter/issues) on GitHub.
