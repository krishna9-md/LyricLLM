# LyricLLM

[English](README.md) | [Bahasa Indonesia](README.id.md)

LyricLLM adalah panduan aturan dan workflow (`AGENTS.md`) untuk menerjemahkan sekaligus melokalisasi lirik hiphop/rap bahasa Inggris ke bahasa Indonesia menggunakan AI agent dengan kurasi manusia.

Terjemahan lirik rap secara harfiah biasanya gagal di tiga hal: luput menangkap double entendre atau sindiran beef, terdengar kaku seperti subtitle atau terjemahan kamus, dan merusak timing lirik per kata. Repo ini berisi aturan main, quality gate, dan protokol pengambilan data lirik supaya tiga masalah tersebut bisa ditangani dengan konsisten.

> **Cakupan:** Pipeline ini dibuat khusus untuk **hiphop/rap**. Lagu di luar genre hiphop butuh keputusan kurator per kasus.

---

## Output yang Dihasilkan

1. **Enhanced LRC Indonesia (`.lrc`)** *(default)* — Lirik asli dengan timestamp `<mm:ss.xx>` word-by-word di baris atas, lalu terjemahan bahasa Indonesia di dalam tanda kurung `(...)` tepat di bawahnya.
2. **Word-by-Word JSON (`.json`)** *(hanya jika diminta eksplisit)* — JSON satu baris (minified) untuk skema lirik music player, dengan terjemahan di field `"backgroundText": ["(...)"]`.
3. **File Makna (`output/<slug>.makna.md`)** *(wajib)* — Catatan pendamping yang menjelaskan idiom, wordplay, referensi budaya, dan subteks Genius untuk baris-baris yang punya lapisan makna di luar teks permukaan, beserta alasan kenapa terjemahan tertentu dipilih.

---

## Cara Pakai

Gunakan `AGENTS.md` sebagai file instruksi untuk AI agent, lalu berikan salah satu input berikut:

- **Opsi A (File lirik tersedia):** Berikan file `.json` atau `.lrc` word-by-word. Agent akan mengonversi timestamp jika perlu, memulihkan kata yang disensor, lalu menjalankan pipeline terjemahan.
- **Opsi B (Judul & artis saja):** Cukup berikan judul lagu dan nama artis. Agent akan mencari lirik word-synced dan mengambil anotasi Genius secara otomatis sesuai protokol di `AGENTS.md`.

Selama proses kurasi, agent cukup mengirim halaman review HTML berisi daftar baris bernomor untuk ditandai kurator—bukan mengekspor file `.lrc` di setiap revisi. File `.lrc` dan `.makna.md` final baru dibuat setelah terjemahan disetujui.

---

## Pipeline 3 Gate

Setiap lagu wajib melewati tiga tahap sebelum disimpan:

### Gate 1: Ekstraksi Lirik, Uncensoring & Bedah Konteks Genius
- Ambil data lirik word-by-word atau syllable-synced sesuai hierarki sumber.
- Ambil ID anotasi dari halaman lirik Genius lewat scraping, lalu tarik teks lengkapnya melalui `https://genius.com/api/annotations/{id}` dengan browser headers.
- Bedah makna baris berdasarkan 4 aspek: target beef/sindiran, double entendre/wordplay, konteks sosial/finansial/jalanan, dan kondisi emosi artis.
- Simpan seluruh catatan struktur, restorasi sensor, dan anotasi ke `notes/<slug>-genius.md`.
- Pulihkan kata yang disensor `*` (dari NetEase/Kugou) per token berdasarkan transkrip resmi Genius tanpa menggeser timestamp milidetik.

### Gate 2: Re-Authoring & Ghostwriting
- Posisikan suara terjemahan sebagai MC di depan mic (sudut pandang orang pertama), kecuali untuk sampel atau kutipan suara pihak lain seperti berita TV, dialog film, atau voicemail.
- Tulis **blind rewrite** di `work/<slug>-blind.md` berdasarkan konsep dan konteks Genius saja—tanpa melihat struktur kalimat Inggrisnya—sebelum menyusun bar final.
- Pastikan konsep baris, rujukan kata ganti/tunjuk, dan gambaran yang muncul di kepala pendengar Indonesia sudah tepat sebelum baris ditulis.
- Jaga bar tetap singkat, padat, punya flow dan rima, serta enak dilafalkan mengikuti beat; hindari calque, bahasa baku/formal, gaya dubbing atau puisi klise, dan jangan menghaluskan kata kasar.

### Gate 3: Audit Mandiri & Kurasi
- Periksa seluruh baris terhadap daftar kata terlarang di `AGENTS.md`, pola imbuhan formal (`ke-...-an`, `pe-...-an`, `-isasi`, `-itas`), uji bahasa sehari-hari, kepadatan baris, konsistensi pengulangan hook/chorus, dan kejelasan baris saat dibaca tanpa teks Inggrisnya.
- Cantumkan baris yang masih diragukan sebagai daftar tersangka pada draft pertama (`v1`).
- Sebelum final, pastikan lewat grep bahwa tidak ada karakter `*` yang tersisa di file `.lrc` dan pastikan `output/<slug>.makna.md` sudah selesai ditulis.

---

## Hierarki Sumber Lirik

Jika user tidak menyertakan file lirik, pencarian dilakukan berurutan:

1. **NetEase Cloud Music (`yrc`)** — Sumber utama untuk timing tingkat suku kata/kata dengan presisi milidetik. Perlu uncensoring per token dengan rujukan Genius.
2. **Kugou Music (`krc`)** — Fallback pertama (`Base64` → lewati header `krc1` → `XOR` → `zlib`). Semua kandidat wajib dicek untuk memilih file yang timestamp per katanya paling lengkap di seluruh baris.
3. **QQ Music (`qrc`)** — Fallback kedua untuk lirik word-synced.
4. **LRCLIB (`syncedLyrics`)** — Fallback terakhir (per baris) jika data word-by-word tidak tersedia di database publik.

---

## Contoh Format Output

Format default Enhanced LRC:

```lrc
[00:14.20]<00:14.20>I'm <00:14.40>straight <00:14.70>out <00:14.90>the <00:15.00>mud, <00:15.40>no <00:15.60>cap
[00:14.20](Gua beneran mulai dari nol, gak pake boong)
```

---

## Struktur File Kerja

Selama proses pengerjaan lagu, pipeline ini menggunakan jalur file berikut:

```text
.
├── AGENTS.md                   # Dokumen utama aturan, kamus slang, dan protokol
├── notes/<slug>-genius.md      # Catatan anotasi Genius, struktur, dan uncensoring
├── work/<slug>-blind.md        # Draft blind rewrite berbasis konsep per baris unik
└── output/
    ├── <slug>.lrc              # File Enhanced LRC Indonesia final
    └── <slug>.makna.md         # File catatan makna dan alasan terjemahan
```

Jika sesi AI terpotong atau terkompaksi di tengah pengerjaan lagu, `AGENTS.md` mewajibkan agent membaca ulang `AGENTS.md`, `notes/<slug>.md`, `notes/<slug>-genius.md`, `work/<slug>-blind.md`, dan catatan audit lagu tersebut dari disk sebelum mengubah baris apa pun.

---

## Contoh Hasil

Terjemahan yang dihasilkan metodologi ini diterbitkan sebagai video lirik terjemahan Indonesia di TikTok: [@lyricllm](https://www.tiktok.com/@lyricllm).
