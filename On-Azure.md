<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
The live demo runs on Azure Container Apps. The runbook says how it is created, deployed, operated and removed: [AzureBank on Azure Container Apps](https://github.com/Gurgant/azurebank-v2/blob/main/infra/README.md). This page is the short version. <!-- src: infra/README.md:1-4 -->

## The shape

- One resource group in Italy North, created from one template that is run by hand. <!-- src: infra/README.md:11; docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md:15 -->
- One replica that scales between zero and one. It holds both hosts: the BFF, behind HTTPS, and the API, which listens on the loopback address only. <!-- src: infra/README.md:19 -->
- Why one replica: the BFF keeps its sessions in memory, so a shared session store has to come before a second replica. What it costs: a deployment that changes the app makes a new revision, which signs every visitor out. <!-- src: docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md:17-18; docs/adr/0001-bff-pattern.md:50-51; infra/README.md:240-241 -->
- The database is Azure SQL Database on the Basic tier. <!-- src: infra/README.md:18; infra/README.md:26 -->
- A job runs every four hours. It deletes the demo copies whose time is over and keeps the pool of free copies filled. <!-- src: infra/README.md:20; infra/README.md:312; docs/runbooks/demo-pool.md:21; backend/tools/AzureBank.Seeder/Commands/RecycleCommand.cs:45 -->

## No database password

The database server takes Microsoft Entra sign-ins only. The app and the jobs sign in as managed identities. No database password exists in any file, secret or parameter. <!-- src: infra/README.md:11-14; infra/README.md:18 -->
The reasons, and the options that were rejected, are in [ADR-0061](https://github.com/Gurgant/azurebank-v2/blob/main/docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md).

## How a commit is deployed

1. A workflow, started by hand from `main`, builds the images of the commit and pushes them. <!-- src: infra/README.md:135-141 -->
2. A second run deploys them. It waits for a manual approval. <!-- src: infra/README.md:140 -->
3. It runs the database migration, moves the app to the new images and checks the address. <!-- src: infra/README.md:146-150 -->
4. If the check fails, the script tries to put the app back on the images it ran before; this has not yet been seen on a real failure. The schema is never put back. <!-- src: infra/README.md:142-143; infra/README.md:151; infra/README.md:327 -->

The identity that deploys can change the app and its jobs and start a job. It cannot list a secret, stop or delete anything, or attach an identity. That is more than moving an image: whoever can change the app or a job can make it run any image, with the secrets in its environment and as the database identity attached to it. The runbook says so. <!-- src: infra/README.md:285; docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md:33-35 -->

## Guards

- A Deny policy refuses any other shape, whoever asks: for example a second replica, or plain HTTP. <!-- src: infra/README.md:18; docs/adr/0061-the-demo-is-deployed-to-azure-container-apps-with-no-database-password.md:17-18 -->
- Three alert rules send a notice and stop nothing. One fired on 2026-10-07 and arrived by e-mail and as a phone notification. <!-- src: infra/README.md:19; infra/README.md:317 -->

## Why the first page is slow

The app sleeps when nobody uses it. Measured from zero replicas, the first request answered after 27.0 s, and on another day after 24.6 s. The first sign-in after that took 6.0 s; on the awake app a sign-in took 0.6 s. <!-- src: infra/README.md:315 -->

## What it costs

The database is the one fixed cost: $0.161 a day, at the price read on 2026-10-02. Three days after the database was created it was the only cost on the bill. <!-- src: infra/README.md:24-26; infra/README.md:319 -->

## What is not here

Nothing stops the app automatically: the alerts only notify. There is no Key Vault, no private endpoint and no rollback of the schema. <!-- src: infra/README.md:333-339 -->

- The full lists: [What is not here](https://github.com/Gurgant/azurebank-v2/blob/main/infra/README.md#what-is-not-here) and [Not measured yet](https://github.com/Gurgant/azurebank-v2/blob/main/infra/README.md#not-measured-yet).
- Every value that was measured, with its date: [Measured on Azure](https://github.com/Gurgant/azurebank-v2/blob/main/infra/README.md#measured-on-azure).
- Next page: [FAQ](https://github.com/Gurgant/azurebank-v2/wiki/FAQ).
