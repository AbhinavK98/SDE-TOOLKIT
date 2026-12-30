---
name: leetcode-solution-post
description: >-
  End-to-end LeetCode solution publisher and archiver. Generates a catchy,
  beginner-friendly LeetCode Solution post covering ALL 3 approaches (Brute
  Force, Better, Optimal) with Title, Intuition, step-by-step Approaches + Dry
  Run, Complexity in $$...$$ math, and clean multi-language Code tabs
  (Python3, C++, Java) for every approach; then uses the browser subagent to open LeetCode, fill the Title & Solution editor, publish
  the post, add an "Add your query here" comment on the published post, grab
  the published solution URL, archive the article topic-wise under
  LeetCode-Solution-Articles/<Topic>/, and link it in the matching .py file.
  Invoke with /leetcode-solution-post or whenever sharing a LeetCode draft or
  published solution URL.
---

# Student-Friendly LeetCode Solution Post, Publisher & Archive

This skill automates the full end-to-end LeetCode solution workflow when you
run `/leetcode-solution-post`:

1. **Generate** a catchy, beginner-friendly post covering all 3 approaches
   (**Brute Force → Better → Optimal**).
2. **Publish & Comment on LeetCode** via the `browser` subagent: open
   LeetCode's Solution editor, enter the Title and Solution Markdown, publish,
   add a comment inviting student questions (`"Add your query here! ..."`),
   and capture the published solution URL.
3. **Archive & Link Locally**: save the article under
   `LeetCode-Solution-Articles/<Topic>/`, update both `README.md` index files,
   and link the URL + article path in the matching `.py` question file.

> If the user explicitly asks for **"draft only"** / **"no browser"**, skip Step 2
> and wait for them to paste the published URL (then run Step 3). If the user
> directly pastes an already-published `leetcode.com/problems/.../solutions/...`
> URL, jump straight to Step 3.

---

## Step 1: Generate the LeetCode Solution Post

### Input Handling
- If the user pastes code or a template, use it as the starting point (fixing any
  bugs or inaccurate complexity labels).
- If the user provides only a problem URL, name, or invokes
  `/leetcode-solution-post` without pasting code, read the active/open `.py`
  file in the workspace (or search `DSA/` for the matching problem file). If
  none exists, solve the problem from scratch across all 3 approaches.
- Even if the draft shows only 1 or 2 approaches, always present the full 3-step
  progression (**Brute Force → Better → Optimal**) so students understand how
  each optimization improves on the previous one.

### Output Structure (Always print in chat too as backup)

1. **Catchy Title (separate copyable `text` block)**
   - High-click-through, beginner-friendly title for LeetCode's Title box.
   - **Always mention all 3 languages (`Python3`, `C++`, `Java`)** along with
     the number of approaches (`3 Approaches`), progression (`Brute Force → ... → O(...)`),
     and a beginner-friendly hook.
   - Example:
     `🔥 3 Approaches: Brute Force → Two Pointers → O(n) Hash Map | Python3 • C++ • Java | Beginner-Friendly`

2. **Solution Body (single copyable ````markdown ... ```` block)**
   Wrap the entire post inside a 4-backtick block (````` ````markdown `````):
   - **`# Intuition`**: Open with a 1–2 sentence plain-English "aha" insight, then
     summarize why each of the 3 approaches improves on the previous one.
   - **`# Approach`**: Step-by-step plain-English walkthrough for **1. Brute
     Force**, **2. Better**, and **3. Optimal**, plus a **Quick Dry Run**
     table/trace for the Optimal approach and at least one common student gotcha.
   - **`# Complexity`**: Comparison table/bullets covering Time and Space
     complexity for **all 3 approaches** using `$$...$$` math delimiters
     **without** wrapping `$$...$$` in backticks (e.g. `$$O(n^2)$$`,
     `$$O(n \log n)$$`, `$$O(n)$$`, `$$O(1)$$` — bare inside prose/table cells).
   - **`# Code`**: Clean, runnable, bug-free `class Solution` code for **ALL 3
     approaches** AND **ALL 3 languages (`Python3`, `C++`, `Java`)**. Under each
     approach subheading (`### 1. Brute Force`, `### 2. Better ...`,
     `### 3. Optimal ...`), place the 3 LeetCode tab blocks consecutively
     (with no extra headings between them so LeetCode groups them into tabs):
     - ```` ```python3 [] ````
     - ```` ```cpp [] ````
     - ```` ```java [] ````
     Use exact LeetCode `Solution` signatures for each language and add concise
     inline comments explaining *why*.

---

## Step 2: Publish on LeetCode & Add Comment (`browser` Subagent)

Invoke the `browser` subagent (`invoke_subagent` with `TypeName: "browser"`)
and pass the **exact problem URL**, **exact Title string verbatim**, **exact
Markdown body verbatim**, and **exact comment text verbatim** (never summarize
or alter them).

### Instructions to Include in the `browser` Subagent Prompt

1. **Navigate & Open Solution Composer**:
   - Go to `https://leetcode.com/problems/<slug>/solutions/` (or open the problem
     page → **Solutions** tab → **Write Solution**).
   - If LeetCode requires opening an **Accepted submission** first to compose a
     solution, check the **Submissions** tab for the latest **Accepted**
     submission and click its **Solution** / **Post Solution** button.
   - **Auth / CAPTCHA / Submission Gate**:
     - If the user is **not logged in**, if a **CAPTCHA / Cloudflare / human
       verification** appears, or if **no Accepted submission exists** and
       LeetCode blocks posting without one: **STOP immediately** and report
       `PAUSED` with the exact reason so the user can complete login, CAPTCHA, or
       submission in the visible browser tab. Never attempt to bypass a CAPTCHA
       or security check.
