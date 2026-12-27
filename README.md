cd /opt/ukflix

echo "=== 1. MINIATURAS GUARDADAS NA BASE DE DADOS ==="

sudo docker exec ukflix-app node -e '
const {PrismaClient}=require("@prisma/client");
const p=new PrismaClient();

async function main(){
  const episodes=await p.episode.findMany({
    select:{
      title:true,
      episodeNumber:true,
      thumbnailUrl:true,
      season:{
        select:{
          seasonNumber:true,
          series:{select:{title:true}}
        }
      }
    },
    take:20
  });

  console.table(episodes.map(e=>({
    serie:e.season.series.title,
    temporada:e.season.seasonNumber,
    episodio:e.episodeNumber,
    titulo:e.title,
    imagem:e.thumbnailUrl
  })));
}

main().catch(console.error).finally(()=>p.$disconnect());
'

echo ""
echo "=== 2. PASTAS DE IMAGENS ==="

sudo find app/public -type d

echo ""
echo "=== 3. FICHEIROS DE IMAGEM ==="

sudo find app/public -type f | grep -Ei '\.(jpg|jpeg|png|webp)$' | head -60

echo ""
echo "=== FIM ==="
=== 1. MINIATURAS GUARDADAS NA BASE DE DADOS ===
┌─────────┬─────────────┬───────────┬──────────┬─────────────────────────────────────┬─────────────────────────────────────────────────────┐
│ (index) │ serie       │ temporada │ episodio │ titulo                              │ imagem                                              │
├─────────┼─────────────┼───────────┼──────────┼─────────────────────────────────────┼─────────────────────────────────────────────────────┤
│ 0       │ 'Hollyoaks' │ 24        │ 58       │ 'Episode 58 - 22nd March 2018'      │ '/images/episodes/hollyoaks/hollyoaks_2018_01.jpg'  │
│ 1       │ 'Hollyoaks' │ 30        │ 78       │ 'Episode 78 - 23rd April 2024'      │ '/images/episodes/hollyoaks/Hollyoaks_2024_28.jpg'  │
│ 2       │ 'Hollyoaks' │ 24        │ 84       │ 'Episode 84 - 27th April 2018'      │ '/images/episodes/hollyoaks/hollyoaks_2018_01.jpg'  │
│ 3       │ 'Hollyoaks' │ 25        │ 142      │ 'Episode 142 - 18th July 2019'      │ '/images/episodes/hollyoaks/hollyoaks_2019_01.jpg'  │
│ 4       │ 'Hollyoaks' │ 27        │ 187      │ 'Episode 187 - 23rd September 2021' │ '/images/episodes/hollyoaks/hollyoaks_2021_01.jpg'  │
│ 5       │ 'Hollyoaks' │ 29        │ 82       │ 'Episode 82 - 25th April 2023'      │ '/images/episodes/hollyoaks/Hollyoaks_2023_34.jpg'  │
│ 6       │ 'Hollyoaks' │ 29        │ 19       │ 'Episode 19 - 26th January 2023'    │ '/images/episodes/hollyoaks/Hollyoaks_2023_37.jpg'  │
│ 7       │ 'Hollyoaks' │ 25        │ 40       │ 'Episode 40 - 26th February 2019'   │ '/images/episodes/hollyoaks/hollyoaks_2019_01.jpg'  │
│ 8       │ 'Hollyoaks' │ 30        │ 146      │ 'Episode 146 - 26th July 2024'      │ '/images/episodes/hollyoaks/Hollyoaks_2024_33.webp' │
│ 9       │ 'Hollyoaks' │ 23        │ 62       │ 'Episode 62 - 28th March 2017'      │ '/images/episodes/hollyoaks/hollyoaks_2017_01.jpg'  │
│ 10      │ 'Hollyoaks' │ 19        │ 37       │ 'Episode 37 - 21st February 2013'   │ '/images/episodes/hollyoaks/hollyoaks_2013_02.jpg'  │
│ 11      │ 'Hollyoaks' │ 21        │ 63       │ 'Episode 63 - 31st March 2015'      │ '/images/episodes/hollyoaks/hollyoaks_2015_02.jpg'  │
│ 12      │ 'Hollyoaks' │ 23        │ 90       │ 'Episode 90 - 5th May 2017'         │ '/images/episodes/hollyoaks/hollyoaks_2017_01.jpg'  │
│ 13      │ 'Hollyoaks' │ 29        │ 122      │ 'Episode 122 - 20th June 2023'      │ '/images/episodes/hollyoaks/Hollyoaks_2023_38.jpg'  │
│ 14      │ 'Hollyoaks' │ 22        │ 224      │ 'Episode 224 - 10th November 2016'  │ '/images/episodes/hollyoaks/hollyoaks_2016_01.jpg'  │
│ 15      │ 'Hollyoaks' │ 26        │ 70       │ 'Episode 70 - 14th April 2020'      │ '/images/episodes/hollyoaks/hollyoaks_2020_01.jpg'  │
│ 16      │ 'Hollyoaks' │ 21        │ 12       │ 'Episode 12 - 19th January 2015'    │ '/images/episodes/hollyoaks/hollyoaks_2015_02.jpg'  │
│ 17      │ 'Hollyoaks' │ 24        │ 253      │ 'Episode 253 - 20th December 2018'  │ '/images/episodes/hollyoaks/hollyoaks_2018_01.jpg'  │
│ 18      │ 'Hollyoaks' │ 23        │ 80       │ 'Episode 80 - 21st April 2017'      │ '/images/episodes/hollyoaks/hollyoaks_2017_01.jpg'  │
│ 19      │ 'Hollyoaks' │ 22        │ 216      │ 'Episode 216 - 31st October 2016'   │ '/images/episodes/hollyoaks/hollyoaks_2016_01.jpg'  │
└─────────┴─────────────┴───────────┴──────────┴─────────────────────────────────────┴─────────────────────────────────────────────────────┘

=== 2. PASTAS DE IMAGENS ===
app/public
app/public/images
app/public/images/backgrounds
app/public/images/series
app/public/images/episodes
app/public/images/episodes/hollyoaks-friday-favourites
app/public/images/episodes/hollyoaks
app/public/images/episodes/hollyoaks-later
app/public/images/episodes/hollyoaks-favourites

=== 3. FICHEIROS DE IMAGEM ===
app/public/images/backgrounds/background.jpeg
app/public/images/series/hollyoaks.webp
app/public/images/series/hollyoaks_later.jpg
app/public/images/series/hollyoaks_friday_favourites.jpg
app/public/images/series/hollyoaks_favourites.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_15.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_03.webp
app/public/images/episodes/hollyoaks/hollyoaks_2022_01.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2019_01.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_11.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_27.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2013_02.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_44.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2014_03.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_10.webp
app/public/images/episodes/hollyoaks/Hollyoaks_2025_09.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2015_01.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_11.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_26.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_05.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2026_01.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_33.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2013_01.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_49.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_36.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_12.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_42.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_18.webp
app/public/images/episodes/hollyoaks/Hollyoaks_2023_43.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_18.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_13.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_12.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_31.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_02.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_05.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_06.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_06.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_21.webp
app/public/images/episodes/hollyoaks/Hollyoaks_2024_15.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2025_08.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_44.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_38.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_21.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_39.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_04.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_28.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_35.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_28.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2015_02.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_42.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_13.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_27.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2014_02.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_25.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2014_01.jpg
app/public/images/episodes/hollyoaks/hollyoaks_2011.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_23.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2024_29.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_29.jpg
app/public/images/episodes/hollyoaks/Hollyoaks_2023_32.jpg

=== FIM ===
