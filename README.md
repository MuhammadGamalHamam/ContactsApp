# ContactsApp

> A contacts app with local storage - create, edit and delete contacts with photos, sort A-Z or Z-A, and call from the list - built with Flutter and sqflite.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Storage](https://img.shields.io/badge/Storage-sqflite-044B8A)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A contacts app that stores everything locally in SQLite: list contacts with photo, name, email and phone, add or edit a contact with a photo from the gallery, delete, sort A-Z or Z-A, and call a contact from the list.

## Features

- List contacts in cards with photo, name, email and phone
- Add and edit contacts (name, email, phone, gallery photo)
- Delete contacts
- Sort A-Z or Z-A
- Call a contact from the bottom sheet
- Discard-changes dialog when leaving an unsaved edit

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Storage | `sqflite` 1.1.5 (local SQLite, `contactsnew.db`, table `contactTable`) |
| Photo | `image_picker` 0.6.0+3 (gallery only) |
| Call | `url_launcher` 5.0.2 (tel:) |
| Other | `cupertino_icons` 0.1.3, `effective_dart` 1.3.0 (dev) |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/ContactsApp.git
cd ContactsApp
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart                  # Entry point, green theme, home: HomePage
  ui/home_page.dart          # Contact list, sort menu, bottom sheet (call / edit / delete)
  ui/contact_page.dart       # Add/edit form with gallery photo
  helpers/contact_helper.dart  # Contact model + sqflite helper (CRUD)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
