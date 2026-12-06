# Yıldız Yolu: AI-LA sıralama oyunu motoru

Gece, sisli bir denizde bir gemi limanın yolunu arıyor. Her bölümde gökyüzünde bir takımyıldız var. Öğrenci alttaki karıştırılmış kartları doğru sırayla seçiyor. Doğru seçilen kart uçup sıradaki yıldızı yakıyor ve yıldızlar arasına çizgi çekiliyor. Bir bölüm bitince gemi limana doğru bir adım ilerliyor. Son bölümde fener yanıyor ve gemi limana varıyor.

AI-LA'daki diğer motorlar quiz, küme ve sınıflandırma türünde. Bu motor **sırala** şemasını kullanıyor: süreçler, yaşam döngüleri, kronoloji, işlem adımları ve küçükten büyüğe dizme. Bu şema her derse uyuyor.

Neden 2D: Asıl iş, kartlardaki metni okuyup sıraya koymak. Kartların projeksiyonda da okunması gerekiyor. 3D kamera bu okumayı zorlaştırır ve oyuna bir şey katmaz. Gökyüzü, deniz, gemi ve fener canvas'ta kodla çiziliyor. Sesler WebAudio ile üretiliyor. Motor dışarıdan hiçbir dosya çekmiyor.

## Oynanış
- Her bölümde 3-6 kart var. Doğru kart takımyıldızda sıradaki yıldızı yakar. Zil sesi her adımda bir nota yükselir, yani doğru bir sıra küçük bir melodi çalar.
- Yanlış kart sallanır ve hata sayılır. Arka arkaya iki yanlış seçimde sıradaki doğru kart parlamaya başlar (ipucu).
- Yıldız puanı: hatasız bölüm 3 yıldız, en çok 2 hatalı bölüm 2 yıldız, daha fazla hata 1 yıldız.
- Bölüm sonunda doğru sıra ve açıklama (`a`) gösterilir.
- **Tek Başına** modunda süre adım başına 16 saniye (en az 3, en çok 10 dakika). Süre ilerledikçe gökyüzü şafağa döner. Panel açıkken süre durur. Süre biterse "Sabah oldu" ekranı gelir.
- **Sınıfla Oyna** modunda süre yok ve yazılar %28 daha büyük.
- Klavye: 1-9 tuşları kartı seçer, Enter paneli geçer.

## AI çıktısı (ince HTML)
```html
<!DOCTYPE html><html lang="tr"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"></head><body><script type="application/json" id="oyun">{"baslik":"...","hikaye":"...","bolumler":[{"ad":"Suyun Döngüsü","soru":"Suyun yolculuğunu baştan sona sırala.","adimlar":[{"t":"Su buharlaşır","e":"♨️"},{"t":"Bulut oluşur","e":"☁️"},{"t":"Yağmur yağar","e":"🌧️"}],"a":"..."}]}</script><script src="https://talent14-edu.github.io/yildiz-yolu/boot.js"></script></body></html>
```

| alan | kural |
|---|---|
| `baslik` | ≤ 40 karakter |
| `hikaye` | isteğe bağlı, ≤ 220 karakter. Verilmezse varsayılan gemi hikâyesi kullanılır |
| `bolumler` | 5 bölüm önerilir. 3-6 arası kabul edilir |
| `ad` | bölüm adı, ≤ 40 karakter |
| `soru` | görev cümlesi, örneğin "… küçükten büyüğe sırala", ≤ 120 karakter |
| `adimlar` | **doğru sırayla** 4-5 adım (3-6 kabul edilir). Kartları oyun karıştırır |
| `t` | adım metni, ≤ 60 karakter |
| `e` | adımı gösteren tek emoji. Sırayı ele vermemeli |
| `a` | kısa açıklama, ≤ 160 karakter |
| `dil` | isteğe bağlı, `"en"` verilirse bütün arayüz İngilizce olur |

3'ten az geçerli bölüm gelirse oyun örnek içerikle ("Doğada Döngüler") açılır. JSON bozuksa `boot.js` hata kutusu gösterir.

## Güvenlik
- AI-LA çıktıyı `sandbox="allow-scripts"` iframe'de açıyor. Motor alert, confirm, fullscreen, localStorage ya da ağdan veri çekme kullanmıyor.
- Bütün metinler `textContent` ile basılıyor. JSON'daki HTML çalışmaz.

## Test
- `_test/ornek.html`: 5. sınıf kesirler, 5 bölüm. Yerelde `python ../../pilot/serve.py 5517 ..` çalışırken açılır.
