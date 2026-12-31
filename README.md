# Automated reporting and newsletter gallery

[Open the gallery](https://reporting-newsletters.vercel.app/) · [Follow a field report into an email](https://www.lonnaedmond.com/work/newsletters) · [Lonna Edmond, PMP](https://www.lonnaedmond.com/)

When a crew reports a delay, the person reading the next update needs to know which job changed and what needs attention. I designed four reports for different audiences and automated their delivery with Google Apps Script and Gmail. That saved about **3.5 hours of preparation each week**.

## Explore the 12 layouts

Choose a daily site report, weekly project summary, weekly business review or monthly operations overview. Then compare the same report in three designs.

| Design | What to look for |
| --- | --- |
| Blueprint Grid | Detailed tables for checking individual records |
| High-Vis Dispatch | Delays and items that need a quick response |
| Executive Dossier | A concise overview for leadership |

## How it works

The reporting workflow pulls operational updates, validates the data and populates HTML email templates. Scheduled sends include checks for duplicates, delivery logs and a fallback when a send fails.

This repository contains the public gallery with sample figures. The [React and TypeScript interface](src/App.tsx) displays the [HTML templates](public). The [template generator](generate-templates.cjs) shows how the layouts are assembled. The live email automation and recipient lists stay private.

[Operations dashboard](https://github.com/LonnaEdmond/portfolio-command-center) · [Python gallery](https://github.com/LonnaEdmond/portfolio-python/tree/main/newsletter)

I built this with AI-assisted coding.
