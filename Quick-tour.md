<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
A short walk through the live demo. You need a browser and nothing else. <!-- src: README.md:106 -->
Most steps name the rule behind them and where that rule is written.

## Before you start

- [Open the demo](https://gurgant.github.io/azurebank-v2/). The entry page starts the server and shows the wait, about 25 seconds when it was asleep. <!-- src: README.md:13-16 -->
- It is a pretend bank and the money is invented. Do not enter real personal data. <!-- src: docs/testing/try-the-demo.md:13-20 -->
- I walked these steps in a Chromium browser, the engine of Chrome and Edge, on the demo as the repository's compose files run it on one machine. A full check in Safari and on an iPhone has not been done yet. <!-- src: docs/testing/try-the-demo.md:5-6 -->

## The walk

1. **Get a copy.** On the entry page press **Open the live demo**. On the sign-in page that opens, press **Try the demo**. You get a private copy with two accounts, Main Savings with €12,450.00 and Checking with €2,300.00, two months of history and two contacts you can pay. The PIN is 123456, and the page shows it. <!-- src: site/index.html:168; site/index.html:602-605; README.md:107-110 -->
2. **Pay a contact.** Open **Transfer**. Type the handle of a contact, without the at-sign, and press **Verify**: your contacts are named in the panel on the home page. Type an amount, press **Review Transfer**, then **Continue**, then type the PIN. <!-- src: docs/testing/try-the-demo.md:174-184 -->

   *The rule behind it:* one PIN entry authorises one payment. The authorisation is bound to the account, the amount and the payee, is valid two minutes and is spent once. See [ADR-0042](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0042-a-transfer-authorisation-is-bound-and-spent-once.md). <!-- src: README.md:53-54 -->
3. **Double-click a deposit.** Press **Deposit**, type 5, then double-click the button that sends it. You should see one deposit: the total goes up by €5.00, not €10.00. <!-- src: docs/testing/try-the-demo.md:435-436 -->

   *The rule behind it:* the page sends one request, because the button is switched off while the request is being sent. The server does not rely on the page: every money move carries an idempotency key, an id the page makes once for that move, and a request that arrives twice with the same key is applied at most once. See [ADR-0009](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0009-idempotency-monetary-operations.md) and [the proof](https://github.com/Gurgant/azurebank-v2/blob/main/backend/tests/AzureBank.Tests/Integration/IdempotencySqlServerConcurrencyTests.cs). <!-- src: frontend/src/components/dialogs/DepositDialog.tsx:540; README.md:40-42 -->
4. **Show a full account number.** Open **Accounts** and press the eye button beside an account. The number stays masked until you type the PIN. <!-- src: docs/testing/try-the-demo.md:129-138 -->

   *The rule behind it:* the number is masked by default, and the full number never appears in a list. <!-- src: docs/architecture/overview.md:166-167 -->
5. **Look in the browser's developer tools.** The session cookie is HttpOnly, so a script cannot read it. Web storage holds no token and no session identifier. In demo mode one key, `azurebank.demoCopy`, holds what signs in to your throwaway copy; a second key appears once you choose a theme. <!-- src: SECURITY.md:74-76; SECURITY.md:154-163; frontend/src/theme/themePreference.ts:19; frontend/src/theme/themePreference.ts:45-49 -->

   *The rule behind it:* the JWT never reaches the browser. See [ADR-0001](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0001-bff-pattern.md). <!-- src: README.md:48 -->
6. **Make the window narrow**, about 390 pixels wide. The home page, Accounts, History and Send Money should not scroll sideways, and a bar at the bottom replaces the menu. <!-- src: docs/testing/try-the-demo.md:264-270 -->
7. **Type a wrong PIN three times.** Start another payment to a contact and type a wrong PIN at its last step, three times. The third wrong PIN locks the PIN for 15 minutes. <!-- src: docs/testing/try-the-demo.md:351; docs/testing/try-the-demo.md:454-455 -->

## When you are done

- **Start over** gives you a fresh copy. <!-- src: README.md:114 -->
- A copy takes sign-ins for 24 hours. <!-- src: README.md:110 -->
- One network gets 10 new copies in any 24 hours. <!-- src: docs/testing/try-the-demo.md:347 -->

## Go further

- Every journey, step by step: [A tour, feature by feature](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#a-tour-feature-by-feature).
- Ways to test it hard: [Things worth trying](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#things-worth-trying).
- Every limit, with its exact words: [The limits](https://github.com/Gurgant/azurebank-v2/blob/main/docs/testing/try-the-demo.md#the-limits).
- Next page: [How it works](https://github.com/Gurgant/azurebank-v2/wiki/How-it-works).
