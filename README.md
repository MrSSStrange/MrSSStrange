<a href="https://ernestmuzafarov.tech/"><img src="./assets/ernest-signal.svg" width="100%" alt="Ernest Muzafarov — AI Engineering &amp; Automation"></a>

<p align="center">
  <a href="https://ernestmuzafarov.tech/"><b>Portfolio ↗</b></a> &nbsp; · &nbsp;
  <a href="https://t.me/ErnestKzn">Telegram</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/ernest-muzafarov-919a323a2/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:mega.ernest13@gmail.com">Email</a>
</p>

## Selected projects

### AI Agents for Support Automation

Six AI agents help technical support teams reduce repetitive work, improve service quality and spot problems early.

The agents analyze incoming tickets, search the knowledge base, draft replies and monitor the quality of support conversations.

**Stack** &nbsp; n8n · PostgreSQL · LLMs · REST APIs · Telegram  
**Status** &nbsp; In development

### [Vacancy Scout](https://ernestmuzafarov.tech/#work) &nbsp; · &nbsp; RSS → Telegram

A daily **n8n** workflow running in Docker filters the Habr Career feed by title and skips previously seen listings. The **DeepSeek API** returns job requirements, skill gaps and a match score as JSON. Scores of 30 or higher trigger a Telegram alert.

**Sample run** &nbsp; 49 listings → 23 passed the title filter → 4 Telegram alerts

Manual review checked the extracted requirements and score explanations against the original postings. Precision and recall haven’t been measured yet.

### [Price list importer](https://github.com/MrSSStrange/price-list-importer) &nbsp; · &nbsp; Excel → JSON

A Python tool assigns category IDs to services and flags ambiguous rows for review. The original version cut processing time from **about two hours to 10–15 minutes per file**. The public demo uses synthetic data.

[View demo ↗](https://ernestmuzafarov.tech/#price) &nbsp; · &nbsp; [Test report · 271 services across 20 synthetic files](https://github.com/MrSSStrange/price-list-importer/blob/main/eval_report.txt)

### [Document importer](https://ernestmuzafarov.tech/#docs) &nbsp; · &nbsp; Word → JSON

A Python tool converts finished Word documents into importable JSON. Skipping the manual step of rebuilding each document block by block reduced processing time from **40–50 minutes to about 10 minutes**.

## Web & Android

- **React & TypeScript** — [SupportDesk](https://github.com/MrSSStrange/ernest-supportdesk) ([demo](https://mrssstrange.github.io/ernest-supportdesk/))
- **JavaScript** — [Patient Registry](https://github.com/MrSSStrange/clinic-patients) ([demo](https://mrssstrange.github.io/clinic-patients/))
- **Kotlin** — [TaskFlow](https://github.com/MrSSStrange/TaskFlow) and [Trip Cost Calculator](https://github.com/MrSSStrange/trip-cost-calculator)
