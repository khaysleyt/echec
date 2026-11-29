# echec

Page d'analyse de parties d'échecs (`index.html`), façon « Bilan de partie » :

- barre d'évaluation, joueurs avec pendules et pièces prises ;
- chaque coup classé : brillant, très bon, meilleur, excellent, bon, théorie, imprécision, erreur, occasion manquée, gaffe ;
- flèche du meilleur coup, ligne du moteur, courbe d'avantage ;
- mode « Réessayer » pour retrouver le bon coup après une erreur ;
- tendances sur plusieurs parties.

Moteur : Stockfish.js (GPL). Pièces : jeu « cburnett » de Colin M.L. Burnett (CC BY-SA 3.0 / GPL).
Ouvertures : positions de la base ECO du paquet npm `chess-openings` (WTFPL).
