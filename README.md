# Şınav Zamanı – TikTok canlı yayın oyunu

Tek dosya: `index.html`. Dış dosya, font, görsel, müzik yok; karakter ("Pofuduk"), seyirciler ve sahne kodla çizilir, sesler WebAudio ile üretilir.

## Açmak
`index.html` dosyasını Chrome'da çift tıklayıp açın (sunucu gerekmez). Dikey 9:16 alana kendini sığdırır.

| Adres parametresi | Anlamı |
|---|---|
| `?clean=1` | Alttaki prototip hediye panelini gizler (yayın için; `D` tuşu da açar/kapar) |
| `?demo=1` | Sahte olaylarla kendi kendine oynar (deneme için) |
| `?goal=50` | Hedef adımı (varsayılan 100; hedef geçilince +50 artar) |
| `?maxreps=30` | Tek hediye olayından çekilecek en çok şınav (varsayılan 50) |
| `?reset=1` | Kayıtlı toplamı sıfırlar (toplam, tarayıcıda saklanır) |
| `?ws=ws://127.0.0.1:8080` | Sizin açacağınız WebSocket'e bağlanır (aşağıya bakın) |

Test kısayolları: `G` hediye, `B` 5'li hediye, `H` 10 kalp, `J` KATIL, `M` ses. Ekrana dokunmak kalp gönderir.

## Canlı olayları bağlamak
Oyun bir köprüden gelen **düz JSON olayları** bekler. Dört olay tipi:

```json
{"type":"gift","user":"izleyici_adi","gift":"Gül","count":3,"id":"benzersiz-olay-no"}
{"type":"like","count":12}
{"type":"chat","user":"izleyici_adi","text":"KATIL"}
{"type":"join","user":"izleyici_adi"}
```

- `gift`: `count` kadar şınav sıraya girer (`reps` verirseniz o kullanılır). `id` verirseniz aynı olay iki kez sayılmaz.
- `like`/`heart`: her kalp enerjiyi artırır.
- `chat`: metinde "katıl" (büyük/küçük harf, Türkçe karakter fark etmez) geçen kullanıcı kenarda seyirci olur. En çok 10 seyirci; dolunca en eskisi yerini bırakır.
- Kullanıcı adları temizlenir ve yalnız düz yazı olarak çizilir (HTML'e yazılmaz).

Üç yoldan biriyle gönderin:
1. **JavaScript:** `LiveGame.handle({type:'gift', user:'ali', count:2})` (ya da `LiveGame.gift/heart/chat/join`).
2. **postMessage / BroadcastChannel:** `postMessage({source:'pushup-live', type:'like', count:5}, '*')`; BroadcastChannel adı `pushup-live` (`source` gerekmez).
3. **WebSocket:** `?ws=...` ile oyun istemci olarak bağlanır, kopunca yeniden dener. Mesaj tek olay ya da olay dizisi olabilir.

Bir TikTok olay kaynağını (kendi köprünüz ya da üçüncü taraf bir araç) bu şemaya çevirmek ayrı bir iş. Bu depoda yok. Hiçbir sunucu başlatılmadı.

## Notlar
- Yayında izleyici dokunuşları bu sayfaya ulaşmaz; TikTok'ta dokunuş "like" olayı olarak gelir. Bu yüzden `like` olayı bağlanınca kalpler yine uçar.
- Güvenli alan: önemli yazılar TikTok'un üst ve alt arayüzünün dışında tutuldu.
- Tarayıcılar sese ilk tıklamadan sonra izin verir. Ses istemezseniz `M`.
