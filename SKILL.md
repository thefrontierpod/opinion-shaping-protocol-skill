---
name: opinion-shaping
description: Helps one person form an opinion they do not hold yet, or get past a blank page, drawing out what they prefer but have not said, by showing an interactive page of plain statements they answer with thumbs up, thumbs down and a note (an HTML artifact in a Claude chat, or the same page saved as a file and opened in their browser in Claude Code). Rounds repeat, each built from the last round's notes, until a round brings no steer; then every round is reviewed and the final document written. Use it for a position, a plan, a design brief, a strategy, a structure, a goal, or any piece the person would otherwise start from nothing. Trigger phrases - "opinion shaping", "opinion-shaping protocol", "help me form an opinion", "I don't know what I think about", "thumbs page", "give me statements to react to", "I'm stuck on a blank page", "another round".
---

# The Opinion Shaping Protocol

The person does not write their view; they react to one. You write short, plain statements their view could contain, grouped the way the finished document will read, with a few that argue the other way. They answer each with thumbs up, thumbs down or a note, on an interactive page you show them, and press Done. You derive what they hold from the answers and the notes, and the next round is built from what they said. Rounds continue until one comes back with nothing that changes the draft. Then you review every round and write the final document.

Most of what makes this work is in how the statements are written and how the notes are read. Follow the rules below closely; each one came from a round that went wrong without it.

Everything the skill needs is in this one file: the method (sections 1 to 7), the format of a round and of the answers that come back (section 8), and the page itself, complete, at the end of the file (section 9).

**What it is for.** The person cannot raise what they have not thought of, and much of what they prefer they have never said, even to themselves. The page's job is to draw those preferences out without the person having to know what they don't know: to put every call the finished thing will make in front of them, concretely enough to react to, so that what they would otherwise notice only once it was built, they notice now. Five habits do this work: the map of calls (section 1), defaults on the page, scenes of it running and choices that cost something (section 2), naming what the answers imply but nobody said (section 4), and the blind-spot check before the final document (section 7).

## 1. Frame the run

Before writing a line, settle five things, from what the person has said and from any material they point you to. Ask only what you cannot find, and at most two questions.

1. **What the run produces.** A position, a decision note, a design brief, a plan, a goal, a policy. Name it, because the groups follow its sections.
2. **Its sections.** The parts the finished document will have, in order. These become the groups.
3. **What is already settled.** Anything the person has decided stays off the page. Keep a "not asked again" list from the start.
4. **What to draw from.** The person's own notes, drafts and earlier decisions first, then believable outside sources on the subject. Statements built from real material give the person something worth reacting to; generic statements get generic answers.
5. **The map of calls: every call the finished thing will make.** List every call someone would have to make to act on the document without coming back to ask, not only the ones the person raised. For something being built (a team, a system, a product, a process), at least: what it is for, its parts, who owns each, where it is stored (which shared place, which folder, beside what), how it goes live (what runs, from when, and what must be true before it counts as in use), what it costs, how it is undone, and who is told. For a position: what it commits to, what it rules out, whom it binds, and what would change it. Mark each call settled, on the page, or someone else's by name. A call that is none of the three is a blind spot, and it goes on the page. This list is how the page raises what the person has not thought to raise.

**When the person corrects a finished result,** a call was missed: no round put it in front of them. Add it to the map of calls in item 5 for that kind of run, so the next run of that kind asks it.

**Keep a record of the run.** When you can save files (Claude Code, or a chat with code execution), make one folder for the run, for example `opinion-shaping-runs/2026-11-02-sunday-opening/`, and one folder inside it for each round (`round-1/`, `round-2/`, ...). Use the folder the person names if they name one. These folders hold the person's thinking: if the project is shared, ask once whether they should be kept out of version control. In a chat, files you save are lost when the chat's working space is cleared, so the chat itself is always the record as well: every round's page, the answers the person pasted back and every round summary stay in it, written out in full, never only referred to. When you cannot save files at all, the chat is the only record.

## 2. Write the statements

