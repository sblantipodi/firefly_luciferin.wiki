> **Two-level compression for LED strips**

---

## Step 1 - Leader / Follower Assignment

Each LED starts with its own color:

```
🔴 🔴 🔴 🔵 🔵 🔵 🔵 🔵 🟢 🟢 🟢 🟢 🟢 🟢 🟢 🟢 🟢 🟢 🟢 🟢
```

Consecutive LEDs of the same color: the first becomes a **Leader**, the others become **Followers**.

```
🔴 L  🔴 F  🔴 F  🔵 L  🔵 F  🔵 F  🔵 F  🔵 F  🟢 L  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F  🟢 F
```

| Badge | Meaning |
|-------|---------|
| `L` | **Leader** - color is sent |
| `F` | **Follower** - follows the leader's color |

> **Groups formed:** 3 \| **Leaders:** 3

---

## Step 2 - Group Sizes

Each group has a size (leader + followers):

| Group | Color | Size |
|-------|-------|------|
| 1 | 🔴 Red | 3 |
| 2 | 🔵 Blue | 5 |
| 3 | 🟢 Green | 12 |

> **Size array:** `[3, 5, 12]`

---

## Step 3 - RLE Encoding of Sizes

Equal consecutive sizes are compressed into `count × size`:

| RLE Entry | Color |
|-----------|-------|
| `1×3` | 🔴 Red |
| `1×5` | 🔵 Blue |
| `1×12` | 🟢 Green |

> **RLE entries:** `1×3, 1×5, 1×12`

---

## Step 4 - Payload Sent to Firmware

### Leader Colors

```
🔴 Red    🔵 Blue    🟢 Green
```

> `3 leaders × 9 bytes = 27 bytes`

### RLE Map

```
1×3    1×5    1×12
```

> `3 entries × 4 bytes = 12 bytes`

### Savings

| Method | Bytes |
|--------|-------|
| **With RLE** | **39 bytes** (39 × 3 = 117 bytes raw equivalent) |
| **Without RLE** | 60 bytes |

```
Without RLE: ████████████████████████████████████  60 bytes
With RLE:    ████████████████  39 bytes
```

> ✅ **Savings: 65% fewer bytes sent!**

---

## Example with Actual Compression

What happens when you have consecutive groups of the **same size**:

```
🟠 L  🟠 F  🟣 L  🟣 F  🟡 L  🟡 F  🟢 L  🟢 F  🟤 L  🟤 F  🟤 F
```

| Group | Color     | Size |
|-------|-----------|------|
| 1 | 🟠 Orange | 2 |
| 2 | 🟣 Purple | 2 |
| 3 | 🟡 Yellow | 2 |
| 4 | 🟢 Green  | 2 |
| 5 | 🟤 Brown  | 3 |

> **Sizes:** `[2, 2, 2, 2, 3]`
> **RLE:** `4×2, 1×3` - 4 groups of size 2, 1 group of size 3
> **Instead of 5 entries, you only send 2!**

---

## Byte Padding (255 Limit)

If a group has **more than 255 followers**, it is split:

```
1×300  →  1×255  +  1×45
```

---

## Efficiency Check

The algorithm calculates whether compression is worth it:

```
(leadersTot + rleEntriesTot) > ledTot  →  RLE disabled
```

If the RLE map weighs more than the raw data, **all LEDs become leaders** and data is sent uncompressed.

### ✅ RLE Active

> 20 LEDs, 3 leaders → 27 + 12 = 39 < 60 bytes

### ❌ RLE Disabled

> 10 LEDs, 10 leaders (all different colors) → 90 + 20 = 110 > 60 bytes

---

## LED Grouping - `groupBy`

When you have **hundreds of physical LEDs** around a monitor, sending one color per LED is wasteful. Human vision can't easily distinguish individual LEDs from a distance.

The `groupBy` parameter groups **N consecutive physical LEDs** into a single **virtual LED** - all N physical LEDs share the same color.

### Visual Example: `groupBy = 4`

Each virtual LED (large circle) controls 4 physical LEDs (small squares below it). All 4 physical LEDs share the virtual LED's color:

| 🔴 | 🔵 | 🟢 | 🟢 | 🟠 | 🟣 |
|:--:|:--:|:--:|:--:|:--:|:--:|
| ●●●● | ●●●● | ●●●● | ●●●● | ●●●● | ●●●● |
| ████ | ████ | ████ | ████ | ████ | ████ |
| *phys* | *phys* | *phys* | *phys* | *phys* | *phys* |

The data stream only sends 6 virtual LEDs instead of 24 physical LEDs - a **4× reduction** before any RLE compression.

### Impact on Bandwidth

| | Without groupBy | With groupBy = 5 |
|---|---|---|
| Physical LEDs | 100 | 100 |
| **Virtual LEDs (sent)** | 100 | **20** (÷5) |
| Raw bytes (no RLE) | 100 × 3 = **300** | 20 × 3 = **60** |
| With RLE (typical) | ~90 bytes | **~15 bytes** |
| **Total savings** | - | **~95% less data!** |