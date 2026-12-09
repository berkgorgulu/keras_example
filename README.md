# Banknot Doğrulama – Keras ile İkili Sınıflandırma

[UCI Banknote Authentication](https://archive.ics.uci.edu/dataset/267/banknote+authentication) veri setiyle (1.372 banknot, 4 sayısal özellik) banknotun sahte mi orijinal mi olduğunu tahmin eden sinir ağı çalışması.

## Yöntem

* Keşifsel veri analizi (sınıf dağılımı, pairplot)
* Stratified **eğitim (%60) / doğrulama (%20) / test (%20)** ayırma; test seti yalnızca en sonda kullanılır
* `StandardScaler` yalnızca eğitim verisiyle öğrenilir
* Karşılaştırma için lojistik regresyon
* Keras modelleri: temel model; `he_normal` başlatma + `BatchNormalization` + `EarlyStopping(val_loss)` + `ModelCheckpoint`
* Doğrulama seti üzerinde rastgele hiperparametre araması (nöron sayısı, optimizer, öğrenme oranı, batch size)
* Test setinde accuracy, precision, recall, F1, ROC-AUC, karmaşıklık matrisi

## Dosyalar

* `Banknot_Keras.ipynb` – analiz ve modelleme
* `banknotes.csv` – veri seti

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook Banknot_Keras.ipynb
```