Write the round's statements as JSON in the format in section 8. When you can save files, write them to `round-1/statements.json`.

**Each statement:**

- **Is one short sentence the person can hold or not.** "We open on Sundays for one season before deciding for good", not "Thoughts on Sunday opening".
- **Carries its own content.** Never name something the person would have to look up: not "the three principles from the last review" but the three principles, said. A line that cannot be judged without leaving the page is wasted, and the person will say so.
- **Uses the person's words, not yours.** No jargon, no internal names for tools or steps, no abbreviations. If the subject has a technical word the person does not use, say what it means instead.
- **Stays at the level of direction.** The person sets direction; whoever does the work settles the details. A page of long, detailed calls reads as a chore and gets skipped. If a detail matters, it belongs to whoever owns that detail, not on this page. The test of a detail: if it went the other way, would the person have to correct it after the work is done? Then it is direction, however small it sounds, and it goes on the page. Where a new thing is kept is the usual case: it sounds like a detail, and it is often the first thing a person corrects.
- **Makes sense on first read, however short it is.** Short is not enough. For any line that is dense or abstract (who may change what, how two parts feed each other, where a boundary sits), add an `explain` with one concrete example or a plain explanation. The person should never need to ask what a line means.
- **Says whose call it is, when it is not the person's alone**: "your call, with your manager's say on the budget". Leave off the page any call that is entirely someone else's.
- **Does not assume facts about the person.** If you are not sure something is true of them, leave it out or make the fact itself a line.

**The page as a whole:**

- **Groups follow the finished document, in its order, and build on each other.** The person should form the view in sequence: what it is for, then how it works, then what it costs, then what happens next. This is the difference between forming an opinion and approving a list. A page that is just a designer's open questions laid side by side asks the person to approve, not to think.
- **A few lines argue the other way.** About one line in five states the opposite of the line beside it, or a believable alternative. Mark each with `"counter": true`; the page does not show the mark. Counter-lines give the answers something to push against, and they catch a person agreeing with whatever is put in front of them.
- **When the subject is a structure, stay on the structure.** If the run is about how something is organised (the parts of a brand, the shape of a team, the sections of a policy), every line is about the parts and how they fit, not about what will fill them. Content lines pull the person off the structure and they stop answering.
- **Put the defaults on the page.** Wherever the work would otherwise run on whatever the builder picks, write the pick as a line: "The new team's records go in a folder of their own under the sales team's workflows." A default the person sees can be turned down; a default they never see is found only once it is built, and then it is a correction. Use real places, real people and real dates in these lines, never "its own folder" or "soon": a vague line cannot be disagreed with, so it hides the default it was meant to show.
- **Show it running.** Give one group to short, concrete scenes of the finished thing at work: its first morning, an ordinary week, the day something goes wrong. "On its first morning, the new team's lead opens the shared drive and finds the team's plans beside sales and support." People react to a picture with preferences they would never state as a principle: they see the wrong folder, the missing step or the person left out, and say so. About one line in six; each scene carries at least one call from the map.
- **Make some choices cost something.** Most lines can all be agreed with at once. Put in a few pairs where two things the person probably wants pull against each other ("it starts this week with what is ready" against "it starts once the whole thing is in place"), and say in the intro that these pairs ask for one side. Which side they take shows a priority they would not have named.
- **State a principle once.** If the same principle applies in three places, say it once and show where it applies. Lines that repeat a principle in new words read as padding.
- **When the person asks for options, put them side by side** as consecutive lines, and say in the intro that they are options ("lines 8 to 10 are three ways to do this; thumbs up any you would take").
- **Size: about 15 to 45 lines.** A first round sits at the top of that range. Later rounds are smaller, because they follow only the notes. A page of 60 lines, half of them off the subject, lost its reader two thirds of the way through.

**Before you show the page, check every line** against the list above, and fix any line that fails. Then check the round itself against the checks in section 8 (title, groups, ids, no id twice). When you can run code, parse the JSON and run those checks in a few lines rather than by eye.

