Oyun çevirisi başlıca şu adımlardan oluşur:
- [Gereksinimler](#Gereksinimler)
- [Giriş](#Giriş)
- [Çevirilecek oyunun bulunması](#Oyunun-bulunması) 
- [Çeviri için gerekli tool'ların bulunması](#tool-anchor)
- [Oyunun çevirilecek parçalarının çıkartılması](#oyunun-çevirilecek-parçalarının-çıkartılması)
- [Oyun fontlarının Türkçe diline uydurulması](#font-anchor)
- [Önceki adımlara göre bir çeviri kılavuzunun oluşturulması](Önceki-adımlara-göre-bir-çeviri-kılavuzunun-oluşturulması)
- [Oyunun çevrilmesi](oyunun-çevrilmesi)
- [Çeviri modunun paketlenmesi ve dağıtımı](Çeviri-modunun-paketlenmesi-ve-dağıtımı)

# Gereksinimler
- Okuma-yazma bilmek(Günümüz çağında önemli<sub>M.Ö 3.500</sub>)
- Bilgisayarın nasıl çalıştığını bilmek
- Dosya formatlarına hakimiyet
- Çevireceğiniz oyunun ana diline bağlı olarak bir yabancı dil(örn: İngilizce veya Japonca)
- Eh yani bir Türkçe bilgisi(ihtiyaç[yaşam için])
- Oyunun dosya ve metinlerdeki değişken isimlerinin yapılarını değiştirmeyecek kadar beyin
- Yeni bir şeyler öğrenmeye açıklık
- (Opsiyonel) Python veya herhangi bir yazılım dili bilgisi

# Giriş

Wiki'nin ana sayfansını tamamen okumanızı öneririz.

Bu wiki'de bir oyunun nasıl çevirileceğine dair elimizden geldiğince bilgi vermeye çalışacağız. Her türlü Contribution'a açığız. Kendi tool'larınızı bu wikiyle paylaşmayı unutmayın. 

Yan içindekiler kısmında da görebileceğiniz gibi Formatlar bölümü ikiye ayrılmaktadır: [Genel-geçer formatlar](Genel-geçer-formatlar) ve [Spesifik formatlar](Spesifik-formatlar). Genel-Geçer formatlar bir motora ya da platforma özel formatlara özgü tool'lar içerirken Spesifik tool'ları/[format yapılarını](Terminoloji#format-yapıları) belirli bir geliştiricinin veya tek bir oynuna/oyunlarına özgü tool'ları/format yapılarını içerir. Eğer çeviri yapmak istediğiniz oyun bazı bilmediğiniz formatları içeriyorsa bu iki sayfayı kontrol etmenizi şiddetle öneririz.

# Oyunun bulunması

Çevireceğiniz oyunun seçerken bazı şeylere dikkat etmelisiniz, bunlar başlıca:

## Oyun/Platformun modlanabilirlik imkânları

Çoğunlukla çeviri yapmanızı ciddi mânada imkansız kılabilecek tek etken budur. Bu konunun filtre grafiği şu şekildedir

```mermaid
stateDiagram
    [*] --> online
    online--> Bırak: Evet
    online: Oyun Online mı?

    turkish: Oyunun herhangi bir şekilde çevirmek istediğiniz dilde çevirisi var mı?
    online --> turkish: Hayır
    turkish --> Bırak: Evet

    encrypt: Oyun Şifrelenmiş mi?
    turkish --> encrypt : Hayır
    encrypt --> Bırak: Evet
    encrypt --> modable: Hayır

    modable: Oyun Yapımcısı ve platform oyunun modlanmasına izin veriyor mu?
    modable --> Bırak: Hayır
    modable --> requirement: Evet

    requirement: Oyunu çevirebilecek bir ekibe ve kapasiteye sahip misin?
    requirement --> Bırak: Hayır
    requirement --> good: Evet

    Bırak: Sana başka oyun mu yok

    good: Başla öyleyse
    good --> [*]
```

## Oyunun büyüklüğü

Çevireceğiniz oyunun ekibinizce bitirebileceğiniz ve en azından %90'ını çevirebileceğiniz bir büyüklükte olmalıdır. Yoksa bu hem akıl sağlığınıza hem de vaktinize mâl olacaktır. Örneğin tek bir kişinin Baldur's Gate gibi sadece diyaloglarının 237 saat olduğu bir oyunu bir iki kişinin çevirmesi proje bâbında imkansızdır. Bu yüzden kendi çeviri becerilerinizi ve ekibinizi göz önünde bulundurarak projelerinizi seçiniz. 

# Çeviri için gerekli tool<sup>[1](#Alt-notlar)</sup>'ların sağlanması
<a name="tool-anchor"></a>

Bunun için Wikinin [Tool'lar](Genel-geçer-formatlar) kısmına bakın. Eğer orada aradığınız tool'ları bulamazsanız [kendi Tool](Assetler#kendi-toolunu-yazmak) bölümüne bakın. Biraz yazılım bilgisi gerektirmekte olsa da bu tür işlerde çok fazla ihtiyacınız olacağı için yavaş yavaş bu işi öğrenmenizi şiddetle öneririm.

# Oyunun çevirilecek parçalarının çıkartılması

# Oyun fontlarının Türkçe diline uydurulması
<a name="font-anchor"></a>

Çoğunlukla oyunlarda fontlar [BitMap](Terminoloji#Bitmap)'ler şeklinde barındırılmaktadır. Çoğunlukla Türkçe karakter eklemek için sadece bu görsellerdeki görünüşlerini değiştiririz. Bu dosyalarda çoğunlukla Avrupa dillerinden gelme bazı karakterler bulunmaktadır. Bu karakterleri Türkçe karakterlerle(ğ, ı, ş) değiştirip, oyunu paketlerken metinlerdeki Türkçe karakterleri fontta değiştirdiğiniz Avrupa karakterleriyle değiştirerek oyunda Türkçe karakterleri elde edebilirsiniz. Daha detaylı ve örneklerle açıklamalar için [Assetler](Assetler) sayfasına bakın.

<img width="256" height="256" alt="resim" src="https://github.com/user-attachments/assets/a4327136-94a9-4af7-b522-9d7e13b3e009" />

# Önceki adımlara göre bir çeviri kılavuzunun oluşturulması

Bu kılavuzun içermesi gereken bazı parçalar şunlardır:
- Oyun dosyalarının nasıl çıkartıldığını, paketlendiğini adım adım anlatan bir yönelge
- Oyunun çevirisinin yapılacağı ortamın(kod editörü, poedit veya crowdin gibi çeviri sistemlerinin) herkesin kolayca anlayabileceği basit bir kullanım yönelgesi
- Çeviri yapılırken nelere dikkat edilmesi gerektiğine dair uyarılar
- Oyunda geçen Karakterlerin, yerlerin, eşyaların isimlerinin bir sözlüğü veya nasıl çevirileceğine dair yönelgeler. 
<details>

<summary>Örneğin</summary>

``` Markdown
Çeviri yaparken:
Dosyalardaki {}, [] karakterlerine, ID, index, attributes içeriklerine dokunmayın!!! Sadece text'ten sonraki [] içindeki metinleri düzenleyin.
Metin içindeki {} karakterleri içindeki hiçbir şeye dokunmayın!!! Sadece yerini aynı diyalog içinde değiştirin!! Yoksa oyun bozulur!
\ karakterlerini silmeyin hatta yerini bile değiştirmemeye çalışın! metnin satır atlamasını sağlar!
Eğer ing metin 3 satırsa ve tr 2 satırsa ekstradan satır "" şeklinde bile olsa kalsın! SİLMEYİN!

Çıkartma:
[Oyun çeviri wikisindeki yönelgeler](https://github.com/NRC-comp/oyun-ceviri/wiki/Spesifik-formatlar)

Paketleme:
[PS2 Disc Patcher](https://www.psx-place.com/resources/psx-ps2-disc-patcher.1156/)

Çeviri ortamı:
VSCode go brr... json dosylarını uygulamada aç ve çevrilecek metinleri çevir

İsimler:
 Karakterler:
    Sakuya Shiomi: Şiomi Sakuya 
    Yukari Takeba: Takeba Yukari
    ...

 Yerler:
   Tatsumi Port Island: Tatsumi Liman Adası
   Paulownia Mall: Paulovniya AVM
   Port Island Station: Liman Adası İstasyonu
   Iwatodai Station: İwatodai İstasyonu
   Tartarus: Tartarus
   Abyss of Time: Hiçliğin Vakti
    
 Özel isimler:
    S.E.E.S: Ö.M.İ.B
    Velvet Room: Kadife oda
    ...

```
</details>

# Oyunun çevrilmesi

Oyunun metin metin çevrilmesi aralarındaki en kaba kuvvet işlemdir. Her insanın beyni farklı yapıda dili işlediği için bu konuda fazla bir söyleyemeyiz ama hiç yoktan dil bilginizi güçlendirmek için [Dil öğrenim kaynaklarındaki](Dil-öğrenim-kaynakları) içeriklere bakabilirsiniz. Çoğunlukla oyun çevirirken ihtiyaç duyacağınız dil kaynaklarını koymaya çalıştık ama bu konuda uzman olmadığımızı hatırlatmak isteriz.

# Çeviri modunun paketlenmesi ve dağıtımı

Modunuzun herkes tarafından kurulabilir olması önemlidir. Gerekirse .exe/.bat/.sh benzeri dosyalar kullanarak kurulum işlemini kolaylaştırmak ne kadar efektif olsa da insanlar içinde virüs olma ihtimali karşısında kurmaktan da vazgeçebilirler. O yüzden gerekmedikçe bu tür bir roundabout'a hiç başvurmadan direkt dosyaların Oyunun içindeki X klasörüne kopyalanmasıyla kurulabilen çeviriler yapmaya çalışalım.

Çevirinin modunun içinde ve indirme sitesinde modun nasıl kurulacağına dair adımların mutlaka yazılması gerektir. Amacımız daha çok insanın erişebilmesidir, daha da zor erişebilmesi değil

Çevirinizin erişilebilir olduğundan emin olmak, Türkiye gibi internet içi topluluklaşmanın(örn: tek bir siteden bütün oyun çeviri grupları ve çevirdikleri oyunlara yönlendiren bir platformun) olmadığı bir ülkede kendi eserinizi öne çıkarmak gerçekten çok zor. Ne kadar bunu kolaylaştırmak için [GameBanana](https://gamebanana.com/) gibi global kaynaklara yükleseniz de veya forumlarda öz-reklamınızı yapsanız da oyuncular sizi bulamayabilir. Bunun farkında olmalısınız. Tabii Steam'de mod desteği olan bir oyunsa biraz daha şanslı olsanız da çevirilerinizi olabildiğince çok yerden paylaşmanızı öneririm.

Günümüzde Steam'in, çoğu platform'un ve hatta emülatörlerin bile mod desteği bulunmakta, bu tür yerlerde mod paylaşmak güzel bir şey ama oyunu farklı platformlardan(epic gibi) oynamak da isteyecektir. Bu insanların tercihlerine saygı duyarak onların da erişebileceği şekilde modu paylaşmayı düşünebilirsiniz(ya da düşünmeyedebilirsiniz, size bağlı). 

# Alt notlar

1: Oyun çevirirken kullanılan yazılımlar bütünü
