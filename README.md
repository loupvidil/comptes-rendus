# Comptes rendus de rendez-vous

Écoute un rendez-vous d'orthodontie et en tire un compte rendu court (Rdv du jour, Prévu), puis les ordonnances et courriers demandés.

- `analyse.js` : reconnaît les termes d'orthodontie dans le texte. `node essais.js` vérifie des phrases types.
- `page.js` : écoute, lignes modifiables, courriers.

La transcription utilise la reconnaissance vocale installée dans l'appareil (Chrome ou Edge 139 ou plus, sur ordinateur). Si elle manque, la page le dit et n'envoie pas le son ailleurs. Le texte est effacé à la fermeture de l'onglet. Aucune donnée de patient ne doit être ajoutée à ce dépôt.
