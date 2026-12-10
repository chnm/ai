---
title: "Teach Zotero to Read Publishers' Websites"
dek: "Use AI to write the small translator that lets Zotero capture a book's metadata from a publisher's page."
date: 2026-11-11
authors: ["Zachary M. Schrag"]
image: "uva-press-icon.png"
level: "Easy"
tools: ["Zotero", "Zotero Connector", "Any LLM"]
tags: ["Bibliography", "Secondary Sources", "Zotero"]
---

A fresh installation of Zotero can capture a book's metadata (author, title, etc.) from Google Books, Amazon, or a library catalog, but not from publishers' websites. This procedure explains how to generate and install the code that will extend Zotero's functionality to those websites. You will need some familiarity with Zotero, the Zotero desktop app installed on your computer, and the Zotero browser extension.

## Problem

Zotero is reference management software that can quickly capture metadata from websites and online databases. One of its best features is its ability to recognize different kinds of media, so it can then store each metadata item (author, title, publisher, etc.) correctly and use those items to generate citations in a range of styles.

For example, if you search Google Books for George Oberle’s *Creating an Informed Citizenry*, the Zotero browser extension will display a blue book icon.

{{< figure src="google-books-icon.png" alt=`The Zotero Connector showing a book icon on the Google Books page for Creating an Informed Citizenry` caption="On Google Books, the Zotero Connector shows a book icon." >}}

Click on that, and the metadata flows into your desktop client, which can then format a footnote: George D. Oberle, *Creating an Informed Citizenry: Knowledge and Democracy in the Early American Republic* (University of Virginia Press, 2025).

Unfortunately, if you view the same title on the publisher’s webpage, Zotero instead displays a blue folded-corner document icon. This shows that the browser extension does not recognize the page as a book listing.

{{< figure src="uva-press-icon.png" alt=`The Zotero Connector showing a web-page icon on the UVA Press page for the same book` caption="<em>Creating an Informed Citizenry</em> -- UVA Press, accessed November 10, 2026, https://upress.virginia.edu/title/10158/" >}}

You can still click on the icon, but now Zotero will register the page as a web page and produce the following citation:


This is frustrating to those of us who often learn of new books from publishers’ websites.

## Causes

Zotero’s ability to capture metadata from a website depends on its access to a “translator,” a small JavaScript file, with a .js extension.

When you download Zotero, it comes with hundreds of these translators, giving the browser extension the ability to recognize websites ranging from ABC News Australia to ZOBODAT (Zoological Botanical Database), with major book databases (such as Amazon and Google Books) along the way. But the client does not ship with translators for individual university presses, so it defaults to capturing the metadata for the website, rather than for the book listed on the website.

Prior to the arrival of AI, writing new translators required a knowledge of JavaScript, but now AI can write the needed code.

## Steps

I have appended AI-generated instructions, which cover multiple contingencies, but the basic process is relatively simple.

1.  Navigate to a publisher’s listing for a book and copy the URL. For example, the URL for UVA Press’s listing of *Creating an Informed Citizenry* is https://www.upress.virginia.edu/title/10158

2.  Ask AI to generate a translator. In many cases, a prompt consisting of just two words and the URL will suffice: e.g.,\
    “zotero translator https://www.upress.virginia.edu/title/10158/”.\
    (This prompt to GPT-5.4 produced a working translator on the first try.)

