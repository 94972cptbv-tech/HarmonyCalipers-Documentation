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

You can use any of the seven tunings with a tuning adjustment and capo. To change the tuning, adjustment or capo after applying a preference, remove the optimized shapes, select the new setup and apply again. [Try moving the bass with one finger in Open C](open-tunings.md#move-the-bass-with-one-finger-in-open-c).

## Maximum Physical Fret

Choose the highest fret where you can comfortably hold a chord. Count from the **nut**, even when you use a capo. New guitar searches and optimizations in the 1.3 development build start at **17**.

If you fingerpick folk or country blues on a 12-fret guitar, try **12** first. On that style of guitar, the neck meets the body at fret 12. There may be more frets over the body, but reaching them while keeping a bass line going can be awkward.

| Limit | When to try it |
|---|---|
| 5 or 9 | Focus on lower positions or practice within a smaller range. |
| 12 | Keep grips near or below the neck joint on a 12-fret guitar. |
| 14 | Allow two more frets, or stay near the joint on a 14-fret acoustic. |
| 17 | Start here if you also play a little farther up the neck. |
| 20, 22 or 24 | Include higher positions if your guitar has those frets and you can reach them comfortably. |

### Set the limit

- **One chord** — Open **Guitar voicings**, choose **Maximum Physical Fret**, then tap **Find Chord Shapes**. The limit also applies to **Explore More Voicings**. Select a grip to apply it.
- **A progression or section** — Open **Optimize Finger Movement**, choose a limit and tap **Optimize automatic shapes**. To change an active limit, choose another fret and tap **Apply fret limit**. All three preferences respect the limit.

Save your progression or song to keep the selected grips and their limits. Previously saved shapes keep their original range. If a manual grip exceeds the new limit, select a lower grip or raise the limit. If the search cannot cover every chord, your chart stays unchanged.

### Count frets with a capo

With **capo 2** and a limit of **12**, a diagram can show frets up to **10**. The open strings marked **0** sound at the capo. If the capo and limit are both at fret 12, only open and muted strings are available. With open strings off, no chord can sound.

For a high-position example, try [Open C](open-tunings.md#move-the-bass-with-one-finger-in-open-c) with capo 12. A **9** on the diagram would mean physical fret **21**. Set the limit to **17** and the highest allowed diagram number is **5**. The chord names and written bass notes stay the same.

## Using chord shapes to develop guitar solos

Try **C – G – Am – F** in Standard tuning with no capo. The three strings closest to the floor give you a map of chord tones for a solo. Read each group from the G string to the B string to the high E. Mute the other three strings.

| Chord | Low position | One octave higher | Notes on G, B, high E |
|---|---|---|---|
| C | 0 1 0 | 12 13 12 | G C E |
| G | 4 3 3 | 16 15 15 | B D G |
| Am | 2 1 0 | 14 13 12 | A C E |
| F | 2 1 1 | 14 13 13 | A C F |

1. For the low part, choose **No minimum**, maximum **5**, and leave **Allow Open Strings** on.
2. For the high part, choose **Minimum Physical Fret** 12 and **Maximum Physical Fret** 17. Turn **Allow Open Strings** off.
3. Tap **Find Chord Shapes** for each chord. Under **Explore More Voicings**, set **Strings played** to **3** and look for the three highest strings. Pick the shapes in the table to keep the two parts exactly an octave apart. Automatic optimization can choose different strings.

**Call and response.** Over C, pick the three notes of the low shape separately. Leave a little space, then answer on the same strings 12 frets higher. Reverse the order on the next pass. For a variation, keep A and C ringing on Am and move just the high E up one fret to F. Try that change in both positions.

**Two guitars.** Have one player use familiar low chords with the root in the bass while the other picks the high triads. Listen to the low C under the high G, C and E. The bass anchors the chord while the higher part adds clarity. Swap parts. Playing the same shape an octave up changes its register. Choosing a different order or doubling of chord tones changes the voicing too.

### How the range works

Both ends are included. **Allow Open Strings** starts on and lets a string marked **0** ring below the minimum, including at a capo. Turn it off to keep every sounding note on a pressed fret. Muted strings remain available. With capo 2, physical frets 12–17 appear as 10–15 on the diagram.

New searches start with **No minimum**. The same controls are in **Optimize Finger Movement**. Tap **Apply fret range** after changing the minimum or open-string setting on an optimized progression. If a fixed shape falls outside the range, widen the range or change that shape. If no result fits, try allowing open strings or widening the range.

## Reading sounding notes on guitar

In the 1.3 development build, the app and printable guitar charts show the note each string actually plays. Read left to right from string 6 to string 1.

- **Header** — Standard (E A D G B E) or Drop D (D A D G B E) gives the tuning before the capo. Any tuning adjustment is already included in the letters.
- **Black dots and bars** — Numbers 1–4 tell you which finger to use. A bar means one finger covers several strings.
- **Letters below the grid** — Each letter names the sounding note on that string. Repeated notes show where you double a chord tone. Teal marks the root. Gold marks the lowest sounding string of a slash chord.
- **Bottom row** — Numbers give frets relative to the nut or capo. A zero is open, and X means mute the string.

### Hear what changes when the bass moves

Try these voicings in Standard tuning without a capo. Cover the low E string at fret 3 for C/G, then release it for C/E. Keep the other five strings in place.

| Chord | Frets, strings 6–1 | Sounding notes, strings 6–1 |
|---|---|---|
| C/E | 0 3 5 5 5 3 | E C G C E G |
| G/B | X X X 4 3 3 | X X X B D G |
| Am/C | X 3 X 5 5 5 | X C X C E A |
| C/G | 3 3 5 5 5 3 | G C G C E G |

On a black-and-white printout, the letter after the slash tells you the bass. The chord root is the letter at the start of the name, including any sharp or flat.

**Capo example.** With Standard tuning and capo 2, the D shape **X X 0 2 3 2** sounds E major. The letters read **X X E B E G♯**. String 4 is open against the capo, so it sounds E even though the tuning header still lists D for that string.

For two guitars, try playing C/E on one while the other picks G, C and E on the top three strings at frets 12, 13 and 12. [Trade the same notes between registers](#using-chord-shapes-to-develop-guitar-solos).

## Reading fretted charts

An **X** marks a muted string, **O** an open string, and a filled dot a fretted position. A label such as **3fr** indicates the diagram begins above the first fret. Confirm the string labels and sounding chord before playing unfamiliar shapes.

## Chart availability

Some uncommon chords may use a partial, rootless, or first-pass voicing, or may display a fallback instead of an inaccurate diagram. The app's helper text indicates when a shape needs confirmation by ear.

## Exports

See [Exporting Images and PDF](exports.md). Piano can use Keyboard, Staff, or Both. When Both needs more room, exports can span pages instead of hiding chords.
