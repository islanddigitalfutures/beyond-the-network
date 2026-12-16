# Data dictionary: SIDS country dataset, version 1.0

File: `data/IDFI_Beyond-the-network_SIDS-dataset_v1.0.csv`. One row per State, 37 rows. Index values run from 0 to 1. Year suffixes refer to the edition of the UN E-Government Survey.

| Column | Meaning |
| --- | --- |
| `state` | United Nations Member that UN DESA lists as a small island developing State |
| `region` | SIDS region as used by UN DESA: Caribbean; Pacific; Atlantic, Indian Ocean and South China Sea (AIS) |
| `ldc` | `yes` where the State is also a least developed country |
| `egdi_rank_2022`, `egdi_rank_2024`, `egdi_rank_2026` | E-Government Development Index rank, out of 193 countries (2022, 2024) and 194 (2026) |
| `egdi_2022`, `egdi_2024`, `egdi_2026` | E-Government Development Index (EGDI) value |
| `osi_2022`, `osi_2024`, `osi_2026` | Online Services Index (OSI) |
| `tii_2022`, `tii_2024`, `tii_2026` | Telecommunication Infrastructure Index (TII). The 2026 TII added an e-government infrastructure component |
| `hci_2022`, `hci_2024`, `hci_2026` | Human Capital Index (HCI) |
| `epi_2024` | E-Participation Index, 2024 |
| `pe_2026` | Participation and engagement subindex of the OSI, 2026. It replaced the E-Participation Index; UN DESA cautions against comparing the two directly |
| `osi_change_2024_2026` | OSI 2026 minus OSI 2024 (IDFI calculation) |
| `osi_pct_change_2024_2026` | Change in OSI from 2024 to 2026, in per cent (IDFI calculation) |
| `tii_2026_above_world` | `yes` where the 2026 TII is above the world average (IDFI calculation) |
| `osi_2026_above_world` | `yes` where the 2026 OSI is above the world average (IDFI calculation) |

Values come from the annex tables of the 2022, 2024 and 2026 Surveys. The OSI is a composite whose weights changed between editions, and each index is rescaled within its edition, so a change in value reflects relative position as well as absolute provision. See the Data and method section of the brief.
