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

## BigByteConverter

- Constructors for SI and IEC units up to YB/YiB
- Getters: exact BigInt and double convenience variants
- Ops: `+`, `-`, `*`, `~/`, comparisons, rounding and `compareTo`
- Formatting: `toHumanReadable(BigSizeUnit)`, `toHumanReadableAuto({...})`
- Parsing: `static parse(String, {standard, rounding})`
- Interop: `toByteConverter()`, `fromByteConverter(ByteConverter)`

## DataRate

- Constructors: bits/bytes per second in SI and IEC
- `bitsPerSecond`, `bytesPerSecond`, `transferTimeForBytes(bytes)`
- `toHumanReadableAuto({...})`, `toHumanReadableAutoWith(ByteFormatOptions)`
- `static parse(String input, {standard})`

## Utilities

- `parseByteSizeAuto(...) -> ParsedByteSize` with `ParsedNormal` and `ParsedBig`
- `ByteFormatOptions` shared by sizes/rates formatters
