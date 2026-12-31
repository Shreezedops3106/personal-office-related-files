# Complete UOM conversion specification — BOQ import system

This document is a self-contained specification. Feed it to an LLM together with an instruction like: "Generate the Laravel seeder for `uom_conversions`, the `UomNormalizer` synonym map as a PHP constant, and the dimension map, exactly from this spec."

---

## 1. Conventions (read before using any number)

- **Canonical codes**: every unit has one lowercase canonical code (left column of the synonym map, §3). All matching, storage, and lookups use canonical codes only.
- **Factor direction**: a row `from_uom = A, to_uom = B, factor = F` means **1 A = F × B**.
- **Bidirectional storage**: for every canonical pair listed in §2, store BOTH directions. The reverse factor is `1 / F`, rounded to 8 decimal places. §2 lists each pair once; the generator must emit both rows.
- **Precision**: `decimal(18,8)`. Factors below are given to at least 6 significant digits.
- **Application in cost math**: `factor` used at estimation time = library base units per 1 sheet unit = lookup `(from = sheet_uom, to = library_uom)`. Effective rate per sheet unit = `unit_price × factor`.
- **Same-dimension only**: this table must NEVER contain cross-dimension rows (e.g. sqm→kg, kg→m). Those are material-specific and live on the alias/mapping record, entered by the estimator (see §5.4).

---

## 2. Conversion seed data (canonical pairs)

### 2.1 Length (dimension: `length`)
Canonical units: `mm, cm, m, km, in, ft, yd`

| from | to | factor | meaning |
|---|---|---|---|
| m | mm | 1000 | 1 m = 1000 mm |
| m | cm | 100 | |
| m | km | 0.001 | |
| m | in | 39.370079 | |
| m | ft | 3.280840 | |
| m | yd | 1.093613 | |
| cm | mm | 10 | |
| cm | in | 0.393701 | |
| cm | ft | 0.032808 | |
| mm | in | 0.039370 | |
| ft | in | 12 | |
| ft | mm | 304.8 | |
| ft | cm | 30.48 | |
| ft | yd | 0.333333 | |
| in | mm | 25.4 | |
| in | cm | 2.54 | |
| yd | in | 36 | |
| yd | mm | 914.4 | |
| km | ft | 3280.839895 | |
| km | mm | 1000000 | |
| km | cm | 100000 | |
| km | in | 39370.078740 | |
| km | yd | 1093.613298 | |
| cm | yd | 0.010936 | |
| mm | yd | 0.001094 | |

(Emit reverses: mm→m = 0.001, ft→m = 0.30480000, in→m = 0.02540000, in→ft = 0.08333333, yd→m = 0.91440000, yd→ft = 3, etc. — always 1/F to 8 dp.)

### 2.2 Area (dimension: `area`)
Canonical units: `sqmm, sqcm, sqm, sqft, sqin, sqyd`

| from | to | factor |
|---|---|---|
| sqm | sqmm | 1000000 |
| sqm | sqcm | 10000 |
| sqm | sqft | 10.763910 |
| sqm | sqin | 1550.003100 |
| sqm | sqyd | 1.195990 |
| sqft | sqin | 144 |
| sqft | sqcm | 929.030400 |
| sqft | sqmm | 92903.04 |
| sqft | sqyd | 0.111111 |
| sqyd | sqft | 9 |
| sqin | sqmm | 645.16 |
| sqin | sqcm | 6.4516 |
| sqcm | sqmm | 100 |
| sqyd | sqin | 1296 |
| sqyd | sqcm | 8361.2736 |

(Emit reverses.)

### 2.3 Weight (dimension: `weight`)
Canonical units: `g, kg, ton, lb` (`ton` = metric tonne)

| from | to | factor |
|---|---|---|
| kg | g | 1000 |
| kg | ton | 0.001 |
| kg | lb | 2.204623 |
| ton | g | 1000000 |
| ton | lb | 2204.622622 |
| lb | g | 453.592370 |

(Emit reverses: g→kg = 0.001, ton→kg = 1000, lb→kg = 0.45359237, etc.)

### 2.4 Volume (dimension: `volume`)
Canonical units: `ml, l, m3, cft, gal` (`gal` = US gallon; `m3` = cubic meter/CUM; `cft` = cubic feet)

| from | to | factor |
|---|---|---|
| l | ml | 1000 |
| l | m3 | 0.001 |
| l | cft | 0.035315 |
| l | gal | 0.264172 |
| m3 | cft | 35.314667 |
| m3 | gal | 264.172052 |
| m3 | ml | 1000000 |
| cft | ml | 28316.846592 |
| cft | gal | 7.480519 |
| gal | ml | 3785.411784 |

(Emit reverses: m3→l = 1000, cft→m3 = 0.02831685, cft→l = 28.31684659, gal→l = 3.78541178, etc.)

### 2.5 Count (dimension: `count`)
Canonical units: `pcs, set, pair, lot, roll, box, bag, length, drum, coil, bundle, point`

**No conversion rows.** Count units never auto-convert to each other or to anything else. Any count↔anything resolution is `needs_factor` (estimator enters a material-specific factor, e.g. "1 length = 6 m" → pcs-per-m = 0.16666667). Exception the generator MAY include: `pair → pcs = 2` and `pcs → pair = 0.5` — include only if the product owner confirms; default is to omit.

---

