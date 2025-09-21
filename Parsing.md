# Parsing 🧮

Parse user input and strings into concrete converters and rates. Parsing is robust to different locales and spacing.

## Sizes

```dart
// SI (decimal) default
final a = ByteConverter.parse('1.5 GB');

// IEC (binary)
final b = ByteConverter.parse('2 GiB', standard: ByteStandard.iec);

// JEDEC binary with KB/MB/GB symbols
final c = ByteConverter.parse('1 MB', standard: ByteStandard.jedec); // 1 MiB

// Full-form words are supported
final d = ByteConverter.parse('1.5 megabytes');

// Bits are recognized (kb, Mb, gib, kib, etc.)
final e = ByteConverter.parse('10 megabits');

// Locale-aware: NBSP, underscore, comma as decimal
final f = ByteConverter.parse('1\u00A0234,56 KB');
```

## Big sizes

```dart
final big = BigByteConverter.parse('1.2 GiB',
  standard: ByteStandard.iec,
  rounding: RoundingMode.floor,
);
```

Rounding modes: `floor`, `ceil`, `round` (applies when the fractional value converts to bytes).

## Unified parse (auto Big/normal)

```dart
final r = parseByteSizeAuto('12.34 ZiB', standard: ByteStandard.iec);
if (r.isBig) {
  // use (r as ParsedBig).value
} else {
  // use (r as ParsedNormal).value
}
```

## Data rates

```dart
final r1 = DataRate.parse('100 Mbps');
final r2 = DataRate.parse('12.5 MB/s');
final r3 = DataRate.parse('1 KiB/s', standard: ByteStandard.iec); // throws in SI
```

Errors are thrown for invalid formats or units inconsistent with selected standard.
