# Support for Multiple Languages

In order to add support for English, Spanish, and other languages, localization package by Unity is used to organize the project. The starting screen for the users are completely organized in this way, with support for English and Spanish. To add more support for other languages, there will be more revisions than adding entries to the table.

To add more questions, including other translated variants, go into the Unity project. Go to Window > Asset Management > Localization Tables and navigate to the HEXAD string table collection. Add the new key, which should be the id of the question, and then include all the supported language translations. By doing so, the questionnaire on the start screen for new users will see these new questions without needing extra code revisions and updates.

After adding new entries, make sure to update the build. Go to Window > Asset Management > Addressables > Groups. Navigate to the top right tab called _Build_ and choose _Update a previous build_. If there are any errors, resolve them.

Similarly since the texts on the start screen scenes are also organized this way, follow the same steps detailed above and choose the correct _start screen_ string table to modify a text.