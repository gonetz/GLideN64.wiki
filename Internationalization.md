If you want to make translation of user interface controls and tooltips to your language, you need to 

1. install and run Qt Linguist:
[doc.qt.io/qt-4.8/linguist-translators.html](http://doc.qt.io/qt-4.8/linguist-translators.html)


2. take special .ts file, which contains all strings to translate, load translation file into Qt Linguist and make translation.


3. Put translated file to Git repository.


I currently added translation files for French 

[github.com/gonetz/GLideN64/tree/french_translation](github.com/gonetz/GLideN64/tree/french_translation)

and German

[github.com/gonetz/GLideN64/tree/german_translation](github.com/gonetz/GLideN64/tree/german_translation)


Both files differ by only one line:

`<TS version="2.1" language="fr_FR">`

`<TS version="2.1" language="de_DE">`


You may take any file, rename it and add your location, e.g. 

gliden64_it.ts

`<TS version="2.1" language="it_IT">`
