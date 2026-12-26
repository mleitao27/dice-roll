# dice-roll

Tap to roll 1–6 dice (d4–d20). One static `index.html`, no dependencies.

## Pi 4

```bash
scp -r ~/Documents/productivity/dice-roll miguel@<pi-ip>:~/
ssh miguel@<pi-ip> 'ln -sfn ~/dice-roll ~/pi-gateway/dice-roll'
```

Open **http://\<pi\>/dice-roll/** (served by pi-gateway). No gateway? `python3 -m http.server 8001 --directory ~/dice-roll`, or just open the file in Chromium.
