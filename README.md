# Infrastructure Multi-Sites POLFRAN (EVE-NG)

Projet annuel réalisé en **Bachelor 3 Systèmes, Réseaux et Cloud Computing** (ESGI Paris).
Ce dépôt documente l'architecture, les configurations et les preuves de déploiement du SI multi-sites **POLFRAN** (polfran.fr) simulé sous **EVE-NG**.

> **Note sur les fichiers volumineux** : Les disques virtuels (.qcow2, ~312 Go) ne sont pas stockés sur GitHub pour des raisons de limite de taille. Seules la topologie légère, les configurations, les schémas et les preuves visuelles sont versionnés ici.

## Architecture globale

* **Sites** : Siège de **Kraków**, agence de **Rzeszów**, et site de **PRA** (Plan de Reprise d'Activité)
* **Réseau & Sécurité** : Routeurs Cisco (**OSPF**, tunnels **GRE/IPsec**), cluster **pfSense en Haute Disponibilité** (**CARP / pfsync**)
* **Systèmes & Services** : Active Directory (**AD / RODC / DFS**), téléphonie VoIP (**3CX**), messagerie (**Postfix / Dovecot / Roundcube**)
* **Supervision & Sauvegarde** : **Zabbix / Grafana**, **Veeam Backup & Replication**, stockage **TrueNAS**

## Structure du dépôt

* topology/ : Export léger de la topologie EVE-NG (.zip / .unl)
* schemas/ : Schémas réseau et plan d'adressage IP / VLANs
* configs/ : Configurations exportées (cisco/, pfsense/, services/)
* scripts/ : Scripts d'administration et d'automatisation
* docs/captures/ : Captures d'écran de validation et de supervision
