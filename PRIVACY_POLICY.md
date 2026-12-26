# Tugbell Privacy Policy

**Effective and last reviewed: 26 December 2026**

Tugbell is developed by Ariel Tyson. It lets someone who has sudden episodes alert people they chose, and keeps a diary for their doctor. This policy describes what the app does with your information.

## In short

Your diary and your readings from Apple Health stay on your own devices. When you start an episode, a small server passes the alert on. What you noted, your name, your address and where you are travel through it encrypted, so only the people you paired with can read them. There are no accounts, advertising or analytics.

## What stays on your devices

- your diary, with your symptoms, answers and notes
- heart rate readings, ECGs and heart notifications that Tugbell reads from Apple Health, with your permission, around the time of an episode
- your conditions, medicines, allergies, family history and year of birth
- the reports you make, until you choose to share one

They're protected by your device's passcode and left out of iCloud backups. Tugbell never writes to Apple Health, never sends your readings anywhere, and never uses them for advertising or research.

## What goes through the server

The server runs on Cloudflare. It has to know some things to pass on an alert:

- random numbers that stand for you, your devices and the people you paired with
- the address Apple uses to send notifications to each phone and watch
- when an episode began, whether someone responded or asked for help, when it ended, and whether it was practice
- when an alert was sent and opened

It also holds these in a form that only you and the people you paired with can unlock, and the developer can't:

- your name, phone number and home address, and each caregiver's name and phone number
- the symptoms and notes you add while an episode is open
- where your phone is during an episode, if you allow it

Cloudflare sees the internet address of a device when it connects, as any website does. Tugbell doesn't store it, and its own logs hold no names, places, symptoms or notification addresses. Alerts are delivered by Apple, and their text on the Lock Screen is general and names nobody.

## How long it's kept

The server deletes each episode after 30 days. Removing someone stops their alerts at once and removes what you shared from their phone the next time it connects.

## Where you are

Tugbell reads your location only during an episode, and only if you allowed it. You can turn it off in Settings. It isn't sent to 911.

## Deleting your data

Choose **Delete everything** in Settings. It removes your household from the server and your diary, details and pairings from your iPhone. Do this before you delete the app, because without the app there's nothing left to prove the data is yours. A caregiver can stop at any time with **Stop getting their alerts**.

## Your health and the law

Tugbell isn't a medical device or a health care provider, and it doesn't contact 911. Health data and location are used only to pass on your alert and to show you your own records. They are never sold or shared for any other reason.

## Children

Tugbell is not directed at children under 13.

## Companies involved

Cloudflare runs the server and Apple delivers the notifications, each under its own privacy policy. If you share analytics with app developers in your device's settings, Apple may give the developer anonymous crash reports.

## Changes and contact

Changes to this policy are published in this repository with a dated commit. To ask a question or report a concern, open an issue at <https://github.com/arieltyson/tugbell-privacy/issues>. Issues are public, so please leave out anything about your health.
