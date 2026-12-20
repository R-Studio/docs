# Windows PE utility (Wpeutil)

*The Windows PE utility (Wpeutil) is a command-line tool that enables you to run commands during a Windows PE session. For example, you can shut down or restart Windows PE, enable or disable a firewall, set language settings, and initialize a network.*

## Examples

### Shutdown

```text
wpeutil shutdown
```

### Disable Firewall

```text
wpeutil DisableFirewall
```

### Set the Keyboard layout

wpeutil SetKeyboardLayout **&lt;LCID>:&lt;KeyboardIdentifier>**

Example changing the Keyboard layout to Swiss German:

```text
wpeutil SetKeyboardLayout 0807:00000807
```

**Find your input profile on:** <https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-input-locales-for-windows-language-packs>

**Locale ID (LCID):** <https://docs.microsoft.com/en-us/previous-versions/windows/embedded/ms912047(v=winembedded.10)>

**KeyboardIdentifiers:** <https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-language-pack-default-values>

### List the supported Keyboard Layouts

```text
wpeutil ListKeyboardLayouts <LCID>
```

### Set multiple languages in priority order

```text
wpeutil SetMuiLanguage de-CH;en-US
```

*More information's: <https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/wpeutil-command-line-options>*
