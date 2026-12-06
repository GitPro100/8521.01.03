# Study 8521.01.03 — AI Agents: Representational Mandate × Sponsorship Disclosure

This repository hosts the standalone HTML experiment app for **Study 8521.01.03**.

- Main GitHub Pages entry point: `index.html`
- Versioned release: `8521.01.03_App_2026_1206_1310.html`
- Intended GitHub Pages address: https://gitpro100.github.io/8521.01.03/
- Survey presentation: embed the Pages URL in this study's **own** Qualtrics survey (not the 8521.01.02 QSF).
- Experimental design: representational mandate × sponsorship disclosure, with 16 configuration variants.

The current app adapts role wording to the assigned representative, randomizes the attribute order on S01, requires confirmation of role understanding on S02, and uses the reverted sponsorship disclosure rather than the later promotional wording.

## Enable publishing

In **Settings → Pages**, select **Deploy from a branch**, **main**, **/(root)**, then save. Verify that the site opens before enabling the Qualtrics participant flow.

The GitHub-hosted app alone does not collect Qualtrics responses or validate Prolific identifiers. The Qualtrics QSF and its data bridge must be updated to match Study 8521.01.03 and tested before recruitment.

## Consent refusal handling

The current application emits a study-specific `STUDY_8521_NO_CONSENT` message when a participant declines informed consent. A corresponding Qualtrics `APP_YG` bridge must validate that message, record only operational exit status, and automatically advance to a **No consent** branch placed immediately after the app block in Survey Flow. That branch must not use the ordinary study-completion code.

The repository includes `no-consent.html` as a **fallback** unsuccessful-exit landing page. It tells participants how to return their Prolific submission without completing the survey.

**Before recruitment**, configure a separate Prolific Completion Path labeled **No consent** with processing **Request a return**, and replace the fallback Qualtrics branch redirect with that path's unique Prolific URL. The fallback page does **not** automatically request a Prolific return.

No QSF is published in this public repository. Keep the Qualtrics survey and response data separate.
