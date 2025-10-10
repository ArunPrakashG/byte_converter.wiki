# Formatting 🎛️

Formatting is powered by `toHumanReadable(...)`, `toHumanReadableAuto(...)`, and the reusable `ByteFormatOptions`.

## ByteFormatOptions

```dart
class ByteFormatOptions {
  const ByteFormatOptions({
    ByteStandard standard = ByteStandard.si,
    bool useBytes = false,
    int precision = 2,
    bool showSpace = true,
    bool fullForm = false,
    Map<String, String>? fullForms,
    String? separator,
    String? spacer,
    int? minimumFractionDigits,
    int? maximumFractionDigits,
    bool signed = false,
    String? forceUnit,
    String? locale,              // NEW in 2.3.0
    bool useGrouping = true,     // NEW in 2.3.0
  });
}
```

### Key behaviors

- standard: SI | IEC | JEDEC
- useBytes: false means format using bits ("Mb", "Gi b", etc.)
- precision: decimal rounding if min/max fraction digits are not specified
- minimumFractionDigits / maximumFractionDigits: precise control of fraction digits
- showSpace/spacer: control spacing between number and unit (e.g., "1.5GB" vs "1.5 GB")
- fullForm/fullForms: use full words like "megabytes" and optionally override them
- signed: include "+" or space prefix for alignment
- forceUnit: pin to a specific unit (e.g., "MiB", "MB", "Gb"); disables auto-scaling
- **locale** (NEW in 2.3.0): locale code for intl-based decimal/grouping formatting (e.g., "de_DE", "fr_FR")
- **useGrouping** (NEW in 2.3.0): toggle thousands separators when locale is set (default: true)

### Examples

```dart
final img = ByteConverter.fromMegaBytes(1536);

// Auto-scale SI
img.toHumanReadableAuto();

// IEC with full form
img.toHumanReadableAuto(
  standard: ByteStandard.iec,
  fullForm: true,
); // e.g., "1.5 gibibytes"

// Locale-ish: comma decimal separator and min/max digits
img.toHumanReadableAuto(
  separator: ',',
  minimumFractionDigits: 1,
  maximumFractionDigits: 1,
);

// Force unit to MB regardless of value
img.toHumanReadableAuto(forceUnit: 'MB');
```

## Locale-aware formatting (NEW in 2.3.0)

Enable locale-aware number formatting using the optional `byte_converter_intl.dart` entry:

```dart
import 'package:byte_converter/byte_converter.dart';
import 'package:byte_converter/byte_converter_intl.dart';

void main() {
  // Enable locale-aware formatting
  enableByteConverterIntl();

  final size = ByteConverter(123456789);

  // German locale: decimal comma + grouping
  print(size.toHumanReadableAuto(
    locale: 'de_DE',
    forceUnit: 'MB',
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  )); // Output: 123,46 MB

  // French locale with full-form units
  final small = ByteConverter(2000);
  print(small.toHumanReadableAuto(
    locale: 'fr_FR',
    fullForm: true,
    forceUnit: 'KB',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  )); // Output: 2 kilooctets

  // Disable grouping
  final big = ByteConverter(9876543210);
  print(big.toHumanReadableAuto(
    locale: 'en_US',
    forceUnit: 'B',
    useGrouping: false,
  )); // Output: 9876543210 B

  // Disable when not needed
  disableByteConverterIntl();
}
```

### Built-in localized unit names

Three locales ship by default:

- **en**: English (kilobytes, megabytes, etc.)
- **de**: German (Kilobyte, Megabyte, etc.)
- **fr**: French (kilooctets, mégaoctets, etc.)

### Custom unit name translations

```dart
import 'package:byte_converter/byte_converter.dart';

// Register custom translations for Spanish
registerLocalizedUnitNames('es', {
  'KB': 'kilobytes-es',
  'MB': 'megabytes-es',
  'kb': 'kilobits-es',
  'mb': 'megabits-es',
});

// Use with fullForm
final size = ByteConverter(1024);
print(size.toHumanReadableAuto(
  locale: 'es_ES',
  fullForm: true,
  forceUnit: 'KB',
)); // Output: 1 kilobytes-es

// Clear custom translations when done
clearLocalizedUnitNames('es');
```
