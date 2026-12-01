# prompts.md: Yapay Zekâ Kullanım Kaydı

Bu projede **Claude** (Anthropic) kullanıldı. Kodun ve belgelerin ilk taslakları yapay zekâ ile hazırlandı. Ödev kuralı gereği her önemli kullanım için: prompt, yapay zekânın verdiği şey, ne değiştirdik, nasıl kontrol ettik.

> **Doldurulacak:** "Ne değiştirdik" ve "Biz nasıl kontrol ettik" satırlarındaki `______` alanlarını teslimden önce **gerçeğe uygun** doldurun. "Yapay zekânın yaptığı kontrol" satırları oturumda gerçekten yapılan kontrollerdir. Boş bırakılan veya yapılmamış bir şeyi yazmak akademik dürüstlük ihlalidir.

---

## 1. Veri seti bulma
- **Prompt:** Ödev belgesindeki kriterleri sağlayan, arkadaşlarımızın almadığı, çok zor olmayan veri seti önerileri. (Film verisi indirilemeyince "farklı ve zayıf yanı olmayan" veri seti istedik.)
- **Yapay zekâ ne verdi:** Aday veri setleri ve OULAD önerisi (CC BY 4.0, 32.593 satır, hassas sütunlar).
- **Ne değiştirdik:** ______
- **Yapay zekânın yaptığı kontrol:** Zip açıldı, satır sayıları resmî sayılarla karşılaştırıldı; `?` işaretleri, `imd_band` etiketi, `date_unregistration` sızıntısı ve `studentVle` boyutu bulundu.
- **Biz nasıl kontrol ettik:** ______

## 2. Kayıt tablosu
- **Prompt:** Fotoğraftaki boşlukları neyle dolduracağımız.
- **Yapay zekâ ne verdi:** Hedef = final result (geçti/kaldı), hassas sütunlar = age band, gender, region, disability, yaklaşım = ETL.
- **Ne değiştirdik:** ______
- **Biz nasıl kontrol ettik:** ______

## 3. Task 1: okuma ve profil (`01_extract_profile.ipynb`)
- **Prompt:** Task 1 ile devam et, her şeyi kodla yaz.
- **Yapay zekâ ne verdi:** Zip'i açan, ham kopyayı SHA-256 ile doğrulayan, 7 tabloyu okuyup profil çıkaran notebook.
- **Ne değiştirdik:** ______
- **Yapay zekânın yaptığı kontrol:** Notebook gerçek veriyle çalıştırıldı, hata yok; ham kopyaların SHA-256 değerleri orijinalle aynı; sayılar bağımsız bir profil betiğiyle aynı çıktı.
- **Biz nasıl kontrol ettik:** ______

## 4. Task 2: temizlik, birleştirme, kontroller (`02_transform_load.ipynb`)
- **Prompt:** Task 2'yi sonuna kadar yap, ödevde nasıl isteniyorsa harfi harfine.
- **Yapay zekâ ne verdi:** `na_values=["?"]`, `imd_band` düzeltmesi, 3 tabloyu birleştirme, `studentVle` özetleme, satır sayısı defteri, 11 `assert` kontrolü, ETL/ELT açıklaması. **Tasarım kararları** (erken uyarı = ilk 30 gün; 30. günden önce bırakanlar çıkarıldı; tekrar satırlar silinmedi, toplandı) yapay zekâ önerisidir.
- **Ne değiştirdik:** ______ (ör. tasarım kararlarını kabul ettik mi, değiştirdik mi?)
- **Yapay zekânın yaptığı kontrol:** Tıklama toplamı özetlemeden önce ve sonra aynı (10.579.762); 11 kontrol geçti; satır sayıları defterle uyumlu.
- **Biz nasıl kontrol ettik:** ______

## 5. Task 3: model (`03_model.ipynb`)
- **Prompt:** Önce böl, baseline, daha iyi model, uygun metrikle karşılaştır.
- **Yapay zekâ ne verdi:** Öğrenciye göre bölme (`GroupShuffleSplit`), `DummyClassifier`, rastgele orman, ROC AUC / balanced accuracy / macro F1, grup çapraz doğrulaması.
- **Ne değiştirdik:** ______
- **Yapay zekânın yaptığı kontrol:** Train ve test'te ortak öğrenci olmadığı `assert` ile doğrulandı; temiz klasörde baştan çalıştırılınca aynı sonuç çıktı.
- **Biz nasıl kontrol ettik:** ______

## 6. Task 4: açıklanabilirlik (`04_xai.ipynb`)
- **Prompt:** SHAP veya permütasyon önemi, 3 tekil tahmin (biri yanlış), yorum.
- **Yapay zekâ ne verdi:** Permütasyon önemi + SHAP (one-hot sütunları ham sütuna toplanmış), üç vakayı seçen kural (medyan doğru, medyan doğru, en emin hata), yorum metni.
- **Ne değiştirdik:** ______
- **Yapay zekânın yaptığı kontrol:** İki yöntemin sıralaması karşılaştırıldı (ilk 5 özellik aynı); grafikler incelendi.
- **Biz nasıl kontrol ettik:** ______

## 7. Task 5: adalet, gizlilik, KVKK (`05_ethics_privacy_security.ipynb`)
- **Prompt:** Adalet analizi, k-anonimlik, genelleştirme ve etkisi, tehdit haritası, veri sayfası, model kartı, KVKK.
- **Yapay zekâ ne verdi:** Grup bazlı ölçüler, k hesabı, genelleştirme şeması (bölge 13→6, imd 10→3, eğitim 5→3, dönem→B/J), bastırma (k ≥ 5), hassas sütunsuz model denemesi, tehdit haritası tablosu, `datasheet.md` ve `model_card.md` (koddan üretilir), KVKK açıklaması.
- **Ne değiştirdik:** ______
- **Yapay zekânın yaptığı kontrol:** Bastırma sonrası k ≥ 5 `assert` ile doğrulandı; belgelerdeki sayılar koddan geldiği için notebook sonuçlarıyla aynı.
- **Biz nasıl kontrol ettik:** ______ (**özellikle KVKK madde numaralarını ve yorumlarını dersin notlarından kontrol edin**; yapay zekâ hukuki danışman değildir. Datasheet/model kartı şablonları Classroom'dadır, yapay zekâ onlara erişemedi, standart başlıklar kullandı.)

## 8. Açıklama belgesi
- **Prompt:** Yapılan her şeyi tek bir dosyada anlat.
- **Yapay zekâ ne verdi:** `ANLATIM.md` (repo dışında, ekip için).
- **Ne değiştirdik:** ______
