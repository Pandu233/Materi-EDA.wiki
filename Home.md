# Exploratory Data Analysis (EDA)
EDA adalah suatu proses uji investigasi awal yang bertujuan untuk mengidentifikasi pola, menemukan anomali, menguji hipotesis dan memeriksa asumsi.

Urutan tahapan dari Exploratory Data Analysis adalah 
## 1. Memahami data 
Memuat dataset dan memahami struktur data, tipe data, jumlah kolom, dan baris
seperti contoh:

`df.head()` digunakan untuk menampilkan beberapa baris pertama dari sebuah DataFrame.

`df.info()` digunakan untuk memberikan informasi ringkas tentang sebuah DataFrame. Informasi yang diberikan oleh pd.info() meliputi:
1. Jumlah baris dan kolom dalam DataFrame.
2. Nama kolom dan tipe data dari setiap kolom.
3. Jumlah nilai non-null di setiap kolom, yang membantu mendeteksi missing values.
4. Jumlah memori yang digunakan oleh DataFrame.

`df.describe()`  digunakan untuk menghasilkan statistik deskriptif dari sebuah DataFrame atau Series. Fungsi ini memberikan ringkasan statistik dasar untuk kolom-kolom numerik secara default, seperti:
1. Count: Jumlah total nilai non-null.
2. Mean: Rata-rata nilai.
3. Std: Standar deviasi, menunjukkan seberapa tersebar data.
4. Min: Nilai minimum.
5. 25%: Kuartil pertama (25th percentile).
6. 50% (Median): Kuartil kedua atau nilai tengah (50th percentile).
7. 75%: Kuartil ketiga (75th percentile).
8. Max: Nilai maksimum.

## 2. Pembersihan Data 
Menangani data yang hilang (missing values), duplikasi, atau data yang tidak sesuai (outliers) dengan menggunakan teknik seperti imputasi, penghapusan data yang rusak, dan sebagainya.
contoh : 
### Mengecek missing value 
`df.isnull().sum()`  
### Menangani missing value
1. `df['kolom'].fillna(df['kolom'].mean(), inplace=True)` Mengisi missing value pada kolom dengan rata-rata (mean)
2. `df['kolom'].fillna(df['kolom'].mode()[0], inplace=True)` Mengisi missing value pada kolom 'kolom' dengan modus
3. `df['kolom'].fillna(df['kolom'].median(), inplace=True)` Mengisi missing value pada kolom 'kolom' dengan median
### Mengecek Duplikasi & Menghapus Duplikasi
`df.duplicated().sum()`Mengecek Duplikasi

`df.drop_duplicates()` Menghapus Duplikasi
### Mengubah Tipe Data 
`astype()`
### Mendeteksi Outliers
`Q1 = data['age'].quantile(0.25)`

`Q3 = data['age'].quantile(0.75)`

`IQR = Q3 - Q1`

`batas_bawah = Q1 - 1.5 * IQR`

`batas_atas = Q3 + 1.5 * IQR`

`outliers = df[(df['age'] < batas_bawah) | (df['age'] > batas_atas)]`

`print("Outliers pada kolom 'age':")`

`print(outliers)`

### Menampilkan data outliers

`outliers = data[(data['age'] < batas_bawah) | (data['age'] > batas_atas)]`

`print("Outliers pada kolom 'age':")`

`outliers`
### Menghapus outliers
`df[(df['Kolom'] >= batas_bawah) & (df['Kolom'] <= batas_atas)]`
## 3. Visualisasi Data Awal 
## 4. Statistik Deskriptif 
## 5. Pemeriksaan Korelasi 
## 6. Pemeriksaan outliers 
## 7. Feature Engineering
## 8. Insight dan Interpretasi