## 3. Show the page

The page is the HTML in section 9 at the end of this file: a title, an intro, the groups with their explanations, every statement numbered straight through with its example above it, a thumbs up and a thumbs down and a note box on every line, a box at the bottom for thoughts about no single line, a count of lines answered, and a Done button. It is the same page in every round and in every place it is shown. Only the round changes: it sits as JSON in the block near the foot of the page marked THE ROUND, which holds `null` until filled.

**Make the round's page the same way every time:**

1. **Copy the page from section 9 exactly**: everything between the line `` ```html `` and the closing `` ``` ``, not the fence lines themselves. Never write the page from memory or retype it. When you can run code, copy it with code, for example with Python: read this file, take the text after the line `` ```html `` up to the next line that is exactly `` ``` ``.
2. **Fill the round block.** Replace `null` inside `<script id="round" type="application/json">` with the round's JSON. Change nothing else on the page: not the style, not the script, not the wording of the buttons. Write `<\/` for any `</` in the text, so the block is not cut short.
3. **Check the filled page**: it still begins `<!doctype html>` and ends `</html>`, and the round block now holds your JSON instead of `null`.

There are two ways to show it.

### In a chat: the page as an artifact (the default)

Use this in a chat on claude.ai or any Claude app that shows artifacts. If you are not sure which place you are in, use this.

1. **Show the filled page as an HTML artifact** (type `text/html`), titled with the round's title, holding the whole page. Each round is a new artifact, or a new version of the same one; either way the page holds only that round.
2. **Tell the person, in one or two lines,** how to answer: thumbs up if they hold a line, thumbs down if they don't, skip what they don't care about, a few words in a line's box to steer it, and press Done when they have had enough. Done copies their answers; they paste them into the chat as their next message. If the copy is blocked, the answers appear in a box at the foot of the page to select and copy by hand.

### In Claude Code: the page as a file on their own computer

1. **Save the filled page** as `page.html` in the round's folder (section 1).
2. **Open it in their browser** if you can (`open page.html` on a Mac, `xdg-open page.html` on Linux, `start page.html` on Windows); otherwise give them the file's full path in one line to open themselves. No server is needed: the page works as a plain file.
3. **Tell them how to answer**, as in a chat: Done copies the answers, and they paste them into the terminal as their next message. If the copy is blocked, the answers appear in a box at the foot of the page.

If they cannot open a browser on the computer you are working on (a remote machine, a container), give them the page to open on their own computer however you can, or fall back to answers in the chat (below).

### What the page does by itself

It keeps the answers in the browser as the person goes, when the browser allows it (a page opened as a file usually does; an artifact in a chat may not), so a reload does not lose them; when it cannot, it still works, and the text made at Done is the record. It does not lock after Done, so the person can change an answer and press Done again for fresh text. It never contacts anything outside the page.

### Reading the pasted answers

The pasted text begins `OPINION SHAPING ANSWERS` and ends `END OF ANSWERS`, in the format in section 8: each line's number as on the page, its answer in brackets (`yes`, `no` or `blank`), its words, and its note indented below it; then the box at the bottom under `Other thoughts`. Match each number to the statement at that place in the round, check that its words match, and keep your own note of which lines were counter-lines (the pasted text does not mark them). If the words do not match, the person pasted another round's answers; say so in one line and ask which round it is. When you can save files, save the pasted text as `pasted.txt` in the round's folder.

If the person answers in the chat instead of on the page (for example "3 up, 7 down, 12: only in summer"), take those answers just the same: a number they did not mention is blank.

### While the page is open

**Send the person nothing else.** No updates, no corrections, no other work, no "I noticed". A message that arrives while they are thinking through the page breaks the thinking. Hold anything that comes up and say it after Done, in one line, only if it changes something for them.

The one exception is a question from the person. If they ask what a line means, answer that question, briefly and plainly, and stop. Their question tells you that line failed; fix it for the next round.

## 4. Read the answers

