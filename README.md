# TURABSA
Turkish Aspect-Based Sentiment Analysis Dataset

Türkçe otel yorumlarından oluşturulmuş **Aspect-Based Sentiment Analysis (ABSA)** veri setidir. Yorumlar, otel deneyiminde öne çıkan farklı konular üzerinden etiketlenmiştir.  

---

## 📌 Genel Bilgi
- **Dil:** Türkçe  
- **Alan:** Otel / Turizm  
- **Amaç:** Türkçe ABSA çalışmalarına kaynak sağlamak  
- **Format:** CSV / JSON / Parquet  
- **Toplam Yorum Sayısı:** 3500  
- **Toplam Aspect Sayısı:** 100  

---

## 📊 Veri Yapısı
Her yorumda bir veya birden fazla *aspect* bulunabilir.  

| review_id | review_text | aspect      | sentiment  |
|-----------|-------------|-------------|------------|
| 001       | Kahvaltı çeşitleri çok iyiydi. | Kahvaltı | Positive |
| 002       | Oda temiz değildi. | Oda Temizliği | Negative |
| 003       | Konum güzel ama personel ilgisizdi. | Konum | Positive |
| 003       | Konum güzel ama personel ilgisizdi. | Personel | Negative |

- **Aspect:** Yoruma konu olan özellik  
- **Sentiment:** `positive`, `negative`, `neutral`

---

## 📂 Dosyalar
- `train.csv` → Eğitim verisi  
- `test.csv` → Test verisi  
- `dev.csv` → Doğrulama verisi  

Her satırda:  
```csv
review_id, review_text, aspect, sentiment

