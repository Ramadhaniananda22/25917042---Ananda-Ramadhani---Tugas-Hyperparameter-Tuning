# Hyperparameter Tuning: Latihan

Ananda Ramadhani | NIM 25917042 | Deep Learning

Kelanjutan contoh hyperparameter tuning dari repositori
[ahmad-fathan/Deep-Learning-Course](https://github.com/ahmad-fathan/Deep-Learning-Course)
(folder `hyperparameter-tuning`). Model MLP, dataset `digits`, dan pembagian train/validation/test
sama dengan contoh, sehingga hasil kedua notebook bisa dibandingkan.

## Notebook

| Notebook | Isi | Latihan yang dikerjakan |
|---|---|---|
| `hyperparameter_tuning.ipynb` | Random Search manual | 1. `batch_size` sebagai hyperparameter. 2. Grid Search untuk `lr` dan `units`. 3. `HyperbandPruner`. |
| `hyperparameter_tuning_optuna.ipynb` | Optuna (TPE + Hyperband) | 1. Perbandingan dengan Random Search. 2. `RandomSampler`. 3. `NopPruner` dan perbandingan waktu. |

Bagian 1 sampai 5 pada tiap notebook adalah contoh aslinya. Penyesuaian kecil (seed per trial dan pencatatan waktu pada notebook Optuna) dijelaskan di bagian yang bersangkutan.

## Rancangan percobaan

- **Random Search:** 12 trial. Pada Latihan 1, kedua percobaan memakai 12 konfigurasi `lr`, `units`, `dropout` yang identik; hanya `batch_size` yang berbeda (tetap 32 atau diacak dari 16, 32, 64, 128).
- **Grid Search:** `lr` dalam {1e-4, 3e-4, 1e-3, 3e-3, 1e-2} dan `units` dalam {32, 64, 128, 256}, yaitu 5 x 4 = 20 kombinasi (`dropout` 0.1, `batch_size` 32).
- **Optuna:** rancangan 2 x 2 (TPE atau Random sampler, dikalikan Hyperband atau tanpa pruner), masing-masing 12 trial dengan objective yang sama.

Angka hasil percobaan ada pada output sel di notebook.

## Cara menjalankan

1. Buka [colab.research.google.com](https://colab.research.google.com), pilih tab GitHub, lalu tempel alamat repositori ini. Atau unggah file `.ipynb` secara langsung.
2. Pilih Runtime, Run all. Runtime CPU bawaan sudah cukup; satu notebook selesai dalam beberapa menit.
3. Notebook Optuna memasang `optuna` di sel pertamanya (`%pip install -q optuna`).
