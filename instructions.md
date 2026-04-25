# Leeds Assessment of Neuropathic Symptoms and Signs (LANSS) – Digital Implementation Guide

The LANSS scale helps differentiate neuropathic from nociceptive pain. It contains five symptom questions and two simple bedside tests. Each item has an assigned point value; the total score ranges from 0 to 24. A score of 12 or more suggests pain of predominantly neuropathic origin【924672276812853†L57-L79】.

## Item layout and scoring

1. **Symptom questions**:
   - **Tingling, pins and needles, or prickling** (5 points)
   - **Skin color differences in the painful area** (5 points)
   - **Sensitivity to light touch or clothing** (3 points)
   - **Sudden electric shocks or bursts of pain** (2 points)
   - **Burning or painful cold sensation** (1 point)
2. **Examination tests**:
   - **Allodynia to light cotton wool**: Brush a piece of cotton lightly over the painful area and a similar non‑painful area. If the cotton causes pain in the affected area, add 5 points【924672276812853†L64-L166】.
   - **Altered pinprick threshold**: Gently prick the affected and unaffected areas with a pin. If the sensation differs, add 3 points【924672276812853†L64-L166】.

## Scoring interpretation

* Sum the points for all items. A total score **≥ 12** indicates a high likelihood of neuropathic pain; a score **< 12** suggests it is unlikely to be neuropathic【924672276812853†L57-L79】.

## Digital design considerations

* Present the five symptom questions with yes/no inputs. Automatically assign the corresponding points when the user answers yes.
* Because the two examination tests require a physical assessment, instruct users to perform them carefully or to obtain results from a clinician. Provide clear instructions on how to perform the cotton wool and pinprick tests safely. Use cautionary text encouraging consultation with a healthcare provider.
* After all items are answered, calculate the total and display whether it reaches the 12‑point cut‑off. Include a short explanation about what neuropathic pain is and the limitations of self‑assessment.