# Contrat commun (ne pas modifier sans accord du chef)

| Élément | Valeur |
|---|---|
| Domaine AD | `meridiane.lab` (NetBIOS `MERIDIANE`) |
| Contrôleur de domaine | `DC01` · 192.168.50.10 |
| Hôte Docker (Debian) | `SRV-WEB` · 192.168.50.20 |
| Poste client | `PC01` · 192.168.50.100 |
| Réseau | 192.168.50.0/24 |
| Intranet | `https://intranet.meridiane.lab` |
| UO racine | `OU=Meridiane` puis `Utilisateurs`, `Groupes`, `Ordinateurs`, `Desactives` |
| Services | Direction, Comptabilite, Commercial, Technique |
| Identifiant | `p.nom` |
| Groupes globaux | `GG_<Service>` |
| Groupes de domaine local | `DL_<Ressource>_<L ou M>` |
| GPO | `SEC-<Portee>-<Objet>` |
