# Tepian Data Architecture Repository

## Alur

1. User yang mana PNS/PPPK memasukkan NIP yang telah disediakan, lalu sistem akan mengecek apakah NIP tersebut terdaftar di kepegawaian
2. User kemudian mengisi form yang telah disediakan.
3. Agent LLM akan memberikan saran dari hasil input form yang telah User isi dan hasil input dan output akan tersimpan di DB dengan NIP sebagai Primary Key.
