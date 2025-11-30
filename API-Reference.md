# API Reference 📚

This summarizes the primary surface area. For full details, see code and tests.

## Import Options

| Import                     | Contents                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| `byte_converter.dart`      | Core: `ByteConverter`, `DataRate`, `BigByteConverter`, namespaces, extensions                |
| `byte_converter_full.dart` | All: `ByteStats`, `TDigest`, `StreamInstrumentation`, `InteropAdapters`, `FormatterSnapshot` |
| `byte_converter_intl.dart` | Localization with `intl` package                                                             |
| `byte_converter_lite.dart` | Lightweight, no `intl` dependency                                                            |

## Namespaces (Recommended API)

```dart
final size = ByteConverter.fromGigaBytes(1.5);

size.display      // ByteDisplayOptions - auto(), fuzzy(), scientific(), gnu(), compound()
size.storage      // StorageNamespace - sectors, blocks, roundToSector(), roundToProfile()
size.rate         // NetworkRate - bitsPerSecond, transferTime(), downloadTime()
size.compare      // ByteComparison - percentOf(), percentageBar(), ratio(), clamp()
size.accessibility // ByteAccessibility - screenReader(), ariaLabel
size.output       // ByteOutputFormats - asMap, asJson(), asArray
size.bitOps       // BitOperations - totalBits, isPowerOfTwo, toHexString()
```

## Enums

- `SizeUnit { PB, TB, GB, MB, KB, B }`
- `BigSizeUnit { YB, ZB, EB, PB, TB, GB, MB, KB, B }`
- `ByteStandard { si, iec, jedec }`
- `ByteRoundingMode { floor, ceil, round, halfUp, halfDown, halfEven, truncate }`

## ByteConverter

- Constructors:
  - `ByteConverter(double bytes)`
  - `ByteConverter.withBits(int bits)`
  - `fromKiloBytes(double)`, `fromMegaBytes(double)`, … up to `fromPetaBytes`
  - Binary: `fromKibiBytes(double)`, `fromMebiBytes(double)`, … up to `fromPebiBytes`
- Getters and ops:
  - `bytes -> double`, `asBytes({precision=2}) -> num`, `bits -> int`
  - SI getters: `kiloBytes`, `megaBytes`, `gigaBytes`, `teraBytes`, `petaBytes`
  - IEC getters: `kibiBytes`, `mebiBytes`, `gibiBytes`, `tebiBytes`, `pebiBytes`
  - `+`, `-`, `*`, `/`, comparisons, `compareTo`
  - Rounding: `roundToSector|Block|Page|Word`
  - Storage profiles : `roundToProfile(StorageProfile, {alignment, rounding})`, `alignmentSlack(...)`, `isAligned(...)`
  - Time: `transferTimeAt(bitsPerSecond)`, `downloadTimeAt(bytesPerSecond)`
- Formatting:
  - `toHumanReadable(SizeUnit unit, {precision})`
  - `toHumanReadableAuto({...})` and `toHumanReadableAutoWith(ByteFormatOptions)`
- Parsing:
  - `static parse(String input, {standard = ByteStandard.si})`
  - `static tryParse(String input, {standard}) -> ParseResult<ByteConverter>` (NEW in 2.3.0)
  - Composite expressions supported: `+`, `-`, `*`, `/`, parentheses, and duration tokens

## BigByteConverter

- Constructors for SI and IEC units up to YB/YiB
- Getters: exact BigInt and double convenience variants
- Ops: `+`, `-`, `*`, `~/`, comparisons, rounding and `compareTo`
- Storage profiles : `roundToProfile(StorageProfile, {alignment, rounding})`, `alignmentSlack(...)`, `isAligned(...)`
- Formatting: `toHumanReadable(BigSizeUnit)`, `toHumanReadableAuto({...})`
- Parsing:
  - `static parse(String, {standard, rounding})`
  - `static tryParse(String, {standard, rounding}) -> ParseResult<BigByteConverter>` (NEW in 2.3.0)
  - Composite expressions supported for large units
- Interop: `toByteConverter()`, `fromByteConverter(ByteConverter)`

## DataRate

- Constructors: bits/bytes per second in SI and IEC
- `bitsPerSecond`, `bytesPerSecond`, `transferTimeForBytes(bytes)`
- Window estimates : `transferableBytes(Duration window) -> ByteConverter`
- `toHumanReadableAuto({...})`, `toHumanReadableAutoWith(ByteFormatOptions)`
- Parsing:
  - `static parse(String input, {standard})`
  - `static tryParse(String input, {standard}) -> ParseResult<DataRate>` (NEW in 2.3.0)
  - Composite expressions with size/duration math supported

## BigDataRate

- Constructors mirror `DataRate` but accept `BigInt` for exact throughput: `bitsPerSecond`, `bytesPerSecond`, decimal (`kiloBitsPerSecond`, …) and IEC (`kibiBitsPerSecond`, …).
- Properties: `bitsPerSecond`, `bytesPerSecond`, `bytesPerSecondExact`.
- Helpers: `transferableBytes(Duration window) -> BigByteConverter`, `toDataRate()` for interoperability.
- Formatting: `toHumanReadableAuto({...})`.
- Parsing:
  - `static parse(String input, {standard, rounding})`
  - `static tryParse(String input, {standard, rounding}) -> ParseResult<BigDataRate>`

## TransferPlan

