# sniff - analyzing ipt competence profiles
![](assets/sniff.png)

## Setup
Needs [mise](https://mise.jdx.dev) (activated in your shell). It provides python, uv and pandoc (pypandoc needs pandoc to read the .docx files).
```sh
mise trust && mise install
mise run setup   # uv sync, also pulls the German spaCy model (de_core_news_sm)
mise run lab     # jupyter lab
```
Add dependencies with `uv add <package>`, not pip, so `uv.lock` stays in sync.

## Data (not in the repo)
- **Competence profiles:** download the folder from GDrive. The notebook expects files named `Competence Profile_<SHORTNAME>.docx` and reads them from `COMPETENCE_PROFILES_DICT_PATH`, which is hardcoded in `notebooks/data_exploration.ipynb`. Point it at your copy.
- **Peer info:** in prisma, open DevTools (F12), load `peers`, copy the `graphql` response and save it as `notebooks/prisma_peers_graphql.json`.
