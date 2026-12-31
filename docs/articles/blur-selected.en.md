# How to blur a name and avatar without hiding the first chat message

[简体中文](blur-selected.md)

Start with a screenshot you can safely share. Find the first word you need to keep. In this sample, the question about going to the beach starts beside the lower half of the cat avatar. A rectangle large enough to hide both the name and the cat would also hide the start of the question.

![A sample chat with the name above the first message](images/blur-selected/chat-chat.webp)

## Fit two boxes around the message

1. Open [Diztoa’s blur tool](https://diztoa.com/blur-image/#chat). Select **Choose image**, then clear **Apply to entire image**. You should see the sharp original again.
2. Drag across the avatar and release. Draw a second, shallower box across the name. The strength slider changes both areas together.
3. If the first line looks fuzzy, use **Remove last** and redraw the name box. To change the avatar instead, turn off its numbered selection and draw a replacement.

![Blur covers both details and leaves the question legible](images/blur-selected/chat-partial.webp)

## Check the file you plan to share

Switch to **Solid** for sensitive details. Use **Hold for original** to locate the ends of the name. Release to check coverage. Select PNG and **Download image**. Reopen the file and read the messages for clues you may still want to remove. Here the reply gives away the meeting time.

![Two opaque masks leave the reply and its meeting time visible](images/blur-selected/chat-download.webp)

We compared the original and the solid export at 1,536 × 1,024. All 1,405,014 pixels outside the two rectangles had matching RGB values. To repeat this check, use your own full-size files and exclude your two rectangles from the difference image. The illustrations here are resized. A match outside the rectangles tells you what stayed unchanged. You still need to check that the rectangles cover every sensitive detail.
