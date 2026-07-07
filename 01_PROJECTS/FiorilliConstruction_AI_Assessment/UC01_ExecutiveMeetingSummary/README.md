\# UC01 – Executive Meeting Summary



\## Overview



This project implements the first business use case from the Fiorilli Construction AI Assessment.



The objective is to automate the process of converting a meeting transcript into a structured executive meeting summary, reducing the time spent preparing meeting documentation and follow-up communications.



\---



\# Business Problem



After meetings, executives and project managers typically spend time:



\* Reviewing meeting transcripts

\* Writing meeting summaries

\* Identifying key decisions

\* Listing action items

\* Drafting follow-up emails

\* Storing meeting documentation



These activities are repetitive and reduce productivity.



\---



\# Solution



An AI-powered workflow automatically processes a meeting transcript and generates structured meeting documentation.



The workflow produces:



\* Executive Summary

\* Key Decisions

\* Action Items

\* Task Owners

\* Follow-up Email



The results are stored in Notion and the follow-up email is automatically sent to participants.



\---



\# Happy Path Workflow



```text

Meeting Transcript

&#x20;       ↓

n8n Workflow

&#x20;       ↓

OpenAI API

&#x20;       ↓

Generate Meeting Summary

&#x20;       ↓

Store in Notion

&#x20;       ↓

Send Gmail Notification

```



\---



\# Technology Stack



\* n8n

\* OpenAI API

\* Notion

\* Gmail

\* GitHub

\* Markdown



\---



\# Repository Structure



```text

docs/

notion/

n8n/

prompts/

screenshots/

```



\---



\# Current Status



\*\*Status:\*\* Planning



The project is currently in the Business Requirements phase.



Development will follow an iterative approach, beginning with a single Happy Path workflow before adding enhancements.



\---



\# Expected Deliverables



\* Business Requirements Document

\* Notion Database

\* n8n Workflow

\* OpenAI Prompt

\* Sample Meeting Transcript

\* Executive Meeting Summary

\* Automated Follow-up Email

\* Screenshots

\* Portfolio Documentation