2. **Fill the Post Fields**:
   - Enter the exact **Title** into the Title input field.
   - Replace the default editor template (`# Intuition ...`) with the exact
     **Solution Markdown Body** (preserving newlines and code fences cleanly).
   - Add relevant tags if required (include `Python3`, `C++`, and `Java`, plus
     matching topic/pattern tags such as `Hash Table`, `Array`, `Two Pointers`,
     etc.).
3. **Publish & Capture URL**:
   - Click **Post** (Publish) and wait for the page to redirect to the live
     published solution URL (`https://leetcode.com/problems/<slug>/solutions/<id>/...`).
   - Record the exact published URL from the address bar.
4. **Add the Query Comment**:
   - On the published solution page, scroll to the **Comments** section, enter:
     `Add your query here! Feel free to ask any doubts about any of the 3 approaches.`
   - Submit the comment and confirm it appears under the post.
5. **Return Result**:
   - Reply with the exact **published solution URL** and confirm that both the
     article and the comment were posted.

### Resuming After a Pause
If the `browser` subagent pauses (for login, CAPTCHA, or submission), tell the
user clearly what action is needed in the browser tab and wait for their reply.
When they confirm, call `send_message` with that **same** `browser` subagent's
`conversationId` so it continues in the open tab (never spawn a second browser
subagent for the same flow).

---

## Step 3: Archive Locally & Link in `.py` File

As soon as the published solution URL is obtained (either returned by the
`browser` subagent in Step 2 or pasted directly by the user):

### Topic Folder Mapping (`LeetCode-Solution-Articles/<Topic>/`)
Use the matching topic folder (creating `<Topic>/README.md` if a new topic is
needed):
- `Arrays`
- `Strings`
- `Binary_Search`
- `Linked_List`
- `Stack_And_Queue`
- `Recursion_And_Backtracking`
- `Trees`
- `Graphs`
- `Heap_And_Greedy`
- `Dynamic_Programming`

### Archiving Steps
1. **Locate Matching `.py` File**:
   - Find `qXX_lc_XXXX_*.py` in `DSA/` (starting from the active file or
     searching `DSA/` by LeetCode number/slug).
   - Extract the 4-digit padded number (e.g. `0167`), snake_case slug (e.g.
     `two_sum_ii`), Topic folder, and Pattern name.
2. **Save Article Markdown**:
   - Path: `LeetCode-Solution-Articles/<Topic>/lc_<XXXX>_<slug>.md`
   - Header format:
     ```markdown
     # <Catchy Title>

     - **Problem:** [#<Num>. <Name>](https://leetcode.com/problems/<slug>/) (<Difficulty>)
     - **Topic:** <Topic>
     - **Pattern:** <Pattern>
     - **Published LeetCode Solution:** [View on LeetCode](<published_url>)
     - **Practice Code:** [<py_filename>](../../DSA/<url_encoded_relative_path>)

     ---
     ```
   - Followed by the full `# Intuition`, `# Approach`, `# Complexity`, `# Code`
     article.
3. **Update Both `README.md` Indexes**:
   - Add a row in `LeetCode-Solution-Articles/<Topic>/README.md`.
   - Increment the topic count and add a row under `## All Published Articles`
     in `LeetCode-Solution-Articles/README.md`.
4. **Link Inside the `.py` Question File**:
   - Add `My Solution Link: <published_url>` and
     `My Solution Article: LeetCode-Solution-Articles/<Topic>/lc_<XXXX>_<slug>.md`
     right after `Question Link:` in the `.py` file's docstring.
5. **Verify & Report**:
   - Run `python3 <py_file>` to verify the file runs cleanly.
   - Share the published LeetCode link, archived article link, and updated `.py`
     file link back to the user in chat.
