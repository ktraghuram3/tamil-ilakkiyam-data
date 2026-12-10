# Tamil Ilakkiyam (தமிழ் இலக்கியம்) — Open Public-Domain Tamil Poetry Corpus

Official offline-first CDN & dataset backing **Tamil Ilakkiyam (தமிழ் இலக்கியம்)** on Android, published by **PolyEr** ([polyerapps.netlify.app](https://polyerapps.netlify.app)).

- **Google Play Store:** [Tamil Ilakkiyam on Google Play](https://play.google.com/store/apps/details?id=com.polyer.tamililakkiyam)
- **Web Hub:** [PolyEr Language & Literature Apps](https://polyerapps.netlify.app)
- **Package ID:** `com.polyer.tamililakkiyam`

## Corpus Scope & Public-Domain Certification

- **80 Certified Public-Domain Poets** across Sangam, Tirumurai, Divya Prabandham, Siddhar, Epic, Ethical, and Modern (pre-1965 PD) Tamil literature
- **308,002 Unique Verified Verses** (0 duplicates, 100% parity across bundled starter pack, SQLite master DB, and CDN gzipped poet bundles)
- Strict copyright clearance under Indian Copyright Act 60-year post-mortem rule (`death_year <= 1965`) and Classical pre-1945 public-domain works

## Featured Poets

- **Kambar (கம்பர்)** — 26,775 verses
- **Bharathidasan (பாரதிதாசன்)** — 19,471 verses
- **Subramania Bharati (சுப்பிரமணிய பாரதியார்)** — 8,761 verses
- **Thiruvalluvar (திருவள்ளுவர்)** — 4,539 verses
- **Ilango Adigal (இளங்கோ அடிகள்)** — 3,986 verses
- **Manikkavasagar (மாணிக்கவாசகர்)** — 3,633 verses
- **Andal (ஆண்டாள்)** — 1,787 verses
- **Avvaiyar (அவ்வையார்)** — 1,014 verses
- **Ramalinga Swamigal / Vallalar (இராமலிங்க அடிகள்)** — 21,849 verses
- **Thirugnanasambandar (திருஞானசம்பந்தர்)** — 11,906 verses
- **Appar / Thirunavukkarasar (திருநாவுக்கரசர்)** — 10,346 verses
- **Sekkizhar (சேக்கிழார்)** — 9,598 verses
- **Umaru Pulavar (உமறுப் புலவர்)** — 9,245 verses
- **Thayumanavar (தாயுமானவர்)** — 6,365 verses
- **Thirumoolar (திருமூலர்)** — 5,803 verses
- **Pattinathar (பட்டினத்தார்)** — 5,264 verses
- **U. V. Swaminatha Iyer (உ.வே. சாமிநாத அய்யர்)** — 4,490 verses
- **Pattukkottai Kalyanasundaram (பட்டுக்கோட்டை கல்யாணசுந்தரம்)** — 3,960 verses
- **Sundarar (சுந்தரர்)** — 3,707 verses
- **Nammazhwar (நம்மாழ்வார்)** — 3,306 verses
- **Karaikkal Ammaiyar (காரைக்கால் அம்மையார்)** — 39 verses

## Repository Layout

- `poets_index.json` — Complete metadata, portraits, era tags, and verse counts for all 80 certified poets
- `starter_poems.json.gz` — Curated offline starter collection (800 verses)
- `poems/manifest.json` — SHA-256 & byte-size manifest for incremental OTA synchronization
- `poems/<POET_ID>.json.gz` — Per-poet gzipped verse archives
- `portraits/<POET_ID>.webp` — Uniform 280x280 public-domain & classical heritage WebP portraits
- `app_config.json` — Remote CDN & catalog configuration
