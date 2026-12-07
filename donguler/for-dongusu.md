# C++ for Döngüsü

## Nerede karşılaştım?
BSM 103 C++ Programlamaya Giriş dersinde ve ders kitabındaki döngüler bölümünde karşılaştım. Aynı işlemi alt alta defalarca yazmak yerine tek seferde tekrar ettirmek gerektiğinde kullanmaya başladım.

## Ne öğrendim?
for döngüsünün başlangıç, koşul ve artış olmak üzere üç parçadan oluştuğunu öğrendim. Başlangıç kısmı en başta sadece bir kez çalışıyor, sonra koşul doğru olduğu sürece döngü içi çalışıp her turun sonunda sayaç artıyor. Bir de süslü parantez koymazsak sadece ilk satırın döngüye dahil olduğunu ve başlıkta tanımlanan sayaç değişkeninin döngü dışında kullanılamadığını öğrendim.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int toplam = 0;
    for (int i = 1; i <= 5; i++) {
        toplam += i;
    }
    cout << "Toplam: " << toplam << endl;
    return 0;
}
```

## Kaynak
[Sinan İlyas C++ Ders Örnekleri - for Döngüsü](https://github.com/sinanilyas/cpp/tree/master/Windows/14%20for%20dongusu)
