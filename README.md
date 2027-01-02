# Lunar

Lunar is software for running an after-school academy (music, dance, sports, art, tuition). This plugin lets an academy owner or admin work with their own Lunar account from a conversation with Claude: students, enquiries and follow-ups, events, admission forms, pages and the academy website, and usage reports. It also helps you prepare courses, programs, fees and batches in a table you can review. It connects to the Lunar server at `https://api.lunarpe.com/mcp` and includes a skill that tells Claude how to use it.

## Getting started

In Claude Code, run `/plugin install academy-manager --marketplace lunarpe/agents` (needs Claude Code 2.1.275 or later). Elsewhere, add the plugin from the directory. Then connect Lunar from the plugin's Connectors section and sign in with your Lunar account. Claude then asks which of your academies to work on, and every change applies to that academy only. Setup help: https://lunarpe.com/help/connect-ai-assistant

## What it does with student and children's data

Academies use Lunar for children's records, such as a student's name, date of birth, guardian's name and phone number, and course or batch. This plugin uses that data only to show it to you and to create or update your academy's own records when you ask. It is visible only to people in your academy who already have access to that data in Lunar, and is not shared with other academies. The plugin does not store anything itself and does not rate or rank staff, teachers or students.

## What Claude can do in your name

Reading records changes nothing. With your confirmation, Claude can also:

- **Create or change records:** students, enquiries (including moving an enquiry to "enrolled", which turns it into a student), events, forms, pages, and your website's draft.
- **Delete:** a student, event or form. Lunar refuses to delete a student who still has active services or unpaid bills.
- **Publish:** your website, a page, or a form, which makes it visible to the public at your academy's address, and revert the website to an earlier published version.
- **Change access:** switch into another business you have been granted a role in. The switch lasts one hour.

Creating or updating a student or enquiry can cause the academy's own automated messages in Lunar (for example welcome notes and reminders to families) to go out, exactly as it would in the Lunar app. The plugin cannot send messages of its own, take payments, or record payments.

Claude is instructed to ask for a clear "yes" before deleting, publishing, moving an enquiry to enrolled, or changing many records at once.

## Files

- `.claude-plugin/plugin.json`: plugin name, description, author and links
- `.mcp.json`: the Lunar server address
- `skills/lunar-academy-management/SKILL.md`: how Claude should work with Lunar

## Privacy and terms

[Privacy policy](https://lunarpe.com/privacy) and [terms of service](https://lunarpe.com/terms).

## License

MIT, see `LICENSE`.
