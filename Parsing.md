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

## Safe parsing with tryParse (NEW in 2.3.0)

Non-throwing `tryParse` methods return detailed diagnostics instead of throwing exceptions:

```dart
// ByteConverter
final result = ByteConverter.tryParse('1.5 GB');
if (result.isSuccess) {
  final value = result.value!;
  print('Parsed: ${value.gigaBytes} GB');
  print('Normalized input: ${result.normalizedInput}');
  print('Detected unit: ${result.detectedUnit}');
  print('Is bit input: ${result.isBitInput}');
  print('Parsed number: ${result.parsedNumber}');
} else {
  print('Error: ${result.error!.message}');
  if (result.error!.position != null) {
    print('At position: ${result.error!.position}');
  }
}

// BigByteConverter
final bigResult = BigByteConverter.tryParse('1 EB');
if (bigResult.isSuccess) {
  print('Success: ${bigResult.value!.exaBytes} EB');
}

// DataRate
final rateResult = DataRate.tryParse('100 Mbps');
if (rateResult.isSuccess) {
  print('Rate: ${rateResult.value!.megaBitsPerSecond} Mbps');
  print('Unit: ${rateResult.detectedUnit}');
}

// Handling errors gracefully
final failed = ByteConverter.tryParse('invalid input');
if (!failed.isSuccess) {
  print('Failed: ${failed.error!.message}');
  // Can still access normalizedInput if available
  print('Attempted: ${failed.normalizedInput}');
}
```

### ParseResult properties

- `isSuccess`: Boolean indicating successful parse
- `value`: The parsed converter/rate (null on failure)
- `originalInput`: Input string as provided
- `normalizedInput`: Cleaned/canonical form of input
- `detectedUnit`: Unit symbol detected (e.g., "MB", "Gb")
- `isBitInput`: Whether the unit was bits-based
- `parsedNumber`: Numeric value before unit conversion
- `error`: ParseError with message, position, and exception details
