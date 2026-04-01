# Persona oyunları

### [CriPakTools](https://github.com/wmltogether/CriPakTools/releases/tag/v20190920): Bütün Persona CPK Dosyalarını açabilmektedir. 

## Persona 1

Oyun metinleri çoğunlukla `PSP_GAME\USRDIR\pack\talk` içinde olsa da bazı metinler yan klasördeki dosyalarda bulunmakta.

### Dokular/Sesler

Oyunun encoding yönteminden dolayı ingilizce hariç bir formatı desteklemediğini unutmayın.

[küçük harfli .bin Dosyaları](https://gamebanana.com/tools/7459)

## Persona 2

Bu iki oyunun orjinalleri yerine PSP versiyonları bariz bir şekilde daha iyi olduğu için(Özellikle P2 sin ve punishment) PSP versiyonları üzerinden anlatılacaktır.

### BNP dosyaları

Ne yazık ki bu format için herhangi bir uygulama bulunmamaktadır. Bu sebeple kendiniz bir tool yazmalısınız.

### Doku düzenleme

Oyun fontları `syscg.BIN` içinde .gim formatında barındırmaktadır.

Konuyla alakalı [Tutorial](https://gamebanana.com/tuts/19208) buradadır.

## Persona 3/4/5

Persona 3 Portable'dan sonrasında çıkan tüm Persona oyunlarında(Persona 3 Portable, Persona 4 Golden, Persona Q, Persona 4 Dancing All Night, Persona 5, Persona 3 Dancing Moon Night, Persona 5 Dancing Star Night, Persona Q2) .CPK dosyaları kullanılmakta.

### [CriFsV2Lib Reloaded](https://github.com/Sewer56/CriFsV2Lib)

Uygulama arayüzü şu şekildedir.
![alt text](image-3.png)

1. Çıkartmak istediğiniz `CPK` dosyasını uygulamaya doğru taşıyın.
2. Sağ tıklayarak `Extract All` tercihini seçin. 
3. Boş bir klasör seçerek dosyayı çıkartın.

<details>
<summary>P4G Switch versiyonunda sıkıntısız bir şekilde çalıştığında dosya yapısı şu şekilde olmalıdır.</summary>

![alt text](image.png)

Bu yapının oyunun platformuna göre değişebileceğini unutmayın. Yani, Switch versiyonu bu şekildeyken PC versiyonunda değişiklikler olabilir.
</details>

### [Persona GUI Editor](https://github.com/Meloman19/PersonaEditor)

Modern Persona oyunlarında kullanılan FNT, SPR, BMD ve MSG gibi formatları açmakta kullanılmaktadır. Uygulamanın arayüzü şu şekildedir:
![alt text](image-1.png)

1. Düzenlemek istediğiniz dosyayı uygulamaya doğru taşıyarak açın
2. Örneğin `field/script/comu00.bf` dosyasını açıp menüden dosyayı genişletin(dosya ismine sağ tıklayın veya üçgen ikonuna tıklayın)
3. BMD ile biten dosyaya iki kere tıklayarak dosyayı açın, ekran şu şekilde gözükmelidir
![alt text](image-2.png)
4. Düzenlemek istediğiniz dosyanın doğru olduğundan emin olduktan sonra `Enable Edit` tikini onaylayarak değişikliğinizi gerçekleştirerek dosyanızı kaydedin.
5. Değişikliklerinizi kontrol etmek için [Mod-Compendium](https://github.com/tge-was-taken/Mod-Compendium) kullanabilirsiniz. Ya da Çıkartırken yaptığınız adımları tersten patchleyebilirsiniz. Bu .cpk dosyası hem pc, hem vita hem de switchde modlanabilmek için kullanılabilir.

# Gust (Koei/Tecmo) oyunları

## PC oyunları

### [Gust tools](https://github.com/VitaSmith/gust_tools)

Bütün Koei/Tecmo oyunların dosyalarını açabilir

Exe dosyalarının üzerine bırakılarak kullanılabileceği gibi `<gust_araç>` `<dosya_yolu>` ile komut ekranından da kullanılabilir 

gust_pak: `.pak` dosyasını açar veya paketler.

gust_elixir: `.elixir[.gz]` dosyasını açar veya paketler.

gust_gmpk: `.gmpk` dosyasını açar veya paketler. 

gust_g1t: `.g1t` dosyasını açar veya paketler.

gust_enc: `.e` dosyasını açar veya paketler.

gust_ebm: `.ebm` dosyasını editlenebilen bir JSON dosyasına dönüştürür.

# Minecraft modları

## .jar dosyaları

.jar dosyalarını bir zip archiver(7-zip önerilir) lang klasörü `assets/mod-adı/lang` içinde genellikle tr_tr.json içindedir. `i18n.zip` içinde de olabiliyor. 

# Paradox oyunları

## Europa Engine oyunları (EU, EU2, HOI, VIC, CK, HOI2)

TODO:

## Clausewitz oyunları (EU3, HOI3, VIC2, CK2, EU4, HOI4, STELLARIS, I:R, CK3, VIC3, EU5)

Bu oyunların hepsi Paradox Development Studio'nun geliştirdiği Clauswitz motorunu kullandığı için çeviri yapması gerçekten çok kolaydır. Oyun klasörü içerisindeki yml dosyalarını kopyalayarak bir mod oluşturabilirsiniz.

# Fallout oyunları

## Fallout 1/2

### MASTER.DAT dosyası

Ne kadar gog versiyonunda direkt oyun klasörü içinde bazı dosyalar olsa da(ve bunları da düzenlemeniz gerekse de) bunlar bazı düzeltmeler, asıl çevirilecek dosyalar `MASTER.DAT` arşivi içindedir. 

#### [Fallout_DAT2](https://github.com/sfall-team/Fallout_DAT2)

Bu terminal uygulaması ile `.DAT` dosyalarını çıkartabiliyorsunuz. Ancak çıkardığınız klasöre dikkat edin! 

### MSG Metin formatı

Bu dosyalar aslen sadece txt dosyalarıdır. VSCode ile direkt düzenlenebilir.

### FRM Resim formatları

#### [Fallout FRM wikisi](https://fallout.wiki/wiki/FRM_File_Format) 
FRM formatının yapısını açıklayan sayfa 

#### [FRM Converter](https://moddb.com/downloads/fallout2-frm-converter-v-20)
FRM formatını nâmlı formatlarına dönüştüren bir uygulama

# Tales of oyunları 

## Unity oyunları (Xillia, Xillia 2, Zestiria, Berseria ve Graces f Remastered)

### [Tales of Tools](https://github.com/DaZombieKiller/TalesOfTools)

Yeterince dökümantasyonu bulunmadığı için kullanımı zor olsa da kullanılabilir bir araç.