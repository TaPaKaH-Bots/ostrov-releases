<p align="center"><a href="README.md">Русский</a> · <b>English</b> · <a href="https://ostrov-windows.web.app/?lang=en">Website and demo</a></p>

# Ostrov for Windows

A small glass panel at the edge of your desktop. Glance at the clock, weather or song title. Hover to control playback, move a file to your phone or open a chat.

**[Download Ostrov for Windows x64](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/download/v0.11.8-v1Fix/OstrovSetup.exe)** · [Backup download](https://raw.githubusercontent.com/TaPaKaH-Bots/ostrov-releases/updates-0.11.8-v1Fix/OstrovSetup.exe) · [Release notes and SHA-256](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.8-v1Fix)

Windows 10 22H2 or Windows 11 · x64 · English and Russian

![Appearance settings with a working preview of the island](images/appearance-en-090.png)

**Already using Ostrov in Russian?** Right-click the tray icon, choose **Настройки**, then **Внешний вид → Language → English**. Save open drafts and click **Restart**. A fresh installation on English Windows starts in English.

## [Ostrov 0.11.8 v1Fix](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.8-v1Fix)

If deleting or restoring a note fails, the list stays intact and Retry appears immediately. Autosave refreshes the list and keeps your selection. You can remove the last deleted note’s recovery copy from the organizer. The guide now includes 24 searchable topics and gesture practice. Open it in Settings → System.

Already using 0.11.8? Save your drafts, quit Ostrov from the system tray and run the installer manually. Automatic updates skip builds with the same version number. On first launch, Ostrov will ask you to accept the revised agreement.

## [Ostrov 0.11.8 · Desktop pets and the Together queue](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.8)

- **Pets.** Throwing a pet now moves the window independently of sprite redraws. Fixed a jump on release.
- **Together.** Open the queue and vote during local file playback. The room keeps its chat when you switch to a playlist.
- **Notifications.** See whether the inbox is empty or access is blocked. Retry after a loading error.
- **Interface.** Fixed clipped buttons, lost keyboard focus and effect speed settings reverting after rapid changes.
- **Privacy.** Network reads check permission throughout the operation. Changing the cloud service or model requires fresh consent before Ghost sends an image.

Opening a specific conversation depends on Windows and your messenger. Telegram, extended sessions on two PCs and throwing on low-end laptops still need testing. Updates use Ostrov’s signing key. The installer does not have an Authenticode signature, so Windows may show a warning.

## [Ostrov 0.11.7 · Games and notifications](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.7)

- **After a game**, see what you missed. In Settings → Messages, opt in to history until exit, prioritize contacts or snooze a reminder.
- **Opening Discord and Telegram conversations** is a separate option requiring Windows notification text access. A banner click or Open in the notification center tries the original Windows notification. Old or duplicate messages may only bring the app forward. Telegram and two-PC tests remain open.
- **In Together**, vote on the next video. The first tied item wins unless the host picks another. Queue and replacement links have separate drafts.
- **Personalization** includes a guide, seasonal effects and individual particle speeds and amounts.
- **Installation** stays manual by default. With auto-install enabled, optionally allow restarts after ten idle minutes when Ostrov is free. The installer does not yet carry a Windows publisher signature.

## [Ostrov 0.11.6 · Startup and updates](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.6)

- **Start with Windows.** In Settings → System, choose whether to launch Ostrov when you sign in to Windows.
- **Automatic installation.** Installation is manual by default. Enable it to download and verify updates in the background. The update installs the next time you start Ostrov, so your current session continues uninterrupted.
- **Cancel a pending update.** Turn off automatic installation before the next launch. Leave automatic checks enabled to get reminders and install updates manually.

## [Ostrov 0.11.5 · Pets and presets](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.5)

Choose a personality and accessories in Settings → Pets. Bring along a second pet or drag your companion to the top of a window to sit there. Ghost is available separately with a personal Studio code.

Try a study, streaming or movie preset. Choose which notifications to keep and how far to lower music volume. Expand the AI browser without reloading the page. Lite mode saves memory on desktop walks.

## [Ostrov 0.11.4 · Together and smart shelf](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.4)

Hosts can switch videos and reorder the queue. Guests can suggest tracks. Share a page from the room browser in chat after checking the URL for personal data. Each person opens it separately. Shared seeking works only in supported players.

On the shelf, open More to create shelves, find duplicates or undo moves. Select copies and click Selected for labels, ZIP and image tools. Copies on the 24 hours shelf expire automatically while Ostrov is running or at the next launch. Originals stay in place.

## [Ostrov 0.11.3 · Music, Together and privacy](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.3)

- **Settings → Privacy.** Block new internet requests from Ostrov services or choose individual permissions for weather, lyrics, automatic update checks, cloud AI and speech. The optional log keeps the last 50 decisions in memory until exit, without messages or URLs.
- **Keep AI and speech on this PC.** Use local Ollama, an installed Whisper model and Windows voices. Ostrov asks before sending an attachment to a cloud API.
- **My music.** Save favorites and playback bookmarks. History and listening statistics are optional and stay on this PC. Set volume profiles, pause on headphone disconnect or lower volume during calls.
- **Together.** Suggest SoundCloud and YouTube tracks and vote for what plays next. Room members can see the links. The host chooses the track and guests confirm loading it.

The internet block closes web chats, the player and the room. Transfers in progress may finish. Other apps, Windows services and LAN sharing operate separately. Open a web chat first to manage site permissions.

## [Ostrov 0.11.2 · Personal modules and app scene templates](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.2)

- **A custom button in chat.** If you received a module code, enter it in **Settings → Activation** and confirm your Telegram account. In an API or Ollama chat, the new button prepares a draft from selected text or the entire input. You can review it before you send. Open **My modules** to disable the button or check for module updates.
- **App profiles.** Go to **Settings → Modules → App scenes** and choose **Work**, **Gaming** or **Music**. Pick an open app and customize the temporary changes. For instance, hide the pet and snow while gaming and bring them back when you switch to the desktop.
- **VPN for chats and APIs.** In **Settings → Assistant**, choose which services require a VPN route check. Tab visibility is independent. If the route disappears, Ostrov closes the affected web chat. The check may miss proxies and split tunnels. Enable your VPN’s kill switch for protection during disconnects.
- **Pets.** We optimized animations while pets walk around the desktop.

## [Ostrov 0.11.1 · Mouse gestures, Liquid Glass 2.0 and 27 chat sites](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.1)

- **Gestures on the collapsed island.** Drag left for the next track, right for the previous one or down to expand Ostrov. Open **Settings → Quick actions** to reassign these gestures, double-click, middle click and both scroll directions. To move Ostrov, hold it for a quarter of a second or drag with **Shift**.
- **Liquid Glass 2.0.** A soft highlight follows your pointer, the glass flexes when pressed and controls fade in as the panel opens. Under **Settings → Appearance**, adjust the spring strength, set transparency for each tab and blend in the Windows accent color. To match your wallpaper, set the accent color to Automatic in Windows Personalization. Lite mode turns off the interactive effects.
- **24 new chat sites.** Choose which of the 27 sites to show under **Settings → Assistant → Chat tabs**. Options include Perplexity, Claude, Alice and GigaChat. Sign-in depends on the service. The pet does not automatically read replies aloud on the new sites.
- **Settings search.** Try searching for “swipe left” and select a result. Ostrov opens the right section and highlights the matching row. **Quit Ostrov** is now next to **Done**, which closes just the Settings window.
- **Memory and CPU use.** With Memory saver or Lite mode on, the idle main panel can unload even while Settings stays open. To take a reading at idle, choose **Settings → Low-spec PCs → Close and measure**. Wait for the time shown without opening Ostrov, then return to the same section to see the result.
- **Installation.** If the installer recommends Lite mode, hover over it or press **Tab** to focus the option and see what changes. Setup checks whether Windows already has WebView2. If it’s missing, confirm the download from Microsoft.

<details>
<summary>All 24 new chat sites</summary>

Perplexity, Claude, Grok, Qwen, Alice, GigaChat, Copilot, Le Chat, Kimi, Z.ai, Poe, You.com, Meta AI, HuggingChat, Duck.ai, Character.AI, Venice, Arena, DeepAI, ChatPDF, Consensus, Baidu, Doubao, Blackbox AI.

</details>

## [Ostrov 0.11.0 · App scenes and a lightweight equalizer](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.11.0)

**Settings → Modules → App scenes.** Hide the pet and message previews in a game or switch to a dark theme while reading. Set up to 20 rules for specific apps or full-screen mode. The first matching rule takes priority. Your usual preferences return when no rule applies.

**Music when collapsed.** Choose the Title layout in Music settings. Ostrov can now draw the cover art, six equalizer bars and a bass-reactive glow directly in Rust. Enable memory saving or Lite mode, keep the lightweight equalizer on and collapse the panel. The web panel can unload when it has no active tasks, and your music keeps playing.

**Settings → Low-spec PCs**

- Click **Measure** to check CPU and memory use, including the Settings window and Ostrov’s WebView2 processes. Measurements run locally only when requested.
- Choose when to reduce the frame rate of effects. Full-screen apps and battery power have separate switches, both off by default.

Lite mode starts unloading the panel after 2 seconds of inactivity when no tasks are running. On a fresh install, Ostrov recommends Lite mode if it detects 8 GiB of RAM or less, up to two logical processors, or only integrated graphics or software rendering. You can clear the checkbox. Updates keep your current mode.

### System requirements

Both modes require **Windows 10 22H2 or Windows 11 (x64)**, **.NET Framework 4.8** and **Microsoft Edge WebView2**. If WebView2 is missing, setup offers to download it from Microsoft over the internet. A dedicated graphics card is optional.

| Mode | RAM | Logical processors | Graphics |
| --- | --- | --- | --- |
| Standard | 8 GB or more | 4 or more | Integrated graphics are sufficient |
| Lite | 4 GB or more | 2 or more | Integrated graphics are sufficient |

These are guidelines for comfortable use. We haven’t tested the exact hardware minimum.

## [Ostrov 0.10.7 · Snow on windows and personal pack requests](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.7)

**Desktop snow**

- Snow still settles along the top edge of regular windows.
- When you maximize a window, snow keeps falling. It no longer builds up along the top edge or slides off when you open Ostrov.
- In full screen, snow stays hidden even when you open Ostrov.

**How to request a personal pack**

1. Open [@Code_ostrovBot on Telegram](https://t.me/Code_ostrovBot) and send `/request`.
2. Describe your pet, attach up to 5 photos and tell the creator which design changes and features you’d like. You can skip any step.
3. Review your request and confirm that you want to send it. Only then can the creator see your answers and photos.

The creator puts packs together by hand and can’t guarantee every request. When the creator issues your pack, the bot sends the code and instructions in a private chat. Enter the code in **Settings → Activation**.

## [Ostrov 0.10.6 · Choose from 19 music services](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.6)

- **See what's playing where.** Click the source above the track title to switch between players detected by Windows or open another service.
- **Your players on Home.** Go to **Settings → Music** to choose which of the 19 services appear in the menu. For example, keep just SoundCloud, Yandex Music and Spotify. Hidden services still appear when Windows detects playback.
- **Default player.** Choose a desktop app or a website that opens in Ostrov or your browser. When no player is active, pressing ▶ opens your selection.
- **Launch installed players.** Auto looks for the player among your Windows apps. If there is no match, the service opens inside Ostrov.
- **Music effects.** Bass moves the outline, while mids and highs add ripples and highlights. Preview the music pill and Home player in settings.
- **Color picker.** When WebView2 cannot pick a color, a native magnifier opens. Click to copy the color or press Esc to cancel.
- **Sign-in and library.** Click **Sign in** next to a service. SoundCloud also has a dedicated **Library** button.
- **Together.** Open any of the 19 services in Ostrov or your browser. Use a direct link to a public SoundCloud track or YouTube video that allows embedding. For other services, search YouTube by title and pick an available recording.

> Each service opens in its own Ostrov profile. The site determines whether sign-in and playback are available. If the site restricts sign-in, click the globe to open it in your browser.

![Ostrov music settings with the default player, sign-in, SoundCloud library and switches for Home shortcuts](images/music-0106-en.png)

## [Ostrov 0.10.5 · Your SoundCloud library in Together](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.5)

- **SoundCloud in Ostrov.** Open **More → Together → SoundCloud**, sign in inside the player and open your library. The player uses its own profile, so you’ll need to sign in even if you’re already signed in to Edge.
- **Share a track.** Play a public track that allows embedding. Return to **Together**, choose the recording and select **Create invitation**. Your friend plays it on their own device. The invitation doesn’t give them access to your account or library.
- **Choose the recording.** If Windows only shows a title, open **Other players** to pick a SoundCloud tab detected by the extension or paste a public link. YouTube search has its own button.
- **Fixes.** Unnamed timers no longer show “Time’s up” on start. Seeking is available when the player supports it and reports the track duration. This update fixes garbled Cyrillic text in window titles and intermittent chat connection failures with a proxy.

> Some sign-in providers restrict access in embedded windows. If you can’t sign in, open SoundCloud in your browser and share a public track using the Ostrov extension or a link.

![SoundCloud sign-in and library in Together](images/together-0105-en.png)

## [Ostrov 0.10.4 · Players and reconnection](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.4)

- **Together.** Open Yandex Music, Deezer or Spotify, play a track and select it from Windows media sessions to search YouTube. Pick an accessible recording for everyone to play independently. Subscriptions are not shared.
- **SoundCloud.** In 0.10.4, sign-in opened in your regular browser. The Ostrov extension picked up public tracks and their playback position.
- **Pinggy.** Update both apps to reconnect automatically after brief outages and switch addresses in active rooms. A new invitation may be needed if the connection drops before handoff. Local files still use a direct connection.
- **Controls.** Larger power buttons with icons and confirmation.

## [Ostrov 0.10.3](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.3) · Watch and listen together

- **Start with the current track.** Select Together on the cover. Ostrov picks up the link and position from the built-in SoundCloud, YouTube or YouTube Music player. For Chrome and Yandex Browser tabs, install the extension once via Extension. If only the title and artist are available, pick a YouTube search result.
- **If a direct connection fails**, select Via Pinggy for public links. Send one private invitation per friend. No reply code is needed. The host needs Windows OpenSSH Client. Local files still require a direct connection.
- **Notifications and animations.** Improved detection of Telegram Desktop pop-ups, smoothed out exclusive pet animations and fixed the Track fingerprint tooltip.

## [Ostrov 0.10.2](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.2) · Player selection and pointer response

- **Player selection.** Click the source above the track to choose a player. Select **Auto** to follow Windows again, or open another player from the same menu.
- **Music in a browser.** Ostrov recognizes SoundCloud, Yandex Music and other services from playback details. If the service is unclear, you’ll see the browser name. A tab appears once the browser exposes its player to Windows.
- **Pointer response.** Repeated events at the edge no longer restart your delay. Ostrov detects the pointer entering and leaving sooner.
- **Activation.** Enter your key or restore a pack on another PC in **Settings → Activation**. Your collection stays in **Pets**. The exclusive pet gets a smoother walk and click reaction with this update. No need to enter your key again.

## [Ostrov 0.10.1](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.1) · Pet collection

**One key can unlock several pets.** Ostrov’s creator can bundle up to 32 exclusive pets from the catalog into a single pack. One exclusive pet is available so far. The [Telegram bot](https://t.me/Code_ostrovBot) hides pet names from recipients. You can preview your pack in Ostrov before you activate it.

- Go to **Settings → Pets → My collection** and click **Select** next to a pet. You can have one active pet per PC.
- To remove just one pet, click the × next to its name and confirm **Remove from this PC**. The other pets stay in your collection.
- Restoring a pack through **Мои наборы → На другой ПК** (My packs → Another PC) brings back the entire pack, including pets you removed locally.

## [Ostrov 0.10.0](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.10.0) · Personal packs

Ostrov’s creator issues keys through the bot and can customize each pack with a pet, a theme and settings for built-in features. For example, the creator can adjust animation timing and the pet’s size during desktop walks. You can preview the changes first. Once activated, the pack works offline.

1. Open the [Ostrov keys bot on Telegram](https://t.me/Code_ostrovBot), tap **Start** and request a key. The owner can approve your request from a phone in a private chat with the bot. Once approved, the bot creates and sends you a single-use `OST2-…` key even if the owner’s PC is off.
2. In Ostrov, open **Settings → Activation → Personal key**. Paste your key and click **Load from GitHub**. Previewing a pack doesn’t use up the key.
3. Open the bot from Ostrov. If all six characters on your PC match those in Telegram, confirm your request in the bot and click **Apply** on your PC. If five minutes have passed, load the pack again.

**Desktop walks.** Some pets can move real shortcuts on your desktop. You can turn this off before activation. To move shortcuts back, go to **Settings → Pets → Restore positions**.

**On another PC.** Your pack is linked to your Telegram account and works on multiple PCs. For packs issued by the bot, select **Мои наборы → На другой ПК** (My packs → Another PC) in the bot to get your `OSR2-…` recovery code whenever you need it. On the other PC, paste it into **Personal key**, click **Load from GitHub**, confirm the request with the same Telegram account and click **Restore**.

**What gets restored?** New keys issued by the bot restore the entire pack, including its appearance and feature settings. Older recovery codes issued manually for a pet restore only that pet.

> Activation and transfers require Telegram, GitHub and Firebase. Only enter keys and recovery codes in the Ostrov app. If you didn’t start a request, don’t confirm it.

## [Ostrov 0.9.9](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.9.9) · Connection details, tabs and in-game messages

**Messages in games.** Turn on **Settings → Messages → Show in games**. When Ostrov is hidden, only a brief card with no buttons appears. Clicks pass through to the game. Exclusive fullscreen mode may hide the card.

**Messages.** A window signal identifies only the app. Ostrov now detects Telegram’s unread count and popups. With your permission, it shows the sender, channel or server when Windows includes them in the notification title.

**Discord calls.** In the regular panel, **Accept** appears only when Discord gives Ostrov access to the answer button for an incoming call. Otherwise, click the card to open the original Discord window.

Open **More → Together → Connection** to check whether you’re connected directly or see what to try if the connection fails. Once connected, click **Refresh** to check round-trip latency in milliseconds. Hosts can see latency for each guest. This panel hides IP addresses and invitation codes.

**Tabs and chat.** The panel keeps the same width across tabs, including embedded chats. Chats stay in place at smaller scales. Move the pointer back mid-collapse to reopen smoothly from the current position. Text and buttons keep their size even with **Memory saver** on.

## [Listen and watch together in 0.9.8](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.9.8)

Open **More → Together** and invite up to seven friends. Any of the eight participants can pause, seek or resume for the whole room. Everyone controls their own volume.


Click Create with an empty field or paste a video, public YouTube playlist, public SoundCloud track or direct HTTPS media link. Auto tries Pinggy using Windows OpenSSH, then the experimental Cloudflare Quick Tunnel. Ostrov downloads its client from GitHub (56 MB) if needed and verifies SHA-256. LAN remains available if both fail. You can also select a mode manually.

Send a fresh invitation privately to each guest. It expires after 10 minutes. For a tunnel, compare six digits over voice or private chat before admitting a friend. Reject unexpected requests. The service sees IP addresses, timing and traffic volume. Links, chat and controls are encrypted. Each player loads the media separately. Ostrov renews Pinggy in advance. A longer outage may require a new invitation. Leaving as host closes the tunnel.

Hosts can switch videos and reorder the queue. Guests can suggest tracks. Share a page from the room browser in chat after checking the URL for personal data. Each person opens it separately. Shared seeking works only in supported players.

Local files require LAN. Exchange invitation and reply codes privately. They contain local addresses. Video uses up to 2.5 Mbps per guest at up to 720p plus audio and network overhead.

<details>
<summary>Video quality, upload speed and link access</summary>

The host streams a local file directly to each guest. Allow up to 2.5 Mbps of upload per guest for video at up to 720p, plus audio and network overhead. Only share media you have permission to share.

Each participant opens links on their own computer. Ostrov keeps playback in sync. Guests need their own access to the content. Closing the room as the host ends the session for everyone.

</details>

### Folders on the Shelf

Drag a folder onto the **Shelf** or click **＋ Folder**. Ostrov keeps a separate copy, including nested files and empty folders. To send a folder by QR, put it in a ZIP file first.

### [Music and Home layout in 0.9.7](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.9.7)

**Where do you want to listen?** Press ▶ on Home when no player is active. Pick a Start menu app, browse for an EXE or open a web player. Set a default in **Settings → Music** to skip the prompt next time.

![Choose a music player](images/player-097-en.png)

**Make Home yours.** Resize and rearrange the blocks. The live preview shows your selection of tabs in order. Here’s an example with eleven tabs.

![Live preview with eleven tabs](images/preview-097-en.png)

- **Messages.** Alerts appear below the tabs so you can still switch views. Ostrov filters duplicate Discord window alerts after a message preview.
- **Clipboard.** Choose a lifetime in minutes, hours or days. Each entry expires separately. Pinned items stay.
- **Screen recording.** Pick GIF or MP4, choose the quality and destination folder and open recent recordings from history.

### [Recording and local sharing in 0.9.6](https://github.com/TaPaKaH-Bots/ostrov-releases/releases/tag/v0.9.6)

On **Home**, click the pencil beside the player and add **Screen recording**. Choose a frame rate and decide whether to include system audio and your microphone. Record your primary screen in MP4 at up to 1080p. Press **Ctrl + Shift + F12** to finish. Find the recording in **Videos → Ostrov**.

![Ostrov screen recording controls](images/record-096-en.webp)

- **Open a screenshot on your phone.** Click Share and scan the QR code. The link lasts five minutes and keeps the file on your PC. Anyone with the link and network access to your PC can open it. Use a trusted network as the transfer uses HTTP.
- **Dictation.** Open Text, dictate a sentence and review it before inserting it. Whisper transcribes speech on your PC.
- **30 pets.** Browse the [gallery](images/pets-096-en.webp), see them move on the [website](https://ostrov-windows.web.app/) and pick a companion in Settings.
- **Search.** Create QR codes in Search. Windows commands via `>` are off by default and require confirmation for each run.

## Choose how many tabs to show

Open **More** and use **−** and **+** to show **1 to 15 tabs**. The default is four. With six or more tabs, the bar switches to icons. You can also change the count in **Settings → Modules**.

Drag tabs between the bar and **More**. Press **Esc** to cancel a move. Ostrov saves your tab count and order automatically.

| Quick actions beside the player | Tab count in More |
| :---: | :---: |
| ![Four quick actions beside the player on Home](images/music-095-en.webp) | ![A bar with nine tabs](images/look-095-en.webp) |

Home fits four quick actions to the right of the player. Click the pencil to choose your own. Update progress follows the download and reaches 100% after the installer passes verification.

Click a notification to return to the messenger window that sent it. If the chat has its own window, you return to that conversation. In a shared window, the messenger decides which conversation to display.

- **Make Home yours.** Use the pencil to arrange four quick actions. Use **＋** on Home to pin an app or folder. You can also show the shortcuts in More. Press **Ctrl+K** inside the panel to find a command.
- **Try changes as you make them.** Click the preview to expand it. Switch between seven scenes or replay an animation to see what your changes look like.
- **Full screen.** Hide the island, reveal it at the edge or keep it visible. Click-through lets the game receive mouse input. Exclusive full-screen apps can cover the overlay.

![A demo Discord banner, app selection and message privacy controls](images/messages-en-090.png)

**Messages** watches for window flashes and unread counts in window titles. Choose Discord, Telegram, WhatsApp, Signal, Viber, Slack, VK or Teams. This mode needs no account token. Support depends on the desktop client.

For sender, channel and message previews, enable Windows notification access separately. The permission covers all notifications. Ostrov filters for selected apps and uses details available in each notification. A client may omit the channel or hide the entire message. Alerts in games are off by default.

## Try it in a minute

| Goal | How |
| --- | --- |
| Send a file to your phone | Drag it onto the Shelf, select it and enable QR sharing for five minutes. Scan the code from the same trusted network. |
| Follow a song | Choose an active Windows media session. Add an LRC file for synchronized lyrics. Try the three audio effects under Music. |
| Set up a workspace | Pin folders and apps on Home. Right-click a shortcut to edit it. Shift-drag one shortcut onto another to group them. |
| Change the glass | Adjust the collapsed and expanded sizes separately. Choose a palette, shape, tint and highlights. |
| Keep memory use low | Try Lite mode in Settings → Low-spec PCs. Close unused chats. |

![All 30 Ostrov desktop companions](images/pets-096-en.webp)

Pick a pet under **Settings → Pets**. Let it wander, drag it to a favorite spot or keep it still. Right-click it to chat. Choose a city under **Weather**. Turn on snow to watch it collect on the edges of regular windows, then brush it away with the pointer.

## Chat and voice

Choose from 27 chat sites inside the panel. In ChatGPT, Gemini and DeepSeek you can sign in with the provider and link the chat to the pet. Website changes can affect this feature. For a separate assistant, choose local Ollama or a compatible API. PC actions are limited and require confirmation.

- **Voice input.** After you confirm setup, Whisper downloads separately (about 69 MB) and transcribes on your PC. Your selected chat receives the transcript. Stop listening with the stop button or collapse the panel.
- **Speech.** Use a Windows voice or connect Google AI Studio or Google Cloud under Voice. Test the selected voice and explicitly enable spoken replies. Google receives text for synthesis and may charge for requests, including previews. You can remove the local key and revoke it with the provider.
- **VPN.** The Assistant page offers a VPN check for selected services. By default, it checks ChatGPT, Gemini and Claude when the Windows region is Russia. DeepSeek and Ollama can connect directly. The check samples local routes. For protection during disconnects or split tunneling, configure your VPN client to block traffic outside its tunnel.

<details>
<summary>More tools and data handling</summary>

- Clipboard history for text and images, pinned items, notes, reminders, timers, screenshots, color picker, sound mixer, Steam and download indicators. Clipboard recording is optional.
- Shelf copies remain until manually deleted. Data stays in <code>%LOCALAPPDATA%\Ostrov</code> after uninstall. Clipboard history and notes are unencrypted. Keep secrets out of them. QR sharing uses unencrypted HTTP.
- Cloud models receive requests and attachments. Weather uses Open-Meteo. Optional online lyrics search sends song titles and artists to LRCLIB. Check your recording preview before streaming, as capture protection varies by app and Windows version.

</details>

## Install and update

Save any drafts and quit an older version from the tray menu before running **OstrovSetup.exe**. The installer uses your local AppData folder by default. Microphone components are optional.

Open the tray menu to check for updates or quit. Automatic checks run after startup and every 15 minutes. You can postpone a reminder for a day or disable checks. If an older version cannot reach GitHub, use the backup download above and install over your copy.

The setup file has no Windows Authenticode certificate. If Windows shows an unknown publisher, verify the SHA-256 in the release notes. In-app updates verify a signed manifest, file size and SHA-256. Install manually or enable automatic installation in Settings → System.

This repository distributes installers and release notes. Screenshots use demo data.
