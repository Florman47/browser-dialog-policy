### TL;DR

- A JavaScript dialog handler must be registered before the action that can open the dialog.
- This project applies exact synthetic type-and-message policies and dismisses unexpected dialogs.
- Reports retain decisions, counts, outcomes, and cleanup evidence without copying raw messages or prompt responses.
- The local fixture covers accepted and dismissed confirmations, a fixed fictional prompt, an unexpected dialog, and an absent dialog.

## Give each modal interaction a narrow policy

A dialog policy states which modal is expected and which decision is approved for one harmless fixture action. An unexpected confirmation should not inherit permission from a different confirmation with similar wording.

JavaScript dialogs also affect control flow. Playwright's [dialog handling guide](https://playwright.dev/docs/dialogs) explains that an installed listener must resolve the dialog; leaving it open can block an action. The repository therefore installs its listener before the click, resolves observed dialogs, and removes the listener afterward.

The workflow is `explicit policy → one approved trigger → modal resolution → fixture outcome check → report`. It handles original `alert`, `confirm`, and `prompt` examples. Native print dialogs, `beforeunload`, and real production transactions are outside its contract.

## Define both the decision and its expected result

The configuration contains a fixture URL, a bounded timeout, and one to eight named cases. Each case specifies a trigger, expected type, exact expected message, `accept` or `dismiss`, and the expected `data-outcome` value on the fixture's result element.

A prompt acceptance also needs a fixed fictional response beginning with `fixture-`. That restriction keeps the demonstration about controlled browser behavior rather than collecting or replaying user input. It is not a general input-validation system.

The [example configuration](config.example.json) contains a single notice case. Keep real configuration private if messages contain operational information. The public fixture uses text written for this repository and contains no customer material.

The expected DOM outcome is a separate condition. Receiving and accepting the configured dialog does not establish that the page reached the intended result. A mismatch in that final marker remains a review outcome.

## Install the pinned browser client

Use Node.js 22.12 or later and install the exact package lock:

```bash
npm ci
```

