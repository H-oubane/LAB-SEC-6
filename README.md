# Lab 6 d'analyse statique APK avec MobSF

## Objectif
Analyser une APK avec MobSF pour identifier des vulnérabilités de sécurité.

## Environnement
- VM Mobexler
- APK: InsecureBankv2.apk
- MobSF (Mobile Security Framework)

---

## Étapes réalisées

### Task 1 - Préparation de l'environnement

Création du dossier de travail :
```bash
mkdir -p ~/apk_analysis/2026-04-26
cd ~/apk_analysis/2026-04-26
```
<img width="1275" height="202" alt="image" src="https://github.com/user-attachments/assets/e62bddbe-e23a-4a14-a0e6-afafd1dae5cd" />

Téléchargement de l'APK :
```bash
wget https://github.com/dineshshetty/Android-InsecureBankv2/raw/master/InsecureBankv2.apk
```
<img width="1600" height="850" alt="image" src="https://github.com/user-attachments/assets/3814e323-626f-4c2b-8524-192162bb82d6" />

Vérification de l'intégrité :
```bash
sha256sum InsecureBankv2.apk
```
Résultat : b18af2a0e44d7634bbcdf93664d9c78a2695e050393fcfbb5e8b91f902d194a4

<img width="1452" height="252" alt="image" src="https://github.com/user-attachments/assets/2d184fba-e586-4cee-8449-ba98c6572c5a" />

Taille du fichier :
```bash
ls -lh InsecureBankv2.apk
```
Résultat : 3.4M

<img width="1347" height="107" alt="image" src="https://github.com/user-attachments/assets/0b02774d-c6f9-4348-83c1-3d9c71c83a13" />

Création du fichier de traçabilité :
```bash
echo "Date d'analyse : $(date)" > analyse_info.txt
echo "Analyste : analyste" >> analyse_info.txt
echo "APK analysé : InsecureBankv2.apk" >> analyse_info.txt
cat apk_hash.txt >> analyse_info.txt
```
<img width="1343" height="251" alt="image" src="https://github.com/user-attachments/assets/226883fb-c69c-4e83-a608-a4574af44e80" />

### Task 2 - Lancement de MobSF
Installation de MobSF :
```bash
pip3 install mobsf
```
Initialisation de la base de données :
```bash
cd ~/.local/lib/python3.7/site-packages/mobsf
python3 -c "
import os
os.environ['DJANGO_SETTINGS_MODULE'] = 'mobsf.MobSF.settings'
import django
django.setup()
from django.core.management import call_command
call_command('migrate', '--run-syncdb')
"
```
Lancement de MobSF :
```bash
~/.local/bin/mobsf
```
<img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/c294f8a2-a7eb-406d-9f6b-140390ba2d71" />

Accès à l'interface :

Ouvrir Firefox

Naviguer vers http://127.0.0.1:8000

<img width="1600" height="827" alt="image" src="https://github.com/user-attachments/assets/1f0f05df-6246-43a9-b228-db7ee070bb67" />


### Task 3 - Import et analyse de l'APK
Upload de l'APK :

Glisser le fichier InsecureBankv2.apk dans l'interface MobSF

Lancer l'analyse


Résultats de l'analyse :

| Champ | Valeur |
|-------|--------|
| Nom | InsecureBankv2 |
| Package | com.android.insecurebankv2 |
| Score de sécurité | 100/100 (critique) |
| Target SDK | 22 |
| Min SDK | 15 |
| Main Activity | LoginActivity |

<img width="1600" height="843" alt="image" src="https://github.com/user-attachments/assets/0866b00d-f431-4873-97fe-c14692280bbf" />

### Task 4 - Analyse du manifeste et permissions
Permissions dangereuses détectées :

- ACCESS_COARSE_LOCATION
- GET_ACCOUNTS
- READ_CONTACTS
- READ_PROFILE
- SEND_SMS
- USE_CREDENTIALS
- WRITE_EXTERNAL_STORAGE

<img width="1600" height="687" alt="image" src="https://github.com/user-attachments/assets/a3a4ec91-7f3a-4494-bf63-c3fed378d91a" />

