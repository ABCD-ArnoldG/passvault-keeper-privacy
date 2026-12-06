---
layout: default
title: PassVault Keeper Privacy Policy
---

# PassVault Keeper — Privacy Policy

Last updated: 2026-12-06

PassVault Keeper ("the app") is an offline password manager published by Silverlake Solution Studio ("we", "us"). This policy explains what happens to your data.

**Short version: your passwords stay on your device. We do not collect, receive, or share them.**

## What the app stores

The app stores the entries you create: title, website, username or email, password and notes. It also stores your settings (theme, lock options) and the data needed to unlock your vault.

All of this is kept on your device only, in an encrypted database (SQLCipher, AES-256). The app does not request internet access and has no network permission, so it cannot send your data anywhere.

## What we collect

Nothing. The app has no account, no analytics, no advertising, no crash reporting and no tracking. We never see your entries or your master password.

## Your master password

You can set a master password. It is not stored. It is used to derive a key that protects the key to your database. If you forget it, we cannot recover it and your entries cannot be read.

You can choose to skip the master password. In that case the database key is stored on the device without a password wrapped around it, and your entries are protected only by Android's app isolation and your device lock. We recommend setting a master password.

If you turn on fingerprint (biometric) unlock, the app asks Android to verify your fingerprint or face. The app never receives your biometric data. Android keeps it.

## Clipboard

When you copy a password or other field, the app places it on the clipboard marked as sensitive (on Android versions that support this) and clears it after 30 seconds if it has not changed.

## Screenshots

The app blocks screenshots and screen recording of its own screens.

## Import and export

You can import entries from a CSV file you pick, and export entries to a CSV file you save. An exported file is **plain text and not encrypted**. Anyone who can open the file can read your passwords. Delete it when you no longer need it. The app only reads or writes the files you choose.

## Android backup

If you set a master password, Android's automatic backup may copy the app's encrypted database and its wrapped key to your Google account backup or to a new device, depending on your device settings. This is done by Android and your Google account, not by us, and we cannot access it. Vaults without a master password are not included in automatic backup.

## Children

The app is not directed at children and does not knowingly collect any data from anyone.

## Changes

If the app changes in a way that affects this policy (for example, if in-app purchases are added), we will update this page and the date above before the change ships.

## Contact

silverlake.solution.studio@gmail.com
