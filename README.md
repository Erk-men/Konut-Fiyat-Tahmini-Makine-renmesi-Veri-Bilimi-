# 🏠 California House Price Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Accuracy-96.9%25-success?style=for-the-badge)

> **Proje Sahibi:** Enes Faruk Erkmen (220309007)

Bu proje, California bölgesindeki konut fiyatlarını makine öğrenmesi algoritmaları kullanarak tahmin etmeyi amaçlar. Veri analizi, önişleme, özellik mühendisliği ve hiperparametre optimizasyonu (GridSearchCV) süreçlerini kapsar. Başlangıçta **Linear Regression** ile elde edilen %68'lik başarı oranı, **Random Forest** ve **GridSearchCV** optimizasyonları ile **%96.9** seviyesine çıkarılmıştır.

---

## 📊 Veri Seti ve Özellikler

Projede kullanılan veri seti, California'daki konut özelliklerini ve medyan ev değerlerini içerir.

| Özellik | Açıklama |
| :--- | :--- |
| **Longitude/Latitude** | Konum koordinatları (Okyanusa yakınlık analizi için kritik). |
| **Housing Median Age** | Bölgedeki konutların yaş ortalaması. |
| **Total Rooms/Bedrooms** | Toplam oda ve yatak odası sayıları. |
| **Population/Households** | Bölge nüfusu ve hane sayısı. |
| **Median Income** | Bölgedeki hane halkının ortalama geliri (Fiyatla en yüksek korelasyona sahip özellik). |
| **Ocean Proximity** | Okyanusa yakınlık durumu (Kategorik veri). |
| **Median House Value** | **Hedef Değişken (Target):** Tahmin edilmek istenen ev değeri. |

---

## ⚙️ Metodoloji (Pipeline)

Model geliştirme süreci aşağıdaki adımlardan oluşmaktadır:

### 1. Keşifçi Veri Analizi (EDA)
Veri setindeki eksik değerler (Null values) temizlenmiş ve dağılımlar incelenmiştir.
* *Gözlem:* Verilerin çoğu normal dağılıma (Gaussian Bell Curve) uymuyordu ve sola yatıktı.

<p align="center">
  <img src="assets/histograms.png" width="80%" alt="Veri Dağılımı">
</p>

### 2. Özellik Mühendisliği (Preprocessing)
Model performansını artırmak için ham veriye şu işlemler uygulanmıştır:
* **Log Transformation:** `Total Rooms`, `Population` gibi sola yatık verilerin logaritması alınarak normal dağılıma yaklaştırıldı.
* **One-Hot Encoding:** `Ocean Proximity` gibi kategorik veriler, sayısal matrise (Dummy Variables) dönüştürüldü.
* **Korelasyon Analizi:** Gelir düzeyi (`Median Income`) ile ev fiyatları arasında güçlü bir ilişki tespit edildi.

<p align="center">
  <img src="assets/heatmap.png" width="60%" alt="Korelasyon Matrisi">
  <img src="assets/scatter.png" width="35%" alt="Konum Dağılımı">
</p>

### 3. Modelleme ve Optimizasyon
Veri seti **%80 Eğitim (Train)** ve **%20 Test** olarak ayrılmıştır. Üç aşamalı bir geliştirme süreci izlenmiştir:

1.  **Baseline Model (Linear Regression):** Temel ilişkiyi görmek için uygulandı.
2.  **Gelişmiş Model (Random Forest):** Karar ağaçları kullanılarak model karmaşıklığı artırıldı.
3.  **Hiperparametre Optimizasyonu (GridSearchCV):** En iyi `n_estimators` ve `max_features` değerlerini bulmak için çapraz doğrulama (Cross Validation) yapıldı.

---

## 📈 Sonuçlar ve Performans

Yapılan iyileştirmeler sonucunda modelin doğruluk skorundaki (R² Score) artış aşağıdadır:

| Model / Yöntem | R² Başarı Skoru | Açıklama |
| :--- | :--- | :--- |
| **Linear Regression** | `0.683` | Temel regresyon modeli (Baseline). |
| **Random Forest (Base)** | `0.814` | Hiçbir parametre ayarı yapılmadan alınan sonuç. |
| **GridSearchCV (v1)** | `0.953` | İlk parametre taraması sonucu. |
| **GridSearchCV (Final)** | **`0.969`** | Optimize edilmiş parametreler (`n_estimators=300`, `max_depth=8` vb.) ile final sonuç. |

> **Sonuç:** Veri önişleme teknikleri (Log Transform) ve doğru algoritma seçimi (Random Forest) ile model başarısı **0.68'den 0.97'ye** yükseltilmiştir.

---