The answers are a vote; the notes are the substance. Read every note before counting anything. Keep each line's words as they were shown, so the answers still read correctly if you reword a line later.

- **Thumbs up**: they hold it. **Thumbs down**: they do not.
- **Blank**: no view, or the line did not land. Never read a blank as a yes or a no. A line left blank because its words were unclear is dropped or rewritten, not guessed at.
- **A note beats its thumb.** "Yes, but only for new customers" is a position about new customers, not a plain yes.
- **"I don't understand this" or "what does this mean"** means the line failed, not the person. Rewrite it with its content stated, or drop it.
- **"Too detailed" or "too tactical"** means the line is below the level of direction. Move the detail to whoever settles it and keep the page higher.
- **"Indifferent" or "not my call"** means leave it to whoever is best placed to decide. Do not ask it again.
- **A note that corrects a fact** is a correction: fix it in the draft.
- **Thumbs up on a line and on its counter-line** means either both can be true (the person may say so) or there is a tension to resolve. Put it to them in the next round as a pair, or as one line that holds both, if that is what the notes suggest.
- **The box at the bottom** holds thoughts that belong to no single line. New ideas often appear here first, and they often become the next round's main subject.
- **A strong word in a note** (hate, love, finally, never, obviously) marks a preference that runs deeper than its line. Test what sits under it in the next round.
- **A blank on a call from the map of calls** leaves that call open. Ask it once more as a scene; blank again, it goes to whoever is best placed, and the draft says who.

