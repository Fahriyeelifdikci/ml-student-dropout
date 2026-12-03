# Öğrenci Başarısı ve Okulu Bırakma Analizi

BMM4111 Makine Öğrenmesi dersi dönem ödevi — Balıkesir Üniversitesi, Bilgisayar Mühendisliği

## Proje özeti
Bu projede aynı veri seti üzerinde sınıflandırma, regresyon ve kümeleme olmak üzere üç farklı makine öğrenmesi problemi ele aldım. Öğrencilerin mezuniyet veya okulu bırakma durumlarını ve üniversiteye giriş notlarını tahmin etmeyi, ayrıca öğrencileri benzer özelliklerine göre gruplandırmayı amaçladım.

## Veri seti
- **Ad:** Predict Students' Dropout and Academic Success
- **Kaynak:** UCI Machine Learning Repository — https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- **Lisans:** CC BY 4.0
- **Boyut:** 4424 öğrenci, 37 sütun, eksik değer yok

## Görevler
| Görev | Hedef | Tahmin anı | Seçilen model |
|---|---|---|---|
| Sınıflandırma | `Target` (Dropout / Enrolled / Graduate) | Birinci yıl sonu | Lojistik Regresyon |
| Regresyon | `Admission grade` | Kayıt anı | ANN (MLP, erken durdurma) |
| Kümeleme | — (hedefsiz) | — | K-Means, K = 3 |

## Sonuçlar (test kümesi)
- **Sınıflandırma:** macro F1 = 0,69 (baseline 0,22)
- **Regresyon:** RMSE = 10,43, R² = 0,48 (baseline RMSE 14,47)
- **Kümeleme:** Akademik başarısı yüksek öğrenciler · Akademik ve maddi zorluk yaşayan öğrenciler · Akşam programındaki yetişkin öğrenciler

## Nasıl çalıştırılır?
1. `ML_Donem_Odevi.ipynb` dosyasını açıp **Open in Colab** butonuna tıklayın.
2. **Çalışma zamanı → Tümünü çalıştır**.
3. Veri doğrudan bu depodan okunur. Ek bir dosya yüklemeye gerek yoktur.
4. Tüm rastgele işlemlerde `RANDOM_STATE = 42` kullanıldığı için sonuçlar her çalıştırmada aynıdır.

## Kullanılan kütüphaneler
pandas, numpy, scikit-learn, matplotlib, seaborn

## Hazırlayan
Fahriye Elif Dikci
