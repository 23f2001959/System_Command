# 🟢 STEP 1: Understand Modes (Very Important)

`vi` has 3 main modes:

1️⃣ **Normal mode** → For commands
2️⃣ **Insert mode** → For typing
3️⃣ **Command mode** → For saving, quitting (`:`)

When you open:

```bash
vi file.txt
```

You are in **Normal mode**.

Press:

* `i` → Insert mode
* `<ESC>` → Back to Normal mode
* `:` → Command mode

---

# 🟢 STEP 2: Basic Practice Commands

## ✏ Insert Text

* `i` → Insert before cursor
* `a` → Insert after cursor
* `o` → New line below

---

## 🧭 Cursor Movement (Super Important)

* `h` → Left

* `l` → Right

* `j` → Down

* `k` → Up

* `w` → Jump to next word

* `b` → Jump back word

* `0` → Beginning of line

* `$` → End of line

Practice this a lot!

---

# 🟢 STEP 3: Editing Commands

## ✂ Delete

* `x` → Delete character
* `dd` → Delete entire line
* `dw` → Delete word

## 📋 Copy & Paste

* `yy` → Copy line
* `p` → Paste below
* `yw` → Copy word

## ↩ Undo / Redo

* `u` → Undo
* `Ctrl + r` → Redo

---

# 🟢 STEP 4: Save & Exit

In Normal mode:

* `:w` → Save
* `:q` → Quit
* `:wq` → Save and quit
* `:q!` → Quit without saving

---

# 🟢 STEP 5: Search & Replace

## 🔎 Search

```
/word
```

Press `n` for next match.

## 🔁 Replace

```
:%s/old/new/g
```

Replace all "old" with "new".

---

# 🟢 STEP 6: Advanced Cool Tricks

* `gg` → Go to top of file
* `G` → Go to bottom
* `5dd` → Delete 5 lines
* `5yy` → Copy 5 lines
* `>>` → Indent line
* `<<` → Remove indent

---