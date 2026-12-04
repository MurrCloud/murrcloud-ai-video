# The Platform Lantern

Build and validate a 15-second fictional storyboard in the local planning workspace.
Follow the [Quick start](../../README.md#quick-start) to set up Studio, then sign in
with your local account. Leave provider keys blank and keep paid features disabled.

## Enter the script

Choose **Plan a video** and enter these settings. The workspace initially uses a
60-second target, a Wan model, and Fade transitions on new scenes.

| Field | Value |
| --- | --- |
| Project name | The Platform Lantern |
| Input type | Full script |
| Target duration (seconds) | 15 |
| Narration language | English |
| Visual style | Quiet observational cinema |
| Target audience | General audience |
| Default video model | Kling 3 Pro · Text to video |
| Project budget (USD) | 10.00 |

Paste this text into **Production script**.

```text
Before dawn, the platform was empty. A traveler found her way by a small light. By sunrise, she knew where to go.
```

Choose **Save & open storyboard**. Check that the target is **15 seconds** and
the **Default video model** is **Kling 3 Pro · Text to video** before adding scenes.
The storyboard uses the default model for new scenes.

## Add and validate the scenes

Select **Add scene** three times. On each scene, confirm that **Video model** is
**Kling 3 Pro · Text to video** and **Resolution** is **1080p**. Set **Duration**
to **5 seconds**, **Aspect ratio** to **16:9**, and **Transition** to **Cut**.
Leave **Native model audio** unchecked. Paste each visual prompt and narration.

| Scene | Duration | Visual prompt | Narration |
| --- | --- | --- | --- |
| 1. Platform | 5 s | Wide locked shot of an empty rural train platform before dawn. A red paper lantern rests on the bench. | Before dawn, the platform was empty. |
| 2. Lantern | 5 s | Medium shot in the same place. A traveler in a navy coat turns on the red paper lantern and unfolds a paper map. | A traveler found her way by a small light. |
| 3. Dawn | 5 s | Wide view down the same tracks as sunrise reaches the bench. The traveler folds the map and waits. | By sunrise, she knew where to go. |

Select **Save draft**, then **Validate saved storyboard**. Expect **Plan validated**
and **15s of 15s target**. The supported options come from the
[seeded model catalog](../../apps/backend/app/catalog.py).

Stop after validation, before spending approval or generation. Treat an unavailable
estimate as unknown and public catalog prices as unverified for your billing
account. The $10.00 project budget sets a planning ceiling. Authorizing a charge
requires a separate approval.
