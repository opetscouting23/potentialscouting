# PotentialScouting (FIFA 23)

## File (semua di folder utama repo)
- `index.html`: struktur halaman
- `style.css`: warna, huruf, layout
- `app.js`: menu, perpindahan halaman, kalkulator
- `players.json`: data pemain (dibuat di Fase 2)

## Skema pemain
`id, name, age, nationality, club, league, overall, potential, marketValue, wage, position, alternativePositions[], preferredFoot, height, skillMoves, weakFoot, workRates, pace, shooting, passing, dribbling, defending, physicality, playerImage (null), dataSource, lastUpdated, isSample`

## MVP
Database, pencarian, filter, profil, Wonderkids Finder, perbandingan, shortlist.

## Batasan
- Data dicatat manual dari game, tanpa foto, jadi belum lengkap.
- Simpanan `localStorage` hanya ada di satu browser.
- GitHub Pages hanya untuk situs statis (tanpa server).

## Roadmap
1. Fondasi (selesai) 2. Database 3. Scouting 4. Analisis 5. Squad 6. Transfer 7. Workspace 8. Testing

## Deploy dari HP
1. Buat repo baru di github.com.
2. Add file > Upload files, pilih keempat file, lalu Commit.
3. Settings > Pages > Deploy from a branch > `main` / root > Save.

## Tes
- Menu terbuka di HP dan setiap item pindah halaman.
- OVR 67, POT 87 menampilkan +20.
- OVR 80, POT 70 menampilkan pesan kesalahan.
