---
name: review-accessibility
description: Check a Focal interface change for accessibility before it merges: VoiceOver labels and announcements, Dynamic Type including accessibility sizes, Reduce Motion, Switch Control and single-tap equivalents, colour contrast in light and dark. Use for any change to a SwiftUI view, a string shown to people, or an animation.
---

# Review accessibility

Focal is built for people who find decisions hard, so the screen must stay calm and operable in every setting. Read the changed views, then check each item; say which you could not check (for example without a simulator).

1. **VoiceOver.** Every control has a label that says what it does, a hint only where the label is not enough, and a state where it changes (completed, selected). Decorative images are hidden. A change the eyes see without moving focus (an undo banner, a new task) is announced, as `UndoBanner` does.
2. **Dynamic Type.** Look at the default size and the largest accessibility size. Nothing truncates or overlaps; side-by-side buttons stack, as Done and Not now do. No fixed point sizes for text.
3. **Reduce Motion.** Every animation respects the system setting and the in-app animations toggle.
4. **Gestures.** A swipe or long press has a visible, single-tap alternative (a button or the edit sheet). Timed actions (the undo window) extend under VoiceOver and Switch Control.
5. **Contrast and colour.** Text meets WCAG 2.2 AA in light and dark; meaning never rests on colour alone.
6. **Copy.** Strings are in `Localizable.xcstrings`, short, in British English, and accessibility strings are held to the same rule as visible ones.

Report `file:line: what is wrong. Fix: what to change`, most serious first, or "No findings" and what you checked.
