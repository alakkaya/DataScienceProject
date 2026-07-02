# Avrupa Futbol Veritabanı — Veri Bilimi Dönem Projesi

**Tema:** Spor Analitiği  
**Ders:** Veri Bilimi (2025–2026 Bahar)  
**Son teslim:** 3 Temmuz 2026, 12:30

## Proje Ekibi

| Öğrenci No | Ad Soyad |
|------------|----------|
| 1306220179 | Ali Akkaya |

## Proje Özeti

2008/09–2015/16 sezonlarında 11 Avrupa futbol ligindeki 25.979 maç verisi kullanılarak ev sahibi avantajı, lig bazlı gol farklılıkları ve Bet365 bahis oranlarının maç sonucunu ne ölçüde yansıttığı analiz edilmiştir. Analiz `notebook.ipynb` içinde yürütülmüş; özet bulgular `rapor.pdf` dosyasında raporlanmıştır.

### Araştırma Soruları

1. Ev sahibi takımlar deplasman takımlarına kıyasla daha mı başarılıdır?
2. Hangi liglerde maç başına daha fazla gol atılmaktadır?
3. Bet365 bahis oranları maç sonucunu ne kadar iyi yansıtmaktadır?

### Öne Çıkan Bulgular

| Konu | Sonuç |
|------|-------|
| Ev sahibi avantajı | Ev 1,54 gol/maç, deplasman 1,16 gol/maç (fark: 0,38); ev galibiyeti %45,9 |
| Lig farkları | En gollü: Eredivisie (3,08), İsviçre Süper Lig (2,93), Bundesliga (2,90); en az gollü: Ekstraklasa (2,42), Ligue 1 (2,44) |
| Bahis oranları | Favori sonuç %53,3 isabet; seçilen model (LR) test AUC 0,702, doğruluk %64,6 |
| Model yorumu | Baseline (%54,1) üzerinde; ev galibiyeti recall %48 — accuracy tek başına yeterli değil |

## Dosya Yapısı

```
DataScienceProject/
├── notebook.ipynb          # Ana analiz notebook'u (EDA + modelleme)
├── rapor.pdf                # Kısa proje raporu
├── prompt_gunlugu.md       # AI prompt günlüğü (Markdown Formatında)
├── prompt_gunlugu.pdf       # AI prompt günlüğü (PDF Formatında)
├── requirements.txt        # Python bağımlılıkları
├── README.md               # Bu dosya
└── data/
    └── database.sqlite     # Veri seti (Kaggle'dan indirilir)
```

## Yöntem (Özet)

1. **Veri yükleme ve temizleme** — SQLite üzerinden JOIN; eksik tarih/gol satırları çıkarıldı.
2. **EDA** — 5 görselleştirme (histogram, pasta, box plot, heatmap, çizgi grafiği).
3. **Modelleme** — Ev sahibi galibiyeti (0/1); özellikler: `B365H`, `B365D`, `B365A`.
   - Modeller: Lojistik Regresyon, Random Forest (100 ağaç, `max_depth=8`)
   - Veri bölünmesi: **%70 eğitim / %15 doğrulama / %15 test** (stratified)
   - Model seçimi: doğrulama setindeki **AUC**; test seti yalnızca nihai değerlendirme için

Detaylı kod, grafikler ve çıktılar için `notebook.ipynb`; yazılı özet için `rapor.pdf` dosyasına bakın.

## Veri Seti

- **Ad:** European Soccer Database
- **Kaynak:** [Kaggle — hugomathien/soccer](https://www.kaggle.com/datasets/hugomathien/soccer)
- **Lisans:** [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/)
- **Dosya:** `database.sqlite` (299 MB)
- **Kapsam:** 25.979 maç, 11 lig, 2008/09–2015/16 sezonları
- **Modelleme alt kümesi:** Bahis oranı mevcut 22.592 maç (%87,0)

### Veri setini indirme

1. [Kaggle veri seti sayfasına](https://www.kaggle.com/datasets/hugomathien/soccer) gidin.
2. `database.sqlite` dosyasını indirin.
3. Proje klasöründe `data/` dizini oluşturup dosyayı `data/database.sqlite` olarak yerleştirin.

> Veri seti boyutu büyük olduğundan GitHub'a yüklenmemektedir (`.gitignore` ile hariç tutulur).

## Kurulum ve Çalıştırma

```bash
# 1. Repoyu klonlayın
git clone <GITHUB_REPO_URL>
cd DataScienceProject

# 2. Sanal ortam oluşturun (önerilir)
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Bağımlılıkları yükleyin
pip install -r requirements.txt

# 4. Veri setini data/ klasörüne yerleştirin (yukarıdaki adımlar)

# 5. Notebook'u başlatın
jupyter notebook notebook.ipynb
```

Notebook'ta **Kernel → Restart & Run All** ile tüm hücreleri sırayla çalıştırın.

## Kullanılan Kütüphaneler

| Kütüphane | Kullanım |
|-----------|----------|
| `pandas` | Veri yükleme, temizleme, dönüşüm |
| `numpy` | Sayısal hesaplamalar |
| `matplotlib` | Görselleştirme |
| `seaborn` | Heatmap, tema |
| `scikit-learn` | Modelleme (LR, Random Forest), veri bölünmesi |
| `scipy` | İstatistiksel testler (eşleştirilmiş t-testi) |
| `sqlite3` | Veritabanından veri çekme (Python stdlib) |
