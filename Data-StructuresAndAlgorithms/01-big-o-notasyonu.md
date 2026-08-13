# Zaman Karmaşıklığı (Big-O Notasyonu)

**Tarih:** 13 Ağustos 2026
**Konu:** Veri Yapıları & Algoritmalar — Giriş

## Nedir?

Big-O notasyonu, bir algoritmanın veri (girdi) büyüdükçe **ne kadar yavaşladığını** ölçen dildir. "n" harfi genelde elimizdeki veri sayısını temsil eder.

## Sıralama (en hızlıdan en yavaşa)

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²)
```

## Temel Kavram

- **O(1) — Sabit zaman:** Veri ister 10 tane olsun ister 10 milyon, işlem hep aynı sürede biter.
  - *Örnek:* Bir dizide `dizi[5]` gibi index ile eleman çekmek. Aslında elemana tek tek bakılmaz; dizinin bellek adresi doğrudan hesaplanır (index × eleman boyutu). Bu yüzden dizi boyutundan bağımsızdır.

- **O(n) — Doğrusal zaman:** Süre, eleman sayısıyla **doğru orantılı** artar.
  - *Örnek:* Sıralanmamış bir dizide belirli bir sayıyı aramak için diziyi baştan sona tek tek kontrol etmek. En kötü ihtimalle (eleman yoksa veya en sondaysa) her elemana bakmak gerekir.
  - *Kritik nokta:* "Karmaşıklık değişmiyor" ile "süre değişmiyor" farklı şeylerdir. O(n)'de tek bir elemana bakma süresi sabittir, ama toplam süre eleman sayısıyla birlikte katlanır. 10 elemandan 100 elemana çıkarsan (10 kat artış), toplam süre de yaklaşık 10 kat artar.

## Sık Yapılan Kavram Hatası

O(1) erişimin çok hızlı olması, örneğin yapay zeka modellerinin hızlı çalışmasının *temel* nedeni değildir — o başka bir konu (attention mekanizması, matris çarpımlarının GPU'larda paralelleştirilmesi vs.). Big-O, tek bir işlemin donanımsal hızını değil, **algoritmanın veri büyüklüğüne göre nasıl ölçeklendiğini** anlatır.

## Alıştırmalar & Çözümler

**S1:** Bir dizide `dizi[5]` gibi index ile erişim hangi karmaşıklıktadır?
**C1:** O(1) — dizinin bellek adresi doğrudan hesaplanır, eleman sayısından bağımsızdır.

**S2:** Sıralanmamış bir dizide bir sayıyı baştan sona tek tek arıyorsun. Karmaşıklığı nedir?
**C2:** O(n) — en kötü durumda her elemana bakman gerekir.

**S3:** 10 elemanlı bir dizide O(n) karmaşıklığında bir işlem var. Diziyi 100 elemana çıkarırsan süre nasıl değişir?
**C3:** Yaklaşık 10 kat artar. Çünkü O(n)'de süre, eleman sayısıyla doğru orantılıdır — eleman sayısı 10 kat artınca süre de 10 kat artar.

## Özet

Big-O, "veri büyüdükçe süre nasıl büyür" sorusunun cevabıdır. Bir sonraki konularda (diziler, aramalar, sıralamalar) her yapı ve algoritma için bu dili kullanacağız — mülakatlarda da genelde ilk sorulan kavramlardan biridir.

---
*Sıradaki konu: O(log n), O(n log n), O(n²) örnekleri.*
