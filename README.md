# Provanas AFK Bot

Minecraft sunucularında sizin yerinize AFK bekleyen bot. Kurulum gerektirmez,
tek dosya olarak çalışır; aynı anda birden fazla hesabı yönetebilir.

## Gereksinimler

- Node.js 18 veya üzeri

## Kurulum

Önerilen yol: resmi kurulum aracı (`calistir`), repoyu çeker, bilgilerinizi
sorar ve botu kendisi başlatır.

Elle kurulum:

```bash
git clone https://github.com/provanasworks/afk-config
cd afk-config
cp bilgiler.example.yml bilgiler.yml
nano bilgiler.yml        # sunucu ve hesap bilgilerinizi girin
node bot.cjs
```

## Yapılandırma

Tüm ayarlar `bilgiler.yml` dosyasındadır:

- `server` -> sunucu adresi ve sürümü (`version: auto` önerilir)
- `bots` -> hesaplar: kullanıcı adı, şifre, oyun modu, home
- `commands` -> girişte otomatik gönderilecek komutlar (login, mod seçimi vb.)
- `timing` -> bekleme süreleri (varsayılanlar çoğu sunucu için uygundur)

Örnekler ve açıklamalar `bilgiler.example.yml` içindedir.

## Kullanım

Bot açılınca terminalde yönetim ekranı gelir: solda bot durumu, sağda oyun
sohbeti. Yazı satırına mesaj yazıp Enter'a basarak sohbet edebilirsiniz.

Sık kullanılan komutlar:

| Komut | Açıklama |
| --- | --- |
| /liste | Botları ve durumlarını gösterir |
| /sohbetsec <id> | Sohbet edilecek botu seçer |
| /botyardım | Tüm komutları listeler |
| exit | Botu kapatır |

Uzun süreli kullanım için botu `screen` içinde başlatmanız önerilir:

```bash
screen -S afkbot node bot.cjs     # başlat
# Ctrl+A, D ile ayrılın; geri dönmek için: screen -x afkbot
```

## Lisans

Bu bot ücretsizdir ancak açık kaynak değildir; kopyalanması ve yeniden
dağıtılması yasaktır. Ayrıntılar için `LICENSE` dosyasına bakın.

Destek: www.provanas.com
