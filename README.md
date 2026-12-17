# Kredi Kartı Dolandırıcılık Tespiti: Autoencoder ve Karşılaştırmalı Modeller

Yapay Zekâ dersi dönem projesi. Yalnızca normal işlemlerle eğitilen bir autoencoder, aşırı dengesiz veride (%0,17 dolandırıcılık) denetimli ve denetimsiz modellerle karşılaştırılır.

## Proje Yapısı

```
Kredi_Karti_Dolandiricilik_Tespiti/
├── data/                                     creditcard.csv buraya konur (repoda yok)
├── ciktilar/                                 Grafikler (PNG) ve tablolar (CSV)
├── kredi_karti_dolandiricilik_tespiti.ipynb  Ana notebook (çıktılarıyla)
└── requirements.txt
```

## Veri Seti

[Kaggle – Credit Card Fraud Detection (ULB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud): 284.807 işlem, 492 dolandırıcılık. Dosya 144 MB olduğu için repoya eklenmedi; indirip `data/creditcard.csv` olarak kaydedin.

## Test Seti Sonuçları

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC |
| --- | --- | --- | --- | --- | --- |
| Random Forest | 0,893 | 0,847 | 0,869 | 0,958 | 0,868 |
| XGBoost | 0,909 | 0,816 | 0,860 | 0,975 | 0,882 |
| Logistic Regression | 0,800 | 0,816 | 0,808 | 0,973 | 0,718 |
| Autoencoder · Derin (24-16-8) | 0,641 | 0,765 | 0,698 | 0,937 | 0,647 |
| Autoencoder · Temel (16-8) | 0,487 | 0,388 | 0,432 | 0,941 | 0,299 |
| Isolation Forest | 0,171 | 0,388 | 0,238 | 0,954 | 0,130 |

Veri %60 / %20 / %20 (stratify) bölündü, ölçekleme yalnızca eğitim setine fit edildi, karar eşikleri doğrulama setinde seçildi. Rastgelelik `SEED = 42` ve TensorFlow deterministik moduyla sabitlendi; sonuçlar birebir tekrarlanabilir.

## Kurulum ve Çalıştırma

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

VS Code'da notebook'u açın → sağ üstten kernel olarak `.venv` seçin → **Run All** (yaklaşık 15 dakika).

## Ekip

Deniz Ezgi Karaymir · Sudenaz Süzgen · Kaan Başol
