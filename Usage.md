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

## Composite expressions

```dart
final size = ByteConverter.parse('(1 GiB + 512 MiB) - 256 MB');
final rate = DataRate.parse('2 GiB/5s + 50 Mbps');
final big = BigByteConverter.parse('2 YiB / 4 + 128 GiB');
```

## Transfer planning

````dart
final plan = ByteConverter.parse('2 GB').estimateTransfer(
  DataRate.parse('120 Mbps'),
  elapsed: const Duration(minutes: 1),
);

print(plan.percentComplete);   // progress fraction as percent
print(plan.remainingDuration); // Duration
print(plan.etaString());       // friendly ETA string
}

### Variable schedules, throttle, and pause/resume

```dart
final plan = ByteConverter.parse('10 MB').estimateTransfer(
  DataRate.megaBytesPerSecond(1),
);

plan
  ..addRateWindow(RateWindow(rate: DataRate.megaBytesPerSecond(1), duration: const Duration(seconds: 10)))
  ..addRateWindow(RateWindow(rate: DataRate.megaBytesPerSecond(3), duration: const Duration(seconds: 10)))
  ..setThrottle(0.5);

print(plan.estimatedTotalDuration); // ETA from weighted average * throttle
print(plan.remainingDuration);

plan.pause();
// while paused, remaining/ETA are null
plan.resume();
````

````

## Storage profiles

```dart
final profile = StorageProfile(
  alignments: const [
    StorageAlignment(name: 'sector', blockSizeBytes: 512),
    StorageAlignment(name: 'object', blockSizeBytes: 4 * 1024 * 1024),
  ],
);

final payload = ByteConverter.parse('1500 KB');
final aligned = payload.roundToProfile(profile, alignment: 'object');
print(aligned.asBytes());
print(payload.alignmentSlack(profile, alignment: 'object').asBytes());
````

## Byte statistics

```dart
final samples = [
  ByteConverter.parse('256 MB'),
  512 * 1000 * 1000,
  ByteConverter.parse('1 GB'),
];

print(ByteStats.sum(samples));
print(ByteStats.percentile(samples, 90));
final histogram = ByteStats.histogram(samples, buckets: [500 * 1000 * 1000]);
for (final bucket in histogram.buckets) {
  print('${bucket.upperBound ?? '∞'} => ${bucket.count}');
}
```

### Streaming quantiles: P² vs TDigest

- Use P² (default `StreamingQuantiles([...])`) when you want a tiny-memory estimator and good speed; best for stationary distributions and a few quantiles.
- Use TDigest (`StreamingQuantiles.tDigest(compression: 200)`) when you need better tail accuracy and many quantiles across varied distributions.
- P² initializes from a small buffer and then updates online; TDigest maintains compressed centroids and interpolates between them.
- Benchmarks: see `tool/bench/bench.dart` for throughput and accuracy comparisons.

## BigDataRate

```dart
final link = BigDataRate.parse('12.5 GB/s');
final burst = link.transferableBytes(const Duration(milliseconds: 100));
print(burst.bytes); // BigInt exact bytes
print(link.toDataRate().toHumanReadableAuto());
```

## FormatterSnapshot

```dart
final snapshot = FormatterSnapshot.rate(
  rateSamples: [
    DataRate.parse('100 Mbps'),
    DataRate.parse('12.5 MB/s'),
  ],
  options: [
    const ByteFormatOptions(),
    const ByteFormatOptions(useBytes: true, precision: 1),
  ],
);

print(snapshot.toMarkdownTable());
```

## Localization & intl

```dart
enableByteConverterIntl();

final localized = ByteConverter.parse('123456 KB').toHumanReadableAuto(
  locale: 'hi_IN',
  fullForm: true,
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
);

print(localized); // १,२३,४५६.00 किलोबाइट्स (hi_IN digits + unit names)
```

- Built-in localized unit names cover English (`en`, `en_IN`), German (`de`), French (`fr`), Hindi (`hi`, `hi_IN`), Spanish (`es`), Portuguese (`pt`), Japanese (`ja`), Chinese (`zh`), and Russian (`ru`).
- Combine with `locale` and `enableByteConverterIntl()` to pick up regional number formatting (e.g., Indian digit grouping with `en_IN` or Devanagari digits with `hi_IN`).
- Use `registerLocalizedUnitNames` to add or override symbols for additional locales as needed.
