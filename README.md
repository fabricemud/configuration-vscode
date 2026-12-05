# Ma Configuration VSCODE

[@fabricemud](@fabricemud)

## Extension

- Laravel: Laravel
- Bootstrap IntelliSense: hossaini
- ESLint: dbaeumer
- French Language Pack for Visual Studio Code: MS-CEINTL
- Git Graph: mhutchie
- HTML CSS Support: ecmel
- Live Server: Ritwick Dey
- Material Icon Theme with Jetbrains Mono Nerd Font: fowind
- MySQL: cweijan
- Peacock: johnpapa
- PHP: devsense
- Prettier - Code formatter: Prettier
- Tailwind CSS IntelliSense: bradlc
- Tokyo Night: enkia
- Laravel Extra Intellisense: amiralizadeh9480
- laravel intellisense: mohamedbenhida
- Vue (Official): Vue


## Paramètres

```json
{
  "editor.fontSize": 13,
  "editor.fontWeight": 400,
  "editor.fontFamily": "JetBrains Mono",
  "editor.fontLigatures": true,
  "editor.lineHeight": 28,
  "editor.wordWrap": "on",
  "editor.linkedEditing": true,
  "editor.acceptSuggestionOnCommitCharacter": false,
  "editor.minimap.enabled": false,
  "editor.renderWhitespace": "trailing",
  "editor.suggest.insertMode": "replace",
  "editor.scrollbar.verticalScrollbarSize": 20,
  "editor.find.history": "never",

  "emmet.triggerExpansionOnTab": true,
  "emmet.includeLanguages": {
    "blade.php": "html",
    "twig": "html"
  },

  "explorer.autoReveal": false,
  "bootstrapIntelliSense": {
      "enable": true,
    "bsVersion": "5.3.8",
    "useLocalFile": false,
    "cssFilePath": "",
    "languageSupport": [
        "html",
      "php",
      "vue-html",
      "blade",
      "markdown",
      "javascript",
      "typescript",
      "css",
      "scss",
      "sass"
    ],
    "enableHover": true,
    "enableColorPreview": true,
    "sortOnSave": false
  },

  "files.autoSave": "onFocusChange",
  "files.defaultLanguage": "markdown",
  "files.saveConflictResolution": "overwriteFileOnDisk",
  "files.eol": "\r\n",

  "search.useIgnoreFiles": false,
  "search.exclude": {
      "**/node_modules": true,
    "**/bower_components": true,
    "**/*.code-search": true,
    "_ide_helper.php": true,
    "_ide_helper_models.php": true,
    ".php_cs.cache": true,
    ".phpstorm.meta.php": true,
    ".phpunit.result.cache": true
  },

  "[json]": {
      "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[blade]": {
      "editor.autoClosingBrackets": "always"
  },
  
  "php.format.rules.spaceWithinCallParens": false,
  "liveServer.settings.donotShowInfoMsg": true,
  "emmet.variables": {
      "lang": "fr"
  },

  "search.quickOpen.includeHistory": false,

  "php.hover.parametersFullName": true,
  "php.inlayHints.parameters.suppressNameMatchingValue": true,

  "workbench.colorTheme": "Tokyo Night",
  "workbench.iconTheme": "material-icon-theme",
  "workbench.notifications.position": "top-right",
  "workbench.tree.indent": 12,
  "workbench.tree.renderIndentGuides": "always",
  "workbench.activityBar.autoHide": true,
  "workbench.editor.highlightModifiedTabs": true,
  "workbench.activityBar.compact": true,
  "workbench.editor.enablePreview": false,
  "workbench.editor.editorActionsLocation": "titleBar",
  "workbench.editor.pinnedTabSizing": "compact",

  "window.zoomLevel": 0,
  "window.titleBarStyle": "custom",
}
```
