
# Web Ekibi Proje Taslakları

**Takım:** 1.5 Adana Formula Student · Web Ekibi
**Hedef kitle:** Yeni katılan web ekibi üyeleri
**Durum:** Taslak

Bu belgede iki proje yer alıyor. Her biri farklı bir beceriyi geliştirmeye yönelik. Projeler sırayla ya da paralel yürütülebilir.

---

## Proje 1: Kişisel Portfolyo Sitesi

### Amaç
Her üyenin kendini ve projelerini tanıtabileceği, düzgün yapılmış bir portfolyo sitesi yapmak. Sıfırdan bir React uygulamasının kurulumunu ve yayına alınmasını öğretir.

### Kullanılacak Teknolojiler
- React + Vite
- CSS Modülleri veya Tailwind CSS
- GitHub Pages veya Vercel (yayın için)
- Figma (tasarım için, isteğe bağlı)

### Yapılacaklar
1. Sayfa taslağını Figma'da ya da kağıt üzerinde çizin.
2. Vite ile yeni bir React projesi oluşturun.
3. Hakkımda, Yetenekler, Projeler ve İletişim bölümlerini kurun.
4. Projeler bölümüne en az üç kart ekleyin; her kartta açıklama, teknolojiler ve bağlantı olsun.
5. Mobil öncelikli tasarlayın ve en az 390px genişlikte test edin.
6. Açık ve koyu tema arasında geçiş ekleyin.
7. Metinleri Türkçe ve İngilizce hazırlayın.
8. GitHub'a yükleyip Vercel veya GitHub Pages ile yayınlayın.

### Kabul Kriterleri
- Sayfa masaüstü ve mobilde düzgün görünüyor.
- Tüm bağlantılar çalışıyor.
- Lighthouse erişilebilirlik puanı 90 ve üzeri.
- Sayfa canlı adreste yayında.

### Tahmini Süre
1 hafta

---

## Proje 2: Takım Sitesi Ana Sayfa Güncellemesi

### Amaç
birbucukadanaformula.com ana sayfasının gövde bölümlerini yenilemek. Mevcut bir üretim sitesinde çalışmayı, mevcut kodu okumayı ve kod incelemesi sürecini öğretir.

### Kapsam
- Dahil: Hero, Hakkında, Araç tanıtımı ve Kaptanlar bölümleri.
- Dahil değil: Navbar ve footer.

### Kullanılacak Teknolojiler
- React (mevcut proje yapısı)
- CSS Modülleri
- Body.jsx ve Body.module.css (hazır dosyalar)

### Yapılacaklar
1. Projeyi yerelde açın, navbar ve footer dosyalarını ayrı tutun.
2. Body.jsx ve Body.module.css dosyalarını `src/components/` altına ekleyin.
3. Ana sayfada eski gövde kodunu kaldırıp `<Body lang={lang} />` ile değiştirin.
4. `T` nesnesinde her metnin Türkçe ve İngilizce karşılığını doldurun.
5. Kaptanların isim ve fotoğraflarını `CAPTAINS` dizisine yazın.
6. Masaüstü, mobil (390px), TR/EN geçişi ve klavye gezinmesini test edin.
7. `feature/ana-sayfa-govde` dalında pull request açın.
8. Bir kaptan ya da mentor incelemesinden sonra birleştirin.

### Kabul Kriterleri
- Navbar ve footer değişmeden kalıyor.
- Dil değişimi gövde bölümünde doğru çalışıyor.
- Hiçbir metin mobilde taşmıyor.
- Hareketi azalt ayarında animasyonlar kapanıyor.
- Pull request incelemeden geçmiş.

### Tahmini Süre
1 hafta

---

## Genel Notlar

- Her proje için bir mentor atanmalı.
- Tüm projeler GitHub üzerinde yürütülmeli ve pull request süreciyle ilerlemeli.
- Her projenin README dosyasında kurulum adımları, kullanılan teknolojiler ve ekran görüntüleri bulunmalı.
- Sıralama önerisi: Önce Proje 2 (mevcut kodu okumayı öğrenmek için), sonra Proje 1.
