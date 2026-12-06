# Server-PT settings

- Static IPv4: 192.168.10.100/24; gateway 192.168.10.1.
- Services > SYSLOG: On.
- Services > NTP: On; set date/time. Authentication disabled in the isolated source exercise.
- Services > TFTP: On for the isolated backup demonstration only.
- Verify log records and backup file in the server GUI. Use authenticated time synchronization and secure backup transport in production.
