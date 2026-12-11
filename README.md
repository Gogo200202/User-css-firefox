
# Custom userContext for FireFox

# Firefox CSS Installation

### 1. Enable custom CSS
1. Open `about:config`.
2. Search for `toolkit.legacyUserProfileCustomizations.stylesheets`.
3. Set it to `true`.

### 2. Create the files
1. Open `about:support`.
2. Find **Profile Folder** and click **Open Folder**.
3. Create a folder named `chrome`.
4. Inside it, create these two files:

```text
chrome/
├── userContent.css
└── logo.png
```

### 3. Add your files
- Paste the custom CSS into `userContent.css`.
- Place your custom logo in the same folder and name it `logo.png`.

### 4. Restart Firefox

Restart Firefox to apply the customization.
