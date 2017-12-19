This wiki is publicly editable, just put some examples below:

```bash
# IPs in tcpdump
tcpdump --immediate-mode -nntt -i eth0 | cut -d " " -f 2-3 | egrep --line-buffered '^IP ' | cut -d. -f -4 | liveuniq
```