Actual local checks used `playwright-core` 1.62.1 and a cached Chromium executable. Set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` when using a separately installed approved browser. **Browser-download gap:** a fresh browser download was not executed; the optional installation command is:

```bash
npx --no-install playwright-core install chromium
```

No service key is necessary for local execution. Hosted mode additionally requires a valid Nstdata key, available access, and an explicitly approved reachable copy of the synthetic fixture. Provider-authenticated CDP remains unrun for this package. The local demonstration and loopback HTTP tests are labelled according to what they actually exercise.

## Run the six original cases

The fictional page has notice, confirmation, prompt, unexpected-dialog, and silent controls. Two different policies use the same confirmation control so acceptance and dismissal can be compared against different expected fixture outcomes.

```bash
npm run demo
```

The executed demo contains six cases: four accepted and two requiring review. The accepted cases cover the notice, a positive confirmation, a negative confirmation, and the fixed prompt. The unexpected notice is dismissed and remains in review. The silent control completes without a dialog and receives `dialog_missing`.

Read the [example report](example-output/report.md) for the summary and the [JSON evidence](example-output/report.json) for individual case states. Every case begins with a fresh navigation to the original fixture URL, which resets its harmless status marker. There is no attempt to replay a production action after an uncertain result.

Demo mode exits 0 after producing its deliberately mixed result. A cloud run with review cases exits 2. Execution failure uses exit 1; neither a process exit nor a click completion replaces inspection of the case report.

## Register, decide, verify, then remove the handler

The implementation follows four distinct stages. First, the listener and finite wait budget are established. Next, a unique explicit trigger is clicked. The handler compares the observed modal with the approved type and message, applies the configured decision only for the first timely exact match, and dismisses other observations.

The [Dialog API](https://playwright.dev/docs/api/class-dialog) provides the type, message, acceptance, dismissal, and prompt-response operations used in that stage. Matching happens in memory; the raw values are not written into event records.

Finally, the page's explicit outcome marker is checked and the handler is removed in a `finally` block. Missing triggers, failed clicks, absent dialogs, mismatched policies, incorrect DOM outcomes, and ambiguous extra dialogs all remain distinguishable review paths.

The deadline governs acceptance. A late observation is dismissed instead of receiving delayed approval. More than one observed dialog makes a case ambiguous, even if the first one matched. A first decision may already have occurred, so a review result does not mean that no browser-side effect happened or that the action can safely be repeated.

## Keep diagnostic records free of modal content

The JSON report records case ID, expected type, configured decision, observed count, match booleans, result status, reason, and handler removal. Its event log records lifecycle events such as handler registration, decision application, and trigger completion.

Messages and prompt responses are intentionally absent from both artifacts. A matching rule is represented by a boolean rather than an echoed value. Exceptions are reduced to safe categorical reasons instead of copying browser exception strings that could include page content.

This minimization has limits. The source page, a configuration file, or an independently enabled recording can contain more information. The example does not claim to redact an entire browser environment. Keep actual captures private and publish original fictional fixture cases when sharing a policy regression.

## Test modal behavior and cleanup together

The suite runs actual dialogs in local Chromium. It checks acceptance and dismissal, a fixed prompt, incorrect outcomes, an unexpected message/type, a second dialog, a missing dialog, a missing trigger, and listener cleanup. Ten loopback HTTP tests separately check the managed-session authentication and lifecycle adapter with fictional credentials.

Run another demonstration into a fresh directory, then execute the suite:

```bash
node run.mjs demo --out runs/repeat
npm test
```

Output directories cannot be overwritten. Keeping a separate result for each reviewed policy makes changes in fixture behavior inspectable. The test count describes these original scenarios, not broad website compatibility or a guarantee that every browser modal behaves identically.

## Use a managed browser for a reviewed fixture

Nstdata Cloud Browser provides the remote browser and temporary connection through its [automation workflow](https://docs.nstdata.io/docs/cloud-browser/browser-automation/overview?utm_source=github-post&utm_content=browser-dialog-policy). The exact dialog policy, privacy-minimized reporting, and synthetic result checks are repository behavior.

Prepare a private `.env` from `.env.example`, then copy and adapt `config.example.json` to `config.json`. The remote URL must be an approved fixture available from the cloud browser; a localhost URL on your computer is not automatically reachable there.

**Live-provider gap:** the following command requires your own API key and has not been executed through authenticated provider CDP. Use it only with the harmless fixture workflow described above.

```bash
node --env-file=.env run.mjs cloud --config config.json --out runs/cloud
```

The command owns the session it creates. Cleanup disconnects the client, requests stop, and polls for the ended state. Check `lifecycle.json` if stop confirmation is unavailable. Ending the script or closing the preview alone should not be treated as proof that a metered session ended.

## FAQ

**Q: Is a JavaScript dialog the same thing as a popup tab?**

No. A JavaScript modal belongs to the current page's dialog flow. A popup is a separate page and needs its own page-lifecycle workflow.

**Q: Why require an exact message as well as a type?**

The exact policy identifies the synthetic modal approved for that case. A type-only rule could accept an unrelated confirmation.

**Q: Does a review outcome prove nothing happened?**

No. An approved first decision may occur before another ambiguity is observed. Inspect the page state and report before deciding what to do next.

**Q: Are prompt values saved for troubleshooting?**

No. The fixture uses a fixed fictional input, and reports retain only policy and outcome observations. Raw prompt responses are omitted.

**Q: Can the original demo run without a provider account?**

Yes. Chromium, the local fixture, and fictional HTTP contract tests run without a real key. Cloud mode has separate account prerequisites.

**Q: Should this policy accept production confirmation dialogs?**

No. The package demonstrates harmless original controls. Production decisions require a separately authorized workflow and cannot inherit approval from these fixture rules.
