# RavensKeep

**A co-pilot for your tabletop RPG table.** RavensKeep listens to your game, whether you
play around a table, on a Discord call or in a game's text chat. It writes down what was
said, and keeps your campaign notes ready for when you need them. When a moment calls for it,
the Raven suggests an idea or two in your character's voice, drawn from your notes and
from everything that has happened in earlier sessions. After the game it writes the recap.

RavensKeep is for Windows, and it works whether you're a player or the game master.

![A live session: the transcript on the left, the Raven's suggestions and the names it heard on the right](docs/screenshots/session.png)

- [Download](#download)
- [What it does](#what-it-does)
- [Getting started](#getting-started)
- [Using RavensKeep](#using-ravenskeep)
- [AI providers and cost](#ai-providers-and-cost)
- [Privacy](#privacy)
- [Your data](#your-data)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Updates, problems and feedback](#updates-problems-and-feedback)

## Download

Get **RavensKeep-Setup-x.y.z.exe** from the
[latest release](https://github.com/ravenskeep-app/releases/releases/latest) and run it.

- It installs for your Windows account only, with no administrator prompt.
- Your campaigns and settings, in `%APPDATA%\RavensKeep`, are kept when you update or
  uninstall. The uninstaller asks before it removes them.
- The installer is code-signed. A new release may still show "Windows protected your PC" while
  its signature builds a reputation with SmartScreen. Click **More info**, then **Run anyway**.
- Each release lists the installer's SHA-256, so you can check the download.

**System requirements:** Windows 10 or 11 (64-bit). Live transcription runs on your PC, on the
CPU or on any graphics card with Vulkan (AMD, Intel or NVIDIA). A graphics card makes it a lot
faster. Transcription needs a one-time download of about 500 MB. The AI features need an AI
provider (see [AI providers and cost](#ai-providers-and-cost)), but transcription works
without one.

## What it does

- **Listens to the session.** It hears your microphone and your PC's audio, which includes
  everyone on a Discord or browser call, and transcribes both on your own PC. With Discord
  connected, every line is labelled with who said it. For games played in text chat, it reads
  the game's chat log file or the chat box on screen.
- **Suggests ideas at the right moment.** It takes a quick, cheap look at what's being said,
  and only asks the AI when a moment might deserve a nudge. That's usually when someone names
  a person, place or thing from your notes, or when you press **Check in**. Ideas come in your
  character's voice, with a line on why.
- **Keeps your campaign notes.** It keeps an entry for every NPC, place, faction, item, god and
  plot thread, with pictures, tabs, tags, relationships and secrets. Entries link to each
  other with `[[links]]`, and hovering over a name shows a preview card.
- **Answers questions.** On the **Ask** tab you can ask "What did Old Mother Hesk ask us to
  do?" and get an answer from your notes and past sessions, with links to where it came from.
- **Writes it all up.** After a session it writes a recap, adds the session to the Raven's
  memory, and proposes updates to your notes, which you review before anything is saved. It
  can even illustrate the session as a short picture story to share with your group.
- **Brings in your history.** You can import notes from sessions you played before you had
  RavensKeep, and it turns them into campaign notes too.
- **Reads your sources.** Paste a player's guide or a handout, or open a PDF, and it proposes
  entries for the people, places and factions in it, for your campaign or a shared world.

## Getting started

On first launch, RavensKeep shows a privacy notice, then offers to run the **setup wizard**.
You can run the wizard again any time from **Settings › General › Run setup wizard**.

![The setup wizard's Audio step](docs/screenshots/wizard.png)

The wizard walks through:

1. **Audio**: pick **System audio** (hears everyone else on the call) and your **Microphone**
   (hears you). On a Discord call, pick both, because Discord never plays your own voice back
   to you. Level meters show that each input hears something.
2. **Transcription**: downloads whisper.cpp and a speech model. **Auto** picks one for your PC.
   You can also choose **Fastest**, **Faster**, **Balanced** or **Best**, which trade speed
   for accuracy.
3. **AI**: picks the provider for suggestions, recaps and Ask, then a **Test** to check it
   works.
4. **Campaign** (first run): names your campaign and asks whether you're a player or the game
   master.
5. **Past sessions** (first run): imports notes from sessions you've already played.
6. **Discord** (optional): names who is speaking on every line. You create your own Discord
   application, and no bot joins your call.

Every step shows what's already set up, and **Skip** changes nothing.

## Using RavensKeep

The app has four tabs: **Session**, **Ask**, **Notes** and **Journal**. **Settings** is on the
right.

### Session: during the game

Pick a source and press **Start session**:

- **Live capture**: speech from your system audio and microphone.
- **Chat log**: a game's chat log file or folder, for games played in typed chat.
- **Chat (screen OCR)**: reads the chat box off the game's window, for games that write no
  log. **Set up and check** shows what it reads.

While the session runs:

- **Transcript** shows every line, and the names of people, places and things from your notes
  are marked as they're said. **Live recap** keeps a running summary.
- **Suggestions** shows the Raven's ideas. **Guidance** sets how often it speaks up on its own:
  Off, Light, Balanced or Hands-On. **Check in** (the lightbulb) asks for an idea right now,
  and you can type a short question to point it at something ("What should I ask the old
  hag?"). **Not useful** drops an idea for the rest of the session, and **Never bring this
  up** mutes it for good.
- **Mentioned** lists the entries that came up. Expand one for its notes, or open
  **Details…** to read the whole entry without leaving the session.
- The **notepad** (**Ctrl+Shift+N**, from any tab) saves a quick note with its session time.
  The recap and notes updates trust your notes over what the transcript heard, and **Write to
  notes…** turns a note into suggested edits to the right entries.
- **Transcribe only (no AI)** transcribes without using the AI at all. **Record this session**
  also keeps the audio.

When you stop, the **After session** bar offers to write the recap, add the session to memory
and update your campaign notes.

### Ask: questions about your campaign

![Ask: an answer with entry names as links, and the sessions it drew from](docs/screenshots/ask.png)

Ask anything about your campaign. Answers draw on your notes, the Raven's memory and the
recaps of recent sessions. Names in the answer link to their entries, and **Drawn from** opens
each source. Chats are kept per campaign, and a failed answer has **Try again**.

### Notes: what the Raven knows

![An NPC's entry page in Notes, with the list of entries on the left](docs/screenshots/entry.png)

Notes is your campaign wiki, and it's what the Raven reads:

- **Your character** (or **Your table**, for a game master) and **Story** head the list,
  followed by the party and an entry for every NPC, place, faction, item, god and thread.
- Each entry has a picture, which you can paste, drop in or **Generate**, plus tabs for its
  sections, tags, relationships, **Secrets**, and **History…**, which shows what each notes
  update changed.
- **Always known** entries go with every suggestion and answer. Others are looked up only
  when they're relevant. The chip beside Back and Forward shows which an entry is, and
  switches it. The bars at the top show how much of the Raven's reading budget your notes use.
- Link entries with `[[Name]]`, or type `[[` to pick one. Relationships take any verb ("sworn
  enemy of"), and **Show map** draws an entry's neighbours.
- Threads have a status (**Open**, **Resolved** or **Abandoned**), and the Raven treats closed
  threads as finished.
- **Find what's missing** reads your transcripts for names that have no entry yet.
- **Update campaign notes…** proposes changes from a session, and **Update from notes…** on
  an entry's page writes that one entry up from what your other entries and recaps say about
  it. You review each change before it's saved.
- **Import from a source…** reads a long text, such as a player's guide or a gazetteer, into
  new entries and additions to existing ones. Paste it, or open a text file or a PDF and pick
  its pages. Each part is reviewed before anything is saved.
- Most changes save at once, with **Undo** in the toast.
- **Advanced** edits the Markdown files directly. Your notes are plain `.md` files in your
  data folder.

**Shared worlds** (**Settings › Worlds**) hold a setting, with its gods, places and factions,
that several campaigns read. A world entry has the same page as a campaign entry, picture
included, and every campaign in the world sees it. A campaign can write its own version of a
world entry, and RavensKeep tells you when the world's version changes. In the Worlds editor,
**Update from notes…** tidies many entries at once, such as ones pasted in from a source book,
and **Missing entries…** lists the names your world mentions that have no entry yet.

### Journal: every session

![The Journal: a session's recap, with names linked to their entries](docs/screenshots/journal.png)

The Journal lists every session, with its **Recap**, **Memory**, **Transcript**, **Notes** and
**Scenes**. You can edit a recap, set the session's in-game date ("Day 12"), illustrate the
session as a short picture story, or delete it. **Import sessions…** brings in notes from
sessions you played before RavensKeep, from files or pasted text. **Update notes from N** then
turns them into campaign notes, oldest first.

## AI providers and cost

![Settings › AI: the provider, and a model for each job](docs/screenshots/settings-ai.png)

In **Settings › AI**, pick one of these providers:

| Provider | What you need |
|---|---|
| **Claude Code CLI** | A Claude subscription, with the `claude` command installed. |
| **Anthropic API** | An Anthropic API key. |
| **OpenRouter** | An OpenRouter API key. You get many models, including picture models. |
| **Ollama** | A local [Ollama](https://ollama.com) server. Everything stays on your network. |
| **Disabled** | Nothing. This is the default: every AI feature is off, and transcription still works. |

Each job (**Suggestions**, **Writing**, **Ask**, **Pictures** and **Describe pictures with**)
can use its own provider and model. For example, you can keep writing on Claude and make
pictures on OpenRouter. **Describe pictures with** needs a model that can read pictures; it
describes each Compendium picture once, so characters look the same from one picture to the
next.

- **Picture style** sets the **Art style** and **Detail and finish** of every picture, with
  an **Art style** of its own for each campaign if you want one.

- **AI spending** in Settings › AI shows what the AI has cost, by day, by campaign, by job and
  by model.
- Buttons that use AI show a ✦ spark icon. Turn on **Cost estimates** to see a rough price in
  their tooltip.
- API keys are stored in Windows Credential Manager, never in a file. Settings never shows a
  saved key again.

## Privacy

**RavensKeep transcribes everyone it hears.** The person running it must tell everyone at the
table that they're being transcribed, and follow the recording laws where each of them lives.

What stays on your PC:

- Audio and transcription. whisper.cpp runs locally, and no audio is ever sent anywhere.
- Recordings, made only while **Record this session** is ticked (it's off by default).
- Discord speaker names, read from the Discord app on your PC. No bot joins the call.
- Your API keys, in Windows Credential Manager.
- PDFs you import. Their text is read on your PC, and only the text you then import is sent.

What goes to your AI provider, only when you've picked one:

| Job | Sends |
|---|---|
| Suggestions | The last few minutes of transcript with speaker names, and excerpts from your notes |
| Writing | The session's transcript, for recaps, memory, notes updates and illustrated stories. For **Update from notes…**, the entry, the entries linked to it and the recap passages that name it. For **Import from a source…**, the text you import and the entries it names |
| Ask | Your question, earlier turns of the chat, recent recaps and excerpts from your notes |
| Pictures | Descriptions of the scene or entry, and Compendium pictures with their descriptions as reference |
| Describe pictures with | One Compendium picture at a time, with nothing else from your notes |

With every job set to **Disabled** (the default), nothing is sent. Ollama stays on your
network. Anthropic, OpenRouter and the Claude CLI send data to that company, under its own
terms and policies. In a player's campaign, the Raven never reads your entries' secrets.

Apart from the AI, RavensKeep goes online only to check this page for a new version when it
starts, to download the speech model (from Hugging Face) and whisper.cpp (from GitHub), and to
sign in to Discord if you turn on speaker names.

## Your data

Everything lives in `%APPDATA%\RavensKeep`: settings, campaigns, worlds, transcripts, recaps
and notes, as plain Markdown, TOML and JSON files.

**Settings › Your data** lets you:

- export a session's transcript as text, Word or PDF;
- open the data or exports folder;
- **Back up…** everything to one file, and **Restore from backup…** on this PC or a new one;
- **Export diagnostics…** to save a zip of logs for a bug report, where you choose what goes
  in.

An older version of RavensKeep won't open data saved by a newer one, so it can't overwrite
anything it doesn't understand.

## Keyboard shortcuts

| Keys | Does |
|---|---|
| **Ctrl+Shift+Enter** | Start the session |
| **Ctrl+Shift+N** | Open the session notepad |
| **Ctrl+Enter** | Check in: ask the Raven for an idea now |
| **/** | Search Notes |
| **Alt+←** / **Alt+→** | Back and forward through the entries you've opened |
| **Ctrl+S** / **Esc** | Save or cancel in any editor |
| **Ctrl+K** | Link the selected text to an entry, in the notes editor |
| **[[** | Pick an entry to link to, in the notes editor |

## Updates, problems and feedback

- RavensKeep checks for a new version when it starts, and tells you when there is one. Every
  release's changes are on the [releases page](https://github.com/ravenskeep-app/releases/releases).
- Found a bug or have an idea? Use **Report a problem on GitHub** in the app, which fills in
  your version and system for you, or
  [open an issue](https://github.com/ravenskeep-app/releases/issues/new) here. Attaching an
  **Export diagnostics…** zip helps.

---

RavensKeep is an independent product. It isn't affiliated with, endorsed or sponsored by any
game publisher, platform or AI provider it mentions, including Wizards of the Coast, Paizo,
Discord, Anthropic or OpenAI. All trademarks belong to their owners.
