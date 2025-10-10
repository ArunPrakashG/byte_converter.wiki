# API Reference 📚

This summarizes the primary surface area. For full details, see code and tests.

## Enums

- `SizeUnit { PB, TB, GB, MB, KB, B }`
- `BigSizeUnit { YB, ZB, EB, PB, TB, GB, MB, KB, B }`
- `ByteStandard { si, iec, jedec }`
- `RoundingMode { floor, ceil, round }`

## ByteConverter

- Constructors:
  - `ByteConverter(double bytes)`
  - `ByteConverter.withBits(int bits)`
  - `fromKiloBytes(double)`, `fromMegaBytes(double)`, … up to `fromPetaBytes`
  - Binary: `fromKibiBytes(double)`, `fromMebiBytes(double)`, … up to `fromPebiBytes`
- Getters and ops:
  - `asBytes({precision=2}) -> num`, `bits -> int`
  - SI getters: `kiloBytes`, `megaBytes`, `gigaBytes`, `teraBytes`, `petaBytes`
  - IEC getters: `kibiBytes`, `mebiBytes`, `gibiBytes`, `tebiBytes`, `pebiBytes`
  - `+`, `-`, `*`, `/`, comparisons, `compareTo`
  - Rounding: `roundToSector|Block|Page|Word`
  - Time: `transferTimeAt(bitsPerSecond)`, `downloadTimeAt(bytesPerSecond)`
- Formatting:
  - `toHumanReadable(SizeUnit unit, {precision})`
  - `toHumanReadableAuto({...})` and `toHumanReadableAutoWith(ByteFormatOptions)`
- Parsing:
  - `static parse(String input, {standard = ByteStandard.si})`
  - `static tryParse(String input, {standard}) -> ParseResult<ByteConverter>` (NEW in 2.3.0)

## BigByteConverter

- Constructors for SI and IEC units up to YB/YiB
- Getters: exact BigInt and double convenience variants
- Ops: `+`, `-`, `*`, `~/`, comparisons, rounding and `compareTo`
- Formatting: `toHumanReadable(BigSizeUnit)`, `toHumanReadableAuto({...})`
- Parsing:
  - `static parse(String, {standard, rounding})`
  - `static tryParse(String, {standard, rounding}) -> ParseResult<BigByteConverter>` (NEW in 2.3.0)
- Interop: `toByteConverter()`, `fromByteConverter(ByteConverter)`

## DataRate

- Constructors: bits/bytes per second in SI and IEC
- `bitsPerSecond`, `bytesPerSecond`, `transferTimeForBytes(bytes)`
- `toHumanReadableAuto({...})`, `toHumanReadableAutoWith(ByteFormatOptions)`
- Parsing:
  - `static parse(String input, {standard})`
  - `static tryParse(String input, {standard}) -> ParseResult<DataRate>` (NEW in 2.3.0)

## Utilities

- `parseByteSizeAuto(...) -> ParsedByteSize` with `ParsedNormal` and `ParsedBig`
- `ByteFormatOptions` shared by sizes/rates formatters (includes `locale` and `useGrouping` in 2.3.0)
- `ParseResult<T>` for non-throwing parse diagnostics (NEW in 2.3.0):
  - Properties: `isSuccess`, `value`, `originalInput`, `normalizedInput`, `detectedUnit`, `isBitInput`, `parsedNumber`, `error`
  - `ParseError` with `message`, `position`, `exception`

## Localization helpers (NEW in 2.3.0)

From `byte_converter_intl.dart`:

- `enableByteConverterIntl()` - Enable locale-aware number formatting
- `disableByteConverterIntl()` - Disable locale-aware formatting

From `byte_converter.dart`:

- `registerLocalizedUnitNames(String locale, Map<String, String> names)` - Register custom unit translations
- `clearLocalizedUnitNames(String locale)` - Clear custom translations
- `localizedUnitName(String symbol, {String? locale})` - Look up localized unit name
