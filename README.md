# An End-to-End AI Pipeline: OULAD

AIDE2107 Intro to AI, Data Engineering and Ethics, Istanbul University (Dr. Sultan Zeybek), 2026-2027 Fall Term

**Ekip:** Uğur Kurban (öğrenci no: ______) ve ______ (öğrenci no: ______)

## Proje

Open University Learning Analytics Dataset (OULAD) ile bir **erken uyarı** modeli: dersin ilk 30 günündeki bilgilerle öğrencinin dersi geçip geçmeyeceğini tahmin eder (`passed`: Pass veya Distinction = 1, Fail veya Withdrawn = 0). Hat: ham veriyi oku → temizle ve birleştir → model → açıkla → adalet, gizlilik ve güvenlik kontrolü.

* Veri: https://analyse.kmi.open.ac.uk/open-dataset (UCI id 349), lisans CC BY 4.0
* Atıf: Kuzilek J., Hlosta M., Zdrahal Z. Open University Learning Analytics dataset. *Scientific Data* 4, 170171 (2017).
* Hassas sütunlar: gender, age_band, disability, imd_band, region
* Yaklaşım: ETL (dönüştürme pandas ile, curated'a yüklenmeden önce)

## Klasör yapısı

```
README.md             bu dosya
prompts.md            yapay zekâ kullanım kaydı
requirements.txt      gerekli paketler
data/raw/             değiştirilmemiş ham veri (studentVle.csv hariç, aşağıya bakın)
data/staging/         student_clean.csv: temiz ve birleşmiş tablo (Task 2)
data/curated/         student_curated.csv: modele giren son tablo (Task 2)
notebooks/            01_extract_profile, 02_transform_load, 03_model,
                      04_xai, 05_ethics_privacy_security
docs/                 datasheet.md, model_card.md, threat_map.md
docs/profile/         profil ve satır sayısı tabloları (CSV)
docs/figures/         notebook'ların ürettiği grafikler
```

## Çalıştırma

1. Zip'i indirin: https://analyse.kmi.open.ac.uk/open-dataset ve repo köküne `open_university_learning_analytics_dataset.zip` adıyla koyun.
2. `pip install -r requirements.txt`
3. Notebook'ları **sırayla** çalıştırın: `01` → `02` → `03` → `04` → `05` (her biri bir öncekinin çıktısını kullanır).

**Google Colab'da:**
```
!git clone https://github.com/<kullanici>/<repo>.git
%cd <repo>
```
Sonra zip'i sol taraftaki dosya panelinden repo köküne yükleyin ve notebook'ları açın. `04` numaralı notebook `shap` paketini kendisi kurar.

Aynı sonuçlar için her yerde `SEED = 42` kullanıldı. Notebook'lar temiz bir klasörde baştan sona çalıştırılıp çıktılarının aynı olduğu doğrulandı.

## studentVle.csv hakkında

`studentVle.csv` 454 MB olduğu için GitHub'ın 100 MB sınırını aşar ve repoya konmadı (`.gitignore`). `01_extract_profile.ipynb` onu zip'ten `data/raw/` içine çıkarır. İndirme linki yukarıdadır.

## Durum

- [x] Task 1: Extract ve profil
- [x] Task 2: Transform ve Load
- [x] Task 3: Model
- [x] Task 4: XAI
- [x] Task 5: Etik, gizlilik, güvenlik