- Constructor: `TransferPlan({required ByteConverter totalBytes, required DataRate rate, ByteConverter? transferredBytes, Duration? elapsed})`.
- Properties: `totalBytes`, `rate`, `transferredBytes`, `elapsed`, `progressFraction`, `percentComplete`, `remainingBytes`, `estimatedTotalDuration`, `remainingDuration`, `etaString({pending, done})`.
- Methods: `copyWith(...)` for immutable updates.
- Extensions:
  - `ByteConverter.estimateTransfer(DataRate rate, {Duration? elapsed, ByteConverter? transferredBytes})`.
  - `DataRate.transferableBytes(Duration window) -> ByteConverter`.
  - `BigDataRate.transferableBytes(Duration window) -> BigByteConverter`.

## StorageProfile

- `StorageProfile({required List<StorageAlignment> alignments, String? defaultAlignment, RoundingMode defaultRounding = RoundingMode.ceil})`.
- `StorageAlignment({required String name, required int blockSizeBytes, RoundingMode? rounding})`.
- API: `alignmentNames`, `defaultAlignment`, `hasAlignment(name)`, `resolve(name)`, `blockSizeBytes([name])`, `roundingFor({alignment, override})`.
- Consumed by `ByteConverter` / `BigByteConverter` via `roundToProfile`, `alignmentSlack`, and `isAligned`.

## ByteStats & BigByteStats

- `ByteStats.sum(Iterable<Object?> values) -> double`
- `ByteStats.average(Iterable<Object?> values) -> double`
- `ByteStats.percentile(Iterable<Object?> values, double percentile) -> double`
- `ByteStats.histogram(Iterable<Object?> values, {required List<double> buckets}) -> Histogram` with `HistogramBucket { double? upperBound, int count }` and `totalCount`.
- `BigByteStats` mirrors the API but operates on `BigInt`, returning `BigInt` sums and `BigHistogram` buckets.

## FormatterSnapshot

- Constructors: `FormatterSnapshot.size({required Iterable<double> sizeSamples, required Iterable<ByteFormatOptions> options, String Function(double)? sampleLabeler, String Function(ByteFormatOptions)? optionLabeler})` and `FormatterSnapshot.rate({required Iterable<DataRate> rateSamples, required Iterable<ByteFormatOptions> options, String Function(DataRate)? sampleLabeler, String Function(ByteFormatOptions)? optionLabeler})`.
- Methods: `buildMatrix() -> List<List<String>>`, `toMarkdownTable({bool includeHeader = true})`, `toCsv({String delimiter = ',', bool includeHeader = true})`.

## Utilities

- `parseByteSizeAuto(...) -> ParsedByteSize` with `ParsedNormal` and `ParsedBig`
- `ByteFormatOptions` shared by sizes/rates formatters (includes `locale` and `useGrouping` in 2.3.0)
- `ParseResult<T>` for non-throwing parse diagnostics (NEW in 2.3.0):
  - Properties: `isSuccess`, `value`, `originalInput`, `normalizedInput`, `detectedUnit`, `isBitInput`, `parsedNumber`, `error`
  - `ParseError` with `message`, `position`, `exception`

### Fast formatting helpers

Public fast-path formatters with minimal overhead for the most common scenarios. These bypass advanced features like locale, grouping, NBSP, fullForm, fixed width, or signs.

- `fastHumanizeSiBytes(double bytes, {int precision = 2}) -> String`  
  Units: B, KB, MB, GB, TB, PB

- `fastHumanizeIecBytes(double bytes, {int precision = 2}) -> String`  
  Units: B, KiB, MiB, GiB, TiB, PiB

- `fastHumanizeSiBits(double bytes, {int precision = 2}) -> String`  
  Units: b, Kb, Mb, Gb, Tb

### Streaming quantiles

- Factories:
  - `StreamingQuantiles(List<double> quantiles)` — default P² estimator (low memory, fast; good for a few quantiles on mostly stationary data)
  - `StreamingQuantiles.tDigest({int compression = 200})` — TDigest estimator (better tail behavior and multi-quantile accuracy; slightly higher overhead)
- Methods:
  - `add(Object? value)` — stream values (supports `double`, `num`, `ByteConverter`, `BigByteConverter`, `BigInt` via conversion)
  - `estimate(double percentile)` — percentile in 0..100
- Tradeoffs:
  - P² uses 5-marker updates per target quantile; tiny footprint, fastest
  - TDigest maintains compressed centroids and interpolates; more accurate in tails and across many quantiles

### Interop adapters

- `OSParsingModes.parseLinuxHuman(String input) -> ParseResult<ByteConverter>`
- `OSParsingModes.parseWindowsShort(String input) -> ParseResult<ByteConverter>`

## Localization helpers (NEW in 2.3.0)

From `byte_converter_intl.dart`:

- `enableByteConverterIntl()` - Enable locale-aware number formatting
- `disableByteConverterIntl()` - Disable locale-aware formatting

From `byte_converter.dart`:

- `registerLocalizedUnitNames(String locale, Map<String, String> names)` - Register custom unit translations
- `clearLocalizedUnitNames(String locale)` - Clear custom translations
- `localizedUnitName(String symbol, {String? locale})` - Look up localized unit name
- `resolveLocalizedUnitSymbol(String token, {String? locale})` - Reverse map localized tokens to canonical unit symbols
- `disableDefaultLocalizedUnitNames()` / `enableDefaultLocalizedUnitNames()` - Tree-shakable toggles for built-in localized names
