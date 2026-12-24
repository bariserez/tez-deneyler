# 5G Ağ Dilimleme Tezi: Deney Kodları ve Veri

Bölüm 4.6 - 4.10 ve Bölüm 5 için ek deneyler.

```text
Gereksinimler: Python 3.12+, numpy, pandas, scipy, scikit-learn 1.9.1, matplotlib
Betikler bu klasörden çalıştırılır.

VERİ
  make_dataset.py  - ana veri setini (tez_veri_seti.csv; k = 3, tohum 42) yeniden üretir
  gen.py, gen2.py  - tarama, dayanıklılık ve benzetim için üreteçler
  DeepSlice : git clone https://github.com/trireg/DeepSlice        (sürüm 648846c)
  TRACTOR   : git clone https://github.com/genesys-neu/TRACTOR     (sürüm 9509fbf)

BÖLÜM 4
  exp1.py          Tablo 4.7 CV sütunu (parantez içindeki ddof1 değerleri tezdeki standart sapmadır)
  exp5.py          Tablo 4.7 test sütunu, McNemar, aşırı değerler
  exp_nb.py        Gauss Naif Bayes test sonucu ve McNemar
  exp2.py          Tablo 4.8; k taraması ve Bayes sınırı (120.000 kayıt)
  exp3.py          Tablo 4.9, 4.11; 5x5 CV, düzeltilmiş t-testi, öznitelik çıkarma ve alt kümeler
  exp4.py          Tablo 4.10; iç içe CV
  exp6.py          Bayes kuralının 6.000 kayıttaki doğruluğu, aşırı değerler çıkarılınca sonuçlar
  exp7.py          Tablo 4.12, ilk dört satır -> robust.json
  exp8.py          Tablo 4.12, son iki satır; yayımlanmış kaynaklara dayalı parametreler -> anchored.json
  pub.py           Bölüm 4.10, DeepSlice
  exp_tractor.py   Tablo 4.13; python exp_tractor.py <TRACTOR klasörü> -> tractor_results.json
                   (JSON'daki standart sapmalar n paydalıdır; tezde n-1 paydalı değerler verilmiştir)

BÖLÜM 5
  alloc_sim.py     benzetim; 'hw' politikası, bulut gecikmesi ve blknorm seçenekleri eklendi, varsayılan davranış değişmedi
  exp_alloc.py     Tablo 5.2-5.5 -> alloc_results.json
  exp_alloc2.py    Holt-Winters, Tablo 5.6, bağımsız gecikme gereksinimi, 10 s aralığı çözümlemesi -> alloc_results2.json

ŞEKİLLER
  figs.py (4.5), figs_alloc.py (5.1), figs_revize.py (4.1, 4.4, 5.2, 5.3)

Not: Tablo 4.8 (tohum 1000-1002) ile Tablo 4.12'nin ilk satırı (tohum 2000-2002) aynı dağılımın farklı veri setleridir.
```

## Şekil betiklerinden önce

`figs.py` betiği `sweep_new.json` ve `bayes_large.json` dosyalarını okur. Önce `exp2.py` çalıştırılmalıdır.
