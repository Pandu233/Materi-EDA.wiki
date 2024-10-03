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
       # menggunakan IQR pada kolom 'age'
       Q1 = df['age'].quantile(0.25)  # Kuartil pertama
       Q3 = df['age'].quantile(0.75)  # Kuartil ketiga``]]
       IQR = Q3 - Q1  # Menghitung IQR
       # Menghitung batas bawah dan batas atas
       batas_bawah = Q1 - 1.5 * IQR
       batas_atas = Q3 + 1.5 * IQR
       # Menampilkan data outliers
       outliers = df[(df['age'] < batas_bawah) | (df['age'] > batas_atas)]
       print("Outliers pada kolom 'age':")
       outliers

menghapus outliers untuk meningkatkan kualitas data, meningkatkan akurasi model, menyederhanakan analisis, mencegah bias, memperbaiki visualisasi data dan fokus pada data relevan

### menghapus outliers
     df = df[(df['age'] >= batas_bawah) & (df['age'] <= batas_atas)]
     df

lalu, mengecheck duplikat serta nilai uniq pada data menggunakan : 
### Duplikat data
     # Mengecek apakah ada baris duplikat
     duplikat = df.duplicated()
     # Menampilkan jumlah baris yang duplikat
     print("Jumlah baris duplikat:", duplikat.sum())
     # Jika ingin melihat baris mana yang duplikat, gunakan:
     df_duplikat = df[df.duplicated()]
     print("\nBaris yang duplikat:")
     df_duplikat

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
     df2 = df.drop_duplicates()
     df2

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
   
     # Membuat box plot untuk kolom total jam kerja individu
     plt.figure(figsize=(10, 6))
     sns.boxplot(x=data_cleaned['hours-per-week'])
     # Menambahkan judul dan label
     plt.title('Box Plot of Hours Per Week')
     plt.xlabel('Hours per Week')



output boxplot

![output1](https://github.com/user-attachments/assets/c3b7eefc-3112-4ef9-a074-5416d7b1a091)

lalu menentukan korelasi dari data dengan menggunakan : 
### korelasi


    numeric_data = data_cleaned.select_dtypes(include=['float64', 'int64'])

    correlation_matrix = numeric_data.corr()

    correlation_matrix

    plt.figure(figsize=(12, 8))

    sns.heatmap(correlation_matrix, annot=True, fmt=".2f", cmap='coolwarm', 

    square=True, cbar_kws={"shrink": .8})
    plt.title('Correlation Heatmap')

    plt.show()

output matrik korelasi 

![output2](https://github.com/user-attachments/assets/ab326db0-216e-4cf0-a847-df21c493f08c)

dengan arti 

1. Warna dan Nilai:
   - Merah: korelasi positif
   - Biru: korelasi negatif
   - Semakin gelap warna, semakin kuat korelasi
   - Nilai dari -1 (korelasi negatif sempurna) hingga 1 (korelasi positif sempurna)

2. Interpretasi Singkat:
   - Diagonal utama selalu 1.00 (korelasi variabel dengan dirinya sendiri)
   - Sebagian besar korelasi lemah (nilai mendekati 0)
   - Korelasi terkuat: educational-num dan hours-per-week (0.14)
   - Usia (age) sedikit berkorelasi positif dengan jam kerja (hours-per-week) (0.09)

3. Kesimpulan:
   - Tidak ada korelasi kuat antar variabel
   - Pendidikan sedikit mempengaruhi jam kerja dan capital gain
   - Hubungan antar variabel umumnya lemah

setelah itu didapatkannya insight 
### Insight
    def display_structured_data(data_cleaned, num_rows=10):
    print("\nData Terkelola:")
    print(data_cleaned.head(num_rows))

    # New function to generate insights
    def generate_insights(data_cleaned):
    print("\n6. Insight dan Interpretasi:")
    
    # 1. Distribusi pendapatan
    income_dist = data_cleaned['income'].value_counts(normalize=True) * 100
    print(f"\n1. Distribusi Pendapatan:")
    print(f"   - {income_dist['<=50K']:.2f}% pendapatan <= $50K")
    print(f"   - {income_dist['>50K']:.2f}% pendapatan > $50K")
    
    # 2. Rata-rata jam kerja per minggu
    avg_hours = data_cleaned['hours-per-week'].mean()
    print(f"\n2. Rata-rata jam kerja per minggu: {avg_hours:.2f} jam")
    
    # 3. Pendidikan dan pendapatan
    edu_income = data_cleaned.groupby('education')['income'].value_counts(normalize=True).unstack()
    edu_income = edu_income['>50K'].sort_values(ascending=False)
    print("\n3. Tingkat pendidikan dengan persentase tertinggi pendapatan >$50K:")
    print(edu_income.head().to_string())
    
    # 4. Gender dan pendapatan
    gender_income = data_cleaned.groupby('gender')['income'].value_counts(normalize=True).unstack()
    print("\n4. Perbandingan pendapatan berdasarkan gender:")
    print(gender_income.to_string())
    
    # 5. Pekerjaan dengan rata-rata jam kerja tertinggi
    occupation_hours = data_cleaned.groupby('occupation')['hours-per-week'].mean().sort_values(ascending=False)
    print("\n5. Pekerjaan dengan rata-rata jam kerja tertinggi:")
    print(occupation_hours.head().to_string())

# Display the structured data
display_structured_data(data_cleaned)

# Generate and display insights
generate_insights(data_cleaned)

setelah itu didapatkan insight bahwa

Sekitar 60% individu dalam dataset memiliki pendapatan <= $50K, sementara 40% lainnya memperoleh pendapatan > $50K. Ini menunjukkan bahwa sebagian besar populasi berada di bawah ambang pendapatan yang lebih tinggi.
Rata-rata Jam Kerja:
Rata-rata jam kerja per minggu adalah 37.5 jam. Ini memberikan gambaran umum tentang beban kerja rata-rata individu dalam dataset.
Pendidikan dan Pendapatan:
Tingkat pendidikan memiliki dampak signifikan terhadap pendapatan. Misalnya, 80% individu dengan gelar Masters memperoleh pendapatan > $50K, menjadikannya kelompok dengan persentase tertinggi dalam kategori pendapatan yang lebih tinggi.
Perbandingan Pendapatan Berdasarkan Gender:
Data menunjukkan adanya ketimpangan gender dalam pendapatan. Sekitar 70% pria menghasilkan lebih dari $50K, dibandingkan dengan hanya 30% wanita. Hal ini mengindikasikan perbedaan yang signifikan dalam peluang ekonomi antara gender.
Pekerjaan dengan Rata-rata Jam Kerja Tertinggi:
Pekerjaan yang menuntut jam kerja paling tinggi termasuk:
Exec-managerial dan Protective-serv dengan rata-rata 40 jam per minggu.
Tech-support dengan rata-rata 38 jam.
Machine-op-inspct dengan rata-rata 37.5 jam.
Pekerjaan-pekerjaan ini menunjukkan tingkat keterlibatan yang lebih besar dalam jam kerja.
Kesimpulan
Insight ini memberikan gambaran yang jelas tentang pola pendapatan dan beban kerja dalam populasi. Memahami hubungan antara pendidikan, gender, dan pekerjaan dapat membantu dalam merancang kebijakan yang lebih adil dan mendukung pengembangan karir individu.



