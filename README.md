# SmartReply Messenger

Android SMS app with automatic replies. Kotlin, Jetpack Compose, SQLite. Android 8.0 (API 26) and later, target API 35.

## Verification status
- The auto-reply rules (`core/`) were compiled and pass 13 unit tests.
- The Android code has **not** been compiled or run: no Android SDK was available where it was written.
  Build it first, then follow the test checklist below.

## Architecture
```
SMS arrives -> SmsReceiver -> Db (store) -> Notifier
                          -> AutoReplyEngine.decide() -> SmsSender -> StatusReceiver (sent/delivered)
Compose UI <- Db.changes (reload after every write)
```
| Folder | Contents |
|---|---|
| `core/` | Pure Kotlin: number matching, schedule, rules, loop protection |
| `data/` | SQLite database, settings, contacts, one-time import of recent SMS |
| `sms/` | Receive, send, delivery status, notifications |
| `ui/` | Chats, chat, Contacts, Auto-Reply, Settings, light and dark themes |

## Design decision and limits
SmartReply works **beside** your default SMS app, it does not replace it. A default SMS app must also handle
MMS; this project does not, and replacing your app would risk losing picture and group messages. So:
- Deleting removes a message from SmartReply only; the phone's own SMS app keeps its copy.
- "Group" means one thread whose messages go to each person as separate SMS (each charged). Replies
  arrive in individual chats. True MMS group chat is not supported.
- Messages you send or receive while the permissions are off are not synced later.
- Importing covers the newest 1000 stored messages, once.
- Unread counts and both apps' notifications are independent.
- RCS ("chat features") messages are not SMS: the app cannot see or answer them.
- Driving and sleeping are not sensed directly. Use a profile, its hours, or "Only during Do Not Disturb".
- The database is in app-private storage with backup disabled, but is not separately encrypted.

## Permissions
| Permission | Why |
|---|---|
| RECEIVE_SMS | Get incoming texts, also when the app is closed |
| SEND_SMS | Send your messages and auto-replies (carrier charges apply) |
| READ_SMS | One-time import of existing history |
| READ_CONTACTS | Show names, set per-contact replies |
| POST_NOTIFICATIONS | Android 13+ notifications |

There is no INTERNET permission.

**Restricted settings:** Android 13+ may block SMS access for an APK installed from a file. Go to
Settings > Apps > SmartReply > ⋮ > Allow restricted settings, then grant SMS.

**Google Play:** Play restricts SMS permissions, mostly to default SMS apps, with limited exceptions that need
approval. Plan on direct APK installation unless you get that approval.

## Auto-reply rules
No reply if: Auto-Reply is off; sender is a short code or a name; contact is "Never"; outside the profile's
hours; DND required but off; message is over 15 minutes late; text looks automated or equals one of your
replies; same person within the cooldown (default 1 hour); 3 replies to that person in 24 hours;
20 replies in total in the last hour. These reduce loops and repeats; no filter recognises every bot.

## Background and battery
The manifest receiver is started by Android when an SMS arrives, so no always-running service is needed.
Open the app once after installing. Do not force-stop it (Android then blocks the receiver until you open it).
On Tecno, Infinix, Xiaomi, Oppo, Vivo, Huawei and similar phones, also allow autostart and unrestricted battery.

## Build the APK
**Android Studio:** install a current version, open this folder, let it sync, then
Build > Build APK(s). Output: `app/build/outputs/apk/debug/app-debug.apk`.

**Command line** (JDK 17, Android SDK 35, `ANDROID_HOME` set):
```
./gradlew testDebugUnitTest assembleDebug      # Windows: gradlew.bat
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
**Without a powerful computer:** upload the folder contents (including `.github`) to a GitHub repository,
open Actions > Build APK > Run workflow, then download the `SmartReply-debug-apk` artifact.

A debug APK is for testing. For release, create a signing key (Build > Generate Signed App Bundle or APK).

## Test checklist
Emulator: simulate an incoming text with `adb emu sms send +255712345678 "Hello"`.
On real phones use two devices.

1. Grant permissions; send a message both ways; check Sending > Sent > Delivered (delivery depends on carrier).
2. Turn Auto-Reply on, pick Busy, text the phone: one reply, marked "Auto-reply".
3. Text again at once: no second reply.
4. Close the app (swipe away), lock the phone, text from another number: reply still arrives.
5. Set a contact to Never, then to Custom (use numbers not replied to in the last hour).
6. Set hours that exclude now: no reply. Try a range over midnight.
7. Send "This is an automatic reply": no reply.
8. Enable "Only during DND": reply only while DND is on.
9. Reboot, unlock, and test step 2 with a new number.
10. Try search, delete, dark mode, hidden previews, screenshot blocking, a long message, dual SIM.

`adb logcat -s SmartReply` shows why a reply was skipped.
