# HistGradientBoosting ile Kalp Hastalığı Sınıflandırması

## Öğrenci Bilgileri

- **Ad Soyad:** Emirhan Eker
- **Üniversite:** Karabük Üniversitesi
- **Bölüm:** Yapay Zeka Operatörlüğü
- **Ders:** Operasyonel Yapay Zeka

## Projenin Amacı

Bu proje, Operasyonel Yapay Zeka dersi kapsamında bir makine öğrenmesi algoritmasının eğitilmesi ve sınıflandırma performansının değerlendirilmesi amacıyla hazırlanmıştır.

Kalp hastalığı durumunun tahmin edilmesi için HistGradientBoostingClassifier algoritması kullanılmıştır. Model parametreleri ve performans metrikleri ayrı değişkenlerde saklanmıştır.

## Veri Seti

Projede Kaggle platformunda bulunan Heart Disease veri seti kullanılmıştır.

| Özellik | Değer |
|---|---:|
| Toplam kayıt sayısı | 10.000 |
| Toplam sütun sayısı | 21 |
| Bağımsız değişken sayısı | 20 |
| Eksik veri sayısı | 500 |
| Kalp hastalığı olan kayıt | 2.000 |
| Kalp hastalığı olmayan kayıt | 8.000 |
| Eğitim verisi | 8.000 |
| Test verisi | 2.000 |

**Veri seti bağlantısı:** https://www.kaggle.com/datasets/oktayrdeki/heart-disease/data

## Kullanılan Teknolojiler

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Kullanılan Algoritma

HistGradientBoostingClassifier, karar ağaçlarını aşamalı olarak eğiten ve histogram tabanlı çalışan bir makine öğrenmesi algoritmasıdır.

Veri setindeki sınıf dengesizliği nedeniyle model eğitiminde sınıf ağırlıkları dengelenmiştir.

## Proje Aşamaları

1. Veri setinin yüklenmesi ve incelenmesi
2. Eksik verilerin tespit edilmesi ve doldurulması
3. Kategorik verilerin One-Hot Encoding ile sayısallaştırılması
4. Eğitim ve test verilerinin ayrılması
5. Model parametrelerinin belirlenmesi
6. HistGradientBoostingClassifier modelinin eğitilmesi
7. Performans metriklerinin hesaplanması
8. Confusion Matrix oluşturulması
9. Mutual Information ile özellik analizi
10. GridSearchCV ile hiperparametre optimizasyonu
11. Model sonuçlarının karşılaştırılması

## Model Parametreleri

| Parametre | İlk Model | Optimize Edilmiş Model |
|---|---:|---:|
| Learning Rate | 0.05 | 0.01 |
| Max Iter | 200 | 100 |
| Max Depth | 4 | 2 |
| L2 Regularization | 1.0 | 5.0 |
| Class Weight | balanced | balanced |

İlk modelin belirlenen parametreleri `model_params`, optimizasyon sonucunda seçilen parametreler ise `best_model_params` değişkeninde saklanmıştır.

## Performans Sonuçları

| Metrik | İlk Model | Optimize Edilmiş Model |
|---|---:|---:|
| Accuracy | %57,05 | %51,45 |
| Precision | %18,94 | %18,24 |
| Recall | %35,00 | %41,00 |
| F1 Score | %24,58 | %25,25 |

Performans metrikleri `model_metrics` ve `best_model_metrics` değişkenlerinde saklanmıştır.

GridSearchCV kapsamında 54 farklı parametre kombinasyonu ve 162 çapraz doğrulama eğitimi gerçekleştirilmiştir.

## Projenin Çalıştırılması

1. Kaggle bağlantısından heart_disease.csv dosyasını indirin.
2. Heart_Disease_Classification.ipynb dosyasını Google Colab ortamında açın.
3. İlk kod hücresini çalıştırarak veri setini yükleyin.
4. Diğer kod hücrelerini sırasıyla çalıştırın.
5. Model sonuçlarını ve oluşturulan grafikleri inceleyin.

## Sonuç ve Değerlendirme

Optimizasyon sonucunda Recall değeri %35'ten %41'e, F1 Score değeri ise %24,58'den %25,25'e yükselmiştir. Accuracy ve Precision değerlerinde düşüş meydana gelmiştir.

Mutual Information analizi sonucunda veri setindeki özelliklerin hedef değişkenle olan bireysel ilişkilerinin zayıf olduğu gözlemlenmiştir. Bu durum model performansının düşük olmasının olası nedenlerinden biridir.

Çalışma kapsamında veri ön işleme, model eğitimi, parametre optimizasyonu ve performans değerlendirme işlemleri gerçekleştirilmiştir.

Bu proje akademik eğitim amacıyla hazırlanmış olup tıbbi teşhis amacıyla kullanılmamalıdır.
