# Project rules for Claude

## What this is

GetNewUUID is a small Windows Forms desktop application. It shows one button, and every click puts a
freshly generated `Guid.NewGuid()` into a read only text box. The UI is bilingual (German, English)
and switchable at runtime through a combo box. Distribution happens as an Inno Setup installer, not
as a NuGet package.

One solution `src/GetNewUUID.sln` with exactly one project, `src/GetNewUUID/GetNewUUID.csproj`.
There is no test project, no example project and no second project of any kind. Repository folder,
solution, project, assembly, namespace and installer all spell `GetNewUUID`.

Layout inside `src/GetNewUUID`:

- `Program.cs`: entry point, `[STAThread]`, `Application.EnableVisualStyles()`,
  `Application.SetCompatibleTextRenderingDefault(false)`, `Application.Run(new Main())`. The modern
  `ApplicationConfiguration.Initialize()` is deliberately not used, the three explicit calls are the
  original code.
- `Main.cs`: the whole application logic, which is the language handling plus a single
  `Guid.NewGuid()` call.
- `Main.Designer.cs` plus `Main.resx`: Windows Forms designer output. `Main.resx` is about 180 kB
  because the window icon is embedded in it, and its `Name1`, `Color1`, `Bitmap1` and `Icon1`
  entries sit inside the commented out template block, they are not real resources. Designer code is
  generated, it does not follow the hand written conventions below, do not reformat it by hand.
- `GlobalUsings.cs`: all usings of the project.
- `languages/de-DE.xml` and `languages/en-US.xml`: the UI texts, one single key `CreateNewUUID` per
  file.
- `GetNewUUID.ico`: application and installer icon. `License.txt`: shipped next to the executable.

