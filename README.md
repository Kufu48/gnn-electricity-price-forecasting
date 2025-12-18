# gnn-electricity-price-forecasting
# Elektrik Fiyat Tahmini için Graph Neural Networks (PTF)

Bu repo, **“Derin Öğrenme ve Uygulamaları”** dersi kapsamında hazırlanmış **nihai proje**yi içermektedir.  
Projenin amacı, **Gün Öncesi Elektrik Piyasası Fiyatı (PTF)** tahminini, farklı elektrik üretim kaynakları arasındaki etkileşimleri **Graph Neural Networks (GNN)** ve özellikle **Graph Attention Networks (GAT)** kullanarak modellemektir.

---

## 1. Problem Tanımı

Elektrik fiyatları; hidroelektrik, rüzgar, güneş ve termik santraller gibi çok sayıda üretim kaynağının **birbirleriyle olan karmaşık etkileşimlerinden** etkilenmektedir.

Klasik makine öğrenmesi yaklaşımları bu kaynakları bağımsız özellikler olarak ele alırken, bu projede problem bir **graf öğrenme problemi** olarak ele alınmıştır.

- **Node (Düğüm):** Elektrik üretim kaynakları  
- **Edge (Kenar):** Kaynaklar arasındaki etkileşimler  
- **Hedef:** PTF (Piyasa Takas Fiyatı) tahmini

---

## 2. Veri Seti ve Ön İşleme Adımları

### Veri Seti
- Kaynak: **TEİAŞ Şeffaflık Platformu (TPYS)**
- Zaman çözünürlüğü: **6 saatlik**
- Zaman aralığı: ~1 yıl
- Hedef değişken: **PTF fiyatı**
- Girdi değişkenleri:
  - Hidroelektrik (HES)
  - Rüzgar (RES)
  - Güneş (GES)
  - Jeotermal (JES)
  - Biyokütle / Biyogaz
  - Doğalgaz
  - Kömür
  - Sıvı Yakıt
  - LNG

> **Not:** Ham veri dosyası repoda paylaşılmamıştır.  
> Notebook çalıştırılırken Excel dosyasının manuel olarak yüklenmesi gerekmektedir.

### Ön İşleme Adımları
- Tarih ve saat bilgilerinden **datetime** oluşturulması
- Zaman sıralamasına göre düzenleme
- Eksik veri temizleme
- Özellik mühendisliği:
  - Saat ve haftanın günü için sin/cos kodlama
  - Gecikmeli fiyat özelliği (`prev_price`)
- Zaman bazlı **train/test bölünmesi (%80 / %20)**
- Standardizasyon (yalnızca eğitim verisi ile fit edilmiştir)

---

## 3. Grafik (Graph) Temsili

- **Düğümler:** Elektrik üretim kaynakları
- **Kenarlar:** Tüm düğümler arasında tam bağlı (directed) grafik
- **Düğüm özellikleri:**
  - Son `L = 24` zaman adımına ait üretim değerleri
  - Zaman özellikleri (sin/cos saat ve gün)
  - Bir önceki zaman adımının fiyatı (`prev_price`)

Bu yapı sayesinde model, üretim kaynakları arasındaki **bağımlılıkları ve etkileşimleri** öğrenebilmektedir.

---

## 4. Model Mimarisi ve Yaklaşımın Gerekçesi

### Neden Graph Attention Networks (GAT)?
- Kaynaklar arası etkileşimleri öğrenebilme
- Attention ağırlıkları sayesinde **yorumlanabilirlik**
- Dinamik ve öğrenilebilir komşuluk ilişkileri

### Mimari
- GATConv (çoklu attention head)
- GATConv (tek head)
- Global Mean Pooling
- Tam bağlantılı çıkış katmanı

- Kayıp fonksiyonu: **Mean Squared Error (MSE)**
- Optimizasyon: **Adam**

---

## 5. Karşılaştırma Modeli (Baseline)

Karşılaştırma amacıyla **Ridge Regression** modeli kullanılmıştır.

**Baseline Test Sonuçları:**
- RMSE ≈ 614  
- MAE ≈ 482  
- R² ≈ -0.04  

GAT tabanlı model, baseline modele kıyasla **belirgin bir performans artışı** sağlamıştır.

---

## 6. Eğitim, Doğrulama ve Test Süreci

- Model 25 epoch boyunca eğitilmiştir
- Test seti üzerinde değerlendirme yapılmıştır
- Kullanılan metrikler:
  - RMSE
  - MAE
  - R²

Tüm eğitim logları ve metrikler otomatik olarak kaydedilmektedir.

---

## 7. Model Çıktıları

Tüm çıktılar `results/` klasörü altında yer almaktadır.

### Nicel Metrikler
- `results/metrics.json`

### Eğitim Grafikleri
- `results/figures/loss_curve.png`
- `results/figures/error_metrics_curve.png`
- `results/figures/r2_curve.png`

### Test Üzerinde Örnek Tahminler
- Gerçek fiyat – tahmin edilen fiyat karşılaştırma grafikleri

---

## 8. Attention (Dikkat) Analizi

İlk GAT katmanındaki attention ağırlıkları analiz edilerek:
- Her üretim kaynağının **çıkış (outgoing)** etkisi
- Diğer kaynaklardan aldığı **giriş (incoming)** etkiler
- Yenilenebilir kaynakların (RES, GES) fiyat üzerindeki rolü

yorumlanmıştır.

---

## 9. Çalıştırma Talimatları

### Seçenek 1: Google Colab (Önerilen)
1. Notebook dosyasını Google Colab’da açın
2. Veri seti Excel dosyasını yükleyin
3. Hücreleri sırasıyla çalıştırın

### Seçenek 2: Yerel Ortam

```bash
pip install -r requirements.txt
