# UiPath Cartographer Guide

A step-by-step guide to UiPath Cartographer: how to get access (organization and Community Edition), key concepts with simple examples, the full workflow from source documents to a PDD, an SDD and an Automation Hub handoff, a process worksheet, plain-English definitions of every term, sample documents, a practice exercise and troubleshooting.

Progress and theme choices are saved in each visitor's browser. Nothing is sent to a server, and no login is needed.

## Folder contents

```
uipath-cartographer-hub/
├── index.html            the guide (open this file)
├── README.md             these instructions
├── .nojekyll             empty file, optional (stops GitHub changing the page)
└── samples/
    ├── sample-pdd.html   sample Process Design Document (invented example)
    ├── sample-sdd.html   sample Solution Design Document (invented example)
    └── sample-tdd.html   sample Task Design Document (invented example)
```

The `samples` folder must stay next to `index.html`, because the sample links use that relative location.

## Run it on your computer (local setup)

No installation is needed.

1. Create a folder, for example `Documents\uipath-cartographer-hub`.
2. Copy `index.html` and `README.md` into it. Create a folder called `samples` inside it and copy the three sample files into it.
3. Double-click `index.html`. It opens in your default browser.
4. Use the tabs to move between sections. Use **Open** or **Download** on the Terms and samples tab to view or save the sample documents.

Notes:
- Fonts load from Google when you are online. Offline, the page uses standard system fonts.
- If the page opens as plain text, right-click `index.html`, choose **Open with**, and pick your browser.

## Publish on GitHub Pages (to share a link)

1. Go to https://github.com/new and create a repository named `uipath-cartographer-hub`. Choose Public, or Private if your company requires it (GitHub Pages on a private repository needs a paid plan).
2. Click **Add file > Upload files**. Drag in `index.html`, `README.md` and the whole `samples` folder, then click **Commit changes**.
   - If GitHub will not accept the folder, create it by hand: click **Add file > Create new file**, type `samples/sample-pdd.html` in the name box, paste the file contents, and commit. Repeat for the other two samples.
3. Open **Settings**, then **Pages** in the left sidebar.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
5. Wait about a minute and refresh. Your link appears at the top of the Pages screen:
   `https://<your-github-username>.github.io/uipath-cartographer-hub/`

## Update later

Edit the file in a text editor and save it, or open it in the repository, click the pencil icon, edit, and commit.
