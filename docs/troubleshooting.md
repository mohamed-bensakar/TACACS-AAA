# Troubleshooting

| Symptom | Check |
|---|---|
| No reply from 192.168.1.100 | Cables on Switch0 Fa0/3, Server0 IP and gateway |
| Login is refused for a good user | Key on R1 and key of the client entry on Server0 are the same |
| Server never answers | AAA service on Server0 is On and client R1 uses IP 192.168.1.1 and type TACACS |
| Prompt asks only for a password | The vty line has `login authentication MR` |
