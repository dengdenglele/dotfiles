# Visual Studio Code

## In html files disable double quotes popping up automatically after typing e.g. `<meta name=` right after `=`

### GUI: In `Settings` go to `HTML: Auto Create Quotes` and disable it

### Config file: In `settings.json` insert the following line
```json
{
  "html.autoCreateQuotes": false,
}
```


### References
- [reddit: Disabling autoclosing quotes?](https://www.reddit.com/r/vscode/comments/vic80e/disabling_autoclosing_quotes/)


## Config file: In `settings.json` insert the following line, to enable python symbol in activity bar
```json
{
  "python.useEnvironmentsExtension": true
}
```

### References
- See hint in python environments extension by Microsoft


## Useful extensions
- C/C++ Extension Pack by microsoft.com, includes:
  - C/C++
  - C/C++ Themes
  - C/C++ DevTools
  - CMake Tools
- Code Runner by Jun Han
- Dev Containers by microsoft.com
- Django by Baptiste Darthenay
- Live Server by Ritwick Dey
- Remote - SSH by microsoft.com, includes:
  - Remote - SSH: Editing Configuration Files
  - Remote Explorer
- Vim by vscodevim
- vscode-icons by vscodeicons.team
