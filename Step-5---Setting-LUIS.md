Sekarang kita akan setting LUIS yang bertugas untuk membaca intent dari kalimat yang kita gunakan ke bot

1. Login ke [http://luis.ai](http://luis.ai) lalu akan muncul window untuk ask permission
2. Buka [http://luis.ai/applications](http://luis.ai/applications) lalu pilih import new app dan gunakan file **Luis-template.json** yang sudah disediakan yaitu di github yang sudah di download pada folder LUIS
3. Buka Apps Luis yang sudah dibuat lalu pilih **Train** 
4. Setelah selesai pilih Publish dan klik **Publish to production slot**
5. Copy **APIKey** pada [https://www.luis.ai/user/settings](https://www.luis.ai/user/settings) 
6. Copy **Application ID** /  **Authoring Key** pada menu Settings
7. Kembali ke web app bot kita, pilih Application Settings, gantilah value **LuisAPIKey** dan **LuisAppid** dengan yang sebelumnya sudah kita copy
8. Save