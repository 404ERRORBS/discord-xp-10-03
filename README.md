# Discord XP Bot

Bot Discord avec système d'XP, invitations, shop, événements et sauvegarde automatique dans Discord.

## Installation sur Render

1. **Fork ce repository sur GitHub**

2. **Créer un nouveau Web Service sur Render**
   - Connectez votre repository GitHub
   - Sélectionnez ce repository

3. **Configuration sur Render**
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python main.py`
   - **Environment Variables**: Ajoutez votre token Discord
     - Clé: `TOKEN`
     - Valeur: Votre token Discord du Developer Portal

4. **Variables d'environnement optionnelles**
   - `CHEF_ID`: ID du propriétaire principal
   - `ADMIN_ROLE_ID`: ID du rôle administrateur
   - `XP_MANAGER_ROLE_ID`: ID du rôle gestionnaire XP
   - `EMOJI_DON`: Emoji personnalisé pour les réactions XP

## Fonctionnalités

- Système d'XP par messages
- Système d'XP par réactions (émoji personnalisé)
- Système d'invitations avec récompenses
- Shop dynamique avec inventaire
- Récompense quotidienne (!daily)
- Événements et cadeaux temporaires
- Système de boosters
- Sauvegarde automatique dans Discord (toutes les 15 minutes)
- Restauration automatique au démarrage

## Commandes principales

- `!xp` - Voir votre XP
- `!daily` - Récompense quotidienne
- `!shop` - Voir le shop
- `!buy <numéro>` - Acheter un item
- `!inventory` - Voir votre inventaire
- `!event` - Participer à un événement
- `!gift` - Recevoir un cadeau

## Support

Le bot sauvegarde automatiquement toutes les données dans Discord toutes les 15 minutes. Les données sont restaurées automatiquement au redémarrage.
