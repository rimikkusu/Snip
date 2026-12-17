# Snip

Ask about part of your screen, a set of photos, text or a PDF. Snip displays the answer in a small overlay and copies it to your clipboard. You can keep working in the same window and use the keyboard to browse earlier answers.

## Download Snip v4.2.1

| Windows 10 or 11, 64-bit | How to run |
| --- | --- |
| [**Standalone EXE**](https://github.com/rimikkusu/Snip/releases/download/v4.2.1/Snip-v4.2.1.exe) | Save **Snip-v4.2.1.exe** in a folder you can write to and open it. |
| [**Complete app ZIP**](https://github.com/rimikkusu/Snip/releases/download/v4.2.1/Snip-v4.2.1-win-x64.zip) | Extract the archive and run **Snip 4.2.1.exe**. It includes this guide, the license and third-party notices. |

Both downloads include .NET and the native libraries. No separate installation is needed. Snip is free to use. AI requests require internet access and your own provider API key. Your provider may charge for requests.

[Release notes](https://github.com/rimikkusu/Snip/releases/tag/v4.2.1) · [All releases](https://github.com/rimikkusu/Snip/releases)

## What's new in v4.2.1

Hold **Alt** and press **Left** to go back one answer or **Right** to go forward. If the overlay is hidden, either shortcut first brings back the latest answer.

Plain **Left** and **Right** now stay with the app you're using, so moving the cursor won't change the answer or overwrite your clipboard. **Up / Down** still scroll the answer. Photo review still uses plain **Left / Right**.

## Previously added in v4.2.0

### Added

- **Direct Anthropic support.** Choose Claude alongside OpenAI, Gemini and OpenRouter. Save and test an Anthropic key in **Settings → Providers**.
- **Up to five images per question.** Press **F2** to start a set. Capture several regions or import JPEG, PNG or BMP files. Press **F3** when you're ready for one answer.
- **Keyboard help.** Press **Ctrl+Alt+H** for eight everyday shortcuts in the top-right corner. Press it again or use **Esc** to dismiss it.
- **In-app updates.** New releases can include a message from the publisher. Use **Update and restart** to install a verified Windows download. Critical releases can require an update to continue.

### Changed and improved

- **Single capture stays quick.** While listening, press **Ctrl+Alt+S**, drag over a region and release to send. You only enter multi-screenshot mode when you choose it.
- **Clearer feedback.** Each capture in a set shows its number and the send shortcut. The fifth image waits for you. If sending fails, you can retry the same set.
- **More model choices.** Updated the OpenAI, Gemini and Claude lists and improved the OpenRouter picker. Snip remembers your last model for each provider. Available models depend on your account.
- **Easier reading.** Shortcut help follows the overlay style and uses solid black or white text. Both Dark and Classic themes keep the same layout.

## First question

1. Open **Settings → Providers**, select a provider, save your API key and choose **Test**. Snip protects saved keys with Windows DPAPI for your user account.
2. Under **Capture → AI**, choose a model that accepts images. Optionally enter your usual request in **Capture → Instructions**. For PDF questions, add files under **Documents**.
3. Select **Start Listening** or press **Ctrl+Alt+Shift+L**. In App or Both mode, use **Ctrl+Alt+S** to select the area you want to ask about.

Snip sends the content needed for your question to the provider you select. Check your captures for sensitive information before sharing them.

### Ask about several screenshots

1. Press **F2** while listening.
2. Use **Ctrl+Alt+S** for each region or **Ctrl+Alt+I** for photo files. A message such as **Screenshot 2/5 · F3 to send all** confirms the count.
3. Press **F3** to send the originals in order, together with your saved instructions. For a custom question, use **Alt+C** instead.

Press **F2** again to review the set. Use **Left / Right** to select a photo and **Delete** to remove it.

## Main shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+Alt+H | Show or hide the compact help panel |
| Ctrl+Alt+Shift+L | Start or stop listening |
| Ctrl+Alt+S | Select a screen region |
| F2 / F3 | Start or review a set / send it |
| Ctrl+Alt+I | Add photo files |
| Alt+C / F1 | Open a prompt / toggle follow-up mode |
| Ctrl+Alt+P / M / R | Change provider, model or supported reasoning level |
| Esc+1 / Esc+2 | Hide the answer / show the last answer |
| Alt+Left / Alt+Right | Previous / next answer while listening |
| Up / Down | Scroll the answer |
| Ctrl+Alt+O | Open the control center |
| Ctrl+Alt+Shift+Esc | Cancel the current request |

For the full list, open the control center and press **Ctrl+3**. Pause listening to use **Alt+Left** and **Alt+Right** for browser navigation.

## Updating Snip

**Coming from v4.1.0?** Open **Settings → About → Check for updates**, choose **Get v4.2.1**, quit the old copy and run the new download from a fresh folder. Versions without a checker can use the download links above.

**Starting with v4.2.0**, Snip checks GitHub at startup and hourly. Open **Settings → About** to check immediately. When an update is available, choose **Update and restart** in the control center. Snip verifies the signed release information and file contents before restarting. The executable keeps its filename, so existing shortcuts still work. Check **About** for the installed version.

If an update is required, you can update or exit. If your folder is read-only or installation fails, use **Releases** to download the latest version manually.

## Copyright and license

Copyright © 2026 [rimikkusu](https://github.com/rimikkusu). All rights reserved.

Snip is freeware. You may install and use it at no charge. Please share the official download link. Copying, repackaging, rebranding or redistributing Snip requires written permission, subject to the [Snip Freeware License](https://github.com/rimikkusu/Snip/blob/main/LICENSE.txt) and applicable law. [Third-party components](https://github.com/rimikkusu/Snip/blob/main/THIRD-PARTY-NOTICES.txt) retain their own licenses.
