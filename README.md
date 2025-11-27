# Team Content Drafts Mailer

AI content automatization for teams that want to speed up their content pipeline.

This script uses a Large Language Model (LLM) to create draft articles for a predefined list of topics, saves the drafts as HTML files on disk, and sends a summary email with previews to a team mailbox. Human authors can then use these drafts as starting points and refine them into unique, high quality articles that rank better.

## What this script does

- Uses an LLM to generate draft articles for each topic in `CONTENT_TOPICS`
- Writes every draft to a local HTML file in a configurable output directory
- Sends one email to a team or org mailbox that contains:
  - A short preview of every draft (plain text)
  - The local file path for each draft
- Leaves editing, SEO tuning and publishing to human writers

No publishing to a CMS is included. The focus is on content creation and handover to the team.

## Use case

For content teams that:

- Work with a backlog of recurring topics
- Want LLM support, but still keep human ownership of final articles
- Prefer to collect drafts in a shared mailbox and editor folder

You define the topics once, then run the script whenever you want a new batch of drafts for your authors.

## Requirements

- Python 3.10 or higher
- An OpenAI API key (or a compatible key) with access to a chat completion model

Install dependencies:

```bash
pip install openai
