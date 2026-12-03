# OpenMP Mini Görev: Ortalama ve En Büyük Değer

C ve OpenMP ile Paralel Programlamaya Giriş deneyi (Güz 2026/27), Adım 8.

Bir dizinin ortalamasını ve en büyük elemanını hesaplayan seri döngü tek bir OpenMP yönergesiyle paralelleştirildi:

```c
#pragma omp parallel for reduction(+:toplam) reduction(max:enb)
for (long i = 0; i < N; i++) {
    toplam += a[i];
    if (a[i] > enb) enb = a[i];
}
```

- `toplam` için `+` reduction: her thread kendi kısmi toplamını tutar, sonda toplamlar birleştirilir.
- `enb` için `max` reduction: her thread kendi aralığındaki en büyük değeri bulur, sonda bunların en büyüğü alınır.

## Derleme ve çalıştırma

```bash
gcc -O2 -fopenmp 10_mini_gorev.c -o mini_gorev
for p in 1 2 4 8; do OMP_NUM_THREADS=$p ./mini_gorev; done
```

macOS'ta Homebrew GCC ile `gcc` yerine `gcc-16` kullanılır.

## Sonuçlar

Apple M2 (4P + 4E çekirdek), GCC 16.2.0, macOS 15.6.1, şarjda. Program iki kez çalıştırıldı; tabloda ilk çalıştırmanın süreleri var.

| Thread | Süre (s) | Hızlanma | Ortalama | En büyük |
|---|---|---|---|---|
| 1 | 0,0629 | 1,00 | 49,950000 | 99,9 |
| 2 | 0,0333 | 1,89 | 49,950000 | 99,9 |
| 4 | 0,0177 | 3,55 | 49,950000 | 99,9 |
| 8 | 0,0110 | 5,72 | 49,950000 | 99,9 |

Sonuç her thread sayısında seri sürümle aynı çıktı. İki çalıştırmanın ham çıktıları `olcum_sonuclari.txt` dosyasında bulunuyor.

## Yorum

- 8 thread'de hızlanma 5,72×'te kaldı. M2'nin 4 çekirdeği yavaş verimlilik çekirdeği olduğu için iş eşit bölününce hızlı çekirdekler onları bekliyor.
- 8 thread'de okuma hızı ~36 GB/s; makinenin bant genişliği ~70 GB/s olduğundan henüz bellek sınırına gelinmedi.
- Ortalamanın son basamakları (10⁻¹⁴ düzeyi) thread sayısına göre değişiyor. Reduction toplama sırasını değiştirdiği için bu normal.
