Input Method Configuration
==========================

Several input method engines are available for use with AOSC OS:

- Fcitx, [homepage].
- IBus, [homepage].
- SCIM, [homepage].

To enable a specific input method engine for the current user, run the following
command as the **current user**:

```
$ imchooser ${IM}
```

`${IM}` here could be any of the following values:

- `fcitx`, for Fcitx.
- `ibus`, for IBus.
- `scim`, for SCIM.

Finally, re-login for the changes to take effect.
