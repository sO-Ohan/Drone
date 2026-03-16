1. The "Plug-and-Check" Method
This is the most foolproof way to identify the port:

Unplug the SiK radio from your USB port.

Open PowerShell and run: Get-PnPDevice -PresentOnly | Where-Object { $_.Class -eq 'Ports' }

Plug the radio back in.

Run the same command again.

The new entry that appears is your radio.
