# Général
* Spécifier Dates:ajd
* Fin de simulation Dates:finSimulation
* Cas de Taratra 
* Devise en Ar

# Possesseurs
* Personnes:Taratra 100%

# Trésoreries
* Trésoreries:TaratraCompteCourant
* Trésoreries:TaratraCompteEpargne

# Opérations
* `trainDeVie()`
* `salaire`, Dates:ajd, entrer 100_000Ar vers Trésoreries:TaratraCompteCourant, jusqu'à Dates:finSimulation tous les 31 du mois
* `transfert_vers_epargne`, Dates:ajd, transférer 50_000Ar depuis Trésoreries:TaratraCompteCourant vers Trésoreries:TaratraCompteEpargne, jusqu'à Dates:finSimulation tous les 15 du mois

# Constructeurs d'opérations
## trainDeVie()
* `frais`, Dates:ajd, sortir 10_000Ar depuis Trésoreries:TaratraCompteCourant, jusqu'à Dates:finSimulation tous les 1 du mois
* `credit`, Dates:ajd, sortir 20_000Ar depuis Trésoreries:TaratraCompteCourant, jusqu'à Dates:finSimulation tous les 1 du mois

# Suivi
* `objectif_TaratraCompteCourant`, le 04 juillet 2026, objectif de 2_000_000Ar pour Trésoreries:TaratraCompteCourant
* `correction_compteCourant`, le 15 mars 2026, corriger 50_000Ar dans Trésoreries:TaratraCompteCourant