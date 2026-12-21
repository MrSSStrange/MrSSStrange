<a href="https://ernestmuzafarov.tech/"><img src="./assets/ernest-signal.svg" width="100%" alt="Ernest Muzafarov — AI Engineering &amp; Automation"></a>

<p align="center">
  <a href="https://ernestmuzafarov.tech/"><b>Portfolio ↗</b></a> &nbsp; · &nbsp;
  <a href="https://t.me/ErnestKzn">Telegram</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/ernest-muzafarov-919a323a2/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:mega.ernest13@gmail.com">Email</a>
</p>

I lead technical support at **GIASOFT**, where my team helps private clinics use MEDMIS. I investigate integration issues, work with developers on fixes and write Python tools to cut down on manual data entry.

I’m looking for **AI engineering and automation** roles. I’m especially interested in evaluating how accurately LLMs turn text into structured data.

## Selected work

### [Price list importer](https://github.com/MrSSStrange/price-list-importer) &nbsp; · &nbsp; Excel → JSON

I wrote a Python tool that reads Excel price lists, assigns category IDs to services and flags ambiguous rows for review. At work, it cut processing time per file from **about two hours to 10–15 minutes**. I rebuilt it here using synthetic data.

[View demo ↗](https://ernestmuzafarov.tech/#price) &nbsp; · &nbsp; [Test report · 271 services across 20 synthetic files](https://github.com/MrSSStrange/price-list-importer/blob/main/eval_report.txt)

### [Vacancy scout](https://ernestmuzafarov.tech/#work) &nbsp; · &nbsp; RSS → Telegram

I built a daily job search workflow in **n8n** running in Docker. It reads the Habr Career RSS feed, filters by job title and skips listings it has already seen.

For each remaining job, the **DeepSeek API** returns JSON with the employer’s requirements, skills I’m missing and a match score. The workflow sends listings that score 30 or higher to Telegram.

**One run** &nbsp; 49 listings → 23 passed the title filter → 4 Telegram alerts

I checked the extracted requirements against the original postings and reviewed the reasoning behind each score. I haven’t measured precision or recall yet.

### [Document importer](https://ernestmuzafarov.tech/#docs) &nbsp; · &nbsp; Word → JSON

Recreating a Word document in the clinic software meant rebuilding it block by block. My Python tool converts the finished document into JSON the system can import directly. That cut the time per document from **40–50 minutes to about 10 minutes**.

## Web & Android

- **React & TypeScript** — [SupportDesk](https://github.com/MrSSStrange/ernest-supportdesk) ([demo](https://mrssstrange.github.io/ernest-supportdesk/)) and [Clinic Schedule](https://github.com/MrSSStrange/clinic-appointments-dashboard) ([demo](https://mrssstrange.github.io/clinic-appointments-dashboard/))
- **JavaScript** — [Patient Registry](https://github.com/MrSSStrange/clinic-patients) ([demo](https://mrssstrange.github.io/clinic-patients/))
- **Kotlin** — [TaskFlow](https://github.com/MrSSStrange/TaskFlow) and [Trip Cost Calculator](https://github.com/MrSSStrange/trip-cost-calculator)
