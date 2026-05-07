# 🛠️ Akıllı Ergonomi Asistanı - QA, Test ve İnce Ayar (Fine-Tuning) Rehberi

Bu belge, 6 kişilik test ekibinden gelen geri bildirimlere göre Python kodunda (`dashboard.py`) nerelere müdahale edilmesi gerektiğini gösteren bir başucu kaynağıdır.

---

## 1. DURUŞ VE MESAFE TOLERANSI (En Sık Değiştirilecek Yer)
**Ne İşe Yarar?** Sistemin sizin "bozuk duruş" sürenizi saymaya başlaması için kalibrasyon değerinizden ne kadar sapmanız gerektiğini belirler.

**🔍 Kodda Nerede?** `dashboard.py` dosyasında, **Kamera Döngüsü** içindeki şu satırı bulun (Yaklaşık 220. satırlar):
```python
if posture_score < (st.session_state.aktif_profil["dik_skor"] - 15) or goz_mesafesi > (st.session_state.aktif_profil["ideal_mesafe"] + 15):

Karşılaşılan Sorunlar ve Çözümleri:

Sorun: "Hafif esnesem bile hemen süreyi saymaya başlıyor, sistem çok katı!"

Çözüm: Oradaki 15 tolerans değerini büyütün. Örneğin 20 veya 25 yapın. Böylece sistem size daha çok hareket alanı tanır.

Sorun: "Bayağı kambur duruyorum ama Bozuk Duruş Süresi artmıyor, sistem beni sağlıklı sanıyor!"

Çözüm: Oradaki 15 tolerans değerini küçültün. Örneğin 10 veya 5 yapın. Sistem çok daha hassas (agresif) hale gelir.


2. UYARI KADEMELERİ / KİLİTLENME SINIRLARI (Aşama 1, 2, 3)
Ne İşe Yarar? Bulanık Mantık sonucunda çıkan % Uyarı Şiddetinin hangi seviyelerde sessiz bildirim, sesli ikaz veya kilit ekranı fırlatacağını belirler.

🔍 Kodda Nerede? dashboard.py dosyasında, Oto-Pilot ve Veri Kaydedici bloğunun hemen altında (Yaklaşık 245. satırlar):

if cikis_degeri < 35:
    # DURUM: İYİ
elif 35 <= cikis_degeri < 55:
    # Aşama 1: Sessiz Bildirim
elif 55 <= cikis_degeri < 65:
    # Aşama 2: Sesli İkaz
else:
    # DURUM: TEHLİKE - KİLİT DEVREDE

Karşılaşılan Sorunlar ve Çözümleri:

Sorun: "Ekran çok çabuk kilitleniyor, işimi yapamıyorum."

Çözüm: Kilitlenme barajını yukarı çekin. elif 55 <= cikis_degeri < 65: kısmını ... < 75: yapın. Sistemi kilitlemek için bulanık mantığın %75'i geçmesi gereksin.

Sorun: "Sürekli sessiz bildirim atıyor, sesli uyarıya geçmiyor."

Çözüm: Orta uyarı (Aşama 2) eşiğini düşürün. 55 değerini 45'e çekerseniz, tehlike artmadan önce sizi daha çabuk sesli uyarır.


3. BULANIK MANTIK "ZAMAN" ALGISI
Ne İşe Yarar? Sistem "kısa süre", "orta süre" ve "uzun süre" kavramlarını saniye cinsinden nasıl algılıyor?

🔍 Kodda Nerede? setup_fuzzy_logic fonksiyonunun içinde (Yaklaşık 90. satırlar):

sure['kisa'] = fuzz.trimf(sure.universe, [0, 0, 15])
sure['orta'] = fuzz.trimf(sure.universe, [10, 20, 30])
sure['uzun'] = fuzz.trimf(sure.universe, [25, 60, 60])

Sorun: "Sadece 10 saniye kambur durdum, uyarı seviyem anında %60'lara (Orta-Yüksek) çıktı."

Çözüm: Sistemin zaman algısını genişletin. [0, 0, 15] değerini [0, 0, 25] yapın. [10, 20, 30] değerini [20, 35, 50] yapın. Böylece "orta süre" kambur kalmak için daha fazla zaman geçmesi gerekir. (Not: Sunum esnasında hızlı çalışması için süreleri kısa tutmanız şov için daha iyidir, ancak gerçek hayatta bu süreler 10-15 dakikaya yayılmalıdır).


4. KALİBRASYON MAKASI (Dik ve Kambur Arasındaki Fark)
Ne İşe Yarar? Kalibrasyonda sistem sizin "Dik" halinizi öğrenir, ancak "Kambur" halinizi matematiksel olarak tahmin eder.

🔍 Kodda Nerede? Kalibrasyonun bittiği (%100 olduğu) if bloğunun içinde (Yaklaşık 200. satırlar):

hedef_kambur = max(0, hedef_dik - 50)

Karşılaşılan Sorunlar ve Çözümleri:

Sorun: "Kalibre edip dik oturuyorum, puanım 80. Ama tamamen masaya yatsam bile puanım anca 50'ye düşüyor, hedef kambura inemiyorum."

Çözüm: Oradaki 50 fark değerini küçültün. Örneğin hedef_kambur = max(0, hedef_dik - 30) yapın. Böylece sadece 30 puanlık bir düşüş bile sizi "Tam Kambur" kategorisine sokar ve kuralları daha şiddetli tetikler.


5. BİLDİRİM VE SES COOLDOWN (Bekleme) SÜRELERİ
Ne İşe Yarar? Sistem sizi uyardıktan sonra, aynı uyarıyı tekrar atmadan önce kaç saniye susup beklemeli? (Kullanıcıyı çıldırtmamak için).

🔍 Kodda Nerede? Oto-pilot uyarı (Aşama 1, 2 ve 3) bloklarının içi (Yaklaşık 250. satırlar):

if su_an - son_toast_zamani > 30: # 30 saniyede bir Windows bildirimi
if su_an - son_ses_zamani > 5:    # 5 saniyede bir 'Bip' sesi

    Karşılaşılan Sorunlar ve Çözümleri:

Sorun: "Bip sesi çok sık geliyor, başım şişti."

Çözüm: son_ses_zamani > 5 değerini 15 yapın. Böylece kırmızı/turuncu bölgede kalsanız bile 15 saniyede bir ses çalar.
"""