# Recipes 👩‍🍳

Real-world snippets using byte_converter.

## Estimate download time from size + Mbps

```dart
import 'package:byte_converter/byte_converter.dart';

Duration estimateDownload(String sizeText, double mbps) {
  // Parse size and convert to bytes
  final size = ByteConverter.parse(sizeText); // e.g., "1.5 GB"
  // Convert Mbps -> bits per second
  final rate = DataRate.megaBitsPerSecond(mbps);
  return rate.transferTimeForBytes(size.asBytes().toDouble());
}

void main() {
  final t = estimateDownload('1.5 GB', 100);
  print(t); // e.g., 2min 0s (Duration format)
}
```

## Humanize logs with locale and forced units

```dart
final c = ByteConverter.parse('1536 KB');
final text = c.toHumanReadableAuto(
  separator: ',',
  minimumFractionDigits: 1,
  maximumFractionDigits: 1,
  forceUnit: 'MB',
);
// => "1,5 MB"
```

## Parse user input robustly

```dart
final a = ByteConverter.parse('1\u00A0234,56 KB'); // NBSP + comma decimal
final b = ByteConverter.parse('12_345.67 MB');     // underscore grouping
final c = ByteConverter.parse('10 megabits');      // full-form bits
```

## Choose Big vs normal automatically

```dart
final r = parseByteSizeAuto('12.34 ZiB', standard: ByteStandard.iec);
print(r.isBig ? 'Big' : 'Normal');
```

## Convert sizes to a specific unit for reports

```dart
String toMB(num bytes) => ByteConverter(bytes.toDouble())
    .toHumanReadable(SizeUnit.MB, precision: 0); // no decimals
```

## Data rate: force unit and signed notation

```dart
final r = DataRate.megaBitsPerSecond(1920);
final text = r.toHumanReadableAuto(
  forceUnit: 'Mb',
  spacer: '',
  minimumFractionDigits: 1,
  maximumFractionDigits: 1,
  signed: true,
);
// => "+1920,0Mb/s" when separator is ','
```

---

## Architecture overview (diagram)

```mermaid
flowchart TD
  A[Input strings] -->|parseSize / parseSizeBig / parseRate| B((Parsing))
  B --> C{ByteStandard}
  C -->|si| D[SI]
  C -->|iec| E[IEC]
  C -->|jedec| F[JEDEC]
  B --> G[ByteConverter]
  B --> H[BigByteConverter]
  G --> I[toHumanReadableAuto]
  H --> I
  I --> J[Text output]
  G --> K[DataRate.transferTimeForBytes]
  L[DataRate] --> I
```

## Image placeholders

- Add a screenshot or logo here: `[[images/logo.png]]`
- Example output snapshot: `[[images/snapshot.png]]`

Create an `images/` folder inside the wiki and drop your assets; reference with `[[images/your-file.png]]`.
