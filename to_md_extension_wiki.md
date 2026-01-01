# Webtext Chrome Extension Installation Wiki

## Table of Contents
- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: Install from Source Code](#method-1-install-from-source-code)
  - [Method 2: Install from ZIP File](#method-2-install-from-zip-file)
- [Post-Installation Setup](#post-installation-setup)
- [Usage Instructions](#usage-instructions)
- [Troubleshooting](#troubleshooting)
- [Uninstallation](#uninstallation)

---

## Overview

**Webtext** is a Chrome extension that allows users to select any DOM element on a webpage and extract its content as Markdown. The extension provides visual feedback during selection and copies the formatted content directly to your clipboard.

### Key Features
- Select any webpage element with visual hover feedback
- Convert HTML content to properly formatted Markdown
- Automatic content copying to clipboard
- Works on most websites (excluding restricted browser pages)
- Supports text, links, images, lists, and various HTML elements

---

## System Requirements

### Supported Browsers
- **Google Chrome** (version 88 or later)
- **Microsoft Edge** (Chromium-based, version 88 or later)
- **Brave Browser**
- **Opera** (Chromium-based)
- Any other Chromium-based browser

### Operating Systems
- Windows 10/11
- macOS 10.14 or later
- Linux (most distributions)

---

## Installation Methods

### Method 1: Install from Source Code

#### Step 1: Download the Extension Files
1. Navigate to the extension repository or source location
2. Download all the following files to a folder on your computer:
   - `manifest.json`
   - `background.js`
   - `content.js`
   - `icons/icon128.png` (create an `icons` folder if needed)

#### Step 2: Prepare the Extension Folder
1. Create a new folder on your computer (e.g., `webtext-extension`)
2. Place all downloaded files in this folder
3. Ensure the folder structure looks like this:
   ```
   webtext-extension/
   ├── manifest.json
   ├── background.js
   ├── content.js
   └── icons/
       └── icon128.png
   ```

#### Step 3: Load the Extension in Your Browser

**For Google Chrome:**
1. Open Google Chrome
2. Navigate to `chrome://extensions/`
3. Toggle **"Developer mode"** ON (top-right corner)
4. Click **"Load unpacked"**
5. Select the `webtext-extension` folder you created
6. The extension should now appear in your extensions list

**For Microsoft Edge:**
1. Open Microsoft Edge
2. Navigate to `edge://extensions/`
3. Toggle **"Developer mode"** ON (left sidebar)
4. Click **"Load unpacked"**
5. Select the `webtext-extension` folder you created
6. The extension should now appear in your extensions list

**For Other Chromium Browsers:**
1. Open your browser's extension management page:
   - **Brave**: `brave://extensions/`
   - **Opera**: `opera://extensions/`
2. Enable Developer mode
3. Click "Load unpacked" or similar option
4. Select your extension folder

### Method 2: Install from ZIP File

#### Step 1: Download and Extract
1. Download the extension as a ZIP file
2. Extract the ZIP file to a folder on your computer
3. Remember the location of the extracted folder

#### Step 2: Follow Installation Steps
1. Follow the same steps as **Method 1, Step 3** above
2. Select the extracted folder instead of a manually created one

---

## Post-Installation Setup

### Pin the Extension
1. After successful installation, look for the puzzle piece icon (🧩) in your browser toolbar
2. Click on it to see all installed extensions
3. Find **"Webtext"** in the list
4. Click the pin icon (📌) next to it to pin it to your toolbar
5. The Webtext icon should now be visible in your browser toolbar

### Verify Installation
1. Navigate to any regular webpage (not `chrome://` or `edge://` pages)
2. Click the Webtext extension icon
3. You should see red outlines appear when hovering over page elements
4. If this works, installation was successful!

---

## Usage Instructions

### Basic Usage
1. **Navigate** to any webpage you want to extract content from
2. **Click** the Webtext extension icon in your toolbar
3. **Hover** over elements on the page to see red outline previews
4. **Click** on the element you want to extract
5. The content will be automatically **copied to your clipboard** as Markdown
6. **Paste** the content wherever you need it

### Supported Content Types
- **Text**: Paragraphs, headings, and formatted text
- **Links**: Converted to `[text](URL)` format
- **Images**: Converted to `![alt text](image URL)` format
- **Lists**: Both ordered and unordered lists
- **Code**: Inline code and code blocks
- **Quotes**: Blockquotes and emphasized text

### Example Output
When you select this HTML content:
```html
<div>
  <h2>Sample Article</h2>
  <p>This is a <strong>bold</strong> paragraph with a <a href="https://example.com">link</a>.</p>
  <img src="image.jpg" alt="Sample Image">
</div>
```

You'll get this Markdown:
```markdown
## Sample Article

This is a **bold** paragraph with a [link](https://example.com).

![Sample Image](image.jpg)
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Extension doesn't appear after installation
**Solution:**
- Refresh the extensions page (`chrome://extensions/`)
- Ensure Developer mode is enabled
- Check that all required files are in the extension folder
- Try restarting your browser

#### Issue: "Extension cannot run on chrome:// or edge:// pages" message
**Solution:**
- This is normal behavior for security reasons
- Navigate to a regular website (e.g., `https://example.com`)
- The extension will work on normal web pages

#### Issue: No red outline appears when hovering
**Solution:**
- Make sure you clicked the extension icon to activate it
- Try refreshing the webpage and clicking the extension icon again
- Check if the page has JavaScript restrictions
- Ensure you're not on a restricted page

#### Issue: Content not copying to clipboard
**Solution:**
- Make sure your browser has clipboard permissions
- Try selecting a different element with visible content
- Check that the selected element contains text or media
- Refresh the page and try again

#### Issue: Extension icon is grayed out
**Solution:**
- The current page might be restricted
- Try navigating to a different website
- Refresh the current page
- Check if the extension is enabled in your extensions list

### Browser Compatibility Issues
- **Chrome 88+**: Fully supported
- **Older Chrome versions**: May have limited functionality
- **Firefox**: Not compatible (this is a Chrome extension)
- **Safari**: Not compatible

---

## Uninstallation

### Complete Removal
1. Open your browser's extensions page:
   - **Chrome**: `chrome://extensions/`
   - **Edge**: `edge://extensions/`
2. Find the **Webtext** extension
3. Click **"Remove"** or the trash can icon
4. Confirm the removal when prompted
5. The extension folder can be deleted from your computer

### Temporary Disable
1. Go to your extensions page
2. Toggle the **Webtext** extension OFF
3. The extension will be disabled but not removed
4. Toggle back ON to re-enable

---

## Additional Notes

### Privacy and Security
- The extension only accesses content on the current active tab
- No data is sent to external servers
- Content is only copied to your local clipboard
- The extension respects browser security restrictions

### Performance
- Minimal impact on browser performance
- Only active when manually triggered
- Automatically deactivates after content selection

### Updates
Since this is installed as an unpacked extension:
- Updates must be installed manually
- Replace the old files with new versions
- Reload the extension in your browser's extensions page

---

## Support

For issues, bug reports, or feature requests:
- Check the [troubleshooting section](#troubleshooting) first
- Report issues on the project's GitHub repository
- Contact the developer via the provided channels

---

**License**: MIT License  
**Developer**: Prasanjit Dutta  
**Version**: 1.0