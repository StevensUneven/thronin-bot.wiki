![](https://c10.patreonusercontent.com/4/patreon-media/p/post/126957948/1b29808066974e51afe742c122f45008/e30%3D/1.png?token-hash=wBqniWF6sLYIt6LwGK8K4iyF6BeyqaJyFgMU7NLfpRE%3D&token-time=1753660800)

### **None (Standard AFK Farming Routine)**

This is the default routine, ideal for AFK farming. Before starting, make sure your character is in the **Safe Zone**.

**How it works:**

- **Safe Zone Actions**

    The bot begins by performing the **Safe Zone routine** (details below).

- **Teleport to Farming Location**

    It teleports to the first location selected in the **Farming tab**.

- **Amitoi House Alignment**

    The bot teleports to the **Amitoi House** and immediately exits. This forces your character to face west for consistent positioning.

- **Move to Farming Spot**

    The character will adjust the camera and move (by running, jumping, or flying) to the optimal spot.

- **Battle Cycle Begins**

    Once in position, the bot enters the combat loop:

    - Detects and performs **Counter Attacks**.
    - Detects and performs **Blocks**.
    - **Respawns** if the character dies, then moves to the next farming location.
    - Gathers nearby **Mining** or **Herb** nodes.
    - Uses **Healing** and **Mana Potions** as needed.
    - Uses **Healing** and **Mana Recovery Skills** if enabled.
    - Summons **Companion** if HP drops below your set threshold.
    - Uses **Quick Slots 3 and 4**, if configured.
    - Activates **Astral Vision** to detect nearby enemies.
        - If no enemies are found after 20 attempts, the bot assumes bad positioning and teleports back to the Safe Zone.
    - Rotates through configured combat skills (skips ones on cooldown, pauses to block, counter, or if LOS is lost).
    - Repeats the Battle Cycle or returns to the Safe Zone.
- **Return to Safe Zone**

    At the defined time interval, the character will try to return to the Safe Zone.

    - If attacked, it will restart the Battle Cycle before trying to return again.
- **Repeat**

    Once back in the Safe Zone, it performs the Safe Zone routine again and moves to the next farming location.


### **Safe Zone Routine**

Performed at the start of the **None** routine or when returning from farming.

**Includes (if configured):**

**Amitoi Collection**

- Teleports to **Amitoi House**.
- Opens **Amitoi Expedition Map**.
- Clicks **Claim Reward**.
- Clicks **Begin Expedition**.
- Exits Amitoi House.

> ⚠️ You must pre-select your Amitoi and destination—Thronin will repeat those settings.
>

**Battle Pass Collection**

- Opens the **Battle Pass** window.
- Clicks **Claim All Points**.
- Clicks **Claim All Rewards**.

> ⚠️ Thronin will not switch between Battle Passes.
>

**Guild Collection**

- Opens **Guild** window.
- (Optional) Donates coins if enabled.
- Opens **Rewards** menu.
- Clicks **Claim All**.
- Clicks **Open**.

**Guild Recruitment**

- Opens chat window.
- Switches to **General** chat.
- Posts the configured recruitment message.

**Kastleton Routine**

- Teleports to **Kastleton**.
- Deposits items in the **Storage Chest**.

**Stonegard Routine**

- Teleports to **Stonegard**.
- Visits the **Contract Coin Merchant** and buys selected items.
- Visits the **Sundries Merchant** and buys selected items.
- Visits the **Guild Merchant** and buys selected items.
- Deposits items in the **Storage Chest**.

![](https://c10.patreonusercontent.com/4/patreon-media/p/post/126957948/501b54c4f8fc47f3bd76fd81aeea0086/e30%3D/1.png?token-hash=PyNa5ll0sKLLKod70Ob9BLa9Hmy7U7nra8DGAxUlP3o%3D&token-time=1753660800)

### **Fishing**

Automatically equips the **Fishing Pole**, casts the line, and reels in fish when a bite is detected.

> 👉 For tips and a full guide, see:
>
>
> https://www.patreon.com/posts/fishing-guide-119865924
>

### **Battle No Exit**

Similar to the **None** routine but without returning to the Safe Zone.

> ⚠️ You must manually place your character in the farming spot.
>

Performs the same **Battle Cycle** as the None routine:

- Counter Attacks
- Blocking
- Respawning
- Gathering resources
- Healing/Mana usage
- Skill rotations
- Astral Vision checks

The bot will **not** teleport back to Safe Zone after combat.

### **Battle Assist**

This routine is for users who want to control movement and only automate skills.

**What it does:**

- Detects and performs **Counter Attacks**
- Uses **Healing** and **Mana Potions/Skills**
- Once a target is selected, rotates through configured combat skills (skips skills on cooldown)
- Repeats while the target is active

> ❌ Does not block, respawn, use quick slots, gather resources, or activate Astral Vision.
>

### **Battle Party**

For users who want this character to follow a party leader in dungeons, daily contracts, or farming.

> ✅ Great for alts or secondary accounts
>
>
> ⚠️ Party leader should move slowly and avoid sharp corners to prevent the bot from getting stuck.
>

**What it does:**

- Waits for and accepts **Party Invite**
- Accepts shared **Contracts**
- If the leader has a target, engages using the **Battle Cycle** (minus respawning and gathering)
- If no target is found, follows the party leader