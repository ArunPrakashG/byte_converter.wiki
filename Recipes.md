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

## CLI usage (simple tool)

Create a small Dart script `bin/bytes.dart` in your app:

```dart
import 'package:byte_converter/byte_converter.dart';

void main(List<String> args) {
  if (args.isEmpty) {
    print('Usage: bytes <size> [--iec|--jedec]');
    return;
  }
  final input = args.first;
  final std = args.contains('--iec')
      ? ByteStandard.iec
      : (args.contains('--jedec') ? ByteStandard.jedec : ByteStandard.si);
  try {
    final bc = ByteConverter.parse(input, standard: std);
    print('Auto: ' + bc.toHumanReadableAuto(standard: std));
    print('MB:   ' + bc.toHumanReadable(SizeUnit.MB));
  } catch (e) {
    print('Error: ' + e.toString());
  }
}
```

Run it:

```bash
dart run bin/bytes.dart "1.5 GiB" --iec
```

## Integration with Flutter UI

```dart
// Example Widget showing formatted size
class SizeTile extends StatelessWidget {
  final String sizeText;
  const SizeTile({super.key, required this.sizeText});
  @override
  Widget build(BuildContext context) {
    final parsed = ByteConverter.parse(sizeText);
    final formatted = parsed.toHumanReadableAuto(
      standard: ByteStandard.si,
      minimumFractionDigits: 1,
      maximumFractionDigits: 1,
    );
    return ListTile(
      leading: const Icon(Icons.sd_storage),
      title: Text(formatted),
      subtitle: Text('Raw: ${parsed.asBytes()} bytes'),
    );
  }
}
```

## Batch convert inputs from a CSV file

Example CSV (`sizes.csv`):

```
filename,size
movie.mp4,1.5 GB
iso.iso,4.7 GB
archive.7z,1536 MiB
```

Dart script `tool/csv_sizes.dart`:

```dart
import 'dart:convert';
import 'dart:io';
import 'package:byte_converter/byte_converter.dart';

Future<void> main() async {
  final file = File('sizes.csv');
  final lines = const LineSplitter().convert(await file.readAsString());
  // Skip header
  for (final line in lines.skip(1)) {
    final parts = line.split(',');
    if (parts.length < 2) continue;
    final name = parts[0];
    final raw = parts[1];
    try {
      // Try IEC first for MiB/GiB; fall back to SI
      ByteConverter parsed;
      try {
        parsed = ByteConverter.parse(raw, standard: ByteStandard.iec);
      } catch (_) {
        parsed = ByteConverter.parse(raw, standard: ByteStandard.si);
      }
      final human = parsed.toHumanReadableAuto(
        minimumFractionDigits: 1,
        maximumFractionDigits: 1,
      );
      print('$name -> ${parsed.asBytes()} B ($human)');
    } catch (e) {
      stderr.writeln('Failed to parse "$raw" for $name: $e');
    }
  }
}
```

Run:

```bash
dart run tool/csv_sizes.dart
```

## Format sizes with i18n

```dart
final file = ByteConverter.parse('1536 KB');

// French-like decimal comma
final fr = file.toHumanReadableAuto(
  separator: ',',
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
  spacer: ' ',
);
// => "1,54 KB"

// Spanish-like with sign and forced unit
final es = file.toHumanReadableAuto(
  separator: ',',
  minimumFractionDigits: 1,
  maximumFractionDigits: 1,
  signed: true,
  forceUnit: 'MB',
);
// => "+0,0 MB"
```

## Troubleshooting: parsing errors

If you get a `FormatException` like unknown units, match the `standard` to your input or use full-form units.

[[images/parsing-error.svg]]

## Image placeholders

- Add a screenshot or logo here: `[[images/logo.png]]`
- Example output snapshot: `[[images/snapshot.png]]`

Create an `images/` folder inside the wiki and drop your assets; reference with `[[images/your-file.png]]`.