<img width="1600" height="736" alt="image" src="https://github.com/user-attachments/assets/1fd0328f-4a4d-47fe-97d4-0e2cd2fc3dd0" />


Composants exportés :

- 4 Activities exportées
- 1 Receiver exporté
- 1 Provider exporté

Vulnérabilités dans le manifeste :

| Problème | Localisation |
|----------|--------------|
| android:debuggable="true" | Application débogable |
| android:allowBackup="true" | Risque d'extraction des données |
| PostLogin Activity exportée | Accès externe |
| DoTransfer Activity exportée | Accès externe |
| ViewStatement Activity exportée | Accès externe |
| ChangePassword Activity exportée | Accès externe |
| TrackUserContentProvider exporté | Risque sur les données |
| MyBroadCastReceiver exporté | Accès externe |

<img width="1600" height="689" alt="image" src="https://github.com/user-attachments/assets/78b7ae6b-72b3-4605-bbea-2df1f53ead9e" />

<img width="1600" height="830" alt="image" src="https://github.com/user-attachments/assets/e6113472-da6f-41cf-a2a2-0e51da447aa5" />


### Task 5 - Analyse de la configuration réseau
Aucun fichier network_security_config.xml détecté.

<img width="1600" height="642" alt="image" src="https://github.com/user-attachments/assets/cb54e515-21e1-474d-bfb5-8093d1e0ffcb" />


L'application peut utiliser du trafic HTTP non chiffré.

<img width="1600" height="779" alt="image" src="https://github.com/user-attachments/assets/bcdb38a1-7bd6-4cc8-87ee-9ab18362a653" />


### Task 6 - Corrélation OWASP MASVS
| Vulnérabilité | Référence MASVS |
|---------------|-----------------|
| android:debuggable=true | MSTG-RESILIENCE-2 |
| android:allowBackup=true | MSTG-STORAGE-8 |
| Activities exportées non protégées | MSTG-PLATFORM-1 |
| Permissions dangereuses excessives | MSTG-PLATFORM-1 |
| Absence de network_security_config | MSTG-NETWORK-2 |
### Task 7 - Export du rapport
Génération du rapport final :
```bash
echo "Fin d'analyse : $(date)" >> analyse_info.txt
echo "Score de sécurité : 100/100 (critique)" >> analyse_info.txt
```
<img width="1600" height="488" alt="image" src="https://github.com/user-attachments/assets/0b75132c-737b-4c55-9150-c684c7763eb4" />

### Task 8 - Rendu final
Fichiers produits dans ~/apk_analysis/2026-04-26/ :

| Fichier | Description |
|---------|-------------|
| InsecureBankv2.apk | APK originale |
| apk_hash.txt | SHA256 de l'APK |
| analyse_info.txt | Métadonnées de l'analyse |
| rapport_final.md | Rapport d'audit complet |

<img width="1317" height="413" alt="image" src="https://github.com/user-attachments/assets/d87e9154-b5db-49dc-89bd-71d590c4d994" />

## Architecture du lab

| Composant | Rôle |
|-----------|------|
| Mobexler VM | Environnement d'analyse |
| MobSF | Framework d'analyse statique |
| Firefox | Interface utilisateur MobSF |
## Commandes utiles pour ce lab

| Commande | Description |
|----------|-------------|
| ~/.local/bin/mobsf | Lancer MobSF |
| sha256sum InsecureBankv2.apk | Vérifier le hash de l'APK |
| cat analyse_info.txt | Afficher les informations d'analyse |
| rm -f ~/.local/lib/python3.7/site-packages/mobsf/db.sqlite3 | Réinitialiser la base de données MobSF |

## Notes importantes
Le score de sécurité 100/100 dans MobSF indique une application très vulnérable

Plus le score est élevé, plus l'application présente de failles

Ce lab utilise une application volontairement vulnérable pour l'apprentissage

## Conclusion
Cette analyse statique avec MobSF a permis d'identifier de multiples vulnérabilités dans InsecureBankv2.apk :

Permissions excessives

Composants exportés non protégés

Configuration de débogage activée

Sauvegarde autorisée

Absence de sécurité réseau

L'application présente un niveau de risque critique et nécessite des corrections majeures avant tout déploiement en production.

## Auteur
**H-oubane**
