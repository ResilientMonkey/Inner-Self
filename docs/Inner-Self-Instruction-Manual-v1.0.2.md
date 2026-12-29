# Inner Self Instruction Manual

Inner Self gives AI Dungeon story characters separate simulated minds. Each character can maintain thoughts, learn from events, form goals or opinions, and change over time. The mod is for story play and is designed to preserve player agency.

**Project:** [ResilientMonkey/Inner-Self](https://github.com/ResilientMonkey/Inner-Self)

**Document version:** 1.0.2

**Last checked:** 2026-12-29

---

## 1. Requirements

- An AI Dungeon account.
- A PC, or a tablet/phone browser set to desktop mode.
- A scenario you can edit, or one that already has Inner Self installed.
- AI Dungeon scripting must be enabled for the adventure.

> [!NOTE]
> Inner Self works with existing adventures created from a scenario that uses it. Adding the scripts to a scenario does not add anything to an adventure made from a different scenario.

---

## 2. Install Inner Self in an AI Dungeon Scenario

Use this process if you create or edit a scenario.

### 2.1 Open the scenario script editor

1. Open [AI Dungeon](https://aidungeon.com/) in a browser.
2. Open **Scenarios**.
3. Create a new scenario or open an existing scenario for editing.
4. Open the **DETAILS** tab.
5. Scroll to **Scripting**.
6. Turn **Scripts Enabled** on.
7. Select **EDIT SCRIPTS**.

### 2.2 Install the Input script

1. Select **Input** in the script tab list.
2. Delete everything in the Input tab.
3. Paste this exactly:

```javascript
// Your "Input" tab should look like this
InnerSelf("input");
const modifier = (text) => {
  // Any other input modifier scripts can go here
  return { text };
};
modifier(text);
```

### 2.3 Install the Context script

1. Select **Context** in the script tab list.
2. Delete everything in the Context tab.
3. Paste this exactly:

```javascript
// Your "Context" tab should look like this
InnerSelf("context");
const modifier = (text) => {
  // Any other context modifier scripts can go here
  return { text, stop };
};
modifier(text);
```

### 2.4 Install the Output script

1. Select **Output** in the script tab list.
2. Delete everything in the Output tab.
3. Paste this exactly:

```javascript
// Your "Output" tab should look like this
InnerSelf("output");
const modifier = (text) => {
  // Any other output modifier scripts can go here
  return { text };
};
modifier(text);
```

### 2.5 Install the Library script

1. Select **Library** in the script tab list.
2. Delete everything in the Library tab.
3. Open [the complete Inner Self Library code](https://github.com/ResilientMonkey/Inner-Self/blob/main/src/library.js).
4. Select all text on that page, copy it, and paste it into the empty Library tab.
5. Confirm that the Library tab contains the full script, including the first and last lines of code.

### 2.6 Save and confirm

1. Select the yellow **SAVE** button in the upper-right corner.
2. Wait for the save operation to finish.
3. Publish or update the scenario if required.
4. Start or resume an adventure made from the scenario.

Every adventure played from that scenario will use Inner Self, including existing adventures made from it.

---

## 3. Add Inner Self to an Existing Adventure

Inner Self must be installed in the **scenario**, not directly in a normal adventure.

1. Open the scenario in the scenario editor.
2. Complete the installation in Section 2.
3. Save the scenario.
4. Open or resume an adventure made from that scenario.
5. If no **Configure Inner Self** card appears, open **Homepage → Settings → Gameplay**.
6. Enable scripts in gameplay settings.

---

## 4. First-Time In-Game Setup

### 4.1 Open the configuration card

1. Open the adventure's story-card list.
2. Find **Configure Inner Self**.
   - It may appear under **Configure** / **Inner Self**.
   - If it is not visible, continue to a turn or refresh the adventure.
3. Open the card.

The card has two editable areas:

- **Entry:** settings.
- **Notes:** player and NPC setup information.

### 4.2 Configure your player character

1. In the card **Entry**, find **First name of player character:**.
2. Replace the value with the protagonist's simple first name.
3. Example: `"Leah"` or `"Morgan"`.
4. If you do not know or want to avoid using a name, leave it as `"the protagonist"` or an empty value.

### 4.3 Add NPC names

1. Scroll to the bottom of the card **Notes**.
2. Find the text: **Write the first name of every intelligent story character...**
3. Enter one simple first name per line.
4. List the names from highest trigger priority to lowest priority.

Example:

```text
Leah
Mara
Sable
```

Use simple names rather than full names or titles. Examples:

- Use `Leah`, not `Leah Rowe`.
- Use `Mara`, not `Queen Mara`.
- Use `Sable`, not `Captain Sable`.

> [!IMPORTANT]
> This list is mandatory for setting up independent minds. Only listed characters are assembled as simulated NPCs.

### 4.4 Save and trigger a check

1. Save the story card.
2. Perform a normal **Continue**, **Do**, **Say**, or **Story** action.
3. A character's brain card should be created after that character's name appears in or is relevant to the adventure.

The brain card is created on demand. It is normal for an NPC's card not to exist before the NPC is first mentioned.

---

## 5. Configuration Settings

Edit these values in the **Configure Inner Self** card Entry. The software validates many values and will substitute a valid default if an invalid value is entered.

| Setting | Purpose | Recommended starting value |
|---|---|---|
| Enable Inner Self | Turns the complete system on or off | `true` |
| Show detailed guide | Shows the in-game Inner Self guide | `false` unless you want to read it during play |
| First name of player character | Helps maintain correct narrative perspective | The protagonist's first name |
| Adventure in 1st, 2nd, or 3rd person | Sets POV handling | Match the scenario: `1`, `2`, or `3` |
| Max brain size relative to story context | Limits how much recent-story context is reserved for brains | `30%` |
| Recent turns searched for name triggers | Controls how far back names are searched | `5` |
| Visual indicator of current NPC triggers | Prefixes the active NPC's brain card title | `🎭` |
| Thought formation chance per turn | Controls attempts to form or revise thoughts | `60%` |
| Half thought chance for Do/Say/Story | Halves the chance after player-driven actions | `true` |
| Brain card notes store brains as JSON | Uses raw JSON instead of the simple format | `false` for easier manual editing |
| Enable debug mode to see model tasks | Prints raw task operations in the story output | `false` |
| Pin this config card near the top | Keeps the config card near the top of the card list | `false` |
| Install Auto-Cards | Enables the optional combined Auto-Cards system | `false` unless desired |

### Setting guidance

- **Max brain size:** Lower it if brains consume too much context or responses become short.
- **Recent turns searched:** Increase it if a character should keep thinking after being mentioned; decrease it if inactive characters appear to keep triggering.
- **Thought formation chance:** Lower it for calmer, more stable behavior. Set it to `0` to disable thought formation attempts. Set it to `100` for frequent attempts.
- **Do/Say/Story:** With `true`, the chance is halved after actions where the player is directly controlling the action.
- **Debug mode:** Keep it off unless troubleshooting; it reveals model-task text inline.
- **Auto-Cards:** This can be installed or removed from this card.

---

## 6. Using Inner Self During Play

### 6.1 Trigger a character

Inner Self looks for character names in recent story actions.

1. Mention an NPC by name in a **Do**, **Say**, **Story**, or **Continue** action.
2. Inner Self searches the configured number of recent turns.
3. When an NPC is active, the NPC's visual indicator appears beside the brain card title.
4. The character's brain can influence later context and story behavior.

For multiple NPCs with the same name or a title, use distinct simple names in the setup list.

### 6.2 Watch the brain card

1. Open the story cards list.
2. Find a card with title `Brain`, or a title that begins with the configured visual indicator.
3. Open the card.

The card has two useful areas:

- **Entry:** a timeline of recent Inner Self operations.
- **Notes:** the NPC's current stored thoughts.

The Entry is the operation log and can repeat as a character maintains older thoughts. It is not a complete representation of the NPC's hidden mental state.

---

## 7. Edit an NPC Brain

Editing a brain changes what Inner Self uses as context for that NPC.

### 7.1 Open the brain card

1. Open the adventure story-card list.
2. Find the NPC's **Brain** card.
3. Open the card.
4. Open **Notes**.

Do not edit the **Keys** field. Inner Self uses it to associate the card with the NPC.

### 7.2 Edit in simple format

The simple format is the default and easiest to edit:

```text
goal: I want to protect Mara.

fear: I worry that I will fail.

secret: I once lied to the group.
```

Rules:

- Put each thought on a separate line in `key: value` form.
- Use a unique, lower-snake-case key for each thought.
- Keep values as short, first-person sentences.
- Blank lines between thoughts are recommended.
- Do not leave an unmatched colon or an empty key.

To change a thought:

1. Replace the text after the key's colon.
2. Save the card.
3. Continue the story once to let Inner Self read the update.

To add a thought:

1. Place the cursor at the end of the Notes field.
2. Add a blank line.
3. Type a new entry, for example: `current_mood: I feel determined but uneasy.`
4. Save the card.

To remove a thought:

1. Delete the complete `key: value` line.
2. Save the card.

### 7.3 Edit in JSON format

Turn on **Brain card notes store brains as JSON** and save the config card if you want braces and quoted keys.

The format must be a valid flat JSON object:

```json
{
  "goal": "I want to protect Mara.",
  "fear": "I worry that I will fail.",
  "secret": "I once lied to the group."
}
```

Rules:

- Every key and value must be in double quotes.
- Separate fields with commas.
- Every value must be a string.
- Do not use comments.
- Do not use nested objects or arrays.

Inner Self can repair or import both JSON and simple formats even when the setting changes later.

### 7.4 Transfer a custom brain between adventures

1. Open the NPC's Brain card in the source adventure.
2. Leave the card **Entry** as-is or replace it with an empty value.
3. Copy the NPC's complete brain from **Notes**.
4. Open or transfer that brain card to the destination scenario/adventure.
5. Paste the copied JSON or simple-format text into **Notes**.
6. Save the card.

For a valid JSON starting brain, use short first-person sentence values and descriptive lower-snake-case keys.

Example concept-to-JSON prompt:

```text
You are a JSON generator.

Always reply with valid JSON only. Do not include comments or
explanations.

Overarching setting:
[Describe the setting.]

Fictional character concept:
[Describe the character.]

Transform the concept into a flat JSON object:
- Keys: descriptive lower_snake_case strings
- Values: short, first-person sentences
- The object represents this character's core identity
- Keep every value as a single string
```

---

## 8. Scenario-Creator Setup

### 8.1 Predefine NPC names in the Library

Before publishing, open the Library script and find:

```javascript
IMPORTANT_SCENARIO_CHARACTERS: ""
```

Replace the empty value with a comma-separated list:

```javascript
IMPORTANT_SCENARIO_CHARACTERS: "Leah, Lily, Lydia"
```

Then save the scenario scripts.

Inner Self will create a brain card for a listed NPC after that NPC is triggered.

### 8.2 Alternative mobile-friendly method

1. Create an AI Dungeon story card for an NPC.
2. Prefix the card title with `@`.
3. Use only a simple first name after `@`.

Example: `@Leah`

The script removes the `@` and uses the remaining title as the NPC's first name.

### 8.3 Creator-level defaults

Near the top of the Library script, the creator can set defaults for:

- Predefined NPC names.
- Whether Inner Self starts enabled.
- The protagonist name.
- Narrative person.
- Maximum brain size.
- Name-trigger look-back distance.
- Visual indicator.
- Thought formation chance.
- Half chance for Do/Say/Story actions.
- Brain JSON format.
- Debug mode.
- Config-card pinning.
- Initial Auto-Cards state.

These defaults are overridden by player changes in the in-game config card.

---

## 9. Optional: Use Auto-Cards

Inner Self includes integrated Auto-Cards support.

### Install it

1. Open **Configure Inner Self**.
2. Find **Install Auto-Cards**.
3. Change the value to `true`.
4. Save the card.
5. Perform a **Continue**, **Do**, **Say**, or **Story** action.

### Uninstall or disable it

1. Open **Configure Inner Self**.
2. Find **Install Auto-Cards**.
3. Change the value to `false`.
4. Save the card.
5. Perform a normal in-game action.

This safely toggles the feature. Inner Self remains active unless **Enable Inner Self** is also changed to `false`.

---

## 10. Troubleshooting

### The Configure card never appears

1. Confirm Scripts Enabled is on in the scenario.
2. Open the scenario or adventure gameplay settings.
3. Enable scripts in **Homepage → Settings → Gameplay**.
4. Reopen or resume the adventure.
5. Continue once.

### NPC brain cards are not created

1. Open the config card.
2. Confirm **Enable Inner Self** is `true`.
3. Check that NPC names are in the bottom Notes list.
4. Use each NPC's simple first name.
5. Mention the NPC in an action or story event.
6. Confirm recent-turn search is at least `1`.

### NPC names trigger too often

1. Open the config card.
2. Lower **Recent turns searched for name triggers**.
3. Lower **Thought formation chance per turn**.
4. Save and continue once.

### NPC names do not keep thinking

1. Open the config card.
2. Increase **Recent turns searched for name triggers**.
3. Increase **Thought formation chance per turn** if thoughts are too infrequent.
4. Save and continue once.

### Responses become short or empty

1. Set AI response length to around 200 tokens.
2. Lower **Max brain size relative to story context**.
3. Lower **Recent turns searched for name triggers**.
4. Lower **Thought formation chance per turn**.

### Brain card text does not update

1. Confirm the card is the NPC **Brain** card, not the config card.
2. Save the card Notes after editing.
3. Continue once.
4. If using JSON, validate braces and quotes.
5. If using simple format, use `key: value` one per line.

### JSON appears broken

Use this valid template:

```json
{
  "core_goal": "I want to finish the journey.",
  "current_mood": "I feel cautious but hopeful."
}
```

Then save and continue once. Inner Self can fall back to simple parsing if JSON repair fails.

### Raw debug text appears in story

1. Open **Configure Inner Self**.
2. Set **Enable debug mode to see model tasks** to `false`.
3. Save.
4. Continue once.

---

## 11. Recommended First Setup

For a normal adventure, use these values:

```text
Enable Inner Self: true
Show detailed guide: false
Adventure in 1st, 2nd, or 3rd person: match the story
Max brain size relative to story context: 30%
Recent turns searched for name triggers: 5
Visual indicator: 🎭
Thought formation chance per turn: 60%
Half thought chance for Do/Say/Story: true
Brain card notes store brains as JSON: false
Enable debug mode: false
Pin this config card: false
Install Auto-Cards: false
```

Set the player name and NPC list correctly, then play a few turns before making more aggressive tuning changes.

---

## 12. Safety and Scope

- Inner Self is a narrative simulation tool, not a guarantee of psychologically realistic behavior.
- The project is intended for fictional role-play and story generation.
- The AI may produce repetitive, incorrect, or surprising thoughts.
- Brain cards are editable and can be reset by deleting Notes and saving an empty object or simple-format value.
- Protect your mental health: stop or change the scenario if the generated narrative is not comfortable.

---

## 13. Source Files

- [README](https://github.com/ResilientMonkey/Inner-Self/blob/main/README.md)
- [Library script](https://github.com/ResilientMonkey/Inner-Self/blob/main/src/library.js)
- [Input wrapper](https://github.com/ResilientMonkey/Inner-Self/blob/main/src/input.js)
- [Context wrapper](https://github.com/ResilientMonkey/Inner-Self/blob/main/src/context.js)
- [Output wrapper](https://github.com/ResilientMonkey/Inner-Self/blob/main/src/output.js)
