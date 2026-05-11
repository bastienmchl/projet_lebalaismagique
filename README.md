# 🧹 SRL Le Balai Magique

**Plateforme de gestion complète pour entreprise de nettoyage et services de conciergerie**

> 💼 **Projet Portfolio** - Showcase d'une solution PHP professionnelle complète pour la gestion d'une entreprise de services

---

## 🎯 À Propos du Projet

**SRL Le Balai Magique** est une entreprise belge spécialisée dans :
- ✨ **Nettoyage professionnel** (gîtes, cabinets médicaux, bureaux)
- 🏢 **Espaces communs** (immeubles, copropriétés)
- 🛏️ **Services annexes** (literie, bricolage, extérieur, jardin)
- ✅ **Check-in/out** (gestion des arrivées/départs)
- 📍 **Pointage GPS** (suivi des équipes en temps réel)

Ce projet présente une **solution complète de gestion digitale** développée en PHP permettant une meilleure organisation interne et un suivi client optimisé.

---

## 🚀 Fonctionnalités Principales

### 📱 **Site Public & Vitrine**
```
✅ Présentation des services
✅ Formulaire de demande de devis
✅ Suivi en ligne des demandes
✅ Contact direct
✅ Responsive et moderne
```

### 👨‍💼 **Espace Équipe (Employés)**
```
✅ Pointage électronique (GPS optionnel)
✅ Visualisation de l'agenda personnel
✅ Gestion des disponibilités
✅ Notifications des tâches
✅ Export calendrier (iCal)
```

### 🔧 **Dashboard Administrateur**
```
✅ Gestion complète des clients
✅ Devis et facturation
✅ Planification des services
✅ Agenda collectif
✅ Historique des prestations
✅ Rapports d'activité
✅ Gestion des employés
✅ Messagerie interne
```

### 🔐 **Sécurité Avancée**
```
✅ Authentification sécurisée
✅ Permissions de fichiers restrictives
✅ Protection CSRF
✅ Validation des données
✅ Logs d'audit
✅ Chiffrement des données sensibles
```

---

## 📸 Captures d'Écran

### Page d'Accueil
![Accueil](./screenshots/01-accueil.png)

### Dashboard Admin
![Admin Dashboard](./screenshots/02-dashboard.png)

### Planning
![Planning](./screenshots/03-planning.png)

### Gestion Clients
![Clients](./screenshots/04-clients.png)

### Espace Employé
![Employe](./screenshots/05-employe.png)

### Pointage GPS
![GPS](./screenshots/06-pointage.png)

---

## 💻 Architecture Technique

### Stack Technologique
- **Backend:** PHP 7.4+
- **Base de Données:** MySQL / MariaDB
- **Frontend:** HTML5, CSS3, JavaScript
- **Email:** PHPMailer (SMTP)
- **Gestionnaire de Paquets:** Composer
- **Contrôle de Version:** Git

### Architecture Modulaire
```
├── 📄 Public (site vitrine)
├── 👥 Admin (panel administrateur)
├── 👨‍💼 Employe (espace équipe)
├── ⚙️ API (endpoints AJAX)
├── 🔧 Config (configuration sensible)
└── 📦 Vendor (dépendances)
```

---

## 🎨 Fonctionnalités Avancées

### 📅 Gestion Calendrier
- Intégration iCal pour export
- Synchronisation multi-appareils
- Notifications en temps réel
- Blocage de créneaux

### 📊 Rapports & Analytics
- Statistiques d'activité
- Suivi des heures travaillées
- Analyses clients
- Export données (CSV, PDF)

### 🗺️ Géolocalisation
- Pointage GPS des équipes
- Historique des déplacements
- Optimisation des trajets
- Suivi en temps réel

### 📧 Communication
- Messagerie interne
- Notifications automatiques
- Templates email personnalisés
- Logs de communication

---

## 🔒 Mesures de Sécurité

✅ **Permissions restrictives** (755 pour dossiers, 640 pour config)  
✅ **Configuration externalisée** (config.php exclu du versionning)  
✅ **Validation stricte** des entrées utilisateur  
✅ **Sessions sécurisées** (httpOnly, Secure, SameSite)  
✅ **Protection CSRF** sur tous les formulaires  
✅ **Audit & Logs** complets des actions sensibles  
✅ **reCAPTCHA** sur formulaires publics  

📄 Voir [AUDIT_SECURITE.md](./AUDIT_SECURITE.md) pour le détail complet.

---

## 📊 Résultats & Améliorations

### Avant Digitalisation
❌ Gestion manuelle des agendas  
❌ Devis sur papier ou email  
❌ Aucun suivi d'activité  
❌ Communication désorganisée  
❌ Pointage approximatif  

### Après Implémentation
✅ **50% gain de temps** administratif  
✅ **90% satisfaction clients** (suivi en ligne)  
✅ **Historique complet** des prestations  
✅ **Communication centralisée**  
✅ **Traçabilité GPS** exacte  
✅ **Facturation automatisée**  

---

## � Documentation Technique

Pour plus de détails sur l'architecture et les spécifications techniques, consultez :
- 📄 [SPECIFICATIONS.md](./SPECIFICATIONS.md) - Architecture, stack, sécurité
- 🔐 [AUDIT_SECURITE.md](./AUDIT_SECURITE.md) - Mesures de sécurité implémentées

---

## 📧 À Propos

**Client:** SRL Le Balai Magique  
📍 Barvaux-sur-Ourthe, Belgique  
📧 contact@babaconnect.be  
🌐 https://www.babaconnect.be  

**Développeur:** [Bastien Michel](https://github.com/bastienmchl)  
**Portfolio:** https://github.com/bastienmchl  

**Période:** 2024 - 2026  

---

## 📄 Licence

**Proprietary** © 2026 SRL Le Balai Magique  
*Tous droits réservés. Aucune reproduction ou utilisation sans autorisation.*

---

**Projet de portfolio showcasing une plateforme PHP complète de gestion d'entreprise**

*Dernière mise à jour: Mai 2026*