Translation comes from the NuGet package
[HaemmerElectronics.SeppPenner.Language](https://www.nuget.org/packages/HaemmerElectronics.SeppPenner.Language/)
(assembly and namespace `Languages`, source in the sibling repository `CSharpLanguageManager`). Its
runtime contract is convention based and this project depends on it:

- `LanguageManager` loads every `*.xml` from a `languages` directory beside the executing assembly.
- Each file deserializes into `Identifier`, `Name` and `Words/Word/Key` plus `Value`. The identifier
  must be a culture name that `CultureInfo` understands (`de-DE`, `en-US`).
- `GetWord` returns `null` for an unknown key, it does not throw and it does not fall back to
  another language. A new UI text therefore has to be added to **both** language files, otherwise
  one language silently shows an empty string.
- `SetCurrentLanguage` and `SetCurrentLanguageFromName` always raise `OnLanguageChanged`, also when
  the new language equals the old one.
- The two XML files are copied to the output directory with `CopyToOutputDirectory=Always`, the same
  holds for `License.txt`. Removing that is what makes the shipped program start without any texts.

## Build

```powershell
dotnet build src/GetNewUUID.sln
```

- Single target framework `net10.0-windows`, `WinExe`, `UseWindowsForms`, `RuntimeIdentifiers`
  `win-x64`, `ApplicationIcon`. This is a Windows only application, unlike the library it
  references.
- All build properties live directly in `src/GetNewUUID/GetNewUUID.csproj`. There is no
  `Directory.Build.props` in this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- Versions come from GitVersion.MsBuild out of the git tags, for example `1.0.8-1` for the first
  commit after tag `1.0.7`. Never edit a version property or an assembly version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build src/GetNewUUID.sln --source https://api.nuget.org/v3/index.json`.
- `Setup/build-setup-files.bat` deletes all `bin` and `obj` folders below `src`, then runs
  `dotnet publish -c Release -r win-x64 --self-contained true -o bin/publish` and removes the
  `*.pdb` files from the publish output. The installer ships the whole runtime, so the target
  machine needs no .NET installation, at the price of roughly 117 MB of publish output. The batch
  file does **not** run the Inno Setup compiler, that is a separate manual step.
- **There are no tests in this repository.** Never claim a test run happened. Verification means a
  clean build, and where behaviour changed, starting the built executable and clicking the button.

## Code conventions

Follow the surrounding code, it is consistent throughout the hand written files:

- File header comment block with `<copyright file="..." company="Hämmer Electronics">` and a
  `<summary>`, then the file-scoped namespace `GetNewUUID`.
- XML doc comments on every type and every member, private members and event handlers included, no
  exceptions.
- `Nullable`, `ImplicitUsings` and `LangVersion latest` are enabled.
- New `using` directives go into `src/GetNewUUID/GlobalUsings.cs`, inside the existing
  `#pragma warning disable IDE0065` block, never at the top of a file. The editorconfig requires
  usings inside the namespace (`csharp_using_directive_placement=inside_namespace:warning`), which
  global usings cannot satisfy, that is what the pragma is for. Do not add other pragmas. The
  comment text in that block is German because Visual Studio generated it, leave it alone.
- Fields, properties, methods and events are always accessed with `this.` qualification
  (`dotnet_style_qualification_for_*` at severity `warning`).
- `src/.editorconfig` also enforces braces everywhere, no multiple blank lines, four spaces, CRLF,
  UTF-8, file scoped namespaces and `IDE0005` as warning. Analyzer warnings are fixed, not silenced.
- `Main.cs` is deliberately split into small single purpose private methods
  (`InitializeLanguageManager`, `LoadLanguagesToCombo`, `LoadTitleAndDescription`, `NewUuidClick`,
  ...). Keep new logic in that shape instead of growing one big handler.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **Only one text is localized.** `CreateNewUUID` is the single key in both language files, and the
  `OnLanguageChanged` handler sets nothing but `buttonNewUUID.Text`. The window title, the combo box
  and the text box carry no translated text at all.
- **The constructor order matters.** `InitializeComponent` first, then `LoadTitleAndDescription`,
  then `InitializeLanguageManager`, then `LoadLanguagesToCombo`. `InitializeLanguageManager` calls
  `SetCurrentLanguage("de-DE")` **before** it subscribes to `OnLanguageChanged`, so that call
  changes no caption. The German button text arrives only through `SelectedIndex = 0` in
  `LoadLanguagesToCombo`, which raises `SelectedIndexChanged` and from there
  `SetCurrentLanguageFromName`. Swapping those two calls leaves the English designer caption
  standing.
- **The designer assigns an English caption.** `Main.Designer.cs` sets
  `buttonNewUUID.Text = "Create new UUID"`. A broken event chain therefore shows English text
  instead of an empty button, which makes the breakage easy to miss.
- **The language actually shown** is whichever file ends up first in the combo box, which is
  `de-DE.xml` only because of the alphabetical file order, not because of the hardcoded `de-DE`
  above.
- `LoadTitleAndDescription` sets **only** the window title, there is no description anywhere in this
  application. The method name comes from the sibling applications.
- The window title is `Application.ProductName` plus `Application.ProductVersion`, and
  `ProductVersion` is the GitVersion informational version. On an untagged commit the title reads
  something like `GetNewUUID 1.0.8-1+Branch.master.Sha.fdf5aec...`. Only a tagged build shows a
  clean version.
- **The generated UUID cannot be copied by a button.** `textBoxUUID` is read only and there is no
  clipboard code, the user selects the text by hand.
- **`src/GetNewUUID.ico` is an unused duplicate.** It is byte identical to
  `src/GetNewUUID/GetNewUUID.ico` (116669 bytes each), both are tracked, but only the one inside the
  project folder is referenced, by `ApplicationIcon` in the `.csproj` and by `SetupIconFile` in the
  `.iss`. Leave the copy alone.
- **The language XML files have mixed indentation.** The `Identifier` line uses four spaces, every
  line below uses tabs, the declaration says `encoding="UTF-8"`, the files carry no BOM, the line
  endings are CRLF and there is no trailing newline. Edit them so that all of this survives.
- `.gitignore` excludes `*.exe` and `[Bb]in`, and `Setup/GetNewUUID-Setup.exe` is not tracked any
  more. Up to and including 1.0.8 it was added with `git add -f` for every release, now it hangs on
  the GitHub release of its version tag.
- `Setup/GetNewUUID-Setup.iss` is UTF-8 **with** BOM and has to stay that way. Inno Setup 6 reads a
  script as UTF-8 only when the BOM is there, without it the file is interpreted in the system ANSI
  codepage and `Hämmer Electronics` becomes `HÃ¤mmer Electronics` in the installer. Editors that
  save "UTF-8 without BOM" by default silently break this.
- `MyAppURL` in the `.iss` is `www.softwareload24.de.tl`, without a scheme, and it ends up as the
  "program on the web" entry in the start menu group. Leave it as it is.
- `src/GetNewUUID.sln` declares only `Any CPU` solution configurations while the project sets
  `RuntimeIdentifiers` to `win-x64`. That combination builds fine, do not "fix" it as a side task.
- `src/GetNewUUID.sln.DotSettings` is tracked and holds nothing but a ReSharper user dictionary with
  the single entry `H_00E4mmer`. Leave it alone.
- `.gitattributes` has only `* text=auto` active, the whole Visual Studio template below it is
  commented out.

## Releasing

The tag comes **before** the installer build, never after. GitVersion derives the assembly version
from the tag, so an installer compiled on an untagged commit contains an executable that reports
something like `1.0.8-4+Branch.master.Sha...` in its window title instead of a clean `1.0.8`.

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.8.0 (2026-08-12)** : Short description.`
3. Bump `MyAppVersion` in `Setup/GetNewUUID-Setup.iss` to the same version, four parts.
4. Commit that, then tag the commit with the plain version number, no `v` prefix (`1.0.7`, `1.0.6`,
   ...). The existing tags are lightweight tags, create new ones the same way.
5. Run `Setup/build-setup-files.bat`, it publishes the tagged commit to
   `src/GetNewUUID/bin/publish`.
6. Compile `Setup/GetNewUUID-Setup.iss` with Inno Setup, it writes `Setup/GetNewUUID-Setup.exe`.
7. Push the commits and the tag, then attach `Setup/GetNewUUID-Setup.exe` to the GitHub release of
   that tag. **Never commit the installer**, `.gitignore` covers it and every committed copy stays in
   the history for good.

Never run the publish or the installer build unless explicitly asked to release.

For step 7 there is no `gh` on this machine. The GitHub API does the job, with the token that
`git push` already uses, so nothing has to be stored anywhere:

```bash
c=$(printf "protocol=https\nhost=github.com\n\n" | git credential fill)
tok=$(printf "%s" "$c" | grep '^password=' | cut -d= -f2-)
id=$(curl -s -X POST -H "Authorization: Bearer $tok" \
  https://api.github.com/repos/SeppPenner/GetNewUUID/releases \
  -d '{"tag_name":"1.0.9","name":"1.0.9"}' | grep -m1 '"id"' | tr -dc 0-9)
curl -s -X POST -H "Authorization: Bearer $tok" -H "Content-Type: application/octet-stream" \
  --data-binary @Setup/GetNewUUID-Setup.exe \
  "https://uploads.github.com/repos/SeppPenner/GetNewUUID/releases/$id/assets?name=GetNewUUID-Setup.exe"
```

Never print that token, and never write it into a file.

There is no CI configuration in this repository, no `.github` folder and no publish pipeline. The
AppVeyor badge in `README.md` points to a build that is configured outside of the repository. There
is no `Updating.md` and no `HowToUse.md` here, the `README.md` with the screenshot
(`Screenshot.PNG`) is the only user documentation.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project files such as `.csproj` are **always English**, regardless
  of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies, the `de-DE.xml` values) always use real umlauts and ß,
  never ASCII transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and
  configuration keys stay unchanged where umlauts are technically undesirable.
