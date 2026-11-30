# Katkı

## Kurulum

Windows'ta Node.js, Rust stable ve Visual Studio 2022 Build Tools kurulu olmalıdır. Depoyu klonladıktan sonra:

```bat
cd alacran-tweak-app
npm ci
```

## Çalıştırma ve test

Geliştirme sunucusu için `npm run tauri dev` çalıştırın. Ön yüz derlemesi ve testleri için sırasıyla `npm run build` ve `npm run test` kullanın. Rust testleri repo kökünden `cmd /c alacran-tweak-app\scripts\test.cmd` ile çalışır. Taşınabilir EXE için `cmd /c alacran-tweak-app\scripts\build.cmd` kullanılır.

## Yeni tweak eklemek

Tweak'ler `alacran-tweak-app/catalog/*.json` içindedir. Dosyalar `tweaks` dizisi içerir. Her kayıtta benzersiz `id`, `category`, Türkçe ve İngilizce `title` ile `description`, `risk`, `reboot`, `min_build` ve uygulanacak `ops` bulunur. Desteklenmeyen alanlar katalog doğrulamasında reddedilir.

Her tweak geri alınabilir olmalıdır. `one_way` alanını `false` bırakın; uygulanan eski değer yedeklenmeli ve geri alma işlemi bu değeri kullanmalıdır. Yeni ayarı eklemeden önce uygulanma, geri alma ve gerekirse yeniden başlatma davranışını test edin.
