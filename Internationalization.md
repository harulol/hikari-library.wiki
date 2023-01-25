Make support for multiple languages somewhat easy, I guess.

The library provides a few (yes, very few, only 2) to set up a simple internationalization system for your plugin. This does not mean it will translate your files for you, translations will have to be done manually or via another library. This only provides a core system for you to do this easier.

For messages, we utilize `.properties` files, you may be familiar with `ResourceBundle`s from Java itself. But these aren't generally too reliable as they fail to find the resources if the user decides to `/reload` for no reason.

### Getting Started

To get the I18n (short for internationalization) started, we use a `LanguageModule`:
```java
final LanguageModule module = new LanguageModule(yourPluginInstance, "model-name");
```

The **model-name** is the name of the folder that will contain your language properties files. Since we may have a lot of modules, maybe even separates for each kind of UIs, so this is the probably the best we can do.

For example, if the `model-name` is specified to be `messages`, the module will load properties file present within `pluginDataFolder/lang/messages/messages_<locale>.properties`. The paths that will be loaded are `/lang/<module-name>/<module-name>_<locale>.properties`.

Locales are abbreviated names of languages and locations present within `Locale` (it's the one in `dev.hawu.plugins.api.i18n.Locale` not Java's tho). All of these are **case-sensitive**.

### Loading locales

Modules automatically load all possible locales if they can find the corresponding file. To force a load, invoke `LanguageModule#saveResource(boolean)`.
The boolean value is `force`, if it's done forcefully, the plugin will overwrite any resources files found on disk using those found under the same path in your .jar file.

For example, the file `/lang/messages/messages_en_US.properties` will be overwritten by a copy of the file found in your jar at `/lang/messages/messages_en_US.properties`. If you use some sort of build tools (Maven, Gradle, SBT), you will see these files under `src/main/resources/lang/messages/messages_en_US.properties`.

### Using locales

Console locales should always stay as English as some consoles may not support other languages' characters. To apply a locale to a player, a player just has to perform `/hlib locale <locale>`. You shouldn't try to change a player's locale programmatically, but there's a way just in case:

```java
final ExtendedUser user = UserAdapater.getUser(player); // Get the ExtendedUser instance first.
user.setLocale(Locale.en_US);
```

Locales are dependent on the player itself. To send a translated message to players, just write a simple logic to send it via a language module.
```java
public void sendMessage(final Player player, final String key) {
    player.sendMessage(module.translate(UserAdapter.getUser(player).getLocale(), key));
}
```

### Random Information

All messages translated via language modules are colored by defaults. You can also provide a "placeholder-filler" list of arguments if you want to `LanguageModule#translate`.

For example, if you want to replace all `%player%` with the player's name, you can do so using the library's version of `Pair` like this:
```java
module.translate(locale, key, Pair.of("player", player.getName());
```

**Caution**: Since the translation will infer in the pair that, the first argument will be the thing to find and replace, the second will have to be the value to replace with. It also infers that the first argument will be a `String`, and it will find and match any substrings with `% + value1 + %`.

That means that passing in `player` as the first argument will cause it to find and replace all `%player%` strings. Please don't put percentage signs in the argument ok.

### Also...

The language modules also support translating simple items via `#translateItem`. You need to provide:
- The key to translate
- The item as "template", since it's too unreliable to make `Material`s customizable.
- The locale, will fallback on default locale if not provided
- The list of replacements like above (optional)

Translating items is a little bit special. When you provide `item` as a key, it will look for the item's display name using the key `item.name` in the properties files, then look for the item's lore using the key `item.lore`.

That's it I guess.
