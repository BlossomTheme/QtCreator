# Blossom Theme for QtCreator

## Preview <!---Do not chang headers (Required for WebBuilder)-->
![](./screenshots/Screenshot01.png)
![](./screenshots/Screenshot02.png)

## Installation <!---Do not chang headers (Required for WebBuilder. Keep the content text-based to avoid WebBuilder conflicts)-->

### 1. Clone or Download

```bash
git clone <repository-url>
cd BlossomTheme-QT
```

*(Or download and extract the repository archive and `cd` into `BlossomTheme-QT`.)*

---

### 2. Install Theme & Color Scheme Files

Qt Creator loads UI themes (`.creatortheme`) from a `themes/` directory and editor syntax color schemes (`.xml`) from a `styles/` directory. Install **both** files so the IDE chrome and code editor match.

#### Linux (User Config — Recommended)

```bash
mkdir -p ~/.config/QtProject/qtcreator/themes ~/.config/QtProject/qtcreator/styles
cp themes/BlossomTheme.creatortheme ~/.config/QtProject/qtcreator/themes/
cp styles/BlossomTheme.xml ~/.config/QtProject/qtcreator/styles/
```

*(If `$XDG_CONFIG_HOME` is customized in your environment, replace `~/.config` with `$XDG_CONFIG_HOME`.)*

#### Linux (Qt Online Installer / Custom Qt Path)

Replace `/path/to/Qt` with your Qt installation directory (default is `~/Qt`):

```bash
cp themes/BlossomTheme.creatortheme /path/to/Qt/Tools/QtCreator/share/qtcreator/themes/
cp styles/BlossomTheme.xml /path/to/Qt/Tools/QtCreator/share/qtcreator/styles/
```

#### Linux (System-Wide Package Install)

```bash
sudo cp themes/BlossomTheme.creatortheme /usr/share/qtcreator/themes/
sudo cp styles/BlossomTheme.xml /usr/share/qtcreator/styles/
```

To check where your distro installed Qt Creator's built-in `themes/` and `styles/` directories:

```bash
find /usr /opt -type d \( -name "themes" -o -name "styles" \) 2>/dev/null | grep qtcreator
```

#### Linux (Flatpak)

```bash
mkdir -p ~/.var/app/io.qt.QtCreator/config/QtProject/qtcreator/themes \
         ~/.var/app/io.qt.QtCreator/config/QtProject/qtcreator/styles
cp themes/BlossomTheme.creatortheme ~/.var/app/io.qt.QtCreator/config/QtProject/qtcreator/themes/
cp styles/BlossomTheme.xml ~/.var/app/io.qt.QtCreator/config/QtProject/qtcreator/styles/
```

#### macOS (User Config — Recommended)

Copy into the Qt Creator user config directory:

```bash
mkdir -p ~/.config/QtProject/qtcreator/themes ~/.config/QtProject/qtcreator/styles
cp themes/BlossomTheme.creatortheme ~/.config/QtProject/qtcreator/themes/
cp styles/BlossomTheme.xml ~/.config/QtProject/qtcreator/styles/
```

#### macOS (App Bundle / Qt Online Installer)

Alternatively, install into the `Qt Creator.app` bundle resources (for example, `~/Qt/Qt Creator.app` from the Qt Online Installer, or `/Applications/Qt Creator.app` for standalone installs):

```bash
cp themes/BlossomTheme.creatortheme "/Applications/Qt Creator.app/Contents/Resources/themes/"
cp styles/BlossomTheme.xml "/Applications/Qt Creator.app/Contents/Resources/styles/"
```

#### Windows (PowerShell — User Config — Recommended)

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\QtProject\qtcreator\themes", "$env:APPDATA\QtProject\qtcreator\styles" | Out-Null
Copy-Item themes\BlossomTheme.creatortheme "$env:APPDATA\QtProject\qtcreator\themes\"
Copy-Item styles\BlossomTheme.xml "$env:APPDATA\QtProject\qtcreator\styles\"
```

#### Windows (Qt Online Installer Directory)

Copy the files into your Qt Creator installation folder (for example, under `C:\Qt`):

- `themes\BlossomTheme.creatortheme` → `<Qt installation path>\Tools\QtCreator\share\qtcreator\themes\`
- `styles\BlossomTheme.xml` → `<Qt installation path>\Tools\QtCreator\share\qtcreator\styles\`

---

### 3. Activate BlossomTheme in Qt Creator

1. **Restart Qt Creator** if it is currently open so it discovers the new theme and color scheme files.
2. Open Preferences / Options:
   - **Linux / Windows (Qt Creator 7+):** **Edit > Preferences** (older versions: **Tools > Options**)
   - **macOS:** **Qt Creator > Settings** (or **Qt Creator > Preferences** on older macOS)
3. Go to **Environment > Interface**, open the **Theme** dropdown, and select **BlossomTheme**.
4. Click **Apply** (or **OK** if shown) and **restart Qt Creator** when prompted so **BlossomTheme** becomes the active UI theme.
5. **Select the editor color scheme (required for User Config installs):**
   - After Qt Creator restarts, open Preferences again and go to **Text Editor > Font & Colors** (the panel title should now read **Color Scheme for Theme "BlossomTheme"**).
   - Select **BlossomTheme** in the **Color Scheme** dropdown (or click **Import** and choose `styles/BlossomTheme.xml`) and click **Apply** (or **OK**).
   - *(Note: Qt Creator stores color schemes per UI theme, and `DefaultTextEditorColorScheme` only auto-resolves files in Qt Creator's installation `styles/` directory — not the user config `styles/` directory. Selecting the color scheme **after** restarting with BlossomTheme active ensures it is bound to BlossomTheme rather than your previous theme.)*

---

## Uninstalling

1. In Qt Creator, switch back to another theme in **Preferences > Environment > Interface** and click **Apply** (or **OK**).
2. Remove the two copied files from your `themes/` and `styles/` directories (for example, `~/.config/QtProject/qtcreator/themes/BlossomTheme.creatortheme` and `~/.config/QtProject/qtcreator/styles/BlossomTheme.xml`).
3. Restart Qt Creator.
