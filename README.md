# The SwapSix Keyboard Layout
A simply better alternative keyboard layout optimising for minimal change and maximum ergonomics.

Website: https://zaffer.github.io/SwapSix/

Watch the journey here:
https://www.youtube.com/watch?v=9JMhIDGfquU


![The SwapSix layout, with arrows marking the six swaps](images/swapsix-layout.png)

What is the minimum number of key positions that need to change the minimum amount in order to get the maximum benefit in typing efficiency?

Somewhere in between **Minimak** and **RowSwap**; I call it __*SwapSix*__.

[Minimak](http://www.minimak.org/)
[Row Swap](https://www.keyboard-design.com/letterlayout.html?layout=qwerty-row-swap.en.ansi)

---

- Only six pairs of keys swap: E/D, T/F, I/K, O/L, P/; and N/J
- Swapped keys use the same finger
- All basic keyboard shortcuts are maintained (Ctrl+Z, X, C, V, A, S)
- Not necessary to change keys visually:
  - Keys only swap one place up or down
  - You can still look at your Qwerty keyboard
  - Keys are close enough to your phone's layout

## Install on Windows

SwapSix runs as an [AutoHotkey](https://www.autohotkey.com/) script. The old Windows installer has been removed.

1. Install AutoHotkey
1. Save the script below as `SwapSix.ahk` and double-click it
1. Practice at keybr.com

```ahk
; SwapSix keyboard layout
e::d
d::e
t::f
f::t
i::k
k::i
o::l
l::o
n::j
j::n
; SC027 is the semicolon key
p::SC027
SC027::p
```

To pause or quit, right-click the AutoHotkey icon in the system tray. To start SwapSix with Windows, press [WIN KEY]+[R], open `shell:startup`, and put a shortcut to `SwapSix.ahk` there.

---

QWERTY
![QWERTY heatmap](images/qwerty.png)

Minimak 8
![Minimak 8 heatmap](images/minimak-8.png)

Minimak 12
![Minimak 12 heatmap](images/minimak-12.png)

RowSwap
![RowSwap heatmap](images/rowswap.png)

SwapSix
![SwapSix heatmap](images/swapsix.png)

## Improvement
### Speed

Week 1
![Typing speed after week 1](images/speed-week-1.png)

Week 2
![Typing speed after week 2](images/speed-week-2.png)

### Keys

Week 1
![Per-key progress after week 1](images/keys-week-1.png)

Week 2
![Per-key progress after week 2](images/keys-week-2.png)
