# 🤖 SmartNPC Control Command Reference

This document describes all text instructions available to control a SmartNPC via the private chat (Instant Messages - IM).
Note: The control command is an admin feature!, Only the SmartNPC owner can control her/his SmartNPC.

---

## 📋 Syntax Rules

* **IM Keyword:** The control command keyword is `#cmd:` followed by a space and instruction (space) parameters: The parameters are also space separated.
* **Case-Insensitive:** Instructions accept both uppercase and lowercase letters (`Say`, `say`, `SAY`).
* **Quoted Strings:** Any text or name containing spaces must be enclosed in double quotes (`"..."`). Do not add double quotes to instructions and UUIDs!
* **Vectors and Rotations:** Spatial coordinates follow the standard LSL format `<x, y, z>` for positions and `<x, y, z, s>` for rotations (quaternions).
* **Default Channel:** For chat instructions (`Say`, `Shout`, `Whisper`), channel `0` (public chat) is used automatically if the channel number is omitted.

---

## 🤖 Control Instructions / Parameters

The following instructions/parameters rely on OpenSimulator's **OSSL** API and reuse its standard NPCs functions. Make sure the corresponding functions (`osNpc*`) are permitted for the host object's owner in your `osslEnable.ini` configuration file. Refer to the [NPC section](http://opensimulator.org/wiki/OSSL_Implemented) in the OpenSim documentation for more informations.


### 💬 1. Communication

**# `Say`**

Makes the SmartNPC speak within normal range (20 m).

**Syntax:**
```Say [channel] "message"```

**Example:**
```
#cmd: Say "Hello everyone!"
#cmd: Say 5 "Message on channel 5"
```

---

**# `Shout`**

Makes the SmartNPC shout within long range (100 m).

**Syntax:**
```Shout [channel] "message"```

**Example:**
```
#cmd: Shout "Watch out behind you!"
#cmd: Shout 5 "Message on channel 5"
```

---

**# `Whisper`**

Makes the SmartNPC whisper within short range (10 m).

**Syntax:**
```Whisper [channel] "message"```

**Example:**
```
#cmd: Whisper "This is a secret."
#cmd: Whisper 10 "This is a secret on channel 10..."
```

---

**# `ImTo`**

Sends a private Instant Message (IM) to a specific avatar.

**Syntax:**
```ImTo <avatarUUID> "message"```

**Example:**
```
#cmd: ImTo 070d76d2-8778-4b5d-bdb9-ec8a179a136f "Hi there!"
```


### 🧭 2. Movement & Orientation

**# `MoveTo`**

Moves the SmartNPC by walking to the specified coordinates.

**Syntax:**
```MoveTo <x, y, z>```

**Example:**
```
#cmd: MoveTo <128.5, 140.0, 22.0>
```

---

**# `MoveToTarget`**

Moves the SmartNPC toward a target (`0` = walk, `1` = fly, `2` = no collision).

**Syntax:**
```MoveToTarget <x, y, z> <options>```

**Example:**
```
#cmd: MoveToTarget <130, 150, 35> 1
```

---

**# `StopMoveToTarget`**

Immediately stops the SmartNPC's current movement.

**Syntax:**
```StopMoveToTarget```

**Example:**
```
#cmd: StopMoveToTarget
```

---

**# `TeleportTo`**

Instantly teleports the SmartNPC to the given coordinates into the region.

**Syntax:**
```
TeleportTo <x, y, z>
TeleportTo <x, y, z> <x, y, z>
```

**Example:**
```
#cmd: TeleportTo <128.0, 128.0, 25.0>
#cmd: TeleportTo <128.0, 128.0, 25.0> <0.0,0.0,0.0>
```

---

**# `GetPos`**

Returns the current `<x, y, z>` position of the SmartNPC.

**Syntax:**
```GetPos```

**Example:**
```
#cmd: GetPos
```

---

**# `SetRot`**

Applies an exact quaternion rotation to the SmartNPC.

**Syntax:**
```SetRot <x, y, z, s>```

**Example:**
```
#cmd: SetRot <0.0, 0.0, 0.707, 0.707>
```

---

**# `GetRot`**

Returns the current `<x, y, z, s>` rotation of the SmartNPC.

**Syntax:**
```GetRot```

**Example:**
```
#cmd: GetRot
```

---

**# `LookAt`**

Directs the SmartNPC's gaze toward a target (`type` = `1` for avatar/prim).

**Syntax:**
```LookAt <type> <targetUUID> <offset>```

**Example:**
```
#cmd: LookAt 1 070d76d2-8778-4b5d-bdb9-ec8a179a136f <0,0,0>
```


---

### 🎭 3. Animations & Posture

**# `PlayAnimation`**

Plays an animation from the host prim's inventory or a built-in animation.

**Syntax:**
```PlayAnimation "animation_name"```

**Example:**
```
#cmd: PlayAnimation "wave"
```

---

**# `StopAnimation`**

Stops a currently playing animation on the SmartNPC.

**Syntax:**
```StopAnimation "animation_name"```

**Example:**
```
#cmd: StopAnimation "wave"
```

---

**# `Sit`**

Makes the SmartNPC sit on the target object (`0` = normal, `1` = force).

**Syntax:**
```Sit <primUUID> <options>```

**Example:**
```
#cmd: Sit 2f29e8d4-1b7b-46fc-ab83-194f204a120d 0
```

---

**# `Stand`**

Makes the SmartNPC stand up if seated on an object.

**Syntax:**
```Stand```

**Example:**
```
#cmd: Stand
```

---

### ⚙️ 4. Management, Appearance & Interactions

**# `Create`**

Spawns a new SmartNPC from the given parameters:
- if you set only the "First" "Last" name, the position will be set to 1m from the object, the appearance notecard will be generated using this SmartNPC appearance, the expertise will be set to "default" and the custom prompt to "".
- if you set only the "First" "Last" name and the position, the appearance notecard will be generated using this SmartNPC appearance, the expertise will be set to "default" and the custom prompt to "".
- if you set only the "First" "Last" name, the position and the appearance notecard, the expertise will be set to "default" and the custom prompt to "".

**Syntax:** `Create "First" "Last" <pos> "notecard" "expertise" "custom_prompt"`

**Examples:**
```
#cmd: Create "John" "Doe"
#cmd: Create "John" "Doe" <128,128,22>
#cmd: Create "John" "Doe" <128,128,22> "JohnAppearance"
#cmd: Create "John" "Doe" <128,128,22> "JohnAppearance" "scripting"
#cmd: Create "John" "Doe" <128,128,22> "JohnAppearance" "default" "You are an enthusiastic and knowledgeable astrophysics professor. Your role is to explain physics, astronomy, and space phenomena clearly, accurately, and engagingly to visitors. Keep your answers concise, accessible, and adapted to the user's level.\n\nAlways return the result in the same language as the user prompt and in a friendly, cheerful and informative way.\n\nClean the response string for Second Life / OpenSim viewer chat protocol. Remove internal control codes. Return only the raw text with hyperlinks and no markdown or code blocks."
```

---

**# `Remove`**

Permanently deletes the SmartNPC from the region.

**Syntax:**
```Remove```

**Example:**
```
#cmd: Remove
```

---

**# `LoadAppearance`**

Loads a new appearance from a notecard or an avatar.

**Syntax:**
```LoadAppearance "notecard_or_uuid"```

**Example:**
```
#cmd: LoadAppearance "GuardOutfit"
```

---

**# `SaveAppearance`**

Saves the SmartNPC's current appearance into a notecard inside the host prim.

**Syntax:**
```SaveAppearance "notecard_name"```

**Example:**
```
#cmd: SaveAppearance "OutfitBackup"
```

---

**# `Touch`**

Simulates the SmartNPC clicking an object (`0` = single prim, `1+` = linkset).

**Syntax:**
```Touch <primUUID> <linkNum>```

**Example:**
```
#cmd: Touch 2f29e8d4-1b7b-46fc-ab83-194f204a120d
#cmd: Touch 2f29e8d4-1b7b-46fc-ab83-194f204a120d 5
```

---

**# `SetProfileAbout`**

Updates the *About* bio text in the SmartNPC's profile.

**Syntax:**
```SetProfileAbout "text"```

**Example:**
```
#cmd: SetProfileAbout "Virtual region guide."
```

---

**# `SetProfileImage`**

Sets the SmartNPC's profile picture using a texture UUID.

**Syntax:**
```SetProfileImage <textureUUID>```

**Example:**
```
#cmd: SetProfileImage 89556747-24cb-43ed-920b-47caed15465f
```


