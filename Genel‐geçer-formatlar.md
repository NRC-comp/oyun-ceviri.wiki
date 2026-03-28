Genel Tool'lar:

### Metin Editörleri

Visual Studio Code: Hangi oyunu çeviriyor olursanız olun ihtiyacınız olacak *tek* ve **nihai** olan metin editörüdür.

### Hex Editörleri

Eğer belirli bir formatı okumanız veya ona özel bir tool oluşturmanız gerekirse ihtiyacınız olacak bu araçlar dosyaların içini VS Code'un aksine direkt olarak byte'lar halinde gösterir bu da çoğu [isimsiz resim formatlarını](Terminoloji) açıp okuyabilmenizi sağlar.

TODO: Buraya konuyla alâkalı bir örnek koy

[ImHex](https://github.com/WerWolv/ImHex): Ücretsiz, Açık kaynak ve bol özellikli olmasıyla öne çıkan bir editör. Arayüz yapısının epey VS Code'a benzemesiyle alışılması kolay bir editör yapıyor. Üstelik pattern editörü ve Data Processor özellikleri sayesinde farklı bir tool kullanmadan bazı ön gösterim yapabilmesini sağlıyor

[HxD](https://mh-nexus.de/en/hxd/): Ücretsiz olup kapalı kaynak olan bu emektar, büyük ihtimalle en çok kullanılan hex editör olabilir. Arayüzünün Windows XP'den beridir değişmemesinden dolayı kullanırken güneş gözlüğü kullanmanızı öneririm ama bu editör çoğu durumda işinizi görecektir.

[010 Editor](https://www.sweetscape.com/010editor/): Paralı olup, baya özellikle dolu olmasıyla göze çarpan bu editör özellikle resim okumada HxD'den daha iyi iş görüyor.

### Resim görüntüleyici/Çıkartıcılar

[ImageHeat](https://github.com/bartlomiejduda/ImageHeat/): Var olmuş *neredeyse* tüm şifrelenmemiş resim formatlarını açabilen o program

### Arşiv çıkartıcılar

[GARBro](https://github.com/morkt/GARbro?tab=readme-ov-file): Eğer bir visual novel(görsel roman) çevirmeyi planlıyorsanız ihtiyaç duyabileceğiniz çoğu formatı açabilmektedir.

[Kuriimu2](https://github.com/FanTranslatorsInternational/Kuriimu2/): Sonradan geliştirilebilir plugin sistemiyle baya işlevli bir araç

# Oyun motorlarına özgü tool stack'ler:

## Unreal Engine

## Unity

### [Asset Ripper](https://github.com/AssetRipper/AssetRipper)

### [XUnity.AutoTranslator](https://github.com/bbepis/XUnity.AutoTranslator)

## Godot
Toolu buraya [Godot PCK Explorer](https://github.com/DmitriySalnikov/GodotPCKExplorer) indirebilirsiniz

<img width="797" alt="image" src="https://github.com/user-attachments/assets/a19c4733-636b-4d8e-8650-1ed25ab0d260" />

Uygulamanın gui böyle gözükmektedir

File kısmından bir dosya açtıktan sonra veya dosyayı uygulama penceresine sürükle bırak yaptıktan sonra `Extract` ile dosyanın içeriği çıkarılır.
Ve hangi değişiklik yapılacaksa yapılır ondan sonra bu dosyayı geri paketlemek gerekir bunun içinde File kısmından pack or Embed seçilir

<img width="852" alt="image" src="https://github.com/user-attachments/assets/dc25d918-a336-477c-a942-489fde2ab851" />

buradan pack tıklarsanız geri paketleyecektir ama önemli bir sorun vardır buda oyunun hangi godot sürümü ile yapıldığını bilmeniz lazım yoksa çeviriniz çalışmaz onun için bir sürü deneme yanılma yapmanınız gerekebilir

## Ren'py

### [Translator++](https://dreamsavior.net/)

## Rpg maker

### [Translator++](https://dreamsavior.net/)



# Platformlara özgü tool stack'ler:

# Nintendon't 

### [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox)

BFRES, BNTX, BFLYT, BFLAN, NUTEXB, XTX, GTX, SARC, BARS, KCL, BFLIM, GFPAK, BEA, AAMP, BYAML/BYML, PTCL, TMPK, PAK / IGA / IGZ (Crash oyunları), BFFNT (sadece dokular), BCRES, BFSHA, BNSH, SHARCFB, SHARC, EFC, PTCL, NUT, MSBT, BFWAV, BFSTM, BCWAV, BCWAV, VGAudio, CSCore, NARC, SP2 (Team Sonic Racing), GFMDL, TEX (3DS), NUSHDB (Switch Namco Shaders), SDF (Snow Drop Engine), NXARC, LZARC, IGA .pak, RARC, GMX (TPHD Models), MKAGPDX .bin Model dosyaları, MKAGPDX .pac Archive dosyaları, ME01 ve SA01 arişivleri, Luigi's Mansion 2: Dark Moon (arşivleri, modeller ve dokular), TPL, TXE, BTI, G1T, CMB (OoT3D, MM3D, LM3DS), CTXB (OoT3D, MM3D, LM3DS), GAR (OoT3D, MM3D, LM3DS), ZSI (OoT3D, MM3D), BinGZ (Hyrule Warriors), PAC (Sonic Forces), GameCube ISO'larını açabilen bu uygulama özellikle Nintendo'nun kendi geliştirdiği oyunlarda çoğunlukla bundan fazlasına ihtiyaç duymazsınız.

## NES

## SNES

## N64

## GAMECUBE

### [GameCube FileTools](https://github.com/LagoLunatic/GCFT)

Yaptığı çoğu işi [Switch Toolbox](#Switch-Toolbox) da yapsa da daha az olan o formatlarla uğraşırken daha iyi bir deneyim sunuyor.

## Wii

## Wii U

## GameBoy / GameBoy Color

## GameBoy Advance

## NDS

### .nds dosyaları

Tüm işlemleri [NDSFactory](https://github.com/Luca1991/NDSFactory) ile yapabilmekteyiz.

#### Çıkartma

.nds dosyasını yükleyip aşağıdaki "Extract Everything" ile çıkartın. Sonra FatTools bölmesinden gerekli üç dosyayı seçerek(az önce çıkarttığınız klasördeler) "Extract FAT Data!" tuşuna tıklayıp klasörü(Buraya fazladan dosya eklemeyin sadece bulunan dosyaları değiştirin. Bundan sonra bu klasörden "FAT" diye bahsedilecek) seçiniz.

#### Patch'leme/Paketleme

Çeviri işlemi bittikten sonra "FAT Patcher" menüsü üzerinden üzerine yazmak istediğiniz fat_data.bin dosyasını seçin ve "New FAT Files Addr" kısmına FAT klasörünüzün adını yazın, gerekliyse Original fat adresini de girin ve patch'i apply'layın.

<img  alt="resim" src="https://github.com/user-attachments/assets/9241609f-51e7-4d32-b9da-29284b0d25e9" />

NDS dosyasını oluşturmak için Packer bölmesinden gerekli dosyaları(Unpacker'da çıkarttığınız klasörde olmalılar) yükleyin ve patch'lediğiniz FAT dosyasını da gerekli bölmeye yükleyerek Build işlemini başlatın. İşlem bittikten sonra yamanız hazır olmuş olacak!

## 3DS

## Switch

### [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox)
Üstte de belirtildiği gibi çoğu modern nintendo formatını açabilmektedir. Çoğunlukla bu program aradığınız formatı açabilmektedir

# PlayStation

## PS One

## PS2

## PS3

## PS Portable

### Patchleme

[UMDGen](https://romhacking.net/utilities/1218/): PSP ISO dosyalarını hem çıkartabilen hem de patch'leyebilen bir araçtır

## PS Vita

# Sega

## Master System

## Genesis

## 32X

## CD System

## Saturn

## Dreamcast

## GameGear

# XBOX

## Original

## 360