# RADIUS server graphical configuration

Desktop > IP Configuration: static 192.168.0.254/24, gateway 192.168.0.1. Services > AAA: On. Confirm port 1645.

| Network configuration | Value |
|---|---|
| Client name | W_Router |
| Client IP | 192.168.0.1 |
| Server type | Radius |
| Shared secret | `<LAB_RADIUS_SECRET>` |

Click Add. Under User Setup, create the following accounts using unique disposable passwords, clicking Add for each.

| Username | Password |
|---|---|
| ali | `<LAB_ALI_PASSWORD>` |
| ravi | `<LAB_RAVI_PASSWORD>` |
| thili | `<LAB_THILI_PASSWORD>` |

All placeholders must be replaced before testing. Never reuse production credentials.
