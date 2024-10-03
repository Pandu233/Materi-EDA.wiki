# Exploratory Data Analysis (EDA)
yang saya untuk EDA yakni membaca data 
menggunakan : 
### membaca data 
`pd.read_csv()`

selanjutnya mencari informasi data menggunakan:

`df.info()` digunakan untuk memberikan ringkasan informasi tentang DataFrame

`df.describe()` digunakan untuk menghasilkan ringkasan statistik deskriptif dari DataFrame

`df.isnull()` digunakan untuk mendeteksi nilai null (atau missing) dalam DataFrame

`df.nunique()` digunakan untuk menghitung jumlah nilai unik (distinct) dalam setiap kolom DataFrame. 

`df.dtypes()` digunakan untuk menampilkan tipe data (data types) dari setiap kolom dalam DataFrame 

melakukan pencarian outliers karena outliers dapat memengaruhi hasil analisis, model prediksi, dan interpretasi data menggunakan :

### Mendeteksi outliers 
`menggunakan IQR pada kolom 'age'`

``Q1 = df['age'].quantile(0.25)  # Kuartil pertama``

``Q3 = df['age'].quantile(0.75)  # Kuartil ketiga``

``IQR = Q3 - Q1  # Menghitung IQR``

``# Menghitung batas bawah dan batas atas``

``batas_bawah = Q1 - 1.5 * IQR``

``batas_atas = Q3 + 1.5 * IQR``

``# Menampilkan data outliers``

``outliers = df[(df['age'] < batas_bawah) | (df['age'] > batas_atas)]``

``print("Outliers pada kolom 'age':")``

``outliers``

menghapus outliers untuk meningkatkan kualitas data, meningkatkan akurasi model, menyederhanakan analisis, mencegah bias, memperbaiki visualisasi data dan fokus pada data relevan

### menghapus outliers
`df = df[(df['age'] >= batas_bawah) & (df['age'] <= batas_atas)]`

`df`

lalu, mengecheck duplikat serta nilai uniq pada data menggunakan : 
### Duplikat data
``# Mengecek apakah ada baris duplikat``

``duplikat = df.duplicated()``

``# Menampilkan jumlah baris yang duplikat``

``print("Jumlah baris duplikat:", duplikat.sum())``

``# Jika ingin melihat baris mana yang duplikat, gunakan:``

``df_duplikat = df[df.duplicated()]``

``print("\nBaris yang duplikat:")``

``df_duplikat``

setelah itu, menghapus duplikat data agar:

1. Meningkatkan Kualitas Data: Memastikan data unik dan akurat.
2. Menghindari Bias dalam Analisis: Mencegah hasil yang terdistorsi dari data yang berulang.
3. Meningkatkan Kinerja Sistem: Mempercepat pemrosesan dan penggunaan sumber daya.
4. Menyederhanakan Analisis: Memudahkan pemahaman pola dalam data.
5. Memperbaiki Visualisasi Data: Menciptakan grafik yang lebih jelas dan informatif.
6. Meningkatkan Validitas Model: Membantu dalam membangun model machine learning yang lebih akurat.
7. Memudahkan Pemeliharaan Data: Menjaga integritas dan kemudahan pengelolaan data.
8. Meningkatkan Pengalaman Pengguna: Memberikan informasi yang lebih relevan dan akurat kepada pengguna.

### menghapus duplikat
`df2 = df.drop_duplicates()`

`df2`

### nilai uniq pada data 

menggunakan : `df.nunique()` Hasil dari fungsi ini memberikan informasi tentang seberapa banyak kategori atau nilai yang berbeda terdapat dalam setiap kolom.

selanjutnya, mengecheck apakaah ada missing values

### missing value check
menggunakan : ``df.isnull()`` digunakan untuk menemukan jumlah missing value disetiap kolom
### Handling missing value
setelah itu, handling missing value menggunakan : ``fillna().mean()`` atau `fillna().mode()`

selanjutnya, memfilter data menggunakan : 
### filtered data

1. `filtered_data = data_cleaned[(data_cleaned['gender'] == 'Male') & (data_cleaned['income'] == '>50K')]` menganalisis Male dengan pendapatan diatas 50K
2. `filtered_data2 = data_cleaned[(data_cleaned['age'] > 30) & (data_cleaned['hours-per-week'] > 40)]` menganalisis usia yang lebih dari 30 tahun yang bekerja lebih dari 40 jam per minggu
3. `filtered_data3 = data_cleaned[(data_cleaned['workclass'] == 'Private') & 
                     (data_cleaned['education'] == "Bachelors") & 
                     (data_cleaned['hours-per-week'] > 40)]` menganalisis individu yang bekerja di sektor swasta, memiliki gelar sarjana dan bekerja lebih dari 40 jam perminggu 

### Membuat boxplot 
Manfaat Boxplot
1. Identifikasi Outlier:
   Menunjukkan nilai ekstrem dalam dataset.
2. Penyajian Ringkas Data:
   Menampilkan median, kuartil, dan rentang interkuartil (IQR) secara kompak.
3. Perbandingan antar Kelompok:
   Memudahkan visualisasi perbedaan median dan rentang antar kelompok.
4. Pemahaman Distribusi Data:
   Menunjukkan bentuk distribusi, apakah simetris atau miring.
5. Analisis Deskriptif:
   Mendukung pemahaman sifat dasar dataset.
6. Simplicity and Clarity:
   Visualisasi yang sederhana dan mudah dipahami.
7. Analisis Multivariat:
   Memungkinkan analisis variabel dependen berdasarkan variabel independen.
8. Penggunaan dalam Evaluasi Kinerja:
   Menilai kinerja berdasarkan distribusi metrik.

contoh boxplot 
`# Membuat box plot untuk kolom total jam kerja individu`

``plt.figure(figsize=(10, 6))``

``sns.boxplot(x=data_cleaned['hours-per-week'])``

``# Menambahkan judul dan label``

``plt.title('Box Plot of Hours Per Week')``

``plt.xlabel('Hours per Week')``

``# Menampilkan plot``

``plt.show()``


