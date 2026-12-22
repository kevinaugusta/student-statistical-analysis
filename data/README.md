# Data inputs

Original course data are private and are not included. Their synthetic status or permission for redistribution has not been confirmed.

The R Markdown notebook generates separate, reproducible synthetic demonstration data in memory by default. The demonstration results do not correspond to the original course results.

To reproduce original course statistics locally, if you are authorized to use those files:

- `takehome-data_mahasiswa.csv`: required fields `Transportasi`, `Fakultas`, `Jenis_Kelamin`, `Gaya_Hidup`, `Kepuasan_Kuliah`, `Makanan`, `IPK`, `Jam_Belajar`, `Waktu_Tempuh`.
- `takehome-data_survei.csv`: required numerical items `Pertanyaan_1` through `Pertanyaan_30`; the ID field must not be included as an item.

Save authorized local copies here, do not commit them, and set the R Markdown parameter `use_demo_data: false`. The repository's ignore rules exclude CSV inputs stored in this directory. Original course results are provided only in aggregate in the documentation and results folders.
