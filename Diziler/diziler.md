# 📚 Diziler (Arrays)

Bu bölümde, Swift programlama dilinde kullanılan Diziler (Arrays) yapısını açıklayan Türkçe kaynaklara erişebilirsiniz.

## 📚 İçindekiler

- <a href="#kısa-örnek">Kısa örnek</a>
- <a href="#turkce-kaynaklar">🇹🇷 Türkçe Kaynaklar</a>
  - <a href="#youtube">🎥 YouTube</a>
  - <a href="#medium">📝 Medium</a>
  - <a href="#hacking-with-swift-tr">💻 Hacking with Swift</a>
  - <a href="#mobilhanem">📱 Mobilhanem</a>
  - <a href="#gelecegi-yazanlar">🚀 Geleceği Yazanlar</a>


## Kısa örnek

Boş bir diziyle başlayalım. `append` dizinin sonuna bir eleman ekler, `count` ise dizide kaç eleman olduğunu verir.

```swift
var meyveler: [String] = []
print(meyveler.count)
print(meyveler.first ?? "Dizi boş")

meyveler.append("Elma")
meyveler.append("Armut")
print(meyveler.count)
print(meyveler.first ?? "Dizi boş")
```

Beklenen çıktı:

```text
0
Dizi boş
2
Elma
```

Dizi boşken `meyveler[0]` geçerli bir elemana karşılık gelmez ve program durur. `first` ise dizi boşsa `nil` döndürür. Bu durumda `??` operatörü sayesinde ekrana “Dizi boş” yazılır. İki meyve ekledikten sonra aynı satır ilk meyvenin adını yazdırır.

Daha fazla örnek için [Collection Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/collectiontypes/) bölümüne bakabilirsiniz.

## 🇹🇷 Türkçe Kaynaklar

### 🎥 YouTube

- [Array Diziler Konu Anlatımı](https://www.youtube.com/watch?v=8_nc6mXu2fc)

### 📝 Medium

- [Swift’te Diziler](https://halilozel1903.medium.com/swiftte-diziler-a1e81d5e7ae0)

### 💻 Hacking with Swift

- [Diziler (Arrays)](https://www.hackingwithswift.com/read/tr/0/6/arrays-diziler)

### 📱 Mobilhanem

- [Swift Array Kullanımı](https://www.mobilhanem.com/swift-array-kullanimi/)

### 🚀 Geleceği Yazanlar

- [Diziler (Arrays) ve Sözlükler (Dictionaries)](https://gelecegiyazanlar.turkcell.com.tr/konu/egitim/swift-ile-ios-101/diziler-arrays-ve-sozlukler-dictionaries)
