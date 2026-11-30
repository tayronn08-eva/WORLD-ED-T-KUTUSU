# WorldEdit Araç Kutusu (Multicraft)

Multicraft / Minetest WorldEdit komutları üreten tek sayfalık araç.

- **Bloklar:** Kendi blok listeni (ad + renk) kaydet. Kayıtlar tarayıcıda saklanır.
- **2D Pixel:** Resmi 16 / 32 / 64 / 128 / 256 çözünürlükte duvar ya da zemin olarak bloklara çevirir.
- **3D Yapı (.nbt):** Minecraft yapı dosyasını okur, blokları kayıtlı bloklarına en yakın renkle eşler.
- Komutlar 10.000 karakterlik parçalara bölünür. Her parçada kopyala butonu, ayrıca toplu PDF ve .txt indirme vardır.

## GitHub Pages ile yayınlama (telefondan)

1. github.com'da giriş yap, **New repository** de. Ad: `worldedit-arac`, **Public**.
2. Depo açılınca **uploading an existing file** bağlantısına bas. `index.html` ve `README.md` dosyalarını yükle, **Commit changes** de.
3. **Settings → Pages** bölümüne gir. **Source: Deploy from a branch**, **Branch: main**, klasör **/(root)** seç ve **Save** de.
4. 1-2 dakika sonra adresin hazır olur: `https://KULLANICI_ADIN.github.io/worldedit-arac/`

Telefonda Settings sayfası görünmüyorsa tarayıcı menüsünden "Masaüstü sitesi" seçeneğini aç.

## Güncelleme

Yeni `index.html` dosyasını aynı adla tekrar yükle, eskisinin üstüne yazılır.

## Blok kayıtlarını taşıma

Kayıtlar tarayıcıda ve adres başına ayrı tutulur. Eski sayfadan **Bloklar → Dışa aktar** ile JSON'u kopyala, yeni adreste **İçe aktar** ile yapıştır. İçe aktarma mevcut kayıtları silmez.

## Notlar

- Yön kuralları (merdiven param2, x ekseni ters çevirme) oyunda test edilerek doğrulanmalıdır.
- Şimdilik sadece `.nbt` dosyaları okunur.
- İnternet gerekir (three.js ve jsPDF kütüphaneleri cdnjs'ten yüklenir).
