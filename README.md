# QA Automation Portfolio — Playwright Test Scripts

## About
This repository contains Playwright automation test scripts written 
for regression testing of a SaaS-based web application used by 
external partners and organisations across New Zealand.

## Tools & Technologies
- Playwright (TypeScript)
- PrimeNG component testing
- Page Object Model (POM) design pattern
- Jira for test case management and traceability

## What These Scripts Cover
This suite covers end-to-end functional regression testing across 
multiple user roles:

- **Admin view** — rich text editor functionality, brand colour 
  configuration, draft saving and formatting retention
- **Responder view** — verifying brand colour formatting displays 
  correctly for end users completing questionnaires
- **Reviewer view** — verifying brand colour formatting displays 
  correctly for reviewers assessing responses

## Testing Approach
- Each test is mapped directly to a functional test case (TC-RTC-01, 
  TC-RTC-02 etc) and traced back to user stories and acceptance criteria
- Tests cover happy path, formatting retention, and multi-step 
  wizard workflows
- Role-based authentication is handled via separate storage state 
  files for admin, responder, and reviewer accounts
- Scripts are designed to run across UAT and production environments 
  as part of regression testing before each release

## Example Test Cases Covered
- TC-RTC-01: Text colour control is available in the rich text editor
- TC-RTC-02: A brand colour can be applied to text
- TC-RTC-04: Brand colour formatting is retained when a draft is saved
- TC-RTC-06: Brand colour formatting is retained after publish
- TC-RTC-09: Brand colour formatting displays correctly in reviewer view

## Languages
TypeScript / JavaScript
