---
name: ux-writing
description: Rules for the words people read in the app - titles, buttons, descriptions, confirmations, errors, notifications. Use BEFORE writing or changing any user-facing text, and when a text is unclear, too long, or sounds like AI.
---
 
# UX writing: text on the app's screens
 
Goal: the user reads the screen once, understands what will happen, and acts. The text passes information. It does not chat.
 
## Rules
 
1. **One idea per sentence.** Simple means a simple idea, not a short sentence. Write full sentences of normal length.
   No three-word fragments and no chains of commas.
2. **Start from a clear verb** that names the real action: *Compress, Move, Delete, Restore, Review, Choose*.
3. **Use the word people use.** *Compress*, not *make smaller*.
4. **State information, so the user can act on it.** No question-and-answer text.
5. **Ask a question only when the app needs a decision**, such as confirming a permanent delete. The buttons answer it
   with the action: *Delete originals* / *Cancel*, not *Yes* / *No*.
6. **It is an app, not a group chat.** No chatty phrasing, jokes, slogans or filler.
7. **Say what happens to the user's files**: where they go, for how long, if they can be restored, and when storage is
   really freed. Never write *freed* while the files are still in Trash.
8. **One name for one thing** on every screen of a flow. Take it from the project's glossary (see the
   `project-glossary` skill). If the name is missing there, propose it before you write the screen.
9. **A button says what it does.** Add the number of files when it helps: *Move 65 originals to Trash*.
10. **An error says what happened and what state the files are in.** Then give the action, if there is one.
 
Remove any sentence the user can do without.
 
## Examples (from a photo cleaning app, replace with your own)
 
| Rejected | Approved | Why |
|---|---|---|
| Your originals | Choose what happens to the original videos | A label without a verb says nothing |
| Replace one by one · Deleted for good, no undo | **Delete the originals permanently** · This frees up storage immediately. You cannot restore deleted videos. | Fragments; the title hid that files are deleted |
| Keep in Trash · 30 days to undo | **Move the originals to Trash** · You can restore them for 30 days. They use storage until Trash is emptied. | Says what happens and what it costs |
| What to do with the big ones after? | Choose what happens to the original videos | Chatty, and a question where information is enough |
| Take a look before the big ones go | Review the compressed videos | Chatty; no clear action |
| We make a smaller copy of each video. Then the big one can go. | Compressing your 68 largest videos will save about 2.6 GB. This takes about 6 minutes. | Explains the machine instead of the result |
| ×3 Couldn't make it smaller | 3 videos could not be compressed. The originals were not changed. | Says the files are safe |
| Delete 68 originals for good? | Delete the original videos permanently? | A real decision, so a question is right |
 
## Steps
 
1. Write down the facts: what the action does, where files go, what can be undone, what it costs. Check them in the code.
2. List the flow's nouns and verbs, one name each. Check the glossary, then the texts already in the app.
3. Write all screens of the flow together, in order, then read them as someone who has never seen the app.
4. Check every line against the rules. Read it aloud: if it sounds like a slogan, a chat or a list of fragments, rewrite it.
5. **Show the user every new or changed text and wait for approval** before it is final. Show it per screen (title, body,
   buttons). Say which numbers are examples.
6. After approval, translate the meaning into the app's other languages, in the same plain style, with every plural form
   the language needs. Tell the user that translations need a native read.
7. Look at the screens in every language and with large text: nothing cut off or overlapping.
 
When the user corrects a text, fix the same problem on every screen of the flow. If the correction is a general rule, add
it here.
 
