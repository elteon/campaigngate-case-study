# Workflow Overview

## Input

A client or operator provides a CSV with common lead fields:

- Email
- First name
- Last name
- Company
- Company domain
- Job title
- LinkedIn URL
- Source
- Notes

## Review checks

Typical checks include:

- Missing email
- Invalid email format
- Duplicate email
- Missing company
- Missing title
- Free email domains
- Role-based inboxes
- Suppression candidates
- Client review comments

## Decisions

Each lead can move through decision states such as:

- Approved
- Rejected
- Suppressed
- Needs review
- Pending

## Outputs

The workflow separates outputs so that only approved records are used for campaign launch:

- Approved-only CSV
- Rejected leads CSV
- Excluded leads CSV
- Suppression list CSV
- Readiness report
- Audit log
