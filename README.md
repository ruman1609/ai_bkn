# Tepian Data Architecture Repository

## Struktur Teknologi

Pengembangan akan terbagi menjadi tiga,

1. Flowise: mengatur chatflow dengan menggunakan Agent Local (kebutuhan lomba)
2. LocalAI: merancang agent dan embedding yang akan disambungkan dengan Flowise
3. Laravel-InertiaJS: untuk tampilan serta pengaturan DB untuk menyimpan output dari chatflow serta input form kepegawaian.

## Alur

1. User yang mana PNS/PPPK memasukkan NIP yang telah disediakan, lalu sistem akan mengecek apakah NIP tersebut terdaftar di kepegawaian
2. User kemudian mengisi form yang telah disediakan.
3. Agent LLM akan memberikan saran dari hasil input form yang telah User isi dan hasil input dan output akan tersimpan di DB dengan NIP sebagai Primary Key.
