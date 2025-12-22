## Problem
Zoraxy reverse proxy fails to connect to OPNsense's web interface with a **400 Bad Request** error due to HTTP GET request handling differences.

## Fix

> [!WARNING]  
> **Backup First**  
> Always backup your OPNsense configuration before making system file changes.
> `cp /usr/local/etc/inc/plugins.inc.d/webgui.inc /usr/local/etc/inc/plugins.inc.d/webgui.inc.backup`

Add this line to `/usr/local/etc/inc/plugins.inc.d/webgui.inc` roughly after line 488, after the debug options:

```bash
server.http-parseopts = ( "method-get-body" => "enable" )
```

**Note:** You can view [line 488 on GitHub](https://github.com/opnsense/core/blob/master/src/etc/inc/plugins.inc.d/webgui.inc#L488) to verify you're editing the correct location.

Then restart the web GUI:

```bash
/usr/local/etc/rc.restart_webgui
```

## Why This Happens

Zoraxy sends HTTP GET requests with body content (allowed per [[RFC 7231](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.1)](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.1) and [[RFC 7230](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3)](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3)). OPNsense's lighttpd web server doesn't expect this by default and returns a 400 error. This configuration tells lighttpd to accept it.

> [!CAUTION]
> **Not Persistent Across Updates**  
> This modification may be overwritten when OPNsense updates. You'll need to check and reapply the fix after updates.

> [!WARNING]  
> **Potential Side Effects Unknown**  
> While this fix works, the full implications of enabling `method-get-body` aren't completely documented. Use at your own risk and monitor your system after applying.

## References

- [GitHub Discussion #228](https://github.com/tobychui/zoraxy/discussions/228)
- [OPNsense Forum Thread](https://forum.opnsense.org/index.php?topic=50038)
- [Specific Solution Post](https://forum.opnsense.org/index.php?topic=50038.msg255386#msg255386)

---

CrazyWolf13, initially posted here: https://github.com/tobychui/zoraxy/discussions/228#discussioncomment-15316651