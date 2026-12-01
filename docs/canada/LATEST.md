# Weekly snapshot

_Generated 2026-12-01 22:22. Corpus: 5,622 papers, 25,779 authors,
1,293 topics, publication years 2023-2026._

![papers per year](charts/papers_per_year.png)

## Emerging topic pairs
_no rows_

![lifecycles](charts/pattern_lifecycles.png)

## Declining topic pairs
| itemset | first_window | first_support | last_window | last_support | change |
|---|---|---|---|---|---|
| Quantum Computing Algorithms and Architecture \| Quantum Information and Cryptography | 2023 | 0.0275 | 2024 | 0.023 | -0.0045 |

## Strongest patterns in 2024-2026
| itemset | k | support_count | n_tx | support |
|---|---|---|---|---|
| Quantum Computing Algorithms and Architecture \| Quantum Information and Cryptography | 2 | 110 | 4780 | 0.02301255230125523 |

## Collaboration network, 2024-2026
| author | collaborators | joint_papers |
|---|---|---|
| Xuemin Shen | 22 | 190 |
| Florian Kofler | 18 | 70 |
| Ujjwal Baid | 17 | 71 |
| Bjoern H. Menze | 16 | 72 |
| Dusit Tao Niyato | 15 | 147 |
| Maruf Adewole | 15 | 60 |
| Verena Chung | 15 | 60 |
| Dominic LaBella | 15 | 56 |
| Habib Hamam | 14 | 122 |
| Udunna Anazodo | 14 | 58 |

![network](charts/coauthor_network.png)

## Link prediction
| model | auc | ap |
|---|---|---|
| graph-mlp | 0.91453636 | 0.9300244 |
| topic | 0.84341997 | 0.82834053 |
| pa | 0.81823343 | 0.8359255 |
| node2vec | 0.7564105 | 0.78495276 |
| aa | 0.6672695 | 0.6669321 |
| cn | 0.6672423 | 0.6668721 |
| jaccard | 0.6670818 | 0.6659139 |

![auc](charts/link_model_auc.png)

Top predicted collaborations: [data/predicted_collaborations.csv](data/predicted_collaborations.csv)
