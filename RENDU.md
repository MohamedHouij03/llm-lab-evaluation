
# RENDU — Évaluation LLM Lab

## Partie 9 — Questions de synthèse

### 1. Pourquoi le modèle n'est-il pas dans Git ?

Les fichiers GGUF pèsent environ 2 Go. Git n'est pas adapté au stockage de ces gros fichiers binaires.

Nous stockons les modèles dans Amazon S3. Le dépôt Git contient uniquement leur configuration dans `deploy/modele.env` : nom, version, chemin S3, empreinte SHA-256 et prompt système.

### 2. À quoi sert l'empreinte SHA-256 ?

L'empreinte SHA-256 permet de vérifier l'intégrité du modèle téléchargé.

Le pipeline recalcule son empreinte avant de créer le modèle dans Ollama. Si quelqu'un remplace le fichier dans S3 sans mettre à jour `MODEL_SHA256`, la vérification échoue et le déploiement est annulé avant de modifier la configuration du modèle actif.

### 3. Pourquoi utiliser une URL d'envoi depuis Colab ?

Une URL d'envoi présignée permet à Colab de transférer le modèle vers S3 sans disposer des identifiants AWS.

Elle autorise une opération précise pendant une durée limitée. Cela évite d'exposer des clés d'accès AWS dans le notebook et réduit les risques de sécurité.

J'ai utilisé la voie B, avec le modèle v2 fourni par l'enseignant.

### 4. Pourquoi activer le versionnage du bucket S3 ?

Les chemins `v1` et `v2` représentent les versions logiques de nos modèles.

Le versionnage S3 protège également chaque objet contre les remplacements ou suppressions accidentels. Si un fichier `model.gguf` est remplacé au même chemin, on peut retrouver une version précédente de cet objet.

Les deux mécanismes sont donc complémentaires.

### 5. Pourquoi le rollback vers v1 était-il rapide ?

Le modèle `eps-assistant:v1` était déjà enregistré dans Ollama.

Le script `deployer_modele.sh` vérifie sa présence et évite ainsi de télécharger à nouveau le fichier GGUF depuis S3. Le pipeline peut directement réactiver ce modèle.

Avec 20 versions successives, il faudrait prévoir une gestion de l'espace disque, une politique de conservation des modèles et un mécanisme de nettoyage des anciennes versions. Il faudrait également conserver les modèles nécessaires aux retours arrière.
