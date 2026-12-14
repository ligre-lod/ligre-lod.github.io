# ligre-lod.github.io

The homepage of [LiGre](https://ligre-lod.github.io/), a lemma bank for Ancient Greek published as linked open data.
GitHub Pages serves the files of this repository as they are. The search, the pages of the lemmas and the SPARQL page
are in the [lemma bank](https://github.com/ligre-lod/ligre_lemmabank), at <https://ligre-lod.github.io/ligre_lemmabank/>.

| Path | Content |
|---|---|
| `index.html` | the homepage |
| `sparql/` | the SPARQL page at a short address, <https://ligre-lod.github.io/sparql/>. It loads the website of the lemma bank, which sees from the address that it must show the SPARQL page (`site/src/config.ts` there), so this page does not change when that website does |
| `query-interface/` | sends visitors of the former address of the lemma bank website to the current one. Keep it: archived releases link to it |
| `.well-known/void`, `.well-known/void.ttl` | the description of the LiGre Knowledge Base, a copy of `ttl/ligre_void.ttl` of the lemma bank. Copy it again after every release of the lemma bank |
| `assets/` | the favicon |
