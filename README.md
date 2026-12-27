cd /opt/ukflix

sudo docker exec ukflix-app node -e '
const {PrismaClient}=require("@prisma/client");
const p=new PrismaClient();

async function main(){
  const images={
    "hollyoaks":"/images/series/hollyoaks.webp",
    "hollyoaks-later":"/images/series/hollyoaks_later.jpg",
    "hollyoaks-favourites":"/images/series/hollyoaks_favourites.jpg",
    "hollyoaks-friday-favourites":"/images/series/hollyoaks_friday_favourites.jpg"
  };

  for(const [slug,posterUrl] of Object.entries(images)){
    const result=await p.series.updateMany({
      where:{slug},
      data:{posterUrl}
    });
    console.log(slug,result.count);
  }
}

main().catch(console.error).finally(()=>p.$disconnect());
'
hollyoaks 1
hollyoaks-later 1
hollyoaks-favourites 1
hollyoaks-friday-favourites 1
tglima@ukflix-desktop:/opt/ukflix$ 
sudo docker exec ukflix-app node -e '
const {PrismaClient}=require("@prisma/client");
const p=new PrismaClient();

p.series.findMany({
  select:{title:true,slug:true,posterUrl:true}
}).then(console.table).catch(console.error).finally(()=>p.$disconnect());
'
┌─────────┬───────────────────────────────┬───────────────────────────────┬──────────────────────────────────────────────────┐
│ (index) │ title                         │ slug                          │ posterUrl                                        │
├─────────┼───────────────────────────────┼───────────────────────────────┼──────────────────────────────────────────────────┤
│ 0       │ 'Hollyoaks'                   │ 'hollyoaks'                   │ '/images/series/hollyoaks.webp'                  │
│ 1       │ 'Hollyoaks Later'             │ 'hollyoaks-later'             │ '/images/series/hollyoaks_later.jpg'             │
│ 2       │ 'Hollyoaks Favourites'        │ 'hollyoaks-favourites'        │ '/images/series/hollyoaks_favourites.jpg'        │
│ 3       │ 'Hollyoaks Friday Favourites' │ 'hollyoaks-friday-favourites' │ '/images/series/hollyoaks_friday_favourites.jpg' │
└─────────┴───────────────────────────────┴───────────────────────────────┴──────────────────────────────────────────────────┘
