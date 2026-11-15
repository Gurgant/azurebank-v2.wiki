<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
The shape of the system, in short. The full description is one document, complete on its own: [How AzureBank works](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md). <!-- src: README.md:176 -->

## The parts

```mermaid
flowchart TB
    Browser["Browser<br/>React 19 SPA"]
    BFF["BFF<br/>ASP.NET Core + YARP"]
    API["API<br/>ASP.NET Core"]
    DB[("SQL Server")]
    Browser -->|"HttpOnly session cookie"| BFF
    BFF -->|"service key + bearer, added server-side"| API
    API -->|"EF Core"| DB
```

<!-- src: README.md:101-111 -->
- The **browser** runs the React app. It holds a cookie, never the JWT. <!-- src: docs/architecture/overview.md:47 -->
- The **BFF** serves the built app, holds the session and is the API's only client. <!-- src: README.md:115 -->
- The **API** owns the money rules. <!-- src: README.md:115-116 -->
- **SQL Server** is the database, reached through EF Core. <!-- src: README.md:106-111 -->
- The README's diagram has a fifth box, the notice relay, which is outside the path of a request. <!-- src: README.md:107; README.md:112 -->

## The one decision everything follows from

The app in the browser never receives, stores or sends a JWT. Its requests are authenticated by an HttpOnly cookie. The BFF keeps the tokens on the server and adds the bearer header itself. <!-- src: docs/architecture/overview.md:54-56 -->

- There is no CORS anywhere, because everything is same-origin. <!-- src: docs/architecture/overview.md:67 -->
- The API refuses a request that does not carry the BFF's service credential, with two exemptions: its health probes and, in Development only, the pages of the API's documentation. <!-- src: SECURITY.md:86-89 -->

## The guarantees, and where each is written

| Guarantee | In short |
|---|---|
| **A payment is applied at most once per key**<br>Read: [Moving money once](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#moving-money-once) · [the proof](https://github.com/Gurgant/azurebank-v2/blob/main/backend/tests/AzureBank.Tests/Integration/IdempotencyConcurrencyProof.cs), run on [SQL Server](https://github.com/Gurgant/azurebank-v2/blob/main/backend/tests/AzureBank.Tests/Integration/IdempotencySqlServerConcurrencyTests.cs) | Every money move carries an idempotency key, and the server claims the key before it acts. It held under 24 concurrent duplicates on a real SQL Server. <!-- src: README.md:48-59 --> |
| **The JWT never reaches the browser**<br>Read: [The one decision](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#the-one-decision-everything-else-follows-from) · [where each guarantee stops](https://github.com/Gurgant/azurebank-v2/blob/main/SECURITY.md#where-each-guarantee-stops-without-the-bff) | The BFF keeps it in a server-side session. <!-- src: README.md:60 --> |
| **One PIN entry authorises one payment**<br>Read: [A second factor](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#a-second-factor-that-is-actually-a-second-factor) | The authorisation is bound to the account, the amount and, for a transfer, the payee, is valid two minutes and is spent once. Three wrong PINs in a row lock the PIN for 15 minutes. <!-- src: README.md:65-67 --> |
| **An audit trail that can be checked**<br>Read: [A tamper-evident record](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#a-tamper-evident-record-of-what-happened) | Security events go to an append-only, hash-chained table. A tool in the repository walks the chain: it is run by hand, on no schedule, and it does not detect rows cut from the end of the table. <!-- src: README.md:71-73 --> |
| **The frontend is held to the API's contract**<br>Read: [Three claims about the contract](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#three-claims-about-the-contract-and-which-are-proven) | The committed contract is what the API generates, and one contract suite runs against the mock and the real stack. <!-- src: README.md:75-76 --> |
| **One trace per request**<br>Read: [Keeping the two halves honest](https://github.com/Gurgant/azurebank-v2/blob/main/docs/architecture/overview.md#keeping-the-two-halves-honest) | A request through the BFF is one trace down to SQL, and every error carries its trace id. Traces leave the process only when a collector's address is set in its environment, and the template of the deployed demo sets none. What its containers print goes to a log workspace kept 30 days. <!-- src: README.md:81-82; docs/adr/0016-observability-three-pillars.md:34-35; docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md:27-28 --> |

## Rules about money

- One money move is at most €100,000. <!-- src: docs/architecture/overview.md:126; backend/src/AzureBank.Shared/Constants/ValidationRules.cs:107-110 -->
- Transfers to other people are at most €5,000 in a UTC day, by default. <!-- src: docs/architecture/overview.md:128; docs/testing/try-the-demo.md:468 -->
- There are no optimistic updates on money: a balance comes from a refetch. <!-- src: docs/architecture/overview.md:119 -->

## Read next

- The tools in each layer: [Stack](https://github.com/Gurgant/azurebank-v2/blob/main/README.md#stack).
- The API itself: [the generated contract](https://github.com/Gurgant/azurebank-v2/blob/main/docs/api/openapiv1.json) and [its guide](https://github.com/Gurgant/azurebank-v2/blob/main/docs/api/README.md). The contract is generated from the API and never edited by hand. <!-- src: docs/api/README.md:3-4 -->
- The security posture in one place, with what is not done: [SECURITY.md](https://github.com/Gurgant/azurebank-v2/blob/main/SECURITY.md). <!-- src: README.md:180 -->
- Next page: [Decisions](https://github.com/Gurgant/azurebank-v2/wiki/Decisions).
