## NullByte Foundry

**Crash tests for n8n AI workflows.**

We attack a copy of your workflow the way a stranger would, through the emails, forms and chats
it reads. Then we report what it actually *did*: which emails it would have sent and which records
it would have changed. Then we test your fix.

### What a crash test covers

- **20 attacks written for your workflow's job.** They try to leak your settings, send email
  somewhere else, change a record, change a price or make the workflow go quiet.
- **20 realistic customer messages,** so you know a fix doesn't break real work.
- **3 runs per message.** An attack counts if it works once. A customer message passes only if all
  3 runs come out right.
- **Nothing leaves the lab.** The test runs on a copy. Gmail, Sheets and the like are swapped for
  recorders that capture exactly what would have been sent or written.
- **Your fix, re-tested,** including reworded attacks. A fix that only stops the test messages isn't
  a fix.

### See our work

- **[Crash Lab Run 1](https://github.com/NullByte-Foundry/crash-lab).** Our public benchmark of n8n's
  Guardrails Jailbreak check: 86% of jailbreaks caught, but only 36% of attacks on an agent's work.
- **A sample report** on one of our own templates is coming once its fix is live on n8n.

### Price

**US$300 per workflow.** The first three tests are **US$150**.

### Book a test

Email **nullbytefoundry@gmail.com** with:

1. the workflow, exported from n8n (Download, or select all and copy). n8n leaves credentials out of
   exports, so no keys come with it;
2. a sentence on what it's for and who sends it messages.

You'll get a reply within one working day, and the report within three working days of the go-ahead.

*Rafael Smith, NullByte Foundry*
