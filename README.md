# indonesia-geojson-metabase

GeoJSON region maps of Indonesia, sized and shaped for [Metabase custom region maps](https://www.metabase.com/docs/latest/configuring-metabase/custom-maps) (polygons, lat/long coordinates, under 5 MB).

![Jawa Barat preview](preview.png)

## Maps

| File | Area | Features | Size |
|---|---|---|---|
| `jawa-barat-kab-kota.geojson` | Jawa Barat, kabupaten/kota | 27 (18 kabupaten + 9 kota) | ~0.8 MB |

### Properties

| Property | Example | Notes |
|---|---|---|
| `kode` | `3273` | BPS 4-digit code (number). Use as the **region identifier**. |
| `kode_bps` | `32.73` | Same code in Kemendagri dotted format |
| `nama` | `Kota Bandung` | Use as the **display name** |
| `jenis` | `Kota` / `Kabupaten` | |
| `nama_upper` | `KOTA BANDUNG` | Uppercase name from the source data |

`jawa-barat-kab-kota-seed.csv` lists all 27 codes and names, for loading as a lookup table (e.g. a dbt seed) to map your data's city names to `kode`.

## Use in Metabase

1. **Admin > Settings > Maps > Add a map**
2. URL: `https://raw.githubusercontent.com/ariq-pb/indonesia-geojson-metabase/main/jawa-barat-kab-kota.geojson`
3. Region identifier: `kode` — Display name: `nama`
4. In a question, return the 4-digit code and a metric, then choose **Map → Region map** and pick this map.

## Source and processing

Boundaries come from [fityannugroho/idn-area-boundary](https://github.com/fityannugroho/idn-area-boundary), which takes its data from [Alf-Anas/batas-administrasi-indonesia](https://github.com/Alf-Anas/batas-administrasi-indonesia). The 27 Jawa Barat regency files were merged and simplified with [mapshaper](https://github.com/mbloch/mapshaper) (`-simplify 3% keep-shapes`, 5-decimal precision), and the properties were renamed as above.

Borders are simplified for dashboard display and are not survey-grade.
