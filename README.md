# 💇‍♀️ Salon Coiffure - Flutter App

Application mobile Android pour la gestion d'un salon de coiffure femmes.
Fonctionne **100% hors ligne** avec SQLite local.

---

## ✅ Fonctionnalités

- 🔐 Login avec rôles (admin / manager / employée / readonly)
- 📊 Dashboard avec KPIs et graphiques
- 📅 Visites - ajout/modification/suppression avec calcul auto commission
- 💅 Services - gestion du catalogue
- 👩 Employées - suivi avec taux de commission
- 👥 Clientes - fiche + recherche
- 💰 Revenus - statistiques par année/mois, par employée et par service
- 👤 Utilisateurs - gestion des comptes (admin only)
- 🌍 Interface bilingue Français / Arabe (RTL)

---

## 🛠️ Installation

### Pré-requis
- Flutter SDK 3.x → https://flutter.dev/docs/get-started/install
- Android Studio ou VS Code
- Android SDK (API 21+)

### Étapes

```bash
# 1. Décompresser le projet
unzip salon_flutter.zip
cd salon_flutter

# 2. Installer les dépendances
flutter pub get

# 3. Générer le APK
flutter build apk --release

# Le APK se trouve dans:
# build/app/outputs/flutter-apk/app-release.apk
```

### Pour tester directement sur téléphone (USB)
```bash
flutter run
```

---

## 🔑 Comptes par défaut

| Email | Mot de passe | Rôle |
|-------|-------------|------|
| admin@salon.dz | admin123 | Administrateur |
| manager@salon.dz | manager123 | Manager |

---

## 📱 Compatibilité
- Android 5.0+ (API 21)
- iOS possible avec `flutter build ipa` (nécessite Mac + Xcode)

---

## 🗂️ Structure projet

```
lib/
  main.dart              # Entry point
  db/
    database_helper.dart # SQLite - toutes les requêtes
  l10n/
    app_strings.dart     # Traductions FR/AR
  utils/
    app_theme.dart       # Couleurs, styles
    auth_provider.dart   # Session + permissions
  screens/
    login_screen.dart
    main_shell.dart      # Navigation bottom bar
    dashboard_screen.dart
    visites_screen.dart
    services_screen.dart
    employees_screen.dart
    clientes_screen.dart
    revenus_screen.dart
    users_screen.dart
  widgets/
    common_widgets.dart  # Composants réutilisables
```
