<!-- Sources: files of Gurgant/azurebank-v2, branch main. A number is followed by its source. -->
AzureBank is a personal banking app that I built as a portfolio project: a .NET 10 API behind an ASP.NET Core backend-for-frontend (BFF), a React 19 single-page app and SQL Server. <!-- src: README.md:3-4 -->
It is a demo with invented money, not a bank. <!-- src: SECURITY.md:3-5 -->

I am the project's architect and sole engineer. I designed the system and decide what gets built. I have written part of the code myself, and I direct the AI coding agents that write the rest under rules I set. I read the code I merge. Every merge is my decision and my responsibility. <!-- src: site/index.html:948-951 -->
[The Engineering Playbook](https://gurgant.github.io/azurebank-v2/docs/engineering-playbook) explains how I work. <!-- src: docs/engineering-playbook.md:1-3 -->

Vladislav Aleshaev · [LinkedIn](https://www.linkedin.com/in/vladislav-aleshaev) · [GitHub](https://github.com/Gurgant) <!-- src: README.md:6; frontend/src/pages/ContactPage.tsx:36 -->

[[https://github.com/Gurgant/azurebank-v2/blob/main/docs/images/dashboard-light.png|alt=The AzureBank dashboard]]

**[Open the live demo](https://gurgant.github.io/azurebank-v2/)** ·
[Code and README](https://github.com/Gurgant/azurebank-v2)
<!-- src: README.md:21; .github/workflows/pages.yml:3-6 -->

On the sign-in page, one press of **Try the demo** gives you a private copy of a bank account, with no sign-up. The app sleeps when nobody is using it: the link opens an entry page that starts it and shows the wait, about 25 seconds when it was asleep. <!-- src: README.md:21-24; docs/testing/try-the-demo.md:71-74 -->

## What it shows

The interesting part is not the screens. It is what has to stay true because the app moves money. <!-- src: README.md:39-40 -->

- A payment is applied at most once per key. <!-- src: README.md:48 -->
- The JWT never reaches the browser. <!-- src: README.md:60-61 -->
- One PIN entry authorises one payment. <!-- src: README.md:65-66 -->
- Security events go to an audit trail that can be checked, and its limits are written down. <!-- src: README.md:71-73 -->
- The frontend is held to the contract that the API generates. <!-- src: README.md:75-77 -->
- On Azure the database has no password. <!-- src: README.md:186-188 -->

## Choose your path

| If you want to | Read |
|---|---|
| see it work in a browser | [Quick tour](https://github.com/Gurgant/azurebank-v2/wiki/Quick-tour) |
| understand the design | [How it works](https://github.com/Gurgant/azurebank-v2/wiki/How-it-works) |
| judge the reasoning | [Decisions](https://github.com/Gurgant/azurebank-v2/wiki/Decisions) |
| judge the evidence | [Tests and CI](https://github.com/Gurgant/azurebank-v2/wiki/Tests-and-CI) |
| see how it runs in the cloud | [On Azure](https://github.com/Gurgant/azurebank-v2/wiki/On-Azure) |
| read what an interviewer asks | [FAQ](https://github.com/Gurgant/azurebank-v2/wiki/FAQ) |
| know how it came to be | [Story](https://github.com/Gurgant/azurebank-v2/wiki/Story) |

## Good to know

- Each page here is short and links to the repository for the detail.
- The decisions are written down: more than sixty records, with the alternatives that were rejected and what is left open, where a record has them. <!-- src: docs/adr/README.md:25; README.md:178 -->
- What is not done is written down too: [Status and known limits](https://github.com/Gurgant/azurebank-v2/blob/main/README.md#status-and-known-limits).
- To run it on your own machine, see [Try it](https://github.com/Gurgant/azurebank-v2/blob/main/README.md#try-it).
- The code is released under the [MIT License](https://github.com/Gurgant/azurebank-v2/blob/main/LICENSE). <!-- src: README.md:213 -->

Next page: [Quick tour](https://github.com/Gurgant/azurebank-v2/wiki/Quick-tour).
