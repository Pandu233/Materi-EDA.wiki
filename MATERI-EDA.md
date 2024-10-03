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
### Mengecek missing value & Menangani missing value
`df.isnull().sum()`  Mengecek missing value

`df['kolom'].fillna(df['kolom'].mean(), inplace=True)` Mengisi missing value pada kolom dengan rata-rata (mean)

`df['kolom'].fillna(df['kolom'].mode()[0], inplace=True)` Mengisi missing value pada kolom 'kolom' dengan modus

`df['kolom'].fillna(df['kolom'].median(), inplace=True)` Mengisi missing value pada kolom 'kolom' dengan median
### Mengecek Duplikasi & Menghapus Duplikasi
`df.duplicated().sum()`Mengecek Duplikasi

`df.drop_duplicates()` Menghapus Duplikasi
### Mengubah Tipe Data 
`astype()`
### Mendeteksi Outliers & menghapus outlier
      Q1 = data['age'].quantile(0.25)
      Q3 = data['age'].quantile(0.75)
      IQR = Q3 - Q1
      batas_bawah = Q1 - 1.5 * IQR
      batas_atas = Q3 + 1.5 * IQR
      outliers = df[(df['age'] < batas_bawah) | (df['age'] > batas_atas)]
      print("Outliers pada kolom 'age':")
      print(outliers)
      outliers = data[(data['age'] < batas_bawah) | (data['age'] > batas_atas)]
      print("Outliers pada kolom 'age':")
      outliers
`df[(df['Kolom'] >= batas_bawah) & (df['Kolom'] <= batas_atas)]` Menghapus outliers
## 3. Visualisasi Data Awal 
### Distribusi Variabel Numerik 
       df['Kolom'].hist(bins=20)
       plt.title('judul')
       plt.xlabel('label')
       plt.ylabel('Frekuensi')
       plt.show()
       df.boxplot(column='kolom')
       plt.title('judul')
       plt.ylabel('label')
       plt.show()
### Distribusi Variabel Kategorikal 
       df['kolom'].value_counts().plot(kind='bar')
       plt.title('judul')
       plt.xlabel('label')
       plt.ylabel('Frekuensi')
       plt.show()
       sns.countplot(x='income', data=df)
       plt.title('Jumlah Data Berdasarkan Income')
       plt.show()
### Korelasi Antar Variabel Numerik
       correlation = df.corr()
       sns.heatmap(correlation, annot=True, cmap='kolom')
       plt.title('judul')
       plt.show()

## 5. Feature Engineering
terdapat beberapa proses seperti : 
1. Normalisasi data 

code normalisasi data

       scaler = MinMaxScaler()
       df_normalized =pd.DataFrame(scaler.fit_transform(df[['kolom', 'kolom']]), 
       columns=['kolom', 'kolom'])
       # ganti 'kolom' dengan kolom yang di normalisasi 
       print(df_normalized)

2. Standarisasi data
di feature engineer ini ada beberapa proses sebagai contoh menornalisasikan data
Min-Max Scaling: Mengubah nilai dalam dataset agar berada dalam rentang [0, 1].
Data yang dinormalisasi membantu dalam meningkatkan performa algoritma pembelajaran mesin.

contoh standarisasi 

       scaler = StandardScaler()
       # Melakukan standarisasi pada kolom yang diinginkan
       # Ganti 'A', 'B', 'C' dengan nama kolom yang ingin distandarisasi
       df_standardized = pd.DataFrame(scaler.fit_transform(df[['kolom', 'kolom']]), 
       columns=['kolom', 'kolom'])
       print("Data Asli:")
       print(df)
       print("\nData Setelah Distandarisasi (Z-score):")
       print(df_standardized)

## 6. Insight dan Interpretasi
Insight dan interpretasi dalam konteks analisis data menjelaskan temuan kunci yang diperoleh dari data, serta memberikan pemahaman yang lebih mendalam mengenai pola, tren, dan hubungan yang ada. Berikut adalah beberapa poin penting yang bisa dijelaskan:

1. Analisis Pola Tren
2. Hubungan Antar Variabel
3. Identifikasi Ketimpangan
4. Pengambilan Keputusan yang Berdasarkan Data
5. Arah Untuk Penelitian selanjutnya