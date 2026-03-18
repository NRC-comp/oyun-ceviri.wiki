Oyun çevirisi başlıca şu adımlardan oluşur:
1.
2. [Çevirilecek oyunun bulunması](#Oyunun-bulunması) 
3. [Çeviri için gerekli tool'ların bulunması](#tool-anchor)
4. Oyunun çevirilecek parçalarının çıkartılması
5. Önceki adımlara göre bir çeviri kılavuzunun oluşturulması
6. Oyunun çevrilmesi
7. Çeviri modunun paketlenmesi ve dağıtımı

# Gereksinimler
- Bilgisayarın nasıl çalıştığını bilmek
- Dosya formatlarına hakimiyet
- Çevireceğiniz oyunun ana diline bağlı olarak bir yabancı dil(örn: İngilizce veya Japonca)
- Eh yani bir Türkçe bilgisi(ihtiyaç[yaşam için])
- Oyunun dosya ve metinlerdeki değişken isimlerinin yapılarını değiştirmeyecek kadar beyin
- Yeni bir şeyler öğrenmeye açıklık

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

Bunun için Wikinin [Tool'lar](Tool'lar) kısmına bakın. Eğer orada aradığınız tool'ları bulamazsanız [kendi Tool](Tool'lar#kendi-toolunu-yazmak) bölümüne bakın. Biraz yazılım bilgisi gerektirmekte olsa da bu tür işlerde çok fazla ihtiyacınız olacağı için yavaş yavaş bu işi öğrenmenizi şiddetle öneririm.

# Alt notlar

1: Oyun çevirirken kullanılan yazılımlar bütünü
