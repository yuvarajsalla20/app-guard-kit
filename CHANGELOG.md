# Changelog

Upgrade notes for app-guard-kit, newest first. Each version is tagged in git (`v1.0.0`).

## 3.0.0

One visible change, on by default. When the app opens with someone already signed in but this phone has no PIN for them (e.g., a phone restored from another phone's backup, where the sign-in comes back but the Keychain PIN does not), the lock screen now asks them to sign in again (`reconfirm`) before a new PIN is set, with the new words `noPinHereTitle` and `noPinHereBody`. Before, the PIN setup screen was shown, so a copied sign-in alone could set a new PIN and get in. A sign-in made while the app is open still goes straight to setup. A saved PIN that disappears while the app is open also uses the new words.

- New option `signInBeforeNewPin` (default true). `false` keeps the old behaviour. Apps that pass no `reconfirm` keep the old behaviour too.
- New state field `reconfirmReason`: `'tries'`, `'noPinHere'` or null.
- Upgrade: repin to the v3.0.0 tag. No code change is needed. A person who signed in but closed the app before setting a PIN signs in once more at the next launch.

## 2.2.0

Nothing breaks. The provider keeps inline theme, brand and component objects steady with app-core-kit's single copy of `useShallowStable` (`app-core-kit/shared`), so the kits no longer carry copies that drift apart. New peer dependency: app-core-kit 1.11.0 or later, which every app on the kits already installs.

## 2.1.0

Nothing breaks. One addition and a tidier layout:

- **`ConfirmIdentity`.** A "Confirm It's You" step for a serious action, e.g., closing the account: Face ID once when it opens, or the PIN. It fits inside a page (e.g., app-account-kit's `exitMenu.unlock`), so apps no longer need their own PIN pad for this. Wrong PINs count toward the same waits as the lock screen, and Face ID reads the same Keychain secret, so a newly added face cannot pass. New strings: `identityTitle` ("Confirm It's You") and `identitySubtitle`.
- **`controller.confirmWithBiometrics()`.** The Face ID check on its own, without changing the lock.
- **Smaller files.** The Keychain access (`vault.ts`), Face ID detection (`biometrics.ts`) and state types (`controllerTypes.ts`) leave `controller.ts`; `ui/screens.tsx` is split into the lock and setup screens, the Face ID offer, the PIN sheets and shared parts. Exports are unchanged.

## 2.0.0

Every word on the lock screen, PIN screens, Face ID offer and Security page is rewritten in one professional, consistent voice: titles and buttons in Title Case ("Confirm Your PIN", "Not Now", "Sign In Again", "Show Amounts", "Lock After"), messages as full, polite sentences ("Incorrect PIN. 2 attempts remaining.", "Unable to verify your PIN. Please try again.").

- The Security page shows its two titled cards, **App Lock** and **Privacy**, by default. Set `lockGroup` and `privacyGroup` to '' for the old single card.
- On Android the biometric is called **Face Unlock** or **Fingerprint** by default (Face ID and Touch ID are Apple's names).
- Apps should delete their own word overrides (`lockGroup`, `privacyGroup`, `forgotPin`, `setupSubtitle`, `lockTitle`, `biometricName`) and use the kit's words.

## 1.8.0

- **`preferFingerprint`** in `createGuardKit` (default false, the old behaviour). True: on a phone with both face and fingerprint unlock, `biometricKind` is 'fingerprint', so the words and the lock-screen icon name the fingerprint. Meant for Android, where face unlock often cannot open apps: pass `Platform.OS === 'android'`, and iPhone keeps Face ID. Nothing changes for apps that leave it out.

## 1.7.0

- **Face ID key on the lock screen** is now the Face ID icon (Touch ID: the fingerprint icon) with "Face ID" in small type under it, instead of "Use Face ID" in words, which wrapped onto two lines with larger text. Screen readers still say "Use Face ID". Nothing to change in an app.
- `PinEntry`'s `leftKey` takes optional `icon` and `caption`.

## 1.6.0

- **Security page headings (opt-in):** new strings `lockGroup` and `privacyGroup`. With `lockGroup` set, the page shows two titled cards: the lock rows (App lock, Face ID, Change PIN, Lock after) and then Hide amounts after. Empty by default, so the page keeps its one card.
- Lock after and Hide amounts after are account-kit `PickerRow`s, so an app that passes `pickers="pullDown"` to the Settings screen (app-account-kit 7.26.0) gets them as grey pills with a pull-down menu, with no change here.

## 1.5.0

For apps where the lock is optional. Nothing changes for apps that don't use the new options.

- **`hideAmountsWithoutLock`** in `createGuardKit` (default true, the old behaviour). False: amounts show while the lock is off, hide once it is on, and `RevealButton` draws nothing while it is off.
- **`useAmountsHidden()`**: whether amounts are hidden right now, following that option. Re-renders only when it flips. For amounts an app draws itself.
- **`Amount`** follows `useAmountsHidden()` and takes three new optional props: `mask` may be an element (for example the currency sign and smaller dots), `adjustsFontSizeToFit`, and `label`, what a screen reader hears while shown, so an animated `value` still reads out the final amount.

## 1.4.0

Speed. Nothing to change in an app; screens look the same. Saved PINs keep working (same hash format and bytes).

- **No freeze while a PIN is checked.** PBKDF2 (10,000 rounds) now runs in short slices with a pause between them, so the lock screen keeps drawing and taking touches. The rounds also run on 32-bit words with no per-round allocation (about 20% faster in an interpreter).
- Optional `modules.pbkdf2` in `createGuardKit`: an app may pass a native PBKDF2-HMAC-SHA-256 (e.g. react-native-quick-crypto) for even faster checks. Left out, the kit uses its own.
- `checkPinAsync`, `hashPinAsync`, `pbkdf2Sha256Async` added; `checkPin` / `hashPin` stay.
- **Fewer redraws.** The controller no longer notifies when a change changes nothing (app switches sent several). `Amount` and `useReveal` now follow only whether amounts show (`useGuardRevealed`, exported), not every lock-state change.
- `GuardProvider` compares the contents of `theme`, `brand` and `components`, so apps passing them inline no longer redraw every amount on each render.

## 1.3.0

Adds opt-in `brand.contentUnderLogo` on `GuardProvider`, used with `logoAtTop`. With it, the title, PIN dots and pad start right under the pinned logo instead of being centred in the space below it, so tall phones don't show a big gap between the logo and the PIN. Apps that don't set it see no change, so no update is needed.

Fix for the `offerAsPage` screen (1.2.0): the "Unlock with Face ID" switch row is now centred (it sat to the left on wide screens), and Continue is a compact centred pill instead of a full-width bar.

## 1.2.0

Adds opt-in `brand.offerAsPage` on `GuardProvider`. With it, the "Unlock with Face ID?" offer after a new PIN is a full guard screen instead of a pop-up card: an "Unlock with Face ID" switch (on by default), a line saying where to change it later ("Face ID is on. You can change this in Settings > Security."), and Continue. New strings: `offerSwitch`, `offerOnNote`, `offerOffNote`, `offerContinue`. Apps that don't set it keep the pop-up card, so no update is needed.

## 1.1.0

Adds opt-in `brand.logoAtTop` on `GuardProvider`. With it, the app's logo sits at the top of every guard screen, centred, and the PIN pad is centred below it. That covers the lock screen, PIN setup, the show-amounts sheet and Change PIN, which used to show a plain lock tile. The app-switcher cover keeps the logo in the middle. Apps that don't set it see no change, so no update is needed.

## 1.0.0

First release. App lock with Face ID / Touch ID and a PIN fallback, PIN setup, change and Forgot PIN (sign in again through the app's `reconfirm`), wrong-PIN waits (5 free, then 30 s, 1, 5, 15 min; sign in again after 10), hidden amounts (`Amount`, `RevealButton`, `useReveal`) that hide after 60 s idle and on leaving the app, an app-switcher cover, and a Security page for app-settings-kit (`app-guard-kit/settings`). The PIN is kept on the phone only, as a salted PBKDF2-SHA-256 hash in the Keychain ("this device only").
