# Changelog

Download any version from [Releases](https://github.com/CAITOUS/JobTailor/releases). To update, back up, replace the files in your Job Tailor folder, then click **Reload** on the extension card. Never click Remove.

## 1.3.2 · December 2026

- **Fixed: downloads still failing with "Invalid filename".** Job sites often hide invisible characters (zero-width spaces, direction marks, soft hyphens) in company names and titles, and the browser rejects file names that contain them. Job Tailor now strips them when it reads a posting and again when it names a file. It also handles names starting with ~ and Windows-reserved names such as CON.
- If a name is still rejected, Job Tailor retries with a plain-letters version, then with "Resume <date>.docx", so a download always saves. Any error now lists the names it tried.

## 1.3.1 · December 2026

- **Fixed: Download buttons did nothing** for some jobs. When the company or job title ended in a period (for example "Acme Inc.") or a long title was cut off at a space, the browser rejected the folder name and the error was hidden. Names are now cleaned up, and if a path is still rejected, Job Tailor falls back to a Save As dialog.
- **Feedback where you click.** A status line under the document buttons confirms each download with the saved path, and shows any error. Buttons briefly show ✓ when done.
- **Mark as applied** now shows ✓ Applied with the date on the button, confirms the first follow-up date, updates the follow-up badge, and explains why when it can't mark the job.

## 1.3.0 · November 2026

- **Clickable links.** Email, LinkedIn and website in the resume and cover letter are real hyperlinks. The full address stays visible as text, on its own line, so applicant tracking systems read it and long URLs don't wrap.
- **Optional QR codes.** Options › Your details › **Add QR codes for LinkedIn and website**. The resume header becomes three columns: name and contact (60%), then LinkedIn and Portfolio QR codes (20% each) with vertical labels. Off by default; best for printed copies.
- QR codes are generated in the extension, with no outside service or library.

## 1.2.0 · November 2026

**Application tracking.** The Log tab is now a follow-up tracker.

- **Stages:** tailored, applied, screening, interviewing, offer, accepted, rejected, withdrawn, no response. Every change goes on the job's timeline.
- **Per job:** next follow-up date, next action, contact, their role, contact info, pay range and notes.
- **Log an activity:** follow-up sent, they responded, recruiter/phone screen, interview, thank-you, offer, rejection or note, with method (email, LinkedIn, phone, text, portal, video, in person, referral), date, who it was with and details. Each one suggests the next follow-up and stage.
- **Timeline** per job, with numbered follow-ups.
- **Due first:** jobs needing a follow-up sort to the top and are flagged. The count shows on the Log tab and the toolbar icon.
- **Filters and search** across jobs, contacts and notes.
- **Exports:** Export CSV (one row per job, with the full timeline) and Activity CSV (one row per activity).
- Existing log entries upgrade automatically. Restoring a backup merges timelines.
- New permission: **alarms**, to keep the toolbar count current.

## 1.1.0 · November 2026

Progressive context (turn gaps into facts), backup and restore, and the user manual.

## 1.0.0

First release: tailor resume and cover letter, answer questions, autofill contact fields, application log.
