Chat keybinds allow you to bind any chat message or command to a given keybind. The following is a breakdown of the options, as well as how to utilise them.

## Translatable Keybinds
Translatable keybinds are down to the user to provide translations for, as this is not something that can be provided programmatically by the mod.

### Adding A Keybind
Adding a translatable name for a keybind is as easy as follows:\
When you add your keybind, having selected the '_Translatable_' option, a translatable string in the format `"key.category.tinkerstoolkit.<keybind name>"` will be presented to the user in the Chat Keybinds Menu.\
A translation for the relevant language for this keybind will need to be provided using a resourcepack.

### Resourcepack Set-up
Once a [basic resourcepack](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack) has been set up, a json file for the language you wish to translate the string into must be created in the `<resourcepack root folder>/assets/tinkerstoolkit/lang` directory. The filenames for each respective language can be found [here](https://minecraft.wiki/w/Language).

For each translatable keybind you create, add a new line to this file with the format `"<translatable keybind name>": "<translated string>",`.
Generally, as mentioned above, the translatable keybind name should be in the format `"key.category.tinkerstoolkit.<keybind name>"`.