# C++ Döngüler (for ve while döngüleri) 

## Nerede karşılaştım?
Programlamaya giriş dersinde bir işlemi birden fazla kez tekrarlamak gerektiğinde karşılaştım.

## Ne öğrendim?
Tekrar sayısı belli olduğunda "for" döngüsünün, belirli bir şart sağlandığında ise "while" döngüsünün kullanıldığını öğrendim.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi, sonuc;

    cout << "Lutfen sayiyi giriniz: ";
    cin >> sayi;
    sonuc = 1;

    for (int i = 1; i <= sayi; i++) {
        sonuc = sonuc * i;
    }

    cout << "Faktoriyel: " << sonuc << endl;
    return 0;
}
```
## Kaynak
[C++ Dersleri: Sıfırdan uzmanlığa nesne tabanlı programlama-Udemy](https://www.udemy.com/course/cpp_programlama/learn/lecture/48260679?start=660#overview)
