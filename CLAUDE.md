# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo (`LarsKraatje/claude`) is a log of changes and tasks performed by Claude Code — it is not (yet) an application with a build, lint, or test pipeline. There is no source code beyond this file and the README at this time.

## About the user and project

The user is Lars, a business strategist and developer for the Shopify webshop **kraatje.eu** (his job), who also runs his own Shopify webshop, **tightpac.eu**, on the side. He's Shopify-savvy, has decent SEO knowledge, and is comfortable picking up new tools quickly, but is newer to git/GitHub workflows.

This repo/collaboration is meant to explore:
- Automating recurring tasks for kraatje.eu and tightpac.eu
- Building custom Shopify apps, sections, or blocks to improve site look & feel and sales
- Market research
- Data analysis

**First initiative:** an automated weekly SEO cron for tightpac.eu — run a weekly SEO audit, use the findings to perform on-site SEO fixes, and prepare off-site SEO tasks (backlink outreach) for review.

## Workflow

Commit and push every file created or changed in this folder to `origin main` automatically, without asking for per-change confirmation. Use a clear commit message describing the change. This is a standing, pre-authorized rule — still confirm before destructive/history-rewriting git operations (force-push, `reset --hard`, rewriting published commits).
