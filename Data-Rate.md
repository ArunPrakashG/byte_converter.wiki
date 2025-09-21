# Data Rate 📶

`DataRate` represents network/data throughput stored as bits per second.

## Create

```dart
const r0 = DataRate.bitsPerSecond(0);
final r1 = DataRate.megaBitsPerSecond(100); // 100 Mb/s
final r2 = DataRate.kibiBytesPerSecond(2);  // 2 KiB/s
```

## Format

```dart
r1.toHumanReadableAuto();                        // "100 Mb/s"
r2.toHumanReadableAuto(standard: ByteStandard.iec, useBytes: true); // "2 KiB/s"

// Force a unit and tweak digits
r1.toHumanReadableAuto(
  forceUnit: 'Mb',
  minimumFractionDigits: 1,
  maximumFractionDigits: 1,
  spacer: '',
  signed: true,
); // "+100,0Mb/s" (with separator: ',')
```

## Parse

```dart
final p1 = DataRate.parse('12.5 MB/s');           // bytes per second
final p2 = DataRate.parse('100 kibps', standard: ByteStandard.iec);
```

## Transfer time

```dart
final file = ByteConverter.fromMegaBytes(1500);
final rate = DataRate.megaBitsPerSecond(100);
final t = rate.transferTimeForBytes(file.asBytes().toDouble());
```

Edge cases and large IEC units (PiB/s, EiB/s, ZiB/s, YiB/s) are supported when using the IEC standard.
