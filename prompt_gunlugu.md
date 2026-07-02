# Prompt Günlüğü — Veri Bilimi Dönem Projesi

Geliştirme sürecinde AI kodlama asistanına (Claude, Cursor) verilen önemli
promptlar, kronolojik sırayla.

---

| # | Adım | Prompt |
|---|------|--------|
| 1 | Tema & veri seti seçimi | "Spor analitiği teması için Kaggle European Soccer Database kullanabilir miyim? 2008–2016 arası 11 Avrupa ligindeki maç verileri ödev kapsamına uygun mu? Araştırma sorularım ne olabilir?" |
| 2 | Veri keşfi | "Kaggle'dan indirdiğim European Soccer Database SQLite dosyasını Python'da açmak istiyorum. sqlite3 ve pandas kullanarak içindeki tüm tablo isimlerini listele, her tablonun kaç satır kaç sütun olduğunu göster. Match, League, Team_Attributes tablolarını JOIN ile birleştirip B365H, B365D, B365A bahis oranı sütunlarını da çek." |
| 3 | Türetilmiş değişkenler | "total_goals, goal_diff, result (H/D/A) ve home_win (0/1) sütunlarını oluştur. result için home_team_goal ile away_team_goal karşılaştır; bu sütunlar EDA ve modelleme için kullanılacak." |
| 4 | Veri temizleme | "Match tablosunda eksik değer oranlarını bar grafikle göster. Null oranı %50 üzerinde olan sütunları düşür. date sütununu datetime'a çevir. home_team_goal ve away_team_goal için IQR yöntemiyle aykırı değer kontrolü yap ama yüksek skorlu maçları silme." |
| 5 | Eksik veri stratejisi | "possession, shoton, shotoff sütunlarında %45 eksik var. Bu sütunları hangi analizlerde kullanabilirim, hangilerinde kullanamam? Modelleme için alternatif feature'lar neler olabilir?" |
| 6 | Q3 revizyonu | "Üçüncü araştırma sorusunu değiştirelim — top/şut analizi yalnızca 8.419 maçla sınırlı kalıyor. Tüm 26 bin maç üzerinde yapılabilecek, Q1 ve Q2'den farklı bir soru öner. Bahis oranları (B365H, B365D, B365A) üzerinden gidebilir miyiz?" |
| 7 | EDA — Ev sahibi avantajı | "Match tablosunu kullanarak şunu hesapla: tüm maçlardaki ortalama home_team_goal ve away_team_goal, ev sahibi galibiyeti / deplasman galibiyeti / beraberlik yüzdesi. Sonuçları DataFrame olarak göster." |
| 8 | EDA — Lig bazlı goller & görselleştirmeler | "Match ve League tablolarını birleştir. Her lig için maç başına ortalama toplam gol hesapla, en golcüden aza sırala. Şu görselleri çiz: (1) ev/deplasman gol ortalaması bar chart, (2) lig bazlı gol yatay bar chart, (3) sezon bazlı gol trendi çizgi grafiği, (4) korelasyon heatmap. En az 5 farklı görselleştirme türü kullan: histogram, pasta, box plot, heatmap, çizgi grafiği." |
| 9 | Bahis türetilmiş değişkenler | "Bahisçinin kazanma ihtimalini 1/oran formülüyle hesapla. En düşük oranlı sonucu 'favori' olarak işaretle. B365H, B365D, B365A sütunlarını içeren df_odds alt kümesini oluştur." |
| 10 | Q3 görselleştirme | "Bahisçinin favorisi ile gerçek maç sonucunu yığılmış %100 bar grafiğiyle göster; her grupta isabet oranını yaz. Kalibrasyon grafiğinde bahisçi tahmini ile gerçek sonucu yan yana çubuklarla karşılaştır." |
| 11 | Grafik anlaşılırlığı | "Favori türüne göre gerçekleşen sonuç grafiğini daha anlaşılır yap. Teknik terimler yerine sade Türkçe etiketler kullan. Metin çıktıları yerine grafik odaklı gösterim kullan." |
| 12 | Modelleme | "Ev sahibi galibiyetini B365H, B365D, B365A oranlarıyla sınıflandır. Lojistik regresyon ve random forest karşılaştır. Baseline olarak çoğunluk sınıfı ekle. classification_report ve confusion_matrix çıktısını göster, confusion matrix'i seaborn heatmap olarak görselleştir." |
| 13 | Model yorumu | "Random Forest test accuracy %58.6, AUC 0.61 çıktı. Bu sonucu şu açılardan yorumla: baseline'a göre iyileşme ne kadar? Futbolda %100 doğruluk neden mümkün değil? Bahis oranlarının feature olarak kullanılmasının anlamı ne?" |
| 14 | Veri bölünmesi | "train_test_split ile %70 eğitim / %15 doğrulama / %15 test ayır, stratify=home_win kullan. Model seçimini doğrulama setindeki AUC ile yap; test setini yalnızca nihai değerlendirme için kullan." |
| 15 | İstatistiksel test | "Ev sahibi gol avantajını scipy stats.ttest_rel ile eşleştirilmiş t-testi kullanarak doğrula. p değerini ve gol farkını Soru 1 grafiğinde göster." |
