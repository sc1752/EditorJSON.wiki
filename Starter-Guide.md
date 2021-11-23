Welcome to the Editor JSON wiki!

# Introduction 
EditorJSON is a free-to-use desktop [JSON](https://www.json.org/json-en.html) editor tool that provide a text editor and a tree view/editor. It is powered by [wxPython](https://www.wxpython.org/) and built-in python JSON Module. 

# Running EditorJSON
Please find latest release 0.5.0 under [Release page](https://github.com/sc1752/EditorJSON/releases/tag/release). There are a couple ways of running the tool:
- Download Windows Executable (.exe) from [Release page](https://github.com/sc1752/EditorJSON/releases/tag/release)
  - The Windows executable is packaged using [PyInstaller](https://pyinstaller.readthedocs.io/en/stable/index.html).
- Running using Python3
  1. Fetch the project by [downloading release zip archive](https://github.com/sc1752/EditorJSON/releases/tag/release) or clone `git clone https://github.com/sc1752/EditorJSON.git`
  2. Install project dependencies
      - Python 3.9+
      - wxPython 4.1.
  3. With all dependency installed, execute the following comment to run EditorJSON: `python3 /path/to/EdtiorJSON.py`

# User Guide
EditorJSON provide two editing modes: JSON Text view and Tree View. 
## Text Editing Mode
![Text View Editor](https://github.com/sc1752/EditorJSON/raw/main/image/TextView.png)

Text edit mode, powered by WxPython's StyledTextctrl, provides basic text editing capabilities along with some JSON formatting options. 
- Undo ![Undo](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_undo.png)
  - Undo previous text input
- Redo ![Redo](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_redo.png)
  - Redo previous text input
- Pretty Format ![Pretty Format](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_formatted.png)
  - Pretty format current document. 
  - Note: EditorJSON uses json module to decode and then re-encode the text into formatted JSON text with 4 spaces indentation
- Compact Format![Compact Format](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_compact.png)
  - Compact format current document. 
  - Note: EditorJSON uses json module to decode and then re-encode the text into formatted JSON text no indentation and tight separators.
- Search Text ![Search](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_search.png)
  - Search for text within the text editor. 
- Validate JSON ![Validate](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_validate.png)
  - Toggle to turn JSON Validation check on and off. The validation is also done through python's built-in JSON decoder module. Errored line, column information will be marked in the editor. 
- Additional Text Editor capabilities
  - Copy, Cut and Paste
  - Search
  - Built in Edit Context Menu

### Text View Limitations
- Custom color scheme 
- Text replace capabilities
- Brace highlight and suggestion
- JSON parent folding and unfolding capabilities
- Limited error indicator

## Tree Editing Mode
![Tree View Editor](https://github.com/sc1752/EditorJSON/raw/main/image/TreeView.png)

Tree view editor, powered by WxPython's TreeListCtrl, provides easy-to-understand visualization of JSON data hierarchy and basic editing capabilities of appending/ deleting new items, as well as editing existing entries' `Property Name`, `Value` and `Value Types`. 

Editing options can be accessed by select an item and then right click to open context menu or using over head buttons. 
- Expand All ![Expand All](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_expand.png)
  - Expand all parent tabs
- Collapse All ![Collapse All](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_collaspe.png)
  - Collapse all parent tabs
- Insert Item ![Insert Item](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_insert.png)
  - Insert a new item after the selected item. If nothing is selected, new item will be inserted after the last child of the root.  
- Append Child Item ![Append Child](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_addchild.png)
  - Append a child item under the selected item. If nothing is selected, new item will be appended as the last child of the root.
  - **Note** Child can only be appended to under Object and Array types. 
- Edit Item ![Edit Item](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_edit.png)
  - Edit selected item's Property Name, Value and value types.
  - **Note** Values cannot by set for certain value types such as null, Object and Array. Boolean Value type accepts any casing of true, false.
- Delete Item ![Delete Item](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_delete.png)
  - Delete selected item and all of its contents.

### Tree View Limitations
- Currently no copy and paste, drag and drop supports
- No batch editing capabilities
- No search and replace capabilities 
- No Modified file detection

## Switching between Text and Tree Editing Mode
To switch between views, simply click on the desired **Editor View**![](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_json.png) or **Tree View**![](https://github.com/sc1752/EditorJSON/raw/main/icon/btn_treeview.png). 

Once switched, data in the current view will be converted to the other view format, for example from JSON Object to JSON Text and vice versa. The conversion is handed using python's built in JSON Encoder and Decoder, therefore some text formatting may be lost. 

Text and Tree editing mode can be toggled anytime, with the exception when JSON text contains error. All format errors must be fixed before views can be switched.

## Loading and Saving Files
File save information are indicated in the application title. As seen in this screenshot ![](https://github.com/sc1752/EditorJSON/raw/main/image/title.png), SampleJSON.json exist however the * suggest document contains unsaved changes. All new and never saved documents will be titled as `Untitled JSON`. 

**Note**: Edits made in Tree view are not detected as document modifications. 

### Shortcuts
The following actions can be accessed from Main Menu or by using keyboard short cuts
- New (Ctrl + N)
- Open (Ctrl + O)
- Save (Ctrl + S)
  - Only prompt save dialogue during the first save
- Save As (Ctrl + Shift + S)
  - always prompt save dialogue

