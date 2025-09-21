# Usage 📦

## ByteConverter (double-based)

```dart
final x = ByteConverter.fromGigaBytes(1.5);
print(x.kiloBytes);     // 1,500,000.0
print(x.megaBytes);     // 1,500.0
print(x.gigaBytes);     // 1.5
print(x.toString());    // cached best unit string, e.g., "1.5 GB"

// Arithmetic
final a = ByteConverter.fromMegaBytes(200);
final b = ByteConverter.fromMegaBytes(350);
final sum = a + b;      // 550 MB
final diff = b - a;     // 150 MB

// Time calculations
final t1 = x.transferTimeAt(100e6); // bits per second
final t2 = x.downloadTimeAt(50e6);  // bytes per second
```

### Human-readable formatting

```dart
x.toHumanReadable(SizeUnit.MB, precision: 1); // "1536.0 MB"
x.toHumanReadableAuto(standard: ByteStandard.iec); // "1.4 GiB"

// With options
final text = x.toHumanReadableAuto(
  standard: ByteStandard.si,
  precision: 3,
  showSpace: true,
  fullForm: false,
  minimumFractionDigits: 0,
  maximumFractionDigits: 3,
  signed: false,
);
```

### Parsing

```dart
final c1 = ByteConverter.parse('1.5 GB');
final c2 = ByteConverter.parse('2 GiB', standard: ByteStandard.iec);
```

## BigByteConverter (BigInt-based)

```dart
final huge = BigByteConverter.fromYottaBytes(BigInt.from(3));
print(huge.toHumanReadable(BigSizeUnit.YB));  // "3 YB"
print(huge.yobiBytes);                        // as double

// Interop with ByteConverter
final approx = huge.toByteConverter();

// Parsing with rounding control
final p = BigByteConverter.parse('1.2 GiB',
  standard: ByteStandard.iec,
  rounding: RoundingMode.floor,
);
```

## DataRate

```dart
final r1 = DataRate.megaBitsPerSecond(200);
print(r1.toHumanReadableAuto()); // "200 Mb/s"

final r2 = DataRate.kibiBytesPerSecond(2048);
print(r2.toHumanReadableAuto(standard: ByteStandard.iec, useBytes: true));
```

## Unified parsing (auto choose Big or normal)

```dart
final parsed = parseByteSizeAuto('12.34 ZiB', standard: ByteStandard.iec);
if (parsed.isBig) {
  print((parsed as ParsedBig).value.toHumanReadableAuto(standard: ByteStandard.iec));
} else {
  print((parsed as ParsedNormal).value.toHumanReadableAuto());
}
```
