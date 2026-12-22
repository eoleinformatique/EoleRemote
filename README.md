# Eole Remote

Client Windows personnalisé par Eole Informatique à partir de [RustDesk](https://github.com/rustdesk/rustdesk).

## Suivi des versions

La base actuelle est RustDesk 1.4.6. Chaque jour, GitHub Actions compare cette base à la dernière version stable officielle et ouvre un ticket pour chaque nouvelle version détectée. La vérification peut aussi être lancée depuis l’onglet Actions.

## Avant de publier une version stable

1. Examiner les changements officiels et intégrer les correctifs dans une branche de test.
2. Vérifier le logo, le nom Eole Informatique, les réglages de connexion et le verrouillage de l’onglet Réseau.
3. Compiler le client Windows et tester une migration sur des postes pilotes Windows 10 et 11. Contrôler la conservation de l’identifiant, des préférences et de l’accès sans surveillance.
4. Tester une connexion en cours, le redémarrage du service, une panne de mise à jour et la restauration de la version précédente.
5. Fournir les sources correspondantes, les instructions de compilation et les mentions de licence [AGPL-3.0](https://github.com/rustdesk/rustdesk/blob/1.4.6/LICENCE).
6. Après validation, publier le paquet Eole et son manifeste signé dans une version stable GitHub Releases.

La détection d’une nouvelle version officielle ne déclenche aucune installation. Aucun paquet stable Eole n’est encore proposé ici.
