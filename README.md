# gg-sample-sops

Repository de test pour chiffrer des secrets avec [sops](https://github.com/getsops/sops) + [age](https://age-encryption.org/).

> ⚠️ Repo jetable : la clé privée age est commitée ici uniquement à des fins de test.

## Contenu

- `keys/age-key.txt` — clé privée age (générée avec `age-keygen`)
- `keys/age-key.pub.txt` — clé publique age correspondante
- `.sops.yaml` — configuration sops (règle de création vers la clé age)
- `secrets.yaml` — données fictives random, chiffrées par sops

## Utiliser

Déchiffrer :

```sh
SOPS_AGE_KEY_FILE=keys/age-key.txt sops -d secrets.yaml
```

Éditer de façon sûre :

```sh
SOPS_AGE_KEY_FILE=keys/age-key.txt sops secrets.yaml
```

Chiffrer un nouveau fichier :

```sh
SOPS_AGE_KEY_FILE=keys/age-key.txt sops --encrypt --in-place <fichier>
```
