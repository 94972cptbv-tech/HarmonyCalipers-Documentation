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

For Guitar in 1.3, [start with one chord](../guitar/start.md) or [explore alternative fingerings](../guitar/explore.md).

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

[Compare the three preferences and keep your own selections](../guitar/movement.md).

## Maximum Physical Fret

[Set both ends of the range and control open strings](../guitar/range.md).

## Using chord shapes to develop guitar solos

[Play a call and response in two registers](../guitar/range.md#using-chord-shapes-to-develop-guitar-solos).

## Reading fretted charts

In version 1.3, the **tuning** above the chart tells you how to tune the open strings. The **note above each fret number** tells you what will sound when you play that shape. Read down one column at a time. On mandolin and mandola, each column represents a pair of strings played together, called a course.

- **O** above the grid and **0** below it mean play the string open.
- **X** means skip or mute the string. It contributes no note.
- A **black dot** shows where to press. A number inside the dot suggests a finger. The number below the note is the fret. A label such as **3fr** means the grid starts at fret 3.
- **Teal** marks each occurrence of the chord root. A rootless shape has no teal note. On [guitar slash chords](../guitar/bass.md), gold identifies the string playing the requested bass.

### Try the same shape on two instruments

Play **0 0 0 3** on a standard ukulele. The last string moves from A to C, giving you a C major chord. Move that shape to a baritone ukulele and the last string moves from E to G. You now have G major. The chart keeps both occurrences of the root so you can see where the sound is doubled.

These examples use standard tunings with no capo. Your selected voicing may use different frets.

| Instrument | Tuning in chart order | Chord | Frets | Sounding notes |
| --- | --- | --- | --- | --- |
| Guitar | E A D G B E | C | X 3 2 0 1 0 | X **C** E G **C** E |
| Mandolin | G D A E | C | 0 2 3 0 | G E **C** E |
| Mandola | C G D A | F | 0 2 3 0 | C A **F** A |
| Five-string banjo | g D G B D | Am | X 2 2 1 2 | X E **A** C E |
| Ukulele | g C E A | C | 0 0 0 3 | G **C** E **C** |
| Baritone ukulele | D G B E | G | 0 0 0 3 | D **G** B **G** |

Bold letters in the table mark roots. Lowercase **g** in the tuning identifies the high string. On banjo, count frets on the short fifth string from its own nut. The first column on banjo and standard ukulele can sound higher than the next one.

On guitar with a capo, count frets from the capo. The notes already include its effect. [See a worked example with a capo and a slash bass](../guitar/charts.md).

VoiceOver announces the string or course number, the note and its role when applicable, and whether the position is open, fretted or muted. The same note and fret rows appear on exported instrument sheets and songbook chord pages.

## Chart availability

Guitar searches prefer complete shapes. [Learn what a labeled fifth omission means](../guitar/explore.md#when-a-fifth-is-omitted).

Some uncommon chords may use a partial, rootless, or first-pass voicing, or may display a fallback instead of an inaccurate diagram. The app's helper text indicates when a shape needs confirmation by ear.

## Exports

See [Exporting Images and PDF](exports.md). Piano can use Keyboard, Staff, or Both. When Both needs more room, exports can span pages instead of hiding chords.
