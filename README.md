# Tamil Ilakkiyam (தமிழ் இலக்கியம்) — Open Public-Domain Tamil Poetry Corpus

Official offline-first CDN & dataset backing **Tamil Ilakkiyam (தமிழ் இலக்கியம்)** on Android, published by **PolyEr** ([polyerapps.netlify.app](https://polyerapps.netlify.app)).

- **Google Play Store:** [Tamil Ilakkiyam on Google Play](https://play.google.com/store/apps/details?id=com.polyer.tamililakkiyam)
- **Web Hub:** [PolyEr Language & Literature Apps](https://polyerapps.netlify.app)
- **Package ID:** `com.polyer.tamililakkiyam`

## Corpus Scope & Public-Domain Certification

- **86 Certified Public-Domain Poets** across Sangam, Tirumurai, Divya Prabandham, Siddhar, Epic, Ethical, and Modern (pre-1965 PD) Tamil literature
- **125,825 Unique Verified Verses / Full Stanzas** (0 duplicates, commentary-free, full multi-line stanzas restored, 100% parity across bundled starter pack, SQLite master DB, and CDN gzipped poet bundles)
- Strict copyright clearance under Indian Copyright Act 60-year post-mortem rule (`death_year <= 1965`) and Classical pre-1945 public-domain works

## Featured Poets

- **Kambar (கம்பர்)** — 10,469 stanzas
- **Arunagirinathar (அருணகிரிநாதர்)** — 8,336 verses
- **Ramalinga Swamigal / Vallalar (இராமலிங்க அடிகள்)** — 7,988 stanzas
- **Bharathidasan (பாரதிதாசன்)** — 6,216 poems & stanzas
- **Thirugnanasambandar (திருஞானசம்பந்தர்)** — 4,977 verses
- **Umaru Pulavar (உமறுப் புலவர்)** — 3,769 stanzas
- **Paranjothi Munivar (பரஞ்சோதி முனிவர்)** — 3,091 stanzas
- **Appar / Thirunavukkarasar (திருநாவுக்கரசர்)** — 3,068 verses
- **Thayumanavar (தாயுமானவர்)** — 2,907 verses
- **Thirumoolar (திருமூலர்)** — 2,797 verses
- **Sekkizhar (சேக்கிழார்)** — 2,384 stanzas
- **Pattinathar (பட்டினத்தார்)** — 2,273 verses
- **Subramania Bharati (சுப்பிரமணிய பாரதியார்)** — 2,152 poems & verses
- **Nammazhwar (நம்மாழ்வார்)** — 2,014 verses
- **U. V. Swaminatha Iyer (உ.வே. சாமிநாத அய்யர்)** — 1,916 verses
- **Thiruvalluvar (திருவள்ளுவர்)** — 1,326 Kurals
- **Sundarar (சுந்தரர்)** — 1,114 verses
- **Pattukkottai Kalyanasundaram (பட்டுக்கோட்டை கல்யாணசுந்தரம்)** — 989 verses
- **Manikkavasagar (மாணிக்கவாசகர்)** — 775 verses
- **Ilango Adigal (இளங்கோ அடிகள்)** — 673 verses
- **Avvaiyar (அவ்வையார்)** — 536 verses
- **Andal (ஆண்டாள்)** — 493 verses
- **Karaikkal Ammaiyar (காரைக்கால் அம்மையார்)** — 38 verses

## Repository Layout

- `poets_index.json` — Complete metadata, portraits, era tags, and verse counts for all 86 certified poets
- `starter_poems.json.gz` — Curated offline starter collection (846 full stanzas)
- `poems/manifest.json` — SHA-256 & byte-size manifest for incremental OTA synchronization
- `poems/<POET_ID>.json.gz` — Per-poet gzipped verse archives
- `portraits/<POET_ID>.webp` — Uniform 280x280 public-domain & classical heritage WebP portraits
- `app_config.json` — Remote CDN & catalog configuration
