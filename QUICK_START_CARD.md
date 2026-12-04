# Sensing Network — One-Page Quick-Start Card

**For End Readers, Museum Visitors, Study Participants & Facilitators**  
*(Printable single page — designed to sit beside the physical model or be read aloud / accessed with a screen reader.)*

---

## Read-Aloud Introduction (For Facilitators & Teachers)

> *"This 3D-printed shape is a real data network that you can hear. Touch any ball (node) firmly with one fingertip and hold steady. You'll hear a quick, high beep telling you which spot you touched, followed by a musical note carrying its data value. Touch another ball to compare—and if it ever goes quiet, let go completely and touch again."*

---

## How to Use the Physical Model

1. **Start audio:** If the screen beside the model shows an **Enable audio** (or **Enable sound and explore**) button, click or tap it once.
2. **Touch one ball (node) at a time** with one fingertip and hold steady.
   - The circuit can only sense **one node at a time**.
   - The connecting sticks (links) are printed in non-conductive plastic and are intentionally silent.
3. **Listen to the sound:**
   - **Quick high beep before the note:** Tells you *which* spot you touched (even if two spots share the same data value).
   - **Higher or lower musical pitch:** Carries the **main data value**. Check the on-screen **"What the sounds mean"** panel for the exact attribute and direction (for size datasets, higher pitch can mean *smaller*).
   - **Different instrument tone (timbre):** Carries the node's **category or group** (on the 4-node flat print, each node also has its own distinct timbre).
   - **Faster or slower pulsing:** Carries a **second data value** (such as betweenness centrality).
4. **Explore without the screen (Accessibility):**
   - Check **Speak values** on `/explore` to hear exact numbers read out loud.
   - Screen readers automatically announce each touched node through a polite live region.
   - Press `Tab` through the numbered buttons in the **Nodes** panel (or use **Play all nodes** / **Play neighbourhood**) to explore with a keyboard alone.

---

## If Nothing Plays

- **Let go completely and touch one ball firmly again.** When a reading does not match any calibrated node (for example, hovering fingers or touching two balls at once), the system stays silent and displays **"no touch"** rather than playing a wrong note.
- **Still silent?** Ask the facilitator or lab administrator to verify that **Enable audio** is active, speakers are unmuted, the model is sitting on a **wood or plastic table** (not metal), and calibration (`config.json`) is loaded.
