---
title: "Developer Guide"
description: "Choose how to use the Bold IDP server from your own code: build a user interface, or send documents from a program."
sidebar:
  label: "Overview"
  badge:
    text: "New"
    variant: "success"
---

You can use the Bold IDP server from your own code in two ways. Choose the one that matches your task. You can also use both.

## Which way do I need?

| | Build your own UI | Send documents from a program |
|---|---|---|
| **Use it when** | People work in screens that you build | A program, such as your ERP system, sends documents by itself |
| **Who signs in** | Each person, with email and password | Nobody. The program has an API key |
| **Sent with each request** | `Authorization: Bearer <token>` | `X-Api-Key: <key>` |
| **Upload address** | `POST /api/v1/documents/upload` | `POST /api/v1/inbound/{sourceId}` |
| **What it can do** | Everything the Bold IDP web app can do | Send documents and read their results |
| **Start with** | [Build your own UI](../build-your-ui/overview) | [Send documents from a program](../api/overview) |

**Example of using both:** your ERP system sends invoices with an API key, and your team checks the unclear ones in your own UI.

**Caution:** Never put an API key in browser code. Anyone who opens the page can read it.

## See it work first

[Run the sample app](../build-your-ui/quick-start) starts the server and a small web page on your computer. You upload an invoice and approve it, without writing code.

## What is in this guide

| Section | Contents |
|---|---|
| **Run the sample app** and **Sample applications** | A working example to try and copy from |
| **Build your own UI** | Connect your pages and sign people in, build the document and review screens, build the setup screens, and go live |
| **Send documents from a program** | API keys, uploads, limits, error codes, and changing keys |
