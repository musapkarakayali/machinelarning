# BMM4111 Makine Öğrenmesi Dönem Ödevi

## Veri Seti

- **Ad:** IBM HR Analytics Employee Attrition & Performance
- **Dosya:** `WA_Fn-UseC_-HR-Employee-Attrition.csv` (1470 satır, 35 sütun)
- **Kaynak (Kaggle):** https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

## Klasör Yapısı

```
.
├── BMM4111_ML_Odevi.ipynb                  # Tüm kodlar ve kayıtlı çıktılar
├── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Veri seti
├── outputs/                                # Grafikler (.png, 300 dpi) ve tablolar (.csv / .txt)
│   ├── 01_*                                # Veri tanıma (EDA)
│   ├── 02_*                                # Sınıflandırma
│   ├── 03_*                                # Regresyon
│   └── 04_*                                # Kümeleme
├── requirements.txt
├── .gitignore
└── README.md
```

## Lokal Çalıştırma

GitHub'dan depoyu klonlayın veya ZIP olarak indirip çıkarın. Terminali proje klasöründe açın.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

# Etkileşimli
jupyter notebook BMM4111_ML_Odevi.ipynb

# veya baştan sona çalıştırıp çıktıları notebook'a kaydetme
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 BMM4111_ML_Odevi.ipynb
```

Windows PowerShell'de etkinleştirme komutu: `.\.venv\Scripts\Activate.ps1`.

## Google Colab'da Çalıştırma

1. Colab'da `Dosya > Not defteri aç` üzerinden `BMM4111_ML_Odevi.ipynb` dosyasını GitHub'dan açın veya bilgisayarınızdan yükleyin.
2. `Çalışma zamanı > Tümünü çalıştır` seçeneğini kullanın. Veri dosyası yoksa notebook yükleme penceresini açar; `WA_Fn-UseC_-HR-Employee-Attrition.csv` dosyasını seçin.
3. Grafikler ve tablolar Colab çalışma ortamındaki `outputs/` klasörüne kaydedilir.
