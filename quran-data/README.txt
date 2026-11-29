QURAN ROOTS DATA - folder layout
================================

quran-data/
  index.html        the Quranic Root Finder page (reads the data folder)
  data/
    index.js        list of available surahs (window.quranIndex)  <- update when a surah is added/changed
    surah-001.js    Al-Fatihah       (complete, 7 of 7 ayahs)
    surah-002.js    Al-Baqarah       (partial, ayahs 1-83 of 286)
    surah-003.js    Ali 'Imran       (partial, ayahs 1-80 of 200)
    roots.js        shared root dictionary, each root once (optional to use)
  loader.js         loadSurah(n) - loads a surah file when needed
  example.html      tiny working example of the above

HOW THE PAGE WORKS NOW
----------------------
index.html no longer contains data. When it opens it reads data/index.js, loads every surah file
listed there, builds its root/word/meaning indexes, and then enables search.
Search, voice, themes and the display are unchanged.
Keep index.html and the data folder together. Opening index.html directly from your computer also works.

HOW YOUR OWN HTML CHANGES (if you use a different page)
-------------------------------------------------------
Before: one <script src="...master.js"> that loaded everything.
Now:    <script src="data/index.js"></script>
        <script src="loader.js"></script>
and wherever the page needs a surah:  loadSurah(2).then(function (surah) { ... });

After loadSurah(n) finishes, the surah is inside window.quranDatabase, in the same format as before.
Do not read window.quranDatabase for a surah before loading it.

ADDING A NEW SURAH (e.g. Surah 3)
---------------------------------
1. Put surah-003.js into the data/ folder.
2. Replace data/index.js with the new index I send (it has the extra entry).
3. Commit and push. No other file changes.

ADDING MORE AYAHS TO A SURAH THAT IS ALREADY HERE (e.g. 2:84-88)
----------------------------------------------------------------
The surah-002.js file is REPLACED by the new version (it then contains 2:1-88).
Also replace data/index.js (its "version" number goes up, so browsers fetch the new file).

UPLOADING TO GITHUB
-------------------
- The website upload takes files up to 25 MB; every surah file here will be far smaller.
- Keep the folder structure exactly as above (data/ inside the repository folder).
- Do not rename the files; the index points to them by name.

TROUBLESHOOTING (page v2)
-------------------------
Under the search box, next to the voice-language selector, the page shows a status line:
  "Dataset ready: 2 surah(s), 72 ayahs, 258 roots · page v3 · data v8"   -> everything loaded.
  "... · ⚠ Could not load data/surah-002.js"                              -> that file is missing or the
        folder is in the wrong place; search still works for the surahs that did load.
  "Dataset not found — make sure the data folder ..."                     -> data/index.js was not found.
        Keep index.html and the data folder together, and open the page from a web address
        (for example GitHub Pages) or from a browser, not from a file-manager preview.
If search ever seems dead, read this line first and tell me what it says.

Display notes (page v4)
-----------------------
Each ayah shows word cards with one short meaning per word. Tapping a word that has a root
shows the root, its meaning, and up to 4 related words with a short phrase from their ayah.
The English / اردو switch (top right) changes glosses, meanings and translations together.
Short word meanings are taken from "contextualEnglish" / "contextualUrdu". To override one,
add "glossEn" and/or "glossUr" to that word in a surah file; the page uses them when present.
