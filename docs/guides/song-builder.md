# Song Builder

**Song Builder** organizes chord progressions into songs. You can work with independent verses, choruses, bridges, and other sections, each with its own tonal center.

!!! info "Version 1.2 — awaiting App Store approval"
    Full-song transposition, automatic song-loading synchronization, and guided navigation are new to 1.2. They become available after the update is approved and released.

## Create an arrangement

1. Start with a custom, suggested, or saved progression.
2. Validate a custom progression before adding it.
3. Choose **Verse**, **Chorus**, **Bridge**, **Intro**, **Break**, **Interlude**, or **Outro** using the **Add to song as** selector.
4. Tap **Add as Verse**, **Add as Chorus**, or the corresponding Add Section action.
5. Give your song a title and review each section's title.
6. Add additional sections and choose **Save Song Set**.

The **Song section** selector used for *suggested progressions* is not necessarily the same as the destination for adding your custom progression. Check the clearly labeled **Add to song as** control before adding.

## Reorder and explore sections

A song might follow **Intro → Verse → Chorus → Verse → Bridge → Chorus → Outro**. Reordering changes the section order, not the chord notes.

Use **Use in Instrument View** on a section to jump directly to the instrument viewer and see that section's chord progression. In 1.2, the Harmony Wheel and tonal center also update to the selected section's key. Loading a saved song initially uses the first section's key and progression, without automatically jumping away from Song Builder.

## Transpose a complete song (1.2)

1. Load or create a song with at least one section.
2. Select **Transpose Song** in **Your Song / Song Builder**.
3. Choose the destination key on the transposition wheel or with the destination-key picker.
4. Scroll within the transposition window to **Compare every song section**. Review the chord sequences, keys, and Roman numerals.
5. Choose one of these actions:

   - **Save as New Song** creates an independent saved version; the source song remains unchanged. You may edit the proposed new song title.
   - **Update Original Song** replaces the saved source only after an explicit confirmation.
   - **Cancel** exits without saving the preview.

### Example: preserving a key change

| Section | Original | Transposed up two semitones |
| --- | --- | --- |
| Verse | C major: C → F → G → C | D major: D → G → A → D |
| Chorus | G major: G → C → D → G | A major: A → D → E → A |

The relative modulation between sections remains intact.

### Song titles and key references

For familiar trailing key labels—such as `— C Major`—the new-song title suggestion uses the destination key instead of stacking suffixes. **User-entered section titles are not silently changed.** If a title appears to mention an outdated key (for example, *Test Chorus in G* when the transposed section is in B major), 1.2 shows a **non-blocking review notice**. The musician may update the title separately.

### Current limitations

- A slash-bass chord may be shown in the preview, but saving a transposition containing slash-bass chords is disabled until the instrument diagrams can represent the requested bass reliably.
- Unrecognized or unsupported chord symbols may prevent the preview. Review the chord notation before retrying.
- The transposition preview does not change the main Harmony Wheel until a song is loaded or the active musical context changes.

## Guided songwriting (1.2)

The **Start creating** panel offers **Show me where** to scroll to the suggested action and briefly highlight it. It can guide you from Custom Progression to Add Section, Save Song, and Instrument View. With an existing saved song, choose **Add another section** to return to Custom Progression instead of being directed toward exploration.

Guidance can be hidden and reopened from **Help / About**. It never forces a fixed workflow.

## Exports and local storage

Use **Full Song View** to review sections before exporting. PDF song packs combine a song overview and instrument charts; longer piano charts may continue across pages.

Saved songs are kept locally on the device. Verify backups and exports before deleting app data or moving to another device.
