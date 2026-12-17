# Modèle Ollama local d'Ani

Le modèle publié vit sur Ollama Hub : **damsvautrain/ani-vautrain-mobile:latest**
(base Llama 3.2 1B, contexte 2048 — la configuration stable sur Redmi A5).

Ce dossier garde la partie légère et propre :

- `Modelfile` : la recette du modèle (base, paramètres)
- les notes de version et de test

Les poids (fichiers de plusieurs Go) ne vont **jamais** dans Git : ils restent
sur Ollama Hub et sur les appareils de Damien.

## Commandes utiles

```bash
ollama pull damsvautrain/ani-vautrain-mobile
ollama create ani-vautrain-mobile -f Modelfile
ollama run ani-vautrain-mobile
```
