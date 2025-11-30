# Iris Veri Seti ile Makine Öğrenmesi Projesi

Bu proje, ünlü Iris çiçek veri seti üzerinde çeşitli makine öğrenmesi algoritmalarının karşılaştırmalı analizini içermektedir.

## 📋 Proje Hakkında

Bu proje, Iris çiçek türlerini (Iris-setosa, Iris-versicolor, Iris-virginica) sınıflandırmak için farklı makine öğrenmesi algoritmalarını test etmektedir. Veri seti, her bir çiçek için 4 özellik (sepal uzunluk/genişlik, petal uzunluk/genişlik) içermektedir.

## 👤 Geliştirici

**hasancan2004**

## 📊 Veri Seti

- **Dosya**: `11-iris.csv`
- **Toplam Örnek Sayısı**: 150
- **Özellikler**: 
  - SepalLengthCm (Çanak yaprak uzunluğu)
  - SepalWidthCm (Çanak yaprak genişliği)
  - PetalLengthCm (Taç yaprak uzunluğu)
  - PetalWidthCm (Taç yaprak genişliği)
- **Hedef Değişken**: Species (3 sınıf)

## 🤖 Kullanılan Algoritmalar

Projede aşağıdaki makine öğrenmesi algoritmaları uygulanmıştır:

1. **Logistic Regression (Lojistik Regresyon)**
   - Doğrusal sınıflandırma algoritması
   - StandardScaler ile ölçeklendirme uygulanmıştır

2. **Support Vector Machine - RBF Kernel (SVM)**
   - RBF (Radial Basis Function) kernel kullanılmıştır
   - En yüksek doğruluk oranına sahip model

3. **Naive Bayes (Gaussian Naive Bayes)**
   - Olasılık tabanlı sınıflandırma algoritması
   - Gaussian dağılım varsayımı kullanılmıştır

## 📁 Proje Yapısı

```
IrisProject/
│
├── 11-iris.csv                    # Iris veri seti
├── IristDatasetWorking.ipynb      # Ana çalışma notebook'u
└── README.md                      # Bu dosya
```

## 🚀 Kullanım

### Gereksinimler

Projeyi çalıştırmak için aşağıdaki Python kütüphanelerine ihtiyacınız vardır:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Çalıştırma

1. Jupyter Notebook'u başlatın:
```bash
jupyter notebook
```

2. `IristDatasetWorking.ipynb` dosyasını açın

3. Tüm hücreleri sırayla çalıştırın

## 📈 Sonuçlar

### Model Performans Karşılaştırması

Projede test edilen modellerin doğruluk (accuracy) skorları:

- **SVM (RBF)**: %97 doğruluk (En iyi performans)
- **Logistic Regression**: Test edilmiş
- **Naive Bayes**: Test edilmiş

### Detaylı Performans Metrikleri (SVM - En İyi Model)

SVM modeli için sınıflandırma raporu:

- **Iris-setosa**: 
  - Precision: 1.00
  - Recall: 1.00
  - F1-Score: 1.00

- **Iris-versicolor**: 
  - Precision: 1.00
  - Recall: 0.90
  - F1-Score: 0.95

- **Iris-virginica**: 
  - Precision: 0.91
  - Recall: 1.00
  - F1-Score: 0.95

- **Genel Doğruluk**: %97

## 🔬 Metodoloji

1. **Veri İnceleme**: Veri setinin yapısı, eksik değerler ve temel istatistikler incelenmiştir
2. **Veri Ön İşleme**: 
   - Özellik ve hedef değişkenler ayrılmıştır
   - Train-test split (%80-%20) yapılmıştır
   - Stratified split kullanılarak sınıf dağılımı korunmuştur
3. **Model Eğitimi**: 
   - Her model için Pipeline kullanılmıştır
   - StandardScaler ile özellik ölçeklendirmesi yapılmıştır
4. **Değerlendirme**: 
   - Accuracy skoru hesaplanmıştır
   - Confusion Matrix görselleştirilmiştir
   - Classification Report oluşturulmuştur
5. **Görselleştirme**: 
   - Petal uzunluk/genişlik dağılımı scatter plot ile gösterilmiştir

## 📝 Notlar

- Tüm modeller için `random_state=42` kullanılarak sonuçların tekrarlanabilirliği sağlanmıştır
- Stratified split kullanılarak her sınıftan eşit oranda örnek train ve test setlerine dağıtılmıştır
- SVM (RBF) modeli en yüksek performansı göstermiştir

## 🔮 Gelecek Geliştirmeler

- Daha fazla algoritma eklenebilir (Random Forest, KNN, Decision Tree vb.)
- Hiperparametre optimizasyonu yapılabilir
- Cross-validation ile daha güvenilir sonuçlar elde edilebilir
- Daha detaylı görselleştirmeler eklenebilir

## 📄 Lisans

Bu proje eğitim amaçlıdır.

---

**Geliştirici**: hasancan2004  
**Tarih**: 2025

