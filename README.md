# PingWizard

Asks for the details of a ping test and runs it: destination, number of packets, size in bytes, and seconds between packets.

```bash
curl -sLo /tmp/ping_wizard.py https://raw.githubusercontent.com/edino/PingWizard/main/ping_wizard.py
python3 /tmp/ping_wizard.py
```

- Needs Linux with Python 3 and `ping`. Every question needs an answer: there are no default values.
- Ctrl+C stops it.
- Your answers go straight into a shell command, so use it only yourself, not as a service for others.

## License

GPL-3.0, see [LICENSE](LICENSE).
