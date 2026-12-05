# BTMM GOLD — source v1.3 (TDI + ADR)

Projet Android Java — source ZIP, pas un APK compilé.

## Inclus
- Moteur d'analyse local avec modes Scalping (M15/M5/M1) et Day Trading (D1/H4/M15).
- Calculs TDI simplifié (RSI, ligne de signal, ligne de marché) et ADR.
- Structure de signaux BUY / SELL / WAIT et score de confirmations.
- Paramètre de risque de simulation par défaut : 5 % (très agressif).
- Aucun placement d'ordre réel.

## Limites importantes
Cette version est un socle de développement. Elle ne constitue pas une reproduction officielle ou complète de la méthode Steve Mauro / BTMM.
Les règles Peak Formation, SharkFin, W/M, T-MBL et T-BB ne sont pas toutes implémentées comme définitions expertes validées. Le TDI fourni est une approximation paramétrique. L'ADR nécessite des bougies journalières réelles.
Aucun backtest de six mois n'a été exécuté avec cette archive et aucun résultat de performance n'est revendiqué.

## Utilisation
Importer le dossier dans Android Studio (ou l'ouvrir depuis un ordinateur). Ajouter les bougies OHLC réelles du broker ou d'une source historique, dans l'ordre chronologique, puis appeler `BtmmEngine.analyze(...)`.
Les prix doivent être cohérents entre unités de temps et horodatés en UTC.

## Sécurité
Analyse et simulation uniquement. Ne pas connecter ce moteur à une fonction d'envoi d'ordres sans développement, tests et validation séparés.
