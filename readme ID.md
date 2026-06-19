# 🎭 Claude Fable 5 - Massive Skill Deployment Guideline

[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/your-username/fable5-skill/graphs/commit-activity)
[![AI Compatibility](https://img.shields.io/badge/AI--Compatibility-Claude%20%7C%20Codex%20%7C%20zCode-blueviolet)](https://anthropic.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Standardisasi instruksi sistem (*System Prompt*) untuk memaksimalkan kapabilitas berpikir logis, otomatisasi file, dan eksekusi kode tanpa *filler* konvensional pada ekosistem AI Desktop & CLI Anda.

---

## 🚀 Mengapa Menggunakan Guideline Ini?

Ketika AI digunakan secara massal dalam tim atau proyek skala besar, inkonsistensi format dan hilangnya logika kritis sering kali menjadi hambatan utama. Guideline **Fable 5 `SKILL.md`** memprogram ulang AI Anda untuk:
* 🧠 **Berpikir Metodis:** Memaksa AI melakukan analisis masalah, pengecekan asumsi, dan mitigasi *edge-case* secara internal sebelum menulis baris kode pertama.
* 📦 **Otomatisasi Berbasis Objek:** AI secara mandiri memisahkan kapan harus menulis jawaban di ruang obrolan (*inline prose*) dan kapan harus membuat/memodifikasi file langsung di komputer Anda (*standalone artifacts*).
* ⚡ **Zero-Fluff Execution:** Menghilangkan basa-basi AI ("Tentu, ini kodenya...", "Ada yang bisa saya bantu lagi?"), menghemat token, dan mempercepat *throughput* pekerjaan.

---

## 🛠️ Panduan Integrasi Massal

Pilih metode integrasi di bawah ini sesuai dengan *tooling* yang digunakan oleh tim Anda:

### 1. Claude Desktop (Via MCP Filesystem)
Untuk penggunaan lokal di mana Claude memiliki akses langsung ke folder kerja Anda:
1. Salin file `SKILL.md` ke folder direktori kerja global tim Anda (misal: `C:\AI_Skills\` atau `/Users/shared/ai_skills/`).
2. Buka file konfigurasi `claude_desktop_config.json` di komputer masing-masing pengguna.
3. Tambahkan folder tersebut ke dalam *allowed directories* pada konfigurasi server MCP Filesystem Anda:
   ```json
   {
     "mcpServers": {
       "filesystem": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\AI_Skills"]
       }
     }
   }