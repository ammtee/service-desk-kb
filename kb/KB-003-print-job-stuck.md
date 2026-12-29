# KB-003: Print job stuck or printer shows offline

| | |
|---|---|
| Applies to | Network printers on Windows |
| Category | Hardware / printing |
| Default priority | P3 (P2 if it's the only printer for a department) |

## Is it one user or everyone?

- Everyone on that printer: the printer or the print server. Go to "Printer side".
- One user: their PC. Go to "PC side".

## Printer side

1. Look at the printer panel: paper jam, out of paper or toner, error code.
2. Print a configuration page from the panel and note the IP address.
3. From a PC: `Test-NetConnection <printer-ip> -Port 9100`. If it fails, the printer is off the network (cable, switch port, IP changed).
4. If the IP changed, the printer probably took a new DHCP address. Ask L2 for a DHCP reservation so it stops moving.

## PC side

1. Settings, Printers, open the queue, cancel all documents.
2. If they won't cancel: run `Clear-PrintQueue.ps1` as admin (stops the spooler, deletes the stuck files, starts it again).
3. Check the port on the printer properties matches the printer's real IP.
4. Remove and re-add the printer.
5. Print a test page.

## Escalate to L2 if

- Print server spooler keeps crashing
- Driver needs to be updated on the print server for everyone
