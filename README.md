# Batas Wilayah Kepolisian (GeoJSON)

Batas wilayah Polda, Polres, dan Polsek di Indonesia dalam format GeoJSON, siap dipakai di Power BI (visual Icon Map) dan perangkat peta lain.

*Boundaries of Indonesia's regional, district and sector police units in GeoJSON, ready for Power BI (Icon Map) and other mapping tools.*

## Cakupan

| Tingkat | Satuan berpoligon | Jumlah satuan | Cakupan |
|---|---|---|---|
| Polda | 36 | 36 | 100% |
| Polres | 511 | 514 | 99,4% |
| Polsek | 5.365 | 5.454 | 98,4% |

Sisanya belum berpoligon karena wilayahnya sudah tercatat pada satuan lain atau belum dapat dipastikan dari sumber publik.

## Berkas

### Untuk peta

| Berkas | Fitur | Ukuran | Kunci pencocokan |
|---|---|---|---|
| `polda.json` | 36 | 7,7 MB | `GID_1` = kode Polda |
| `polres.json` | 511 | 13,4 MB | `GID_2` = kode Polres |
| `polsek.json` | 5.365 | 22,9 MB | `GID_3` = kode Polsek |

Setiap fitur memuat kode satuan (`GID_0` sampai tingkatnya), nama satuan (`NAME_0` sampai tingkatnya), `KODE_SATUAN`, dan `NAMA_SATUAN`.

### Untuk pelaporan

| Berkas | Fitur | Ukuran |
|---|---|---|
| `Lampiran_B_Polda.geojson` | 36 | 7,7 MB |
| `Lampiran_B_Polres.geojson` | 511 | 13,6 MB |
| `Lampiran_B_Polsek.geojson` | 5.365 | 23,8 MB |

Ketiganya berkunci `Kode Satuan` dan memuat nama satuan, satuan induk, provinsi, kabupaten/kota, kecamatan, serta luas (`Luas_km2`).

## Pemakaian

Isi properti **GeoJSON URL** pada visual Icon Map dengan salah satu alamat berikut:

```
https://raw.githubusercontent.com/afiyahsm/batas-wilayah-kepolisian/main/polda.json
https://raw.githubusercontent.com/afiyahsm/batas-wilayah-kepolisian/main/polres.json
https://raw.githubusercontent.com/afiyahsm/batas-wilayah-kepolisian/main/polsek.json
```

Cocokkan data lewat kode satuan, bukan lewat nama, karena ejaan nama wilayah bisa berbeda. Alamat harus HTTPS; alamat `http://` diblokir peramban.

## Catatan data

- **Tanah Papua.** `polda.json` memuat empat Polda: Papua (`060.01.32`), Papua Barat (`060.01.33`), Papua Barat Daya (`060.01.36`), dan Papua Tengah (`060.01.37`). Wilayah Papua Selatan dan Papua Pegunungan digabungkan ke Polda Papua sejak 31 Oktober 2026. Poligon terpisahnya tersimpan di riwayat repo (`git show 91d4807:polda.json`).
- **Kode induk.** Pada sebagian satuan di `polres.json` dan `polsek.json`, terutama di Tanah Papua, `GID_1` berbeda dari awalan `GID_2` atau `GID_3`. Pakai `GID_2` sebagai kunci tingkat Polres dan `GID_3` untuk tingkat Polsek.
- **Kawasan pelabuhan dan bandara.** Satuan yang bertugas di kawasan memakai batas kawasannya, yang dipisahkan dari wilayah Polsek di sekitarnya.
- **Celah.** Sekitar 745 km² di utara Wamena belum tercakup poligon mana pun.

## Sumber dan lisensi

Poligon dasar dikembangkan dari data batas wilayah publik, lalu dilengkapi dengan dua sumber berikut.

**Batas kecamatan dan kabupaten/kota** — [`cahyadsn/wilayah_boundaries`](https://github.com/cahyadsn/wilayah_boundaries),
sesuai Kepmendagri No. 300.2.2-2430 Tahun 2025. Lisensi MIT:

> MIT License — Copyright (c) 2025 cahya dsn
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this
> software and associated documentation files (the "Software"), to deal in the Software
> without restriction, including without limitation the rights to use, copy, modify, merge,
> publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons
> to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or
> substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
> PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE
> FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
> OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
> DEALINGS IN THE SOFTWARE.

**Kawasan pelabuhan dan bandara** (2 Polres dan 18 Polsek kawasan) — © OpenStreetMap
contributors, tersedia di bawah
[Open Database License (ODbL)](https://www.openstreetmap.org/copyright).