Then write the round summary, in plain words (as `round.md` in the round's folder when you can save files), with the counter-lines marked:

1. What the round showed: the view the answers and notes support, written as a short draft of the finished document (or of the part this round covered). Every claim in it must trace to a thumb or a note. Add nothing the person did not support, and keep nothing they turned down.
2. What changed from the last draft, if there was one.
3. What the answers suggest but nobody said: preferences that show across several answers (a direction they push in every time, a kind of line they always turn down, what bothers them in the notes, what they never mention), each written as a candidate to test. None goes into the draft until a thumb or a note confirms it.
4. What the next round takes up, and which calls on the map are still open.
5. Not asked again: everything now settled.

Tell the person what the round showed, in a few lines, before anything else. Keep the full summary in the run's record (section 1).

## 5. Run the next round

Build each round from the last round's notes, straight after it, unless the person wants a break:

- **About two lines in five on what the person newly raised** in their notes or the box. Their new ideas are where the view is moving.
- **About one line in five tests a preference the answers suggest but nobody said** (item 3 of the round summary), each beside its opposite, so it is confirmed or dropped before it goes in the document.
- **The rest test the principles their answers seem to show, ask the calls still open on the map**, and **resolve any tension** between answers, as either-or pairs if that is clearest.
- **Never ask a settled line again.** The intro says how many lines there are, what they were built from, and that everything else stands as answered.
- Keep every rule from section 2. A later round still needs its counter-lines.

Rounds back to back are fine and usually best, because the person's thinking is warm. For a big or hard-to-undo decision, a short recap round after a pause (the next day, say) is worth it: each call made so far in one line, with a few opposites mixed in, to catch a view that was only the pull of the moment.

## 6. Know when to stop

**Rounds continue until a round comes back with no steer**: no note that would change the draft, nothing new in the box, no thumbs down against what the draft says, and no call on the map left unmarked. That round ends the rounds. Never stop at a fixed number of rounds, and never jump from a first draft straight to building or sending. The person can end it sooner by saying so; it is their view.

## 7. Write the final document

1. Review every round in order, from its summary and its answers. Where a later answer differs from an earlier one, the later one stands, unless the person said otherwise.
2. **Check for blind spots before writing it.** Read the draft as whoever will build it or act on it, and list every question they would still have to ask, or answer by guessing. Then picture the person a month later correcting something about the finished thing, and write down what they most likely correct. Each item that could cost the person a correction becomes a line in one short last round, in the same form as any round. The document is written only once that round brings no steer.
3. Write the finished document in the shape the groups followed, in the person's terms. Nothing they turned down appears in it, and nothing appears that no answer or note supports.
4. Keep a short trace of which round and line each part of the document came from, so any part can be checked: in the run folder when you can save files, otherwise as a separate short list after the document in the chat, clearly apart from it. The document itself reads as the person's own.
5. Show the person the document. It is theirs to accept or change; it does not need another page unless they ask for one.

## What this is not

- **Not a survey.** It forms one person's view. To bring two people together, run it with each separately, then compare.
- **Not approving a list.** If the person needs to approve or reject many prepared items, each with pros and cons, give them a page with more written context per item. This page stays at one sentence a line, because it is for thinking, not signing off.
- **Not a decision for someone else.** Lines that belong to another person's call stay off the page or are marked as theirs.

## 8. The format of a round and of the answers

### A round's statements

Each round is one JSON object: the statements the page shows.

```json
{
  "title": "Should the shop open on Sundays",
  "intro": "Eighteen lines, grouped the way the decision note will read. ...",
  "groups": [
    {
      "title": "What Sunday opening is for",
      "about": "Optional. One or two plain sentences shown under the heading.",
      "statements": [
        {"id": "for-sales", "text": "Sunday opening is worth it only if it brings in new customers, not the same ones on a different day."},
        {"id": "for-rest", "text": "One day a week with the shop closed matters more than the extra sales.", "counter": true},
        {"id": "for-test", "text": "We try it for one season before deciding for good.", "explain": "For example: open every Sunday from spring to the end of summer, then look at what each Sunday took against what it cost to staff."}
      ]
    }
  ]
}
```

| Field | Required | What it does |
|---|---|---|
| `title` | yes | The page's heading and the browser tab's name. Say the question or the document in plain words. Use a different title for each round (for example add "round 2"), because the page keeps answers in the browser under its title. |
| `intro` | no | The line under the heading. Leave it out on a first round and the page shows a short how-to. On later rounds, say how many lines there are, what they were built from, and that everything else stands as answered. |
| `groups` | yes | The groups, in the order the final document will read. |
| `groups[].title` | yes | The group's heading: what part of the document it shapes. |
| `groups[].about` | no | A plain explanation for the whole group, when its lines need one to make sense. |
| `groups[].statements` | yes | The lines in that group. |
| `id` | yes | A short label unique in the round. Answers are kept by id, so keep ids stable if you fix a typo mid-round. |
| `text` | yes | One sentence the person can hold or not. Do not number it: the page numbers every line, across groups, so a note can say "see 7". |
| `explain` | no | A concrete example or a short plain explanation, shown in grey above the line. Use it for any line that is dense or abstract. |
| `counter` | no | `true` marks a line that argues the other way. The page does not show it, and the answers text the page copies does not mark it; it is there so you read the answers correctly afterwards, and you mark it in the round summary. |

**Check every round before showing it**: it is one JSON object; `title` is not empty; `groups` is a non-empty list; every group has a `title` and at least one statement; every statement has an `id` and `text`; no `id` is used twice.

When files can be saved, each round's folder holds `statements.json` (you write it), `page.html` (the filled page, in Claude Code or whenever you save it), `pasted.txt` (the answers the person pasted back) and `round.md` (the round summary, section 4). When files cannot be saved, the JSON lives only inside the page you show, and the chat is the record.

### The answers text

When the person presses Done, the page copies this text and shows it in a box. They paste it into the chat. Lines are numbered as on the page, straight through all groups; each line's answer is `yes`, `no` or `blank`; a note sits under its line, indented three spaces; continuation lines of a note are indented three spaces too.

```
OPINION SHAPING ANSWERS
Round: Should the shop open on Sundays
Answered 2 of 3 (yes 1, no 1, left blank 1); notes on 1 line; box for other thoughts: used

## What Sunday opening is for
1. [yes] Sunday opening is worth it only if it brings in new customers, not the same ones on a different day.
2. [no] One day a week with the shop closed matters more than the extra sales.
   note: we close Mondays instead, so we still get a day
3. [blank] We try it for one season before deciding for good.

Other thoughts (the box at the bottom):
Ask the staff first.
END OF ANSWERS
```

The `Other thoughts` part appears only when the box was used.

## 9. The page

Copy everything between the fence lines exactly (section 3), and change only the `null` in the block marked THE ROUND.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Opinion shaping</title>
<style>
:root{color-scheme:light dark;--bg:light-dark(#f7f7f5,#161615);--card:light-dark(#ffffff,#20201e);--ink:light-dark(#1d1d1b,#ededea);--soft:light-dark(#5e5e58,#a5a59e);--line:light-dark(#d9d9d2,#3a3a36);--pick:light-dark(#1d1d1b,#ededea);--pickink:light-dark(#ffffff,#161615);--r:10px}
:root[data-theme="light"]{color-scheme:light}
:root[data-theme="dark"]{color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 -apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif}
main{max-width:860px;margin:0 auto;padding:28px 16px 190px}
h1{font-size:26px;line-height:1.25;margin:0 0 8px}
p.lead{color:var(--soft);margin:0 0 22px}
h2{font-size:15px;text-transform:uppercase;letter-spacing:.06em;color:var(--soft);margin:30px 0 10px}
p.about{color:var(--soft);margin:-2px 0 12px}
.item{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:14px;margin:0 0 10px}
.explain{color:var(--soft);margin:0 0 8px}
.text{margin:0 0 10px}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
button{font:inherit;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:var(--r);padding:8px 14px;cursor:pointer;min-width:96px}
button.on{background:var(--pick);color:var(--pickink);border-color:var(--pick);font-weight:600}
textarea.note{height:auto;min-height:42px;resize:vertical;overflow:hidden;scroll-margin-bottom:150px;flex:1;min-width:200px;font:inherit;border:1px solid var(--line);border-radius:var(--r);padding:8px 10px;background:var(--bg);color:var(--ink)}
.bar{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-top:1px solid var(--line);padding:12px 16px}
.bar .in{max-width:860px;margin:0 auto;display:flex;gap:12px;align-items:center;flex-wrap:wrap}
#extra{flex:1 1 320px;min-width:0;height:46px;resize:vertical;font:inherit;border:1px solid var(--line);border-radius:var(--r);padding:10px;background:var(--bg);color:var(--ink)}
.end{display:flex;gap:12px;align-items:center;margin-left:auto}
#count{color:var(--soft);white-space:nowrap}
#msg{font-weight:600}
#out{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:14px;margin:30px 0 0}
#out[hidden]{display:none}
#out h2{margin:0 0 6px}
#out p{color:var(--soft);margin:0 0 10px}
#answers{width:100%;min-height:220px;resize:vertical;font:13px/1.4 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;border:1px solid var(--line);border-radius:var(--r);padding:10px;background:var(--bg);color:var(--ink)}
#out .row{margin-top:10px}
</style>
</head>
<body>
<main>
<h1 id="title"></h1>
<p class="lead" id="intro"></p>
<div id="list"></div>
<section id="out" hidden>
<h2>Your answers</h2>
<p>Paste this into the chat as your next message. If it did not copy by itself, select everything in the box and copy it.</p>
<textarea id="answers" readonly aria-label="Your answers, ready to paste into the chat"></textarea>
<div class="row"><button id="copy">Copy again</button></div>
</section>
</main>
<div class="bar"><div class="in">
<textarea id="extra" aria-label="Other thoughts" placeholder="Park any thought that isn't about one line. It stays here while you scroll."></textarea>
<div class="end"><span id="count"></span><span id="msg" role="status"></span><button id="done" class="on">Done</button></div>
</div></div>

<!-- THE ROUND. Put this round's statements as JSON inside the block below, replacing null.
     Nothing else on this page changes from round to round. Write "<\/" for any "</" inside the text,
     so the block is not cut short. -->
<script id="round" type="application/json">
null
</script>

<script>
// The page stands alone: answers are kept in this browser as the person goes (when the browser allows it),
// and Done copies them as text to paste back into the chat. It contacts nothing outside the page.
const DEFAULT_INTRO = "Each line is something your view could say. Thumbs up if you hold it, thumbs down if you don't, and skip anything you don't care about. A few words in the box beside a line steer it. Press Done when you've had enough.";
const state = {votes: {}, notes: {}, extra: ""};
let data = null, total = 0;

function el(tag, cls, text){ const e = document.createElement(tag); if (cls) e.className = cls; if (text) e.textContent = text; return e; }

function label(button, on){
  const yes = button.dataset.v === "yes";
  button.textContent = (yes ? "\u{1F44D} Yes" : "\u{1F44E} No") + (on ? " \u2713" : "");
  button.classList.toggle("on", on);
  button.setAttribute("aria-pressed", on ? "true" : "false");
}

// The bar at the bottom covers the foot of the screen, so the box being written in is kept above it.
function keepClear(box){
  const bar = document.querySelector(".bar").getBoundingClientRect(), q = box.getBoundingClientRect();
  if (q.bottom > bar.top - 12) window.scrollBy(0, Math.min(q.bottom - bar.top + 24, q.top - 24));
  else if (q.top < 12) window.scrollBy(0, q.top - 24);
}
function grow(box){ box.style.height = "auto"; box.style.height = Math.max(42, box.scrollHeight + 2) + "px"; if (document.activeElement === box) keepClear(box); }

function answered(){ return Object.values(state.votes).filter(Boolean).length; }
function count(){ document.getElementById("count").textContent = `${answered()} of ${total} answered`; }

function paint(first){
  count();
  document.querySelectorAll(".item").forEach(d => {
    const id = d.dataset.id;
    d.querySelectorAll("button").forEach(b => label(b, state.votes[id] === b.dataset.v));
    if (first){ const box = d.querySelector(".note"); box.value = state.notes[id] || ""; grow(box); }
  });
  if (first) document.getElementById("extra").value = state.extra || "";
}

// Browser storage can be missing or refused (a private window, a sandboxed frame); then the page still
// works, it just cannot remember across a reload, and the answers text made at Done is the record.
function storeKey(){ return "opinion-shaping:" + (data && data.title || ""); }
function save(){ count(); try { localStorage.setItem(storeKey(), JSON.stringify(state)); } catch (e) {} }
function readSaved(){ try { return JSON.parse(localStorage.getItem(storeKey()) || "{}"); } catch (e) { return {}; } }

// Whatever is in a box is what is kept, however it got there (typed, pasted, dictated, or put in by an app
// that sends no event): every box is read on each event that can carry text, and every box once a second.
function sweep(){
  let changed = false;
  document.querySelectorAll(".item").forEach(d => {
    const box = d.querySelector(".note"), id = d.dataset.id;
    if ((state.notes[id] || "") !== box.value){ state.notes[id] = box.value; grow(box); changed = true; }
  });
  const extra = document.getElementById("extra");
  if ((state.extra || "") !== extra.value){ state.extra = extra.value; changed = true; }
  if (changed) save();
}

// The answers as text, in the fixed format the skill reads back. Counter-lines are not marked,
// because the person never sees which lines they are.
function answersText(){
  let n = 0, yes = 0, no = 0, noted = 0;
  for (const g of data.groups) for (const s of g.statements){
    n++;
    const v = state.votes[s.id]; if (v === "yes") yes++; if (v === "no") no++;
    if ((state.notes[s.id] || "").trim()) noted++;
  }
  const extra = (state.extra || "").trim();
  const out = [
    "OPINION SHAPING ANSWERS",
    "Round: " + data.title,
    `Answered ${yes + no} of ${n} (yes ${yes}, no ${no}, left blank ${n - yes - no}); notes on ${noted} line${noted === 1 ? "" : "s"}; box for other thoughts: ${extra ? "used" : "empty"}`,
    ""
  ];
  n = 0;
  for (const g of data.groups){
    out.push("## " + g.title);
    for (const s of g.statements){
      n++;
      out.push(`${n}. [${state.votes[s.id] || "blank"}] ${s.text}`);
      const note = (state.notes[s.id] || "").trim();
      if (note) out.push("   note: " + note.replace(/\r?\n/g, "\n   "));
    }
  }
  if (extra) out.push("", "Other thoughts (the box at the bottom):", extra);
  out.push("END OF ANSWERS");
  return out.join("\n");
}

function copyAnswers(){
  const box = document.getElementById("answers"), msg = document.getElementById("msg");
  const fallback = () => {
    let ok = false;
    try { box.focus(); box.select(); ok = document.execCommand("copy"); } catch (e) {}
    msg.textContent = ok ? "Copied. Paste it into the chat as your next message." : "Select the answers below, copy them, and paste them into the chat.";
  };
  try {
    navigator.clipboard.writeText(box.value).then(() => { msg.textContent = "Copied. Paste it into the chat as your next message."; }, fallback);
  } catch (e) { fallback(); }
}

function render(){
  document.title = data.title;
  document.getElementById("title").textContent = data.title;
  document.getElementById("intro").textContent = data.intro || DEFAULT_INTRO;
  const list = document.getElementById("list");
  for (const group of data.groups){
    list.appendChild(el("h2", "", group.title));
    if (group.about) list.appendChild(el("p", "about", group.about));
    for (const s of group.statements){
      total++;
      const d = el("div", "item"); d.dataset.id = s.id;
      if (s.explain) d.appendChild(el("p", "explain", s.explain));
      d.appendChild(el("p", "text", `${total}. ${s.text}`));
      const row = el("div", "row");
      for (const v of ["yes", "no"]){
        const b = el("button"); b.dataset.v = v; label(b, false);
        b.onclick = () => { state.votes[s.id] = state.votes[s.id] === v ? null : v; paint(); save();
          const box = d.querySelector(".note"); box.focus({preventScroll: true}); keepClear(box);
          box.setSelectionRange(box.value.length, box.value.length); };
        row.appendChild(b);
      }
      const note = el("textarea", "note"); note.rows = 1; note.placeholder = "Steer it (optional)"; note.setAttribute("aria-label", `Note on line ${total}`);
      for (const ev of ["input", "change", "keyup", "blur", "compositionend"]) note.addEventListener(ev, sweep);
      note.addEventListener("paste", () => setTimeout(sweep, 0));
      note.addEventListener("focus", () => keepClear(note));
      row.appendChild(note);
      d.appendChild(row);
      list.appendChild(d);
    }
  }
}

const extraBox = document.getElementById("extra");
for (const ev of ["input", "change", "keyup", "blur", "compositionend"]) extraBox.addEventListener(ev, sweep);
extraBox.addEventListener("paste", () => setTimeout(sweep, 0));
document.getElementById("copy").onclick = copyAnswers;

// Done never locks the page, so the person can change an answer and press Done again for fresh text.
document.getElementById("done").onclick = () => {
  sweep(); save();
  document.getElementById("answers").value = answersText();
  document.getElementById("out").hidden = false;
  document.getElementById("out").scrollIntoView({block: "start"});
  copyAnswers();
};
document.addEventListener("visibilitychange", () => { if (document.visibilityState === "hidden" && data) { sweep(); save(); } });

try { data = JSON.parse(document.getElementById("round").textContent); } catch (e) { data = null; }
if (!data || !Array.isArray(data.groups)){
  document.getElementById("title").textContent = "This page has no statements yet.";
  document.getElementById("intro").textContent = "The round's statements go in the block marked THE ROUND near the foot of this page's source.";
  document.querySelector(".bar").hidden = true;
} else {
  render();
  const saved = readSaved();
  if (saved && saved.votes){ state.votes = saved.votes; state.notes = saved.notes || {}; state.extra = saved.extra || ""; }
  paint(true);
  setInterval(sweep, 1000);
}
</script>
</body>
</html>
```

---

"The Opinion Shaping Protocol" by The Frontier, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
