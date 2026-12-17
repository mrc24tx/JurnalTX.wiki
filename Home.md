# JurnalTX – Desktop Journaling Application for Linux

Latest: **Version 1.4.0**

<img width="200" height="200" alt="logojurnaltx" src="https://github.com/user-attachments/assets/3aba1629-acb1-4aac-ae92-1756546cc593" style="pading-top:25; padding-bottom:24" />

<br>
<br>

**JurnalTX** is a desktop journaling application specifically designed for Linux operating systems (tested and running smoothly on Ubuntu 24.04). This application is **lightweight**, **simple**, and can be utilized for various personal and private note-taking needs, such as managing assignments, work, projects, personal diaries, and other important records.

**Journaling** and **note-taking** are two essential activities that promote organization, track sequential steps, and provide thorough documentation for assignments and projects. Human memory is inherently limited. Many inventors and experts frequently have their personal notes examined to understand their perspectives, discoveries, or life experiences, which often serve as historical or biographical references. Documenting personal growth and positive milestones along life's journey also becomes a cherished form of memorabilia. All of this can be seamlessly accomplished using the JurnalTX Application.

<br>

---

## Download
Please visit the **Releases** page to download the available Version of the application. Click the link below:

[Download JurnalTX – GitHub Releases](https://github.com/mrc24tx/JurnalTX/releases)

<br>

---

## Installation

JurnalTX is distributed as a ***Standalone*** package, meaning it does not require a traditional installation process (*Portable Folder*).

Follow these steps:

1. Download the **.tar.gz** file from [https://github.com/mrc24tx/JurnalTX/releases](https://github.com/mrc24tx/JurnalTX/releases).
> [!NOTE]
> For example, Version 1.4.0 --> `jurnaltx_1.4.0_linux_amd64_en.tar.gz`
2. Extract the downloaded archive.
3. Open the `jurnaltx_1.4.0_linux_amd64_en` *folder*.
4. Move the `jurnalTX_v1-4-0_en` *folder* to your preferred directory.
5. Next, open the `jurnalTX_v1-4-0_en` *folder* and locate the `JurnalTX.bin` *file*.
6. Ensure that the `JurnalTX.bin` *file* has permission to run as an *executable*. To do this, right-click the *file*, open its properties/permissions, and enable the **Run as executable** option.
7. Double-click the `JurnalTX.bin` *file* to launch the application.

Subsequently, create or designate an empty *folder* to serve as the storage directory for all your Notes and Journals.

> [!CAUTION]
> Do not execute the `JurnalTX.bin` *file* from outside the `jurnalTX_v1-4-0_en` *folder*. Doing so may cause the application to lose its directory paths or the mapping of required functions and files.

If the app has an error occured. Just install the dependacies below on your system:
```bash
sudo apt install gir1.2-gtk-4.0 \
  gir1.2-gtksource-5 \
  libgtk-4-media-gstreamer \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav \
  librsvg2-common \
  python3-gi-cairo \
  python3-pygments
```

**Linux Application Menu Integration**

You may create a `.desktop` *file* to display the JurnalTX application within your computer's application menu. Use `logojurnaltx.png` as the application icon.

<br>

---

## Application Features

JurnalTX is equipped with a variety of features designed to support your note-taking and *journaling* activities, including:

<br>

### 1. Text *Auto-Formatting*

Supports text formatting using the following **Markdown** syntax:

| Format | Syntax | Result |
|---|---|---|
| Bold | `**Text**` | **Text** |
| Italic | `*Text*` | *Text* |
| Bold Italic | `***Text***` | ***Text*** |
| Underline | `<ins>Text</ins>` | <ins>Text</ins> |
| Superscript | `2<sup>2</sup>` | 2² |
| Subscript | `2<sub>2</sub>` | 2₂ |

---

### 2. *Inline Code*

To display syntax within a line of text, use the following format:

```markdown
`code`
```

---

### 3. *Pre-formatted Code* with *Syntax Highlighting*

JurnalTX supports code blocks with syntax highlighting tailored to specific programming languages.

Example:

````markdown
```bash
sudo apt update
```
````

---

### 4. *Headings*

Supports three levels of *headings*:

```markdown
# Heading 1

## Heading 2

### Heading 3
```

---

### 5. Tables

You can create structured tables using standard Markdown syntax.

Example:

```markdown
| Name | Address |
| --- | --- |
| Wowo | Hambiling |
| Wiwi | Solois |
```

---

### 6. External *Links*

Create hyperlinks directing to external webpages or websites.

Format:

```markdown
[link text](link url)
```

---

### 7. Inter-Note *Links* (Internal Links)

JurnalTX supports bi-directional linking between note pages using the following format:

```markdown
[[Note Title]]
```

As you type `Note Title`, a pop-up menu will appear displaying a list of existing notes that match your input.

Select the desired note. Once the text converts into a clickable *link*, you can click it to navigate directly to the referenced note page.

If the referenced note does not yet exist, a new note page will be automatically generated upon clicking the *link*.

---

### 8. *File Upload*

This feature allows you to attach and consolidate files relevant to specific activities or notes.

How to use:

1. Type the `/` character within the typing area.
2. Select the **Upload File** option from the menu.
3. Choose the *file* you wish to upload.

The *file* will be stored inside the `Assets` folder within your primary JurnalTX storage directory.

Once the *upload* process is complete, a *file link* will appear inside your note, which can be clicked to access the *file*.

---

### 9. Image *Upload*

In addition to standard file uploads, JurnalTX supports direct image *uploads*.

Select the **Upload Gambar** (Upload Image) option from the context menu that appears when typing the `/` character.

The image will automatically be saved inside the `Assets` *folder* and rendered as an inline *preview* within your note or journal page.

---

### 10. Alerts / Callouts

JurnalTX supports *alert* blocks across various categories:

Format:

```markdown
>[!VARIABLE]
>The alert content is written on the subsequent line.
```

Replace `VARIABLE` with any of the following supported keywords:

**English VARIABLE:**

- NOTE
- TIP
- INFO
- IMPORTANT
- WARNING
- CAUTION
- IDEA
- ASK
- RESULT
- SUMMARY
- CONCLUSION

**Indonesian VARIABLE:**

- CATATAN
- PETUNJUK
- PENTING
- PERHATIAN
- WASPADA
- IDE
- TANYA
- HASIL
- RINGKASAN
- KESIMPULAN

> [!IMPORTANT]
> Alerts will not render properly if **any other character precedes** the `>` symbol at the beginning of the line.

---

### 11. Blockquotes

To create a standard blockquote, simply place the `>` symbol before your text.

Example:

```markdown
> This is an example of a blockquote.
```

---

### 12. Tasks / Checklists

Supports creating to-do lists using interactive *checkboxes*.

Example:

```markdown
[ ] Incomplete task

[x] Completed task
```

In the formatted view mode, *checkboxes* can be clicked directly with your *mouse* to toggle their completion status.

When a task is marked as completed, the application will display a *checklist* emoji and update the text color accordingly.

---

### 13. Daily Journal

Upon launching the application, JurnalTX displays the journal page corresponding to the current date by *default*.

Each calendar date is assigned its own dedicated journal page.

**Journal Calendar**

Located in the upper-right corner is a calendar icon button. Clicking this icon opens an interactive calendar view.

If a journal entry contains text on a specific date, that date will be highlighted with a distinct indicator on the calendar.

---

**Calendar Icon Customization**

You can customize the calendar icon to your preference by placing a PNG image file into the following directory:

```text
~/.config/jurnaltx/
```

This directory is also used to store the `custom.css` and `settings.ini` *files*.

Calendar icon requirements:

- The file name must be strictly `calendar_icon10.png`.
- Minimum dimensions of 56 × 58 pixels (Optional).
- Must be in PNG format.

You may use a personal photograph, a picture of your pet, a logo, or any other preferred graphic. A sample `calendar_icon10.png` file is provided in the extracted folder.

Upon restarting the application, the calendar icon will automatically update.

---

### 14. Typing Context Menu

While inside the editor area, right-clicking your *mouse* opens a context menu providing standard text-editing functions:

- Copy
- Cut
- Paste
- Delete
- Undo
- Redo
- Select All
- Insert Emoji
- Change Case (modifies the capitalization of selected text)

Standard *keyboard shortcuts* such as `Ctrl+C`, `Ctrl+V`, and `Ctrl+X` are fully supported.

To open the Insert Emoji picker directly, press `Ctrl+;` or `Ctrl+.`.

---

### 15. Note Search and Management

The left *sidebar* panel contains a search bar alongside your list of notes.
Simply type a note title into the search bar, and the application will dynamically filter the list based on your input.
If the note you are searching for does not exist, type the desired title completely and press **ENTER** to immediately create a new note page.

**Rename and Delete**

Right-click on any note listed in the *sidebar* to access the management menu:

- **Rename:** Modify the title of the note.
- **Delete:** Permanently remove the note *file*.

---

### 16. Full-Text Search Across Journals and Notes

As your collection of notes and journals grows, you can perform a global text search across all entries by clicking the **Scrapping Text** button.

After entering your search query, press Enter or click the Search button. The application will display a list of all Journals and Notes containing the matching text. Clicking on any result will navigate you directly to the relevant section.

---

### 17. Asset File Management

Files uploaded via the *Upload File* or *Upload Image* features are stored inside the `Assets` folder.
Deleting a note that contains a file link will not automatically delete the corresponding file from the `Assets` folder.
This serves as a protective mechanism to prevent the accidental loss of important attachments.
Even if an upload link is removed from a note or the entire note page is deleted, the original file remains safely preserved inside the `Assets` directory.

> [!NOTE]
> If you wish to delete unused files or verify whether any files are no longer linked to a Journal or Note, you can access the **File List** page.

---

### 18. File List and Link Validation

You can inspect all files stored within the `Assets` folder by clicking the **File List** button. This directs you to an overview page displaying every file in the `Assets` directory, complete with an automated check indicating which Journal or Note titles currently reference each file. If a file is orphaned (not linked to any Journal or Note), a broken link emoji (⛓️‍💥) will be displayed next to it.

You can click the **Copy Raw Text Link** button to copy the Markdown link for an existing file and paste it into your Notes or Journals.

You can also click the **Delete File** button to permanently remove a file from the `Assets` folder.

You can also click the **Purge** button to massive deletion all files that detected as the orphan file.

> [!CAUTION]
> - Once deleted, files cannot be recovered (*undo* is not supported).
> - Please utilize this feature with caution.

---

### 20. Centralized Uncompleted Task

All uncompleted tasks on journals or notes, can be seen on Task List. Its checkbox can be clicked to declare it as completed task and automatically synchronized at its source page.

---

### 21. Markdown *File* Storage

Every character you type is automatically saved in *real-time* into plain-text Markdown *files* in the background.
These *files* are stored inside the primary directory you designated upon launching the application for the first time, organized into the following *folders*:

- `Note`
- `Journal`

Consequently, all your journal entries and notes are preserved as standard Markdown *files* within their respective folders, allowing effortless portability and migration to other applications whenever desired.

---

### 22. PDF Exporting for Journals or Notes

On the opened page, Journal or Note, can be exported to PDF from right click menu.

Page break and page number.

---

### 23. HTML Exporting for Journals or Notes

On the opened page, Journal or Note, can be exported to HTML from right click menu.

This HTML file can be directly placed on your website or blog.

---

### 24. Song Player

While you are typing, you can play your favorite songs which you have put in `Songs` folder. There is a bar which contains standard music player buttons such as Play, Pause, Next, Previous, Stop, and the song title.

> [!NOTE]
> Audio Format supported:
> `MP3, OGG, OGX, OGA, M4A, AAC, WMA, OPUS, FLAC, WAV, WV, ALAC, APE, TTA, AIFF, DSF`.

---

### 25. Graph View

You can easily see your journals and notes in nodes and its each linking. It helps to identify the linking tracks of your journals and notes. It may helps you to consider the relationship of what you have written, to find a solution or an idea.

---

### 26. Settings and Interface Customization

Located above the note search bar is the **Settings** icon.
Click this icon to customize the interface color scheme and configure application preferences to suit your workflow.

---

### 27. Theme Customization (Advanced)

You can install custom editor themes using custom XML *files*.

The XML *file* must adhere to the standard GtkSourceView theme XML schema.

Place your custom XML *file* into the following *folder*:

```text
gtksourceview-5/styles
```

> [!IMPORTANT]
> Be sure to inspect the XML structure of the pre-installed themes to ensure your custom theme conforms to the required syntax. Formatting errors may prevent the application from loading the theme properly.

---

## Performance and Technology

JurnalTX is engineered to meet your *journaling* needs with a minimal resource footprint, ensuring it does not place excessive load on your CPU or RAM.

Based on benchmark testing conducted on a system equipped with an **Intel Core i5 dual-core (4-thread) processor**:

| Component | Benchmark Result |
|---|---|
| CPU Consumption | Maximum of approximately 7% |
| RAM Usage | Maximum of approximately 50 MB |

This efficiency is achieved because JurnalTX is not built on a resource-heavy mini-browser framework (such as Electron), but rather operates as a true native *full desktop application*.

The application is developed using the Python programming language and its supporting libraries.

---

## Support and Development

JurnalTX Version 1.4.0 is available **100% free and private** for personal use.

If you have suggestions, feedback, bug reports, or would like to share your experience using the application, please submit them via the **Issues** tab on GitHub:

[GitHub – mrc24tx](https://github.com/mrc24tx)

User feedback is invaluable for refining existing functionality and guiding feature development in upcoming releases.

---

## Donations

If you find JurnalTX helpful and wish to show appreciation for its ongoing development, you can contribute a donation via the following SociaBuzz *link*:

[Sosianesia's Sociabuzz](https://sociabuzz.com/sosianesia/donate)

Your support serves as great motivation to continue maintaining and improving the JurnalTX Application.

---

> [!TIP]
> **Enjoy documenting your important moments privately, freely, and in style.**

Happy Journaling,

<img width="50" height="50" alt="mrc24tx-Logo" src="https://github.com/user-attachments/assets/c72969e3-d80b-4ba2-bcc3-0a4c303e8be5" />

**<ins>mrc24tx</ins>**