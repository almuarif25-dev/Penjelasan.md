# Analisis Model AQI

Data polusi udara diperoleh dari OpenWeather Historical Air Pollution API untuk lokasi Fakultas Teknik Universitas Syiah Kuala pada periode 2 Januari 2021 hingga 31 Januari 2021. Variabel yang digunakan adalah Ozone (O₃), Carbon Monoxide (CO), PM2.5, dan PM10, dengan AQI sebagai variabel target.

Pemodelan dilakukan menggunakan Linear Regression dengan metode forward selection. Setiap variabel diuji secara terpisah, kemudian dipilih variabel dengan nilai R² tertinggi sebagai model awal. Selanjutnya, variabel lain ditambahkan satu per satu dan dipilih yang memberikan peningkatan nilai R² terbesar.

Proses ini diulangi hingga peningkatan kualitas model tidak signifikan lagi (≤ 0,002). Hasil akhirnya adalah model dengan kombinasi variabel terbaik yang mampu memprediksi nilai AQI secara optimal berdasarkan data polusi udara yang tersedia.
