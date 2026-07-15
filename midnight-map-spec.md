# THE MIDNIGHT MAP — Build Spec (saved reference)

## Passwords (normalize: uppercase, trim, strip internal spaces + punctuation)
1 Garden Halls: WREN (tutor)
2 Russell Square: EIGHT (riddle -> next location: 8 museum witnesses / letters of MIDNIGHT)
3 British Museum: MIDNIGHT (letters M-I-D-N-I-G-H-T from DEMOTIC/KING/PEDIMENT/ANCESTOR/NIGERIA/GILDED/HUMPS/TURQUOISE)
4 Seven Dials: RED (riddle -> Chinatown lanterns)
5 Chinatown: SHAKESPEARE (tutor; points to Leicester Square)
6 Leicester Square: LIONS (tutor; points to Trafalgar Square)
7 Trafalgar Square: ARCH (riddle -> Admiralty Arch)
8 Admiralty Arch/The Mall: PARK (riddle -> St James's Park)
9 St James's Park: PROMISE (tutor)
10 Victoria Memorial: DEDUCTION (riddle -> Final Deduction)
Final: OLIVERMARCH / OLIVER MARCH
NOTE: observation answers (fountain, six, four, The Mall, Victoria, Taiwan) are recorded in tasks but are NOT passwords; each obs level shows a forward-pointing "Cartographer's Lock" riddle.

## Story locks
- Thief = Oliver March = The Cartographer (never revealed early)
- Motive = protect the London Promise (Ada Wren's 1897 capsule of children's messages) from a private collector
- Glass eye = genuine map component (weakens Reed evidence)
- Chinatown receipt = PLANTED against Mara
- Mara's edited video = lie unrelated to theft; alibi confirmed at Leicester Square
- Leaf vs Sofia = inconclusive (common leaf)
- 1605/Guy Fawkes = misdirection lesson only
- Oliver's contradiction revealed gradually: Seven Dials (no mechanical clock) -> Mall surveillance (broken watch 11:05 worn after theft)

## Final deduction (3 stages)
1. Suspect: OLIVER MARCH
2. Motive: To protect the London Promise
3. Verdict: Map returned, Promise opened publicly

## Systems required
- Team setup: name, 3-8 players, roles (Navigator, Clue Reader, Photographer, Video Director, English Captain, Evidence Recorder, Timekeeper, Detective Chief) + Randomise Roles, tutor name
- Opening cinematic: 1897 Ada Wren story, empty-case evidence list, Cartographer message, CASE 1897 OPENED
- 10 locked sequential levels + final deduction; locked nodes = silhouettes/question marks; future names hidden
- Password rules: case/space/punctuation-insensitive; attempt 1 = generic msg, attempt 2 = non-spoiler hint, attempt 3 = tutor assist; never auto-reveal
- Tutor Mode: 4-digit PIN at first launch; Approve Mission (auto-enter or private password card), view answers/tasks/media, manual unlock, reset level/game (PIN + confirm), change team/roles, disable task, backup tasks (recorded), export progress summary, sound/accessibility control; no spoilers on student screen
- Camera/media: Take Photo / Record Video / Upload Evidence / Retake / Delete / Save; previews; local-only storage (IndexedDB); privacy notice; fallback: upload -> tutor manual approval
- All level tasks exactly per spec (L1 video statements + hidden symbol; L2 fountain/preposition photo/3 directions/chant; L3 eight-object museum quest w/ any-order slots, riddles, room numbers, letter extraction, pose photo, 20s report, Object Temporarily Unavailable backup; L4 six sundials/interviews/confused guide/7-pose photo; L5 six photo slots/SOHO+QING DYNASTY+TAIWAN questions/English challenge checkboxes/ad video/recommendation; L6 character hunt/pose/3 interviews+vote/song/Shakespeare line/trailer; L7 four lions/lion photo/announcement/2 interviews/news report w/ 4 required words + 1605 Gunpowder misdirection reveal; L8 The Mall/march/group photo/suspect predictions + watch surveillance; L9 agent exchange/nature doc/2 interview questions/royal photo/observation notes + Ada's diary & London Promise reveal; L10 Victoria observation/3 final photos + four suspect statements & responses)
- Notebook tabs: Current Mission / Suspects / Evidence / Passwords Found / Interviews / Museum Objects / Ada's Diary / London Map / Team Media
- Suspect board: portrait, motive, statement, evidence for/against, gradual suspicion meter (Oliver not obviously highest early)
- Evidence cards: broken watch, theatre mask, dried leaf, glass eye, receipt, 1605 page, surveillance photo, edited video, Ada's diary, London Promise; labels VERIFIED/UNVERIFIED/PLANTED/MISLEADING/IMPORTANT/EXPLAINED
- Top-down pixel London route map, animated avatar travel, landmark art per node, completion stars
- Original generated chiptune audio (WebAudio), mute button, no autoplay
- Accessibility: large text, dyslexia-friendly font, high contrast, reduced motion, captions, screen-reader labels, keyboard nav, colour-independent status icons, no-flash option
- Safety screen before first outdoor task + interview etiquette panel with "We understand" button
- Save: localStorage + IndexedDB; autosave everything; Continue / New / Export / Import; survives refresh
- Error handling: friendly Wren messages, no stack traces
- Ranks: London Observer / Clue Tracker / Evidence Expert / Master Cartographer / Guardian of the Promise (task/participation-based, not speed)
- Ending: Cartographer->Oliver animated reveal, full final message, 5 London Promise children's messages, Ada's closing message, CASE CLOSED + full stats (photos, videos, interviews, wrong attempts, evidence, rank)

## Delivery
Complete playable self-contained browser game (all 10 levels + final deduction), no placeholders or "add later" comments, no external DB/paid APIs/accounts/server, responsive (phone/tablet/laptop), touch+keyboard+mouse, original pixel art only (no Pokemon assets), explain tutor access + saving + browser limitations, everything finished and tested per section 33.
