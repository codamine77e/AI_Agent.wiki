Welcome to the AI_Agent wiki!

Deskripsi Proyek
Mischell AI Assistant merupakan asisten pribadi berbasis suara yang memanfaatkan kecerdasan
buatan lokal (LLM) serta teknologi pengenalan suara untuk berinteraksi dengan pengguna melalui
perintah lisan. Sistem ini dirancang untuk membantu berbagai aktivitas sehari-hari seperti
membuka aplikasi, menjawab pertanyaan, dan memberikan informasi.

Teknologi yang Digunakan

* * Speech Recognition speech_recognition + Google API Mengubah suara menjadi teks
* * Text-to-Speech gTTS + pygame Mengubah teks menjadi suara
* * LLM ollama (llama3.2:1b) Memproses perintah kompleks
* * Eksekusi Sistem subprocess Menjalankan aplikasi
* * GUI tkinter + threading Antarmuka interaktif

Cara Kerja
Sistem bekerja dengan mendengarkan suara pengguna, mengubahnya menjadi teks,
memprosesnya melalui perintah langsung atau LLM, kemudian memberikan respons dalam bentuk
suara atau teks.

Mischell AI Assistant adalah contoh implementasi asisten AI multimodal yang mengintegrasikan
berbagai teknologi dalam satu aplikasi desktop.