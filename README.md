# sevenx_smarty

**Official status:** Officially Supported for Exponential 6. Smarty support is built into the Exponential kernel since Exponential 6.0.15, so this extension is no longer required there; it brings the same engine to installations without the kernel feature.

## Exponential 6.0.15 and later

Smarty support is built into the Exponential kernel since Exponential 6.0.15: the Smarty engine is the kernel's own
(`lib/smarty` with `smarty/smarty` ^5.9.5, `settings/smarty.ini`, the `.stpl` templates of the design fallback). The
kernel no longer requires or activates this extension, and new installations do not need it. Where it is still
installed, it defers to the kernel: it ships no class that the kernel already has, and the kernel's `.autoloadignore`
keeps the autoload generator out of `extension/sevenx_smarty`, so nothing is registered twice and no kernel class is
overridden. It can stay active or be removed; templates keep working either way.
