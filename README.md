<picture>
  <source media="(max-width: 767px) and (prefers-reduced-motion: reduce)" srcset="assets/upload-802859881e74d769.png">
  <source media="(max-width: 767px)" srcset="assets/upload-ceaff242ce08c5a0.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/upload-7d8dbd5aefb6c14c.png">
  <img src="assets/upload-d10af5e40a9e9425.gif" width="100%" alt="Pixel art of a dinosaur park at dusk. A cat sleeps on a four-GPU server, a dog keeps watch from the grass, and a small dinosaur has got through the fence and is chewing the server's cable. A sign reads: days since last escape, 0.">
</picture>

I'm Surenther Saravanan. I've got four GPUs at home and I keep AI agents on them the way you'd keep dinosaurs. They're amazing right up until one walks through a fence.

So I build fences, and a few other things you end up needing.

### The park

<img src="assets/upload-72255cdb0aca70cd.png" width="32" alt=""> **[ctxc](https://github.com/wH1TYh4CKS/ctxc) is the fence.** An agent changes a function, forgets the places that call it, and tells you it's done. ctxc doesn't let that commit out:

```console
$ ctxc check
FAIL: 2 watched sites not changed and not acknowledged
[py] 0 new errors
...
  app.py:5 (area, ref) return area(3, 4)
  app.py:9 (area, ref) return area(10, 20)

$ ctxc ship add depth
NOT SHIPPED: the last check failed: fix it and run `ctxc check` again
```

Zero errors, and still no. In a small test on ruff, VS Code and mypy, agents with the biggest context window I could fit broke 2 jobs out of 12. With ctxc, the same models broke none. To be fair, a smaller window broke none either, it just read at least 25 times as much to get there. [Full results](https://github.com/wH1TYh4CKS/ctxc/blob/main/results/agent-trial-2026-10-24.md).

<img src="assets/upload-35549697b968d506.png" width="32" alt=""> **[memfacts](https://github.com/wH1TYh4CKS/memfacts) is the footprints.** It keeps what really happened in my Claude Code sessions, copied by plain code. I stopped trusting AI-written notes when a spot check (also done by an AI, I know) found 8 in 30 claiming things the log didn't show.

<img src="assets/upload-77059536c72b0c1c.png" width="32" alt=""> **[llmw](https://github.com/wH1TYh4CKS/llmw) is the power room.** Four 3090s, wired in pairs. It works out which cards a model should go on and starts it.

<img src="assets/upload-5f0970c7bb3188d9.png" width="32" alt=""> **[kb](https://github.com/wH1TYh4CKS/kb) is the field guide.** An agent looks up one section instead of reading the whole book. My first version lost to plain text files, 24 to 27 out of 30. In the rematch [it drew level and read less](https://github.com/wH1TYh4CKS/kb/blob/main/results/agent-trial-2026-10-29.md).

<img src="assets/upload-c2b39066de9880e7.png" width="32" alt=""> **[Podmetrix](https://github.com/wH1TYh4CKS/Podmetrix) is the trail camera.** It goes through hours of footage and drops markers into your video editor, so you're not scrubbing for the good bit at 2 am.

### Staff

<table>
<tr>
<td align="center" width="50%"><img src="assets/upload-8cb0a745a0105428.png" width="100" alt="Pixel portrait of my dog"><br><b>Head of security</b><br>Hides in the grass. Never fooled by a green tick.</td>
<td align="center" width="50%"><img src="assets/upload-76d98a158e458e6f.png" width="184" alt="Pixel portrait of my cat"><br><b>Night shift</b><br>Sleeps on the server, because it's warm.</td>
</tr>
</table>

And me. Java backends by day, dinosaurs after. I speak English, Chinese, Tamil and Malay, and I'm in Malaysia (UTC+8). More on [my website](https://wh1tyh4cks.github.io), or say hi on [LinkedIn](https://www.linkedin.com/in/surenther-saravanan-b69406237/).
