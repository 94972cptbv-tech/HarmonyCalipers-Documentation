# Piano and Fretted Instrument Charts

Instrument View shows chord information for a selected chord or steps through a progression.

## Piano

Piano offers three display modes:

- **Keyboard**: highlighted keys for a piano chord/voicing.
- **Staff**: bass and treble grand-staff notation for the represented piano voicing.
- **Both**: staff and keyboard shown together.

The voicing panel separates **Bass**, **Treble**, and **Chord tones**. A chord should be drawn as a **simultaneous vertical sonority** on the staff, not as a left-to-right melody. Sharps and flats use notation accidentals such as ♯ and ♭; bass notes may need ledger lines.

The default Piano display is Keyboard. The active Piano display mode also determines corresponding piano-chart export modes when those exports are selected.

## Fretted instruments

Supported views include:

- Guitar (six strings)
- Mandolin (four courses)
- Mandola (four courses)
- Banjo (five-string arrangement)
- Ukulele (four strings)
- Baritone Ukulele (four strings)

The correct chord shape depends on **instrument tuning**. The same fret pattern can produce different notes on mandolin and mandola, or standard and baritone ukulele. Never assume diagrams are interchangeable.

[Find open guitar tunings and capo positions for all 12 major chords](open-tunings.md) or [print the chart (PDF)](Open-Tunings-C-to-B.pdf).

## Optimize Finger Movement

In the Harmony Calipers 1.3 development build, choose **Guitar** and **Progression** in Instrument View. Open **Optimize Finger Movement** for a progression or song section with at least two chords. Optimization is optional. Your chart stays as it is until you apply a preference.

| Preference | When to use it |
|---|---|
| **Prefer Easier Shapes** | Choose this if stretches or barres make a grip hard to hold. You may move farther between chords. |
| **Balanced** (default) | Start here to weigh the effort of holding each shape alongside the movement between chords. |
| **Minimize Finger Movement** | Try this when quick changes are the challenge. You may use more barres to stay near one position. |

### Compare the same progression

1. Try **C/E → G/B → Am/C → C/G** in Standard tuning with **As tuned** and **No capo**.
2. Leave **Balanced** selected and tap **Optimize automatic shapes**. Play through the changes slowly.
3. Choose **Prefer Easier Shapes** or **Minimize Finger Movement**, then tap **Apply preference**. Compare how the grips feel and how far your hand travels. Two preferences can produce the same shapes.
4. Save the progression or song to keep your choices. **Remove optimized shapes** restores automatic selection for the optimized chords and keeps any shapes you picked yourself.

The search compares recommended fingerings, so it can still suggest a barre in **Prefer Easier Shapes**. It respects the written bass of slash chords and prefers complete voicings. If the available grips require an omitted fifth, the diagram is labeled. To keep a favorite grip, select it manually before optimizing.

You can use any of the seven tunings with a tuning adjustment and capo. To change the setup after applying a preference, remove the optimized shapes, select the new setup and apply again. [Try moving the bass with one finger in Open C](open-tunings.md#move-the-bass-with-one-finger-in-open-c).

## Reading fretted charts

An **X** marks a muted string, **O** an open string, and a filled dot a fretted position. A label such as **3fr** indicates the diagram begins above the first fret. Confirm the string labels and sounding chord before playing unfamiliar shapes.

## Chart availability

Some uncommon chords may use a partial, rootless, or first-pass voicing, or may display a fallback instead of an inaccurate diagram. The app's helper text indicates when a shape needs confirmation by ear.

## Exports

See [Exporting Images and PDF](exports.md). Piano can use Keyboard, Staff, or Both. When Both needs more room, exports can span pages instead of hiding chords.
