# OpenCode in Google Colab

Run the official OpenCode web application in a Google Colab runtime and open it
from your computer's browser.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nightmare-De9/opencode-web/blob/main/OpenCode_Colab.ipynb)

## Quick start

1. Open the notebook above in Google Colab and run its cells from top to bottom.
2. The install cell downloads OpenCode from its official installer.
3. Run the launch cell. It starts OpenCode's native web UI in the Colab runtime
   and displays a link to open it from your computer, plus a generated password.
4. Open the link and enter username `opencode` and the generated password.
   Configure your provider and choose a model in OpenCode.

The native OpenCode UI provides the features supported by OpenCode, including
model selection, file attachments, and its coding workflows. Provider rate
limits are set by the provider and are not bypassed by this notebook.

## Workspace and persistence

By default, OpenCode works in `/content`. Upload project files using Colab's
Files panel before starting OpenCode, or use the optional Google Drive cell in
the notebook to work in Drive. You can also change `OPENCODE_WORKSPACE` in that
cell to select a different folder.

Colab runtimes are temporary and can disconnect or be reclaimed. Save important
files to Google Drive or download them before the runtime ends. Keep the
notebook private: its launch-cell output contains the password for the running
web server. The link only works while that Colab runtime is active.

## Notes

- OpenCode and the notebook do not include model-provider credentials. Add your
  provider credentials through OpenCode.
- Colab CPU, memory, and runtime limits apply. Build and other shell commands
  run inside the Colab VM.
- The launch cell binds OpenCode to the Colab runtime and protects it with a
  generated HTTP Basic Auth password.
