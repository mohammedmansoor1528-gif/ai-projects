# Falcon: control a laptop by voice

Say "Falcon" once and keep talking. It opens apps, clicks buttons, scrolls, fills in forms, and explains what is on the screen by drawing on it.

I started it in December 2026 after seeing OpenAI's Skydive. I wanted something similar on my own laptop, using free tools and the Claude subscription I already had.

## The main idea: two roads

![Known commands go straight to the click. Questions go through Claude, which plans once.](images/falcon-two-roads.png)

Early versions sent too many sentences to an AI model, and simple things took seconds. Now a sentence takes one of two roads:

- **Known commands** are matched by rules against a live map of every window, tab and button. In my log of about 2,500 commands, half were understood within about 0.5 seconds.
- **Questions and new tasks** go to Claude. It gets the window as text, makes one plan, and Falcon carries out the steps. Claude is asked again only if the screen looks different from what the plan expected.

## How it works

| Part | What I used |
|---|---|
| Hearing | Speech recognition on the laptop itself (NVIDIA Parakeet through sherpa-onnx), with Google's model as an optional second listener |
| Only my voice | A speaker model compares each sentence with my voice and ignores other people and videos |
| Seeing | Windows UI Automation for buttons and text, and Windows OCR where an app doesn't share them |
| Thinking | Claude Haiku, Sonnet or Opus, chosen by how hard the task is |
| Phone control | A web page served by the laptop. Pair it with a QR code; there is no app to install |
| Away from home | A small relay on Cloudflare Workers that only passes on encrypted messages |

It is about 11,800 lines of source, with more than 100 test scripts.

## It can teach, not only click

![Falcon circles a button in an image editor and explains what to press next](images/falcon-guide.png)

Ask how to do something and Falcon circles the button and explains the step. You can press it yourself or say "do it for me". (The editor in this picture is a practice page.)

## The phone as a touchpad and screen

![Three phone screens: laptop view with talk box, quick buttons, and touchpad](images/falcon-phone.png)

The page sends only the parts of the screen that changed. In a test with a simulated 200 ms round trip, it still showed 13 to 17 pictures a second.

## Three problems that taught me the most

**It stopped listening after a long task.** Falcon had asked a question, and then took every sentence as the answer. I replayed that whole session from the log, separated questions from commands, and kept the replay as a test. Commands now always work, even while a question is open.

**It clicked and nothing happened.** Another window had come to the front between looking and clicking. Falcon now brings the right window forward first, and presses once more if the click was lost.

**It learned a command that led nowhere.** Falcon can learn shortcuts from me. Once it learned "lock the screen" as a shortcut for "lock the screen", so the command only called itself and nothing happened. It now refuses such shortcuts and removes any it already has.

## Safety rules

- Anything that spends money needs a physical key press, never a voice command.
- Windows I mark as private, such as banking, are never read.
- It asks before closing programs I marked as important.
- Passwords and one-time codes are typed by me.

## Known limits

- It still misses buttons in some apps, and I'm working on a daily score to measure that.
- It is slower than Skydive on hard questions, because it has to wait for a general model.
- Control from outside the home network has been tested in simulation, not yet on a real trip.
- It is built for one person on one Windows laptop.

[Back to the overview](README.md)
