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
