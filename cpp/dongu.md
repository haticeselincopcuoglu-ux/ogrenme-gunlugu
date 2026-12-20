# C++ Döngüler (`for`, `while`, `do-while`)

## Nerede karşılaştım?
Programlama dersindeki örneklerde bir koşul sağlandığı sürece tekrar çalıştırmam gereken yerlerde döngülerle karşılaştım.

## Ne öğrendim?
- **`for` döngüsü:** Tekrar sayısı genellikle baştan bilindiğinde kullanılır; başlangıç, koşul ve artırma/azaltma adımları tek satırda toplanır.
- **`while` döngüsü:** Koşul doğru olduğu sürece çalışır; koşul başta sağlanmazsa döngü hiç çalışmayabilir.
- **`do-while` döngüsü:** Koşul döngü sonunda kontrol edilir, bu yüzden kod bloğu en az **1 kez** çalışır.
- Döngülerde koşul güncellenmezse sonsuz döngü oluşabilir.

## Örnek
```cpp
#include <iostream>

int main() {
    for (int i = 1; i <= 3; ++i) {
        std::cout << "for: " << i << "\n";
    }

    int sayi = 1;
    while (sayi <= 2) {
        std::cout << "while: " << sayi << "\n";
        ++sayi;
    }

    int kontrol = 5;
    do {
        std::cout << "do-while (en az 1 kez): " << kontrol << "\n";
        ++kontrol;
    } while (kontrol < 3);

    return 0;
}
```
 
`while` döngüsü olsaydı koşul (`kontrol < 3`) baştan yanlış olduğu için hiç çalışmazdı, ama `do-while` döngüsü kod bloğunu 1 kez çalıştırdı çünkü koşulu en sonda kontrol eder. Çıktıdaki `"do-while (en az 1 kez): 5"` satırı da bunu gösteriyor.
## Kaynak
[Hocamın C++ dersi: for döngüsü](https://github.com/sinanilyas/cpp/tree/master/Windows/14%20for%20dongusu)