## 3. UOM normalization synonym map

Rule: input is lowercased, trimmed, periods/extra spaces stripped, then matched against this map. Unknown values pass through cleaned (no exception thrown) with `dimension = null`.

| canonical | dimension | synonyms (match after cleaning) |
|---|---|---|
| m | length | m, mtr, mts, meter, metre, meters, metres, lm, l m, lin m, linear meter, linear metre, rmt, r mt, rm, running meter, running metre, mtrs |
| ft | length | ft, feet, foot, lft, rft, r ft, lin ft, running feet, running foot |
| in | length | in, inch, inches, " |
| mm | length | mm, millimeter, millimetre, millimeters, millimetres |
| cm | length | cm, centimeter, centimetre, centimeters, centimetres |
| km | length | km, kilometer, kilometre, kilometers, kilometres |
| yd | length | yd, yard, yards, yds |
| sqm | area | sqm, sq m, m2, m², sqmt, smt, square meter, square metre, square meters, square metres |
| sqft | area | sqft, sq ft, ft2, ft², sft, square feet, square foot |
| sqmm | area | sqmm, sq mm, mm2, mm² |
| sqcm | area | sqcm, sq cm, cm2, cm² |
| sqin | area | sqin, sq in, in2, square inch, square inches |
| sqyd | area | sqyd, sq yd, square yard, square yards |
| kg | weight | kg, kgs, kilogram, kilograms, kilo, kilos |
| g | weight | g, gm, gms, gram, grams |
| ton | weight | ton, tons, tonne, tonnes, mt, m t, metric ton, metric tonne, t |
| lb | weight | lb, lbs, pound, pounds |
| l | volume | l, ltr, ltrs, litre, liter, litres, liters |
| ml | volume | ml, millilitre, milliliter, millilitres, milliliters |
| m3 | volume | m3, m³, cum, cu m, cbm, cubic meter, cubic metre, cubic meters, cubic metres |
| cft | volume | cft, cu ft, ft3, ft³, cubic feet, cubic foot |
| gal | volume | gal, gallon, gallons |
| pcs | count | pcs, pc, piece, pieces, no, nos, num, number, numbers, each, ea, unit, units, qty, u |
| set | count | set, sets, st |
| pair | count | pair, pairs, pr |
| lot | count | lot, ls, l s, lumpsum, lump sum, job, item |
| roll | count | roll, rolls, rl |
| box | count | box, boxes, bx |
| bag | count | bag, bags |
| length | count | length, lengths, len |
| drum | count | drum, drums |
| coil | count | coil, coils |
| bundle | count | bundle, bundles, bdl |
| point | count | point, points, pt |

Cleaning detail: because periods and repeated spaces are stripped BEFORE lookup, `"L.M."` → `l m` → matches; `"Sq.Ft"` → `sq ft` → matches; `"Nos."` → `nos` → matches. Synonyms above are written in their post-cleaning form — the generator must not re-add punctuation variants.

Collision guard for the generator: every synonym string must appear under exactly one canonical code. If generating code, add a test that asserts map-wide uniqueness.

---

## 4. Resolution algorithm (for the service consuming this data)

Given `sheet_uom` (raw from BOQ) and `library_uom` (raw from material record):

1. `s = normalize(sheet_uom)`, `l = normalize(library_uom)`
2. `s == l` → status `match`, factor `1`
3. `dimension(s)` and `dimension(l)` both known and equal → lookup `(from=s, to=l)`:
   - found → status `auto_convert`, factor from table
   - not found (e.g. any count pair) → status `needs_factor`, factor null
4. Both dimensions known but different → status `incompatible` (manual factor allowed only with explicit user confirmation flag)
5. Either dimension unknown → status `unknown` (treated like `needs_factor` in UI, no dimension hint)

Server-side commit guard: for `auto_convert`, reject a submitted factor deviating >5% from the table value; for `match`, force factor = 1.

---

## 5. Domain notes the generator/LLM must respect

1. **Size ≠ UOM.** "1 inch" in a pipe/valve/conduit name is a diameter, not a pricing unit. Library records with `uom` normalizing to `in`, `mm`, or `cm` where the item name also contains a size token are almost certainly data errors — the validation layer should flag them and ask "what unit is the price per?". Do not silently convert against such records.
2. **`lm` is meters.** In construction BOQs, "Lm / L.M. / RMT / running meter" all mean linear meter → canonical `m`. Never treat `lm` as a distinct unit.
3. **`mt` is ambiguous in the wild** (metric ton vs meter). This spec assigns `mt → ton` (dominant Indian construction usage). If a client sheet uses MT for meters, that gets corrected via the per-client alias, not by changing the global map.
4. **Cross-dimension pairs that are legitimate in MEP but material-specific** — never global table rows, always estimator-entered factors stored on the alias:
   - GI duct: sheet in `sqm`, priced per `kg` → factor = kg per sqm (gauge-dependent, e.g. 24G ≈ 5.0–6.5)
   - Cable: sheet in `m`, priced per `kg` (or drum) → factor from weight-per-meter datasheet
   - Insulation: `sqm` ↔ `m3` via thickness
   - Pipe: `pcs`/`length` ↔ `m` via standard length (commonly 3 m or 6 m)
5. **Rounding**: converted unit rate rounded to 4 dp; line amounts to 2 dp; factors stored to 8 dp.
