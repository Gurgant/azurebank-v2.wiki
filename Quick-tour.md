<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
A short walk through the live demo. You need a browser and nothing else. <!-- src: README.md:129 -->
Most steps name the rule behind them and where that rule is written.

## Before you start

- [Open the demo](https://gurgant.github.io/azurebank-v2/). The entry page starts the server and shows the wait, about 25 seconds when it was asleep. <!-- src: README.md:21-24 -->
- It is a pretend bank and the money is invented. Do not enter real personal data. <!-- src: docs/testing/try-the-demo.md:13-20 -->
- The app's browser tests run only in Chromium, the engine of Chrome and Edge: Firefox, Safari and the iPhone are not tested. <!-- src: frontend/playwright.config.ts:77-81; docs/adr/0031-e2e-playwright.md:68; docs/adr/0032-real-stack-layers-in-ci.md:65 -->

## The walk

1. **Get a copy.** On the entry page press **Open the live demo**, which reads **Open when ready** while the server wakes. On the sign-in page that opens, press **Try the demo**. You get a private copy with two accounts, Main Savings with €12,450.00 and Checking with €2,300.00, two months of history and two contacts you can pay. The PIN is 123456, and the page shows it. <!-- src: site/index.html:167; site/entry.js:74-75; site/index.html:610-613; docs/testing/try-the-demo.md:71-74; docs/testing/try-the-demo.md:82-86; README.md:131-133 -->
2. **Pay a contact.** Open **Transfer**. Type the handle of a contact, without the at-sign, and press **Verify**: your contacts are named in the panel on the home page. Type an amount, press **Review Transfer**, then **Continue**, then type the PIN. <!-- src: docs/testing/try-the-demo.md:179-189 -->

   *The rule behind it:* one PIN entry authorises one payment. The authorisation is bound to the account, the amount and the payee, is valid two minutes and is spent once. See [ADR-0042](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0042-a-transfer-authorisation-is-bound-and-spent-once.md). <!-- src: README.md:65-66 -->
3. **Double-click a deposit.** Press **Deposit**, type 5, then double-click the button that sends it. You should see one deposit: the total goes up by €5.00, not €10.00. <!-- src: docs/testing/try-the-demo.md:450-451 -->

   *The rule behind it:* the page sends one request, because the button is switched off while the request is being sent. The server does not rely on the page: every money move carries an idempotency key, an id the page makes once for that move, and a request that arrives twice with the same key is applied at most once. See [ADR-0009](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0009-idempotency-monetary-operations.md) and [the proof](https://github.com/Gurgant/azurebank-v2/blob/main/backend/tests/AzureBank.Tests/Integration/IdempotencyConcurrencyProof.cs). <!-- src: frontend/src/components/dialogs/DepositDialog.tsx:676; README.md:48-50 -->
4. **Show a full account number.** Open **Accounts** and press the eye button beside an account. The number stays masked until you type the PIN. <!-- src: docs/testing/try-the-demo.md:134-143 -->

   *The rule behind it:* the server masks the number in every account it sends, and sends the full number only from a request of its own, which needs the PIN. See [ADR-0020](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0020-account-number-reveal.md). <!-- src: docs/architecture/overview.md:169-170; docs/adr/0020-account-number-reveal.md:8-9; docs/adr/0020-account-number-reveal.md:19-20; docs/adr/0020-account-number-reveal.md:27-29; docs/adr/0020-account-number-reveal.md:57 -->
5. **Look in the browser's developer tools.** The session cookie is HttpOnly, so a script cannot read it. Web storage holds no token and no session identifier. In demo mode one key, `azurebank.demoCopy`, holds what signs in to your throwaway copy; a second, `azurebank.theme`, appears once you choose a theme, or once your system's theme changes while the page is open. <!-- src: SECURITY.md:74-76; SECURITY.md:154-163; frontend/src/theme/themePreference.ts:19; frontend/src/theme/themePreference.ts:56-61; frontend/src/theme/themePreference.ts:82-85; frontend/src/theme/themePreference.ts:112-115 -->

   *The rule behind it:* the JWT never reaches the browser. See [ADR-0001](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0001-bff-pattern.md). <!-- src: README.md:60 -->
6. **Make the window narrow**, about 390 pixels wide. The home page, Accounts, History and Send Money should not scroll sideways, and a bar at the bottom replaces the menu. <!-- src: docs/testing/try-the-demo.md:271-277 -->
7. **Type a wrong PIN three times.** Start another payment to a contact and type a wrong PIN at its last step, three times. The third wrong PIN locks the PIN for 15 minutes. <!-- src: docs/testing/try-the-demo.md:358; docs/testing/try-the-demo.md:469-470 -->

## When you are done

- **Start over** gives you a fresh copy. <!-- src: README.md:134-135 -->
- A copy takes sign-ins for 24 hours. <!-- src: docs/testing/try-the-demo.md:15 -->
- One network gets 10 new copies in any 24 hours. <!-- src: docs/testing/try-the-demo.md:354 -->

## Go further

- Every journey, step by step: [A tour, feature by feature](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#a-tour-feature-by-feature).
- Ways to test it hard: [Things worth trying](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#things-worth-trying).
- Every limit, with its exact words: [The limits](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#the-limits).
- Next page: [How it works](https://github.com/Gurgant/azurebank-v2/wiki/How-it-works).
