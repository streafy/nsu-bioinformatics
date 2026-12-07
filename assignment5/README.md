### 1–3. Последовательность и предсказание структур

Последовательность: `MTSPLCRAASANALPPQDQASTPSSRVKGREASGKPSHLRGKGTAQAWTPGRSKGGSFHRGAGKPSVHSQVAELHKKIQLLEGDRKAFFESSQWNIKKNQ`

Используемые программы: AlphaFold2 и OmegaFold

| Программа  | Ноутбук                                                               | Модель                                                                                 |
| ---------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| AlphaFold2 | [AlphaFold2.ipynb](notebooks/Копия_блокнота__AlphaFold2_ipynb_.ipynb) | [PDB](models/row16_af2_e9d75_0_unrelaxed_rank_001_alphafold2_ptm_model_1_seed_000.pdb) |
| OmegaFold  | [OmegaFold.ipynb](notebooks/Копия_блокнота__omegafold_ipynb_.ipynb)   | [PDB](models/row16_omega_e9d75.pdb)                                                    |

[Архив AlphaFold2](<models/row16_af2_e9d75_0.result (1).zip>)

### 4. Выравнивание структур

Использовался [RCSB Alignment](https://www.rcsb.org/alignment) с методом **jFATCAT-flexible**

![Настройки запуска](<alignment/Screenshot 2026-12-07 174323.png>)

- [Совмещённые структуры mmCIF](alignment/structures_2026-12-7-17-44-50.zip)
- [Выравнивание в FASTA](alignment/sequence_alignment_2026-12-7-17-44-50.fasta)
- [Матрицы преобразования](alignment/transformation_matrices_2026-12-7-17-44-50.json)

![Таблица метрик и результат выравнивания RCSB](<alignment/Screenshot 2026-12-07 174357.png>)

### 5–6. Визуализация в PyMOL

Для визуализации использованы совмещённые mmCIF из RCSB. AlphaFold2 показан синим, OmegaFold - оранжевым.

[Сессия PyMOL](visualization/row16.pse)

![Совмещение AlphaFold2 и OmegaFold](visualization/row16.png)

### 7. Интерпретация результатов

| Метрика RCSB     |  Значение |
| ---------------- | --------: |
| RMSD             |    2,47 Å |
| Aligned Residues | 76 из 100 |
| Identity         |       88% |
| TM-score         |      0,07 |

**Вывод.** Лучше всего модели AlphaFold2 и OmegaFold совпали на C-концевом участке 68–100. Обе модели предсказывают длинную спираль и её витки хорошо накладываются. В остальных блоках видны расхождения, а первые 19 остатков обеих моделей остались вне выравнивания. Поскольку jFATCAT-flexible совмещает блоки независимо, полученный результат показывает прежде всего локальное совпадение C-концевого участка.
