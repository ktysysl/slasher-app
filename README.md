# Slasher

Windows için Türkçe video ve ses kurgu uygulaması. Görüntüyü kare kare inceleyin, klipleri kesin, aralarına geçiş ekleyin veya yalnızca ses üzerinde çalışın. Proje dosyaları özgün medyayı değiştirmez.

## Windows x64

**[Slasher 1.0’ı indir (ZIP, 66,8 MB)](https://github.com/ktysysl/slasher-app/releases/download/v1.0.0/Slasher-1.0-Windows-x64.zip)** · [Tüm sürümler](https://github.com/ktysysl/slasher-app/releases)

1. Bilgisayarınızda yoksa Microsoft’un [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/tr-tr/download/dotnet/8.0) paketinin **Windows x64** sürümünü kurun.
2. ZIP dosyasının tamamını bir klasöre çıkarın.
3. `Slasher` klasörü içinden `Slasher.exe` dosyasını çalıştırın. `ffmpeg` klasörü ve DLL dosyaları uygulamayla birlikte kalmalı.

## İlk kurgu

Bir video veya ses dosyasını pencereye sürükleyin. Sol ve sağ oklarla istediğiniz kareye gelip **Ctrl + K** ile klibi bölün. **Ctrl + S** projeyi kaydeder. **Ctrl + M** videoyu veya sesi dışa aktarır.

Tüm kısayollar için **F1** tuşuna basın. Desteklenen biçimler ve codec seçenekleri paketteki `Kullanim.md` dosyasında yer alır.

## Dosya doğrulama

Slasher 1.0 Windows x64 paketinin SHA-256 değeri

```text
8c26ebc8011eaae1918b5d58c9d41419f556818e25890a0c556e106e934337b0
```

Slasher medya işlemleri için [FFmpeg](https://ffmpeg.org/) kullanır. İlgili sürümün [kaynak kodu](https://github.com/FFmpeg/FFmpeg/tree/3d16b774d7) ve paket içindeki `ffmpeg/LICENSE.txt` dosyası üçüncü taraf bileşenlere ilişkin bilgileri içerir.
