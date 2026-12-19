# Python f-string Kullanımı

## Nerede karşılaştım?
Python'da ekrana değişkenlerle birlikte mesaj yazdırmaya çalışırken + işaretiyle metin birleştirmek zor ve hatalı oluyordu; bunu araştırırken f-string yöntemiyle karşılaştım.

## Ne öğrendim?
Metnin başına f harfi koyup süslü parantez {} içine değişken adını yazarak metin ve sayıları çok daha okunaklı ve hatasız şekilde birleştirebileceğimi öğrendim. Ayrıca sayıların ondalık basamaklarını kolayca biçimlendirebiliyorum.

## Örnek
```python
ad = "Ayşe"
puan = 92.567
print(f"{ad} sınavdan {puan:.1f} puan aldı.")
# Çıktı: Ayşe sınavdan 92.6 puan aldı.
```
## Kaynak
[Python Resmi Dokümantasyonu - Formatted String Literals](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)
