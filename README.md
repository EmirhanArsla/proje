# Kelime Benzerliği (C)

Kullanıcının yazdığı kelimeye en çok benzeyen kelimeyi `Words.txt` listesinden bulan bir C programı. Grup projesi olarak yazıldı, proje raporu `1.Şube-9.Grub-Proje.docx` dosyasında.

## Nasıl çalışır

1. Program aranan kelimeyi klavyeden alır.
2. `Words.txt` içindeki kelimeleri belleğe okur.
3. Her kelimeyle harf harf karşılaştırır. Aynı konumdaki eşleşen harflerin sayısı, listedeki kelimenin uzunluğuna bölünerek 0 ile 1 arasında bir benzerlik oranı bulunur.
4. En yüksek oran 0,4'ten büyükse "Bunu demek istediniz" cümlesiyle kelime ve oran yazdırılır. Değilse eşleşme yok mesajı çıkar.

## Çalıştırma

```
gcc main.c -o main
./main
```

`main.c` içinde `Words.txt` dosyasının yolu sabit yazılmış. Derlemeden önce `dosya_islemleri` çağrısındaki yolu kendi bilgisayarındaki konuma göre değiştir.

## Sınırlar

- Kelimeler en fazla 20 karakter olabilir.
- Karşılaştırma aynı konumdaki harflere bakar. Bir harf eksik ya da fazla olunca oran hızla düşer.
