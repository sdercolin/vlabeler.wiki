# Create a project

Before labelling a NNSVS database using the **NNSVS Singer labeller**, make sure your file directories are set up the following way:

```
- my_nnsvs_database
    - wav
      - 1.wav
      - 2.wav
    - lab
```
![Zrzut ekranu 2023-09-03 150134](https://github.com/sdercolin/vlabeler/assets/101723985/b434e68c-fc69-4aff-9fd9-4cc91992b40e)

After opening **vLabeler**, go to `Start > New Project...` to create a work environment.

## Directory Settings

**Sample directory** - directory of your singing database. Contrary to the name, you point it to the *working directory* instead of the `wav` folder. (in this case: `no7singing`)

**Project name** - the displayed name of your project.

### Advanced settings

**Project location** - location to which the project files will be saved.

**Cache directory** - location to which the cache files will be saved.

![Zrzut ekranu 2023-09-03 150333](https://github.com/sdercolin/vlabeler/assets/101723985/47036be9-052f-4e6e-9c1a-afef6dede1c4)

## Labeler Settings

From **Category**, pick `NNSVS`. The only supported **Labeler** from this category will be the `NNSVS singer labeler`.

![Zrzut ekranu 2023-09-03 151009](https://github.com/sdercolin/vlabeler/assets/101723985/65f71f78-8840-4308-83f2-a9cd0ff5ad31)

On the right of the drop-down list, there's a ⚙ icon. Hitting it opens a pop-up menu that lets you set the paths of your data folders within the working directory. `wav folder name` could point to the `wav` folder, or the `wav_O` folder in this case (both of them contain different audio files). One **wav** folder can be edited at a time.

![Zrzut ekranu 2023-09-03 151655](https://github.com/sdercolin/vlabeler/assets/101723985/0911e734-8e37-48dc-80c0-0dba4796d03e)

## Data Source Settings

**Create by...** section lets you pick between two options:

`Default` - creates an empty label sub-project for every audio file. <-- *Preferred option*

`Template generator` - lets you generate a template sub-project for every audio file:  
**Audacity labels to Sinsy lab format** - converts pre-existing Audacity-style labels to NNSVS-compatible label sub-projects  
**Lab generation with ust (ja-kana)** - converts pre-existing USTs in Hiragana to label sub-projects  
**Lab generation with ust and custom dictionary** - converts pre-existing USTs in a custom phonetic system to label sub-projects  
**Regex raw label generator** - generates label sub-projects from a Regex command

![Zrzut ekranu 2023-09-03 152146](https://github.com/sdercolin/vlabeler/assets/101723985/cfcf3c77-6b80-4dfe-b2a5-3d31f59e1ed6)

Once everything is set up, hit the **Finish** button. vLabeler should proceed to the project editing mode, provided each path and setting had been entered correctly.

# Basic processes

**Navigate and search**

**Edit parameters**

**Scissors tool**

**Scroll and zoom**

**Audio playback**

## Save/Export

## Limitations

- `NNSVS Singer labeler` doesn't update the project file after adding new `*.wav` files to your `wav` folder. You have to re-make a project file in order to edit the new files and optionally [merge it with your older project file](https://github.com/sdercolin/vlabeler/wiki/FAQ#q-im-doing-nnsvs-labeling-and-i-want-to-add-a-new-wav-how-can-i-do-that). Edited existing `*.wav` files are updated, though.

*NOTE: Output labels from this labeler can be used for DiffSinger databases. You can later convert NNSVS-style labels together with WAV files into a ready-to-train DiffSinger database using [a dataset format converter](https://github.com/UtaUtaUtau/nnsvs-db-converter).*