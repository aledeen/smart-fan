# Smart Fan

Aplikasi web (bisa dipasang di HP) untuk mengontrol kipas pintar berbasis ESP32 + ESPHome lewat MQTT.

- Suhu, kelembapan, dan RPM kipas
- Nyala/mati, slider kecepatan, tombol 25–100%
- Mode auto (mulai 26°C, penuh 32°C)
- Mode terang/gelap, cahaya pelangi sebagai hiasan

Tanpa broker, aplikasi berjalan dalam **mode demo**. Untuk kipas asli, buka pengaturan (ikon roda gigi) dan isi alamat broker MQTT (WebSocket, port 8884). Username dan password hanya disimpan di perangkat.

Topik MQTT (awalan `smart-fan`): `sensor/suhu/state`, `sensor/kelembapan/state`, `sensor/rpm_kipas/state`, `fan/kipas/state`, `fan/kipas/speed_level/state`, `switch/mode_auto/state`, `status`, dan perintah `.../command`.
