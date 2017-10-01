# Uses
This plugin was used translate content in your website. It was built by PHP.

# Using
Firstly, you create a new JSON file in `lang` folder: `locale.json` (Example: `en.json`)

In file, you can type some text between the default language and the language of JSON file:

`[{"source#1": "Xin chào", "target#1": "Hello"}]`

If you want to add translate groups, you only apply structure on above. You must remember numbering for translate groups.

`[{"source#n": "Default text", "target#n": "Translated text"}]`

Countinue, you create a new file with name `index.php`

At this file, you declare `$locale = 'name-lang-file'` (Example: `$locale = 'en'`)

Then, you include file `Translator.php`

`require_once 'Translator.php'`

Last, you call function in the library:

`__('Xin chào')`

You will have result like bellow:

`Hello`

# Note
- If a text in content is not exist in dictionary, it will return the text itself.
- You must remember numbering for translate groups in dictionary.

Thanks you for following.