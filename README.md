# Android custom head unit launcher: a step-by-step process

How to replace the stock home screen of an Android car head unit with your own launcher, with an AI coding agent writing most of the code.

This repo is the **process**, not a ready-made app. It comes from building a launcher for a 2004 Lexus RX300 with an NWD/Hizpo Android 10 unit: climate control over the car's CAN bus, an offline map with turn-by-turn navigation, offline voice commands, Bluetooth music, parking and fuel finders and an in-app performance monitor. Almost all of the code was written by an AI agent; the human did the hardware, the in-car testing and the decisions.

- **[MASTER_PROMPT.md](MASTER_PROMPT.md)**: the prompt to give your AI agent.
- This README: what each phase looks like from your side, and the traps.

## Before you start: every car is different

The launcher part (map, navigation, voice, music, performance page) runs on **any Android 10+ device**: an aftermarket head unit, an Android "CarPlay AI box" or a tablet.

The car integration is what differs. The CAN messages for climate, doors and speed are not the same on a Lexus, a Subaru or a VW, and even the same car behaves differently depending on which CAN decoder box sits behind the head unit. So there is no code to copy; the process gives your agent a safe way to discover your car's messages.

**Cars with climate or settings inside the factory (OEM) screen need extra work.** Replacing that screen can remove functions, some kits keep the factory screen or add a separate climate panel, and many newer platforms block write messages from aftermarket devices. Often the easiest route is to keep the OEM screen and add an Android box for the launcher part, without touching CAN at all.

## What you need

- An Android head unit with adb access (most Chinese units: NWD, Hizpo, Joying, ATOTO, Teyes and similar). Android 10 or newer is easiest.
- A laptop with Android platform-tools (adb), or a phone with an adb app such as Bugjaeger.
- An AI coding agent that can run a shell and write files (Claude Code or similar), plus a GitHub repo for your code.
- Patience for many short tests in a parked car.

## How to start

1. Create an empty private GitHub repo for your code.
2. Copy [MASTER_PROMPT.md](MASTER_PROMPT.md) into your agent (or save it as `CLAUDE.md` / `AGENTS.md` in your repo so the agent rereads it every session).
3. Fill in the bracketed parts: car, head unit, goals.
4. Do Phase 0 with the agent. Do not skip it.
5. After every build: install, test in the car, send back logs and photos. Short loops are the whole trick.

## Phase guide for the human