3.  Move the file to your Zotero translator folder. For instructions on finding the folder, see [Step 3](#step-3-save-the-file-in-the-zotero-translators-folder) of the AI-generated instructions.

4.  Reset the Zotero Connector’s translators. This is the hardest step, so see [Step 4](#step-4-reset-the-zotero-connector) of the AI-generated instructions.

5.  Quit Zotero desktop and reopen it.

6.  Open a new browser window and go to the publisher’s website. For whatever reason, refreshing the page doesn’t seem to suffice.

Occasionally this will take some iteration. For example, some publishers’ sites use one book’s listing to advertise other books, in which case the first effort at the translator may pick up those books’ metadata. Just explain to your AI what happened, and it will generate a revised translator.

## Next steps

Creating a translator for a publisher is the simplest Zotero translator task that I know. Once you have become familiar with it, you can also request translators for blogs, serials, and other sites that are not working with Zotero as you might wish.

If you make a lot of translators, you can speed up the installation process by creating a shortcut to your translators folder. I have such a shortcut on my Mac Finder sidebar.

## Using AI to Create a Zotero Translator for a Publisher Website

*The instructions below were generated by Claude Fable 5.1.*

### What a translator is

A Zotero translator is a small JavaScript file that tells the Zotero Connector (the browser extension) how to read a particular website: which pages describe a book or article, and where on the page the title, authors, publisher, date, ISBN and other fields live. Zotero ships hundreds of them, one per site or site family, which is why the Connector's toolbar icon changes shape on JSTOR, Amazon, or a library catalog.

Every translator has two main functions. `detectWeb` looks at a page and returns an item type (such as book) if it recognizes it; the Connector uses that answer to decide which icon to show. `doWeb` then scrapes the page and saves the item. Translators live as plain .js files in a translators folder inside your Zotero data directory, so you can add your own without touching Zotero itself.

Small and mid-size publishers (university presses especially) often have no translator, or the publisher has redesigned its site and broken the old one. Writing a translator by hand requires JavaScript and knowledge of Zotero's conventions; an AI assistant can do most of that work if you give it the right inputs and then test the result carefully. This guide walks through that process using the University of Virginia Press as an example: <https://www.upress.virginia.edu/title/10158/>.

### Step 1: Confirm that a translator is needed

The Connector's toolbar icon is the diagnostic. Open a book's page on the publisher site and look at the Zotero button in your browser toolbar.

| **What the icon shows** | **What it means** | **Do you need a translator?** |
|----|----|----|
| A book icon (small blue-and-white book) | A site translator recognized the page as a book | No. Click it and check the saved metadata; if fields are wrong, the existing translator needs fixing rather than a new one |
| A folder icon | A translator recognized a list of books (a search result or series page) | No, the site is covered |
| A gray web-page icon | No translator matched. Zotero will fall back to generic "Embedded Metadata" and save a Web Page item, often with only a title and URL | Yes |
| A document/article icon on a book page | A generic translator (Embedded Metadata, DOI) fired but guessed the wrong item type | Probably; test by saving and inspecting the result |

Before writing anything, do three quick checks:

1.  Hover over the icon. The tooltip names the translator that will fire (for example "Save to Zotero (Embedded Metadata)"). Anything other than a site-specific name means no dedicated translator exists.

2.  Save the item once anyway and look at it in Zotero. If the generic result already has the right item type, title, authors, publisher, date and ISBN, you may not need a custom translator at all.

3.  Check whether Zotero already has one you simply haven't received yet. Search the translator list at <https://github.com/zotero/translators> for the publisher's name. If one exists, click Update Translators in the Connector (see Step 4) rather than writing a new one.

If the icon stays generic and the saved item is poor, continue to Step 2.

### Step 2: Request the translator from the AI

Start with the quick version. An assistant that can browse the web (Claude with web search, for example) usually produces a working translator from the URLs alone. The extra material in 2b is for when it does not.

#### 2a. Quick first attempt

Pick two or three book URLs from the site. If you can, include one with multiple authors or an editor and one in a series, so the translator is tested against the variations the site uses. Add a listing URL (a subject or series page) if you want the folder icon to work there too. Then ask:

{{< prompt title="Quick first attempt" >}}
Write a Zotero web translator for the University of Virginia Press website.

Example book pages:
- https://www.upress.virginia.edu/title/10158/
- [one or two more]

Listing page: [subject or series URL, optional]

Fetch the pages, work out where the metadata is in the HTML, and return the complete .js file ready to drop into Zotero's translators folder. Use a fresh UUID as translatorID, follow the conventions of the zotero/translators repository, and include at least one test case.
{{< /prompt >}}

Save the reply as `University of Virginia Press.js`: plain text, with a .js extension, not .txt or .js.txt. On a Mac, TextEdit will try to save rich text; use a code editor (VS Code, BBEdit) or choose Format → Make Plain Text first. Then go to Step 3. If Step 6 shows the book icon and correct fields, you are done.

#### 2b. If the first attempt fails

Go back to the same chat and supply what the AI was guessing at. Add only what the symptom calls for.

1.  **The page source**, if the icon stays gray or most fields come back empty. Sites built with JavaScript frameworks often serve the AI's fetcher a nearly empty page; what you see in the browser is what the translator will actually run against. Right-click the book page, choose View Page Source (Cmd-U on a Mac, Ctrl-U on Windows), select all, copy, and paste it into the chat or attach it as an .html file. If it is very long, the \<head\> section plus the block containing title, author, and publication details is enough.

2.  **The expected record**, if the item saves but specific fields are wrong. List the fields and the correct values as they appear on the page: item type (Book), title and subtitle, each author or editor with role, publisher, place, date, ISBN, pages, series, abstract. Name only the ones that failed.

3.  **The exact symptom and any error text**: gray icon, wrong item type, empty field, or the red error from the Translator Editor (see Troubleshooting).

A fuller prompt for this round:

{{< prompt title="Revision prompt" >}}
The translator did not work: [symptom]. Attached is the HTML source of https://www.upress.virginia.edu/title/10158/.

Revise it so that:
- detectWeb returns "book" on /title/ pages and "multiple" on listing pages.
- doWeb saves a Book item with title, subtitle, authors and editors with the correct creator type, publisher "University of Virginia Press", place "Charlottesville", date, ISBN, number of pages, series, and abstract, plus a snapshot.
- It prefers structured data on the page (JSON-LD, schema.org, Open Graph, Dublin Core meta tags) and falls back to CSS selectors on the visible page.
- It uses Zotero's helpers (attr, text, ZU.cleanAuthor, ZU.cleanISBN, ZU.strToISO) and treats every field as optional so a page missing one does not break the rest.

Return the complete corrected .js file, not a patch.
{{< /prompt >}}

### Step 3: Save the file in the Zotero translators folder

Translators live in a translators subfolder of your Zotero data directory, not inside the Zotero application. The data directory is the folder that also holds zotero.sqlite and your storage folder.

1.  Find the data directory. In Zotero, open Settings (Zotero → Settings on a Mac, Edit → Settings on Windows), go to **Advanced → Files and Folders**, and click **Show Data Directory**. The default locations are:

| **System** | **Default data directory** |
|------------|----------------------------|
| macOS      | /Users/\<you\>/Zotero      |
| Windows    | C:\Users\\\<you\>\Zotero   |
| Linux      | ~/Zotero                   |

2.  Open the translators folder inside it. It already contains several hundred .js files; that is the right place.

3.  Copy your new file in, for example University of Virginia Press.js. Do not put it in a subfolder.

4.  Check the file name: no .txt suffix, and a unique name that does not collide with an existing translator. If a translator with the same label or translatorID already exists, Zotero will load only one of them.

Two cautions about this folder:

- **Reset Translators…** in Zotero desktop's own settings deletes everything in this folder, your file included (see Step 5). Keep a backup copy somewhere else, such as a Zotero translators folder in your Documents.

- Zotero's automatic translator updates will overwrite a file only if its translatorID matches one on Zotero's server. A fresh UUID (which you asked the AI for in Step 2) protects your file from that.

### Step 4: Reset the Zotero Connector

The Connector (the browser extension) keeps its own cached copy of the translators and refreshes it from the running Zotero desktop app. Clearing that cache is usually all it takes to pick up a new file, so try it first. Zotero desktop must be open.

1.  Open the Connector preferences. In Chrome, Edge, or Brave: right-click the Zotero toolbar button and choose **Options** (or go to the Extensions page, find Zotero Connector, click Details, then Extension options). In Firefox: right-click the button and choose **Manage Extension**, then the Preferences tab. In Safari: Safari → Settings → Extensions → Zotero Connector → Preferences.

2.  Go to the **Advanced** tab.

3.  Under Translators, click **Reset Translators**. In the Connector this button is safe: it discards the cached copy and fetches a fresh set from Zotero desktop. **Update Translators** also works but only picks up changes it detects; Reset is more reliable when you have just added a file.

4.  Reload the publisher's page in the browser (a hard reload, Cmd-Shift-R or Ctrl-Shift-R, if the icon does not change).

If the Connector button now shows the book icon, skip to Step 6. If it is still the gray web-page icon, Zotero desktop has not loaded the file yet; continue to Step 5.

### Step 5: Restart Zotero desktop

Zotero reads the translators folder when it starts, so a file added while it is running may not reach the Connector until Zotero restarts.

1.  Quit Zotero completely (Zotero → Quit Zotero, or Cmd-Q on a Mac). Closing the window is not enough on macOS.

2.  Reopen Zotero.

3.  Optional check: open **Tools → Developer → Translator Editor**, click **Open**, and look for your translator's label in the list. If it is there, Zotero loaded it. If the editor asks for a translator directory the first time, point it at the translators folder from Step 3.

4.  Repeat Step 4 so the Connector fetches the refreshed set, then reload the page.

**Do not click Reset Translators… in Zotero desktop.** The button in Settings → Advanced (under Files and Folders or Database Maintenance, depending on version) has the same name as the Connector's but does the opposite: it deletes every file in the translators folder, your custom one included, and restores Zotero's bundled set. It is not a reload. If you click it by accident, copy your file back from the backup you made in Step 3.

The Connector only reads translators from the desktop app while Zotero is open. If Zotero is closed, the Connector falls back to translators downloaded from zotero.org, which will never include your custom file.

### Step 6: Verify the translator fires and saves correct metadata

**Is it firing?** Open one of the example book pages and look at the Connector button.

- The icon should now be the **book icon**. Hover over it: the tooltip should read "Save to Zotero (University of Virginia Press)" or whatever label you gave the translator. That confirms detectWeb matched the URL and returned book.

- On a search or subject listing page, you should see the **folder icon**, and clicking it should open a checklist of the books on the page.

- If the icon is still the gray web-page icon, detectWeb is not matching. Go to Troubleshooting.

**Is the metadata right?** Click the icon to save the book, then open it in Zotero and compare field by field against the publisher's page.

| **Field** | **What to check** |
|----|----|
| Item Type | Book, not Web Page or Document |
| Title | Full title; subtitle present after a colon; no publisher name, no trailing " \| University of Virginia Press" |
| Authors / Editors | One creator per line, last name and first name split correctly, editors marked as Editor, no "Edited by" or "and" left in a name |
| Publisher | University of Virginia Press |
| Place | Charlottesville (if the AI included it; some translators omit place) |
| Date | Year, or full date in ISO form if the page gives it |
| ISBN | 13-digit ISBN with no spaces; if the page lists hardcover and paperback ISBNs, note which one was chosen |
| \# of Pages | A number, not "256 pp." |
| Series | Series name if the book belongs to one |
| Abstract | The publisher's description, without HTML tags or "Read more" text |
| URL and Accessed | Page URL and today's date |
| Attachments | A snapshot attached, if you asked for one |

Test at least three different books, including the edge cases you chose in Step 2 (multiple authors, an edited volume, a book in a series). A translator that works on one page and fails on the next usually relied on a selector that only appears on some pages.

For a more rigorous check, open **Tools → Developer → Translator Editor** in Zotero, load your translator, paste a book URL into the Browser tab, and click **Run detectWeb** and **Run doWeb**. The Output pane shows every field the translator would save, without adding anything to your library, and prints JavaScript errors you would otherwise never see.

### Step 7: Troubleshooting

Work through the table from the top; most problems are in the first three rows.

| **Symptom** | **Likely cause** | **What to do** |
|----|----|----|
| Icon never changes from the gray web-page icon | The Connector has not received the file | Confirm Zotero desktop is running; click Reset Translators in the Connector's Advanced tab and hard-reload the page; if still gray, quit and reopen Zotero, then reset the Connector again |
| Still gray after resetting | File not where Zotero looks, or wrong extension | Open Show Data Directory → translators and confirm the file is there and ends in .js, not .js.txt. On a Mac, turn on Finder → Settings → Advanced → Show all filename extensions |
| Still gray, file is in place | Zotero refused to load it because the header block is malformed | Open Tools → Developer → Translator Editor → Open. If your label is missing from the list, the JSON header (the block between the first { and }) has a syntax error: a missing comma, a trailing comma, or smart quotes. Ask the AI to validate the header |
| Loads in the Translator Editor but icon stays gray | target regex does not match the real URL | Compare the regex with the address bar. Common misses: http vs https, www. present or absent, a trailing slash, or Zotero escaping. Ask the AI to loosen the pattern |
| Icon is right but clicking it saves nothing or shows an error | doWeb threw a JavaScript error | Run doWeb in the Translator Editor and read the red error in the Output pane. Paste the error and the surrounding code back to the AI |
| Saved item is a Web Page with a bare title | detectWeb returned false and Embedded Metadata ran instead | Same as the regex case above, or detectWeb is checking for a page element that does not exist on this page |
| Some fields empty or wrong | A CSS selector or meta tag the AI guessed is not on the page | In the browser, right-click the missing value and choose Inspect to see its real HTML; give that snippet to the AI and ask it to update the selector |
| Authors appear as a single name, or "and" is in the name | Author string not split | Ask the AI to split on commas and "and" and run each name through ZU.cleanAuthor(name, "author") |
| Works on one book, fails on another | Page layout differs (no subtitle, no series, two ISBNs) | Send the AI the HTML of the failing page and ask it to make each field optional |
| Worked yesterday, gray today | Zotero's automatic update replaced it, or Reset Translators was clicked in Zotero desktop | Restore from your backup copy; check that translatorID is a unique UUID |
| Translator fires in the Translator Editor but not in the browser | Editor and Connector are using different copies | Reset Translators in the Connector again; make sure only one Zotero instance is running |

**Getting diagnostic output.** If the table does not resolve it, turn on logging. In the Connector's Advanced tab, under Debug Output Logging, check Enable Logging, reproduce the problem, then View Output. In Zotero desktop, Help → Debug Output Logging → Enable does the same for the desktop side. Both logs name the translator that ran and print any errors; paste the relevant lines to the AI.

**Iterating with the AI.** Each round trip is the same: describe the symptom, paste the exact error or the HTML snippet, and ask for the complete corrected file rather than a patch. Replace the file in the translators folder, click Reset Translators in the Connector, and reload the page; if the icon does not change, quit and reopen Zotero and reset the Connector again. Keep the old version until the new one is confirmed working.

**Disable plugins when in doubt.** Some Zotero plugins modify or add translators. If behavior is inconsistent, disable plugins (Tools → Plugins), restart Zotero, and retest.

### Optional: editing in the Translator Editor and contributing upstream

Zotero 7 includes a translator development environment (long called Scaffold) at **Tools → Developer → Translator Editor**. You do not need it for the basic workflow above, but it shortens the test loop considerably.

- **Open** loads any installed translator, including yours, into a code editor with syntax checking.

- The **Browser** tab loads a live page; **Run detectWeb** and **Run doWeb** execute against it and print results to the Output pane without saving to your library.

- **Save** writes the file back to the translators folder and prompts Zotero to reload it, so you can skip the quit-and-reopen step. You still need Reset Translators in the Connector afterwards.

- The **Tests** tab can record a test case from the current page, which is what the Zotero team expects in a submitted translator.

If the translator works well, consider contributing it so every Zotero user of that publisher benefits. Fork <https://github.com/zotero/translators>, add your file with at least one passing test case, and open a pull request. Zotero's contribution notes are at <https://www.zotero.org/support/dev/translators>. A translator in the official repository will also survive Reset Translators and arrive automatically on all your machines, which a local file never will.

### Sources

- Zotero, [Scaffold: an IDE for Zotero translators](https://www.zotero.org/support/dev/translators/scaffold)

- Zotero, [Translator development](https://www.zotero.org/support/dev/translators)

- Zotero, [Connector preferences: Advanced](https://www.zotero.org/support/connector/preferences/advanced)

- Zotero, [Settings: Advanced](https://www.zotero.org/support/preferences/advanced)

- Zotero Forums, [Confusing "Reset Translators" buttons](https://forums.zotero.org/discussion/132730/confusing-reset-translators-buttons)
