# Nâmlı Formatlar
JPEG, PNG veya BMP gibi genel geçer resim formatlar

# İsimsiz Formatlar
JPEG, PNG veya BMP gibi genel geçer resim formatlarından olmayan, çoğunlukla bir motora, konsola ya da firmaya özel olan formatlar

# Yerelleştirme platformu

Crowdin ve Lokalise gibi çeviriye yardımcı olan yazılımlar.

# Format yapıları

Aşağıdaki gibi gözüken, bir dosya formatının içindeki byte'ların neleri belirlediğini gösteren tablolardır. ImHex gibi programlardaki pattern processor(makro) gibi özelliklerle dosyanın okunabilmesini sağlayabilir.

```
// header
8 bytes (char) - signature // "FONTbfn1"
4 bytes (uint32) - file size
4 bytes (uint32) - number of chunks
16 bytes - padding


// chunks
// for each chunk
   4 bytes (char) - chunk signature  // e.g. "INF1"
   4 bytes (uint32) - chunk size

   if chunk_type == "INF1":
      2 bytes (uint16) - font type  // 0 - 1-byte font (e.g. CP-1252)
                                    // 1 - 2-bytes font (e.g. UTF16)
                                    // 2 - multi-byte font (e.g. Shift-JIS)
      2 bytes (uint16) - ascent
      2 bytes (uint16) - descent
      2 bytes (uint16) - character width
      2 bytes (uint16) - leading (line height)
      2 bytes (uint16) - default character code
      12 bytes - padding


   else if chunk_type == "GLY1"
      2 bytes (uint16) - minimum character code
      2 bytes (uint16) - maximum character code
      2 bytes (uint16) - glyph width
      2 bytes (uint16) - glyph height
      4 bytes (uint32) - single image size
      2 bytes (uint16) - texture format  // 0x00 - I4, 0x01 - I8, 0x02 - IA4, 0x03 - IA8,
                                         // 0x04 - RGB565, 0x05 - RGB5A3, 0x06 - RGBA8,
                                         // 0x08 - C4. 0x09 - C8, 0x0A - C14X2, 0x0E - CMPR
      2 bytes (uint16) - number of columns
      2 bytes (uint16) - number of rows
      2 bytes (uint16) - single image width
      2 bytes (uint16) - single image height
      2 bytes (uint16) - reserved

      // for each image
         x bytes - image data  // each image has columns*rows characters


   else if chunk_type == "MAP1"
      2 bytes (uint16) - mapping type
      2 bytes (uint16) - starting character
      2 bytes (uint16) - ending character
      2 bytes (uint16) - number of mapping entries
      x bytes - mapping entries


   else if chunk_type == "WID1"
      2 bytes (uint16) - minimum character code
      2 bytes (uint16) - maximum character code
      
      // widths array
      // for each entry
         1 byte (uint8) - glyph kerning
         1 byte (uint8) - glyph width
```