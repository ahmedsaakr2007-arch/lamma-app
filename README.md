# لمّة على أندرويد — Lamma App

The Android app of Lamma: a WhatsApp-style chat for a group of friends, with eight games played inside the conversation. Arabic first with full right-to-left layout, English second. This repository is the Android side of Lamma; the web site is a separate repository built from the same Flutter code.

The app talks to a hosted Supabase project (free plan), so two phones with the app installed see each other's messages through the server.

Sign-up is a phone number and a display name plus a password of six characters or more. The number is stored in international form but it is **not verified by SMS**: SMS costs money and this project runs on free tiers only.

![group menu](screenshots/group-menu.png)

## What it does

- Accounts, direct chats, groups, realtime send and receive, read receipts, typing indicator, last seen, search inside a chat, pin, mute, archive.
- Voice notes, photos, videos and files up to 25 MB, stickers and emoji, reply, reactions, forward, delete for me and delete for everyone, profile picture, status.
- An offline queue for text: a message typed with no connection is retried until the server accepts it. It lives in memory, so closing the app loses it.
- Eight games played inside the conversation (below).
- Group admin roles and closed groups (below).

## The eight games

Open the games button next to the message box, pick a game, and both people play in the same conversation. Every move is a row in `game_moves` with a small jsonb payload, and the shared state lives in the `games` row, so a game does not need both phones awake at the same moment.

| Game | How a round goes |
| --- | --- |
| حجرة ورقة مقص | both pick at the same time; the round line names who won it |
| لعبة الذاكرة | sixteen face-down cards, two flips a turn, a matching pair scores and stays open |
| إكس أو | three by three, three in a row wins |
| خمن الكلمة | one person picks a word, the other guesses letter by letter on an Arabic keyboard; six wrong letters loses |
| تفضل إيه | both answer privately, then the card says whether you agreed |
| أسئلة وأجوبة | three questions, a point for each right answer, the right answer shown at the end of each |
| ارسم وخمن | one draws on a grid, the other guesses what it is |
| الكلمة الممنوعة | one picks three clue words out of eight, the other guesses the secret word from six; picking the trap word loses |

The three guessing games keep their answer out of the shared row. The answer lives in `game_secrets`, which only the player who set it can read, and a guess goes to the `game_guess` function on the server, which compares it and writes the new public state. The person guessing never receives the answer on their phone, only the result.

![xo](screenshots/game-xo.png)
![memory](screenshots/game-memory.png)

## Group admin roles and closed groups

Three levels, enforced in the database, not only in the buttons:

- **Creator** (the person who made the group): can promote and demote admins, remove anyone, delete any message, close and reopen the group, rename it.
- **Admin**: can add ordinary members, remove ordinary members (never another admin or the creator), delete any message, close and reopen the group.
- **Member**: can read and send, leave, and delete their own message. No moderation powers.

The creator's own role cannot be changed and the group's creator cannot be reassigned. A closed group still shows its history but takes no new messages until the creator or an admin reopens it.

## Security notes

Row-level security is on for every table. In short:

- You can only read a conversation you belong to, and only write messages as yourself.
- `conversations.created_by`, `messages.sender_id` and a membership row's conversation and user cannot be changed by an update.
- Only the sender may change a message's text. An admin or the creator may only delete it for everyone, with an empty body and no media.
- Only the chat creator may add an admin or change a role.
- `game_secrets` is readable only by the player who set the answer, and a guess is checked by a server function.
- `game_guess` is not executable by anonymous visitors.
- Sessions are held by the Supabase client; the anon key in `lib/api.dart` is a public client key by design and the service key is never in this repository.

## Build the APK

```
flutter pub get
flutter build apk --release --target-platform android-arm64
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`. It is arm64 only and signed with the Android debug key, which is fine for sideloading to a phone but not for publishing to a store. To install it, copy the file to the phone and allow installing from unknown sources, or run `adb install app-release.apk`.

The build needs JDK 17: this project uses Gradle 9.5, which will not run on JDK 11.

To use your own backend: create a free Supabase project, run `supabase/schema.sql` in its SQL editor, turn off email confirmation in Auth settings, then put your project URL and anon key in `lib/api.dart`.

## Tests

- `flutter test` runs 57 unit tests: phone-number normalisation, login email, the rules of all eight games (including that every word in the word bank can be typed on the letter board) and the Arabic and English strings.
- `python3 test/server_e2e.py` signs up three throw-away accounts and checks 25 rules against the real server, the same server the app uses.
- `flutter analyze` reports no errors and no warnings.

## Diagrams

![architecture](docs/architecture.png)
![database](docs/erd.png)
![message flow](docs/flow.png)
![games](docs/games.png)

## Layout

```
lib/        app code (main.dart screens, api.dart server calls, game.dart, i18n.dart, theme.dart)
android/    the Android project (Gradle 9.5, JDK 17, arm64 release build)
supabase/   schema.sql, the whole database with its security rules
test/       unit tests and the server end-to-end check
docs/       diagrams (.dot sources and .png)
assets/     photos, fonts, stickers
screenshots/  the images used in this README
```

## Known limits

- The APK is signed with the debug key and is arm64 only.
- The offline queue keeps unsent text only while the app stays open.
- Audio and video calls are not built; the `calls` table is empty.

## Credits

Stickers are Google Noto Animated Emoji, licensed CC BY 4.0 (https://googlefonts.github.io/noto-emoji-animation/), resized to 160 px in `assets/stickers/`.
