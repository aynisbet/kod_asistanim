# kod_asistanim

Proje Yazarı: Adınızı ve soyadınızı yazınız.
# Projenin Adı: Kod-Asistan v0.1
## Projenin Amacı: Kullanıcılara günlük işlerinde (hesaplama, selamlama vb.) yardımcı 
olacak bir dijital asistan tasarlamak
## Projenin Hedefleri: Bu asistanın ilerleyen zamanlarda hangi özellikleri kazanacağını 
(örneğin v1.0 Akıllı Menü, v2.0 Veri Saklama) maddeler hâlinde yazınız.

KRİTİK EŞİK sözde kod mantığı

BAŞLA
  saat = 1
  su_seviyesi = 0

  SÜREKLİ TEKRARLA (Döngü Başlangıcı):
    Sensörden su_seviyesi değerini OKU

    EĞER su_seviyesi > 50 İSE:
      DÖNGÜYÜ KIR (Döngüden Çık)
    DEĞİLSE:
      EKRANA YAZ: "Saat " + saat + ": Su seviyesi normal (" + su_seviyesi + " m). Kapaklar kapalı."
      saat = saat + 1
    EĞER BİTİR

  DÖNGÜ BİTİR

  EKRANA YAZ: "KRİTİK UYARI! Eşik aşıldı."
  EKRANA YAZ: "Tahliye Saati: " + saat + ". saat"
  EKRANA YAZ: "Kritik Su Seviyesi: " + su_seviyesi + " m"
BİTİR



Ahilik kültüründeki ustaya saygı ve doğruluk ilkesinin modern yazılımdaki karşılığı olarak 
belgenin en altına yararlandığınız kaynakları (örneğin ders kitabınızı) içeren kurumsal bir ## 
Kaynakça bölümü ekleyip atıflarınızı tamamlayınız
