# MTT Spot Trainer

A lightweight tool for coaching tournament poker spots. The coach builds hands ahead of time: stack sizes in big blinds, positions, antes, hole cards and the board. During a session the coach plays the hand out on a virtual table while the client decides what to do on each street.

Everything lives in one file, `index.html`. There is nothing to install and no account to create.

## Try it online

Open the hosted version:

**https://andyisbuilding.github.io/mtt-spots/**

The online version is good for trying the trainer and running a session. Scenarios you save there stay **only in that browser**. To keep your own scenarios safely, download a copy (below) or save them to a JSON file.

## Download your own copy

1. In this repository, click **`index.html`**.
2. Click the **Download raw file** button (the download arrow at the top right of the file view).
   You can also click the green **Code** button and choose **Download ZIP**, then unzip it.
3. Move `index.html` somewhere permanent, such as your Desktop or Documents folder. Don't leave it in Downloads if you clear that folder.
4. Open it in **Google Chrome** or **Microsoft Edge**: double-click the file, or right-click it and choose **Open with**.

Chrome and Edge can save scenarios straight into the file. Safari and Firefox work for playing hands, but they can't write to files (see [Saving scenarios](#saving-scenarios)).

## Create a scenario

Go to the **Scenarios** tab and click **New scenario**.

| Setting | What it does |
| --- | --- |
| Scenario name | The name shown in the spot list. |
| Table | 6-max, 8-max or 9-max. |
| Hero (client) | The seat your client plays. Their hole cards are shown face up at the table. If you change the hero seat after entering cards, the cards move with the hero. |
| Antes | **Online**: every player posts an ante (default 0.125 bb). **Live**: the big blind posts a big blind ante (default 1 bb). Blinds are always 0.5 / 1 bb. |
| In hand | Seats that are not ticked fold automatically when the action reaches them. |
| Stack (bb) | Each player's stack in big blinds. **Enter 0 for a player that has already busted.** Their seat shows as empty. Keep SB and BB above 0 so both blinds are posted. |
| Hole cards | Click a card slot and pick both cards in a row. Villain cards stay face down at the table until the coach reveals them. |
| Board | Click any board slot to pick the flop, turn and river in one go. Click **Done** to keep only the flop, or the flop and turn. Any street left blank can be picked live when it's dealt. |
| Postflop bet sizes | Percent-of-pot buttons for each street, separated by commas (for example `33, 75, 150`). **Use flop sizes on all streets** copies the flop sizes to the turn and river. |
| Coach notes | Private notes, hidden at the table until you open them. |

## Saving scenarios

### Into the trainer file (Chrome and Edge)

Click **Save**. The first time, Chrome asks where to save:

1. Go to the folder where your `index.html` is.
2. Select that same `index.html`.
3. Confirm **Replace**.

After that, Save writes straight into the file. Chrome may ask once more for permission to edit the file after you restart the browser. Reload the page to confirm: your scenarios load from the file itself.

If you pick a different file by mistake, the trainer tells you and lets you choose again.

### Safari and Firefox

These browsers can't write to files, so **Save** downloads an updated `index.html` with your scenarios inside. Replace your old file with the downloaded one.

### Into a separate JSON file

Under the scenario list:

- **Save JSON file** saves all your scenarios to `mtt-scenarios.json`. Use it as a backup, to share spots with another coach, or to move your spots into a newer version of the trainer.
- **Load JSON file** loads scenarios from a JSON file. Choose whether to **add** them to the scenarios already there or **replace** them all. Then click **Save** to keep them.

## Updating to a new version

Your scenarios are stored inside your own copy of `index.html`, so a new version from this repository won't have them. To move them across:

1. In your **current** copy, click **Save JSON file**.
2. Download the new `index.html` from this repository and put it where your old one was.
3. Open the new file, go to **Scenarios**, click **Load JSON file**, choose **Replace**, and pick your `mtt-scenarios.json`.
4. Click **Save**, select the new `index.html`, and confirm **Replace**.

## Running a session

The trainer is designed to be screen-shared (for example over Zoom) with the coach driving it.

- Pick a spot from the **Spot** menu and click **Deal again** to restart it.
- The panel beside the table shows whose turn it is, chips behind, the amount to call, the effective stack and, after the flop, the stack-to-pot ratio (SPR).
- The coach clicks every action: the client's choice and each villain's response.
  - Preflop raise buttons are **2bb / 2.5bb / 3bb** for an open and **2x / 2.5x / 3x** facing a raise.
  - After the flop, the buttons are the scenario's percent-of-pot sizes.
  - **Fold**, **Check/Call** and **All-in** are always available when they're legal.
- Each player's last action shows as a tag under their seat.
- Click **Deal flop / turn / river** to reveal the next street.
- Click a villain's face-down cards to reveal them, or use **Reveal villain cards**.
- **Undo** (or Ctrl/Cmd+Z) steps back one action at a time, so you can rewind and try another line.
- **Coach notes** opens the scenario's private notes.

Hands are played in a vacuum: the trainer doesn't award or split the pot at showdown.

## Good to know

- **This repository is public.** Anyone can read the `index.html` here, including any scenarios saved inside it: villain cards, boards and coach notes. Your downloaded copy stays private on your computer.
- Scenarios saved on the online version are kept only in that browser. Clearing browsing data deletes them, so use **Save JSON file** if they matter.
- Heads-up and 7-handed tables and straddles aren't supported yet.

## Feedback

Found a bug or want a change? Open an issue in this repository, or message the person who shared the trainer with you. Include the spot name, the street, and what you expected to happen.
