# Mediawiki to Markdown
## Export Mediawiki Files to XML

In order to convert from MediaWiki format to GFM and use in GitLab (or GitHub), you will first need to export all the pages you wish to convert from Mediawiki into an XML file. Here are a few simple steps to help you accomplish this quickly:

1.  MediaWiki -> Special Pages -> 'All Pages
2.  With help from the filter tool at the top of 'All Pages', copy the page names to convert into a text file (one file name per line). If 'All Pages' does not show all page names, go to 'All Pages (with Prefix)'.
    *To replace the tabs with new line, copy the page names to VS Code and use search & replace: ![](attachments/mediawiki-to-markdown-vscode-search-replace-new-line.png)
3.  MediaWiki -> Special Pages -> 'Export'
4.  Paste the list of pages into the Export field.
5.  Check: 'Include only the current revision, not the full history'  
    Note: This convert script will only do latest version, not revisions.
6.  Uncheck: Include Templates
7.  Check: Save as file
8.  Click on the 'Export' button.
9.  An XML file will be saved locally.
10.  Use this convert.php script to convert the XML file a set of GFM formatted pages.


- Copy all Images from FTP
- Get all files in subfolders and move to "root" `Get-ChildItem -File -Recurse | Move-Item -Destination .`
- ":" are not allowed for files names, that's why it will be replaced with a stupid character. That's why I have to rename all the files to remove this stupid character: `ls * | Rename-Item -NewName {$_.Name -replace "",""}`
- The same issue for a double quote: `ls * | Rename-Item -NewName {$_.Name -replace "",""}`
- The same issue for backslashes: `ls * | Rename-Item -NewName {$_.Name -replace "",""}`
- Remove the Mediawiki categories: 
```powershell
$files = (ls -filter *.md).FullName
Foreach ($file in $files) {
  (Get-Content $file) -replace "\[Kategorie\:.+" | Set-Content $file
}
```
- Fix image/files references:
```powershell
$files = (ls -filter *.md).FullName
Foreach ($file in $files) {
  (Get-Content $file) -replace "\!\[Datei\:", "![" | Set-Content $file
}
```
- Fix some broken titles:
```powershell
$files = (ls -filter *.md).FullName
Foreach ($file in $files) {
  (Get-Content $file) -replace "\\== (.+) ==", '$1' |select-string "\==" #| Set-Content $file
}
```
- Convert Wikitables to GFM tables: https://tableconvert.com/mediawiki-to-markdown
- [ ] Images, center? size? (https://github.com/R-Studio/material-mkdocs-test/blob/master/docs/Example/InfluxDB_2.x_Task_Downsampling.md)
- [ ] Filenames, underline? whitespace? -> https://forum.obsidian.md/t/use-h1-or-front-matter-title-instead-of-or-in-addition-to-filename-as-display-name/687/131
- [ ] evtl. Line Breaks with whitespaces

https://github.com/outofcontrol/mediawiki-to-gfm

```console
## Run in WSL
cd /mnt/c/Users/rh31/OneDrive/TEMP/wiki_to_markdown/mediawiki-to-gfm
./convert.php --filename Wiki-WebPerfect-20221021213031.xml --output=../exported2/ --format=gfm+hard_line_breaks --flatten --indexes
```