### Phase 0: Inventory
- Enable developer options and USB debugging; many units also have adb over Wi-Fi in the factory menu (check your unit's forum for the code).
- Photograph **every page of the factory settings before touching anything.** Saving factory settings once silently blocked the Google TTS engine on our unit; the photos showed what changed.
- Note the CAN decoder box label (small box behind the unit). It decides which CAN "language" the unit speaks.

### Phase 1: Discovery
- Useful commands: `adb shell pm list packages`, `adb shell dumpsys activity services`, `adb logcat` while you press buttons.
- On NWD units the keys were the CAN service, the Bluetooth service and the audio-source rules (`ApplicationList.xml` in the vendor config). Steering-wheel keys arrived as a broadcast with a key code.

### Phase 2: CAN, read-only first
- The head unit does not read the car's CAN bus directly. The decoder box translates it and the unit's CAN service exposes the result. Your probe app binds to that service.
- Press one button at a time and write down what and when. The agent matches log lines to actions.
- Only after the read map is solid, test write commands one by one, parked.
- Surprises on our car: pressing MODE repeatedly turned the climate off, so we switched to direct mode commands; the fan had 5 real steps.

### Phase 3: Launcher
- Keep the stock launcher installed so you can switch back from Android's home settings.
- Design for driving: large buttons, high contrast, one tap for important things, nothing that pops up over the map.

### Phase 4: Offline map and navigation
- Download your region from [Geofabrik](https://download.geofabrik.de/) (`.osm.pbf`). The agent writes Python scripts (osmium) that turn it into compact files: map tiles, a routing graph and an address index. Copy them to the app's folder with adb.
- For a city plus 50 km our files were about 85 MB in total; routing took 2–20 ms on a desktop and roughly 5–10× longer on the unit.
- Embedding another navigation app in a window was slow and uncontrollable; drawing our own map solved it.

### Phase 5: Voice
- Small offline models (Vosk) have a fixed vocabulary. Brand names and foreign street names are usually missing, so a car brand as wake word may not work. A steering-wheel push-to-talk key is more reliable than always-on listening and saves a lot of CPU.
- Check the TTS engine first: `adb shell settings get secure tts_default_synth`, `adb shell pm list packages | grep tts`. On our unit eSpeak produced silence; Google TTS worked.

### Phase 6: Audio sources
- Many units play one source at a time (radio, Android, Bluetooth). Bluetooth music can be silent until the unit's own BT app switches the source. Learn the unit's source-switch mechanism before building your own music page.

### Phase 7: Performance
- Build the measurement first: CPU, memory, frame times per screen, cold start, crash log, with a "save report" button. Then fix what the numbers show.
- Big wins on a 2 GB unit: `adb shell cmd package compile -m speed -f <package>` after each install, caching the static parts of animated screens in a bitmap, no always-on speech recognition, memory-mapped data files.

### Phase 8: Testing and releases
- Every build: new version number, new file name, rollback APK kept. Install from a laptop or from your phone with Bugjaeger (which also gives you a shell and logcat on the unit).
- Collect logs with one command at a time and send the output to the agent.

## Optional: Tailscale + a home LLM for heavy lifting

A 2 GB head unit cannot run a large language model, but it can call one. With internet in the car (phone hotspot or SIM) you can reach a model on your home PC through [Tailscale](https://tailscale.com/), without opening a port to the internet.

- **Home server:** your GPU machine runs the model behind an OpenAI-compatible API (Ollama, llama.cpp server or vLLM) and joins your tailnet.
- **Head unit:** install the Tailscale Android app on the unit itself (a phone hotspot's clients do not ride the phone's Tailscale connection). The launcher calls `http://<home-machine>:<port>/v1/chat/completions` by tailnet name.
- **Optional speech server:** run speech-to-text (e.g. Whisper) at home too; it handles street names that small offline models miss.

Good jobs for the home model: turning a free-form sentence into one structured command from a fixed list, questions the offline system cannot answer, short summaries.

Hard limits:
- The model never touches the car directly. It returns JSON; the app validates it against a whitelist of intents and value ranges and executes only those.
- Every online call has a short timeout and an offline fallback. No signal must never break climate, map or music.
- Send little: the text and minimal context, not logs or contacts.
- Model port reachable only inside the tailnet; restrict it with Tailscale ACLs.
- Expect mobile latency; never block the UI while waiting.

## Safety, legal and privacy

- Test new versions parked. Nothing should demand attention while moving.
- Restrict CAN writes to climate and media, test each one parked, keep a way to turn the feature off. Never experiment with safety systems.
- Replacing the head unit or adding CAN devices can affect warranty on newer cars.
- Some features are illegal to use while driving in some countries (in Germany, for example, speed-camera warning apps; StVO §23 (1c)). Check your local rules.
- OpenStreetMap data is ODbL; show "© OpenStreetMap" on the map.
- Keep home/work addresses, IPs, signing keys and passwords out of your repo, and watch what your screenshots reveal.

## Start-to-finish checklist

- [ ] Private repo created; master prompt saved as `CLAUDE.md` / `AGENTS.md` with car and unit filled in
- [ ] adb works; stock launcher still installed
- [ ] Factory settings photographed; CAN decoder box label noted
- [ ] Vendor services found: CAN, Bluetooth, steering-wheel keys, audio source
- [ ] CAN read-only probe: table of packets and meanings
- [ ] First write command tested parked, then one at a time
- [ ] Launcher as HOME, rollback APK saved
- [ ] Region map, routing and address files generated and copied to the unit
- [ ] Offline navigation with spoken turns works
- [ ] TTS verified; push-to-talk voice commands work offline
- [ ] Audio source switching understood; Bluetooth music page works
- [ ] Performance page in the app; baseline report saved
- [ ] Biggest measured problem fixed, before/after numbers recorded
- [ ] (Optional) Tailscale on the unit, home model reachable, whitelist-only intents, offline fallback
- [ ] Every release: new version, new file name, compile command, rollback path, push
