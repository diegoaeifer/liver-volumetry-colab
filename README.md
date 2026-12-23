# Colab notebooks for testing

Research use only. Not a medical device. Colab is a Google server: upload only anonymised exams you are allowed to
transfer.

| Notebook | What it does | Token | Open |
|---|---|---|---|
| `liver_volumetry_colab.ipynb` | Liver, Couinaud segment and vessel volumes from a portal-venous CT | not needed | [Colab](https://colab.research.google.com/github/diegoaeifer/liver-volumetry-colab/blob/main/liver_volumetry_colab.ipynb) |
| `registration_colab.ipynb` | Lung ventilation and liver iodine maps by CT registration | `GITHUB_TOKEN` secret | [Colab](https://colab.research.google.com/github/diegoaeifer/liver-volumetry-colab/blob/main/registration_colab.ipynb) |
| `measurement_colab.ipynb` | Automatic measurements on one CT | `GITHUB_TOKEN` secret | [Colab](https://colab.research.google.com/github/diegoaeifer/liver-volumetry-colab/blob/main/measurement_colab.ipynb) |

The two token notebooks install private repositories. Create a fine-grained GitHub token with *Contents: read* on them
and add it under Colab *Secrets* as `GITHUB_TOKEN`. Never write the token in a cell.
