# Stampdesk

Stampdesk is the next portfolio project after Meshline. Meshline is the message system. Stampdesk is the shop application that must not lose the news when it saves an order.

It fits the job because it is a Java service built around events, reliable delivery, and tests. It fits the resume because the day-to-day work is already e-commerce SaaS, REST APIs, Postgres, and a dashboard. GitHub is full of React, Next.js, and .NET products. Bitbucket is mostly games. This one is the Java piece those do not show.

This file is the plan. The running app comes next.

## What it is, in plain words

A customer places an order. The shop has to do two things that must agree: save the order, and tell the rest of the company "this order was placed."

If the app saves the order and then crashes before the message goes out, the warehouse never hears about it. If the app sends the message and then crashes before the save, the warehouse prepares an order that does not exist.

Stampdesk writes both in the same database save. The message sits in an outbox, a table of notes waiting to leave. A worker sends each note, then marks it sent. If the worker dies and starts again, it sends the same note id again. The other side treats that id as "I already have this," so the order is not acted on twice.

## What a visitor can do

A small page lists recent orders.

- **Waiting** means the order is saved and the note has not left yet.
- **Sent** means the worker handed the note off.
- **Failed** means the send was tried and needs a person.

Buttons place a sample order, crash the worker on purpose, and start it again. After the crash, the same order is still there, and the note is sent once.

## What it does not copy

- Meshline already shows brokers, topics, queues, and the control plane. Stampdesk does not build another broker.
- CarePulse, MajorHR, and AutoQuotePro are already product demos in other stacks. This one stays on one path: save the order, emit the event, show whether it left.
- ApexStreamEngine already shows live market data. This is not a ticker.
- Gear Slayer and the other Bitbucket games stay games.

## Why this one

The resume shows product work: React, Next.js, Node, Postgres, Azure, AWS, Docker, and CI. The job asks for Java, event-driven services, careful APIs, and tests. Stampdesk uses the e-commerce story you already know, and tells it in Java.

## Stack

Java 21, Spring Boot, Postgres, JUnit. A small Next.js page for the desk. Docker Compose so Postgres and the API start together.

## Build order

1. The outbox rules in plain Java, with tests: one save creates the order and the note, a crash leaves the note waiting, a retry uses the same id.
2. The Spring service and Postgres tables.
3. The page with Waiting, Sent, and Failed.
4. A short README in the same plain language as Meshline, then screenshots for Adobe Portfolio.

## Portfolio text

Paste this when the app exists. Until then, use it as the page draft.

**Title:** Stampdesk

**One line:** A shop service that saves an order and its event together, so a crash cannot lose the news or send it twice.

**Overview:** Stampdesk is a Java service for a made-up shop. Placing an order writes the order and a note in one database save. A worker sends that note, then marks it sent. If the worker dies, it sends the same note id again. The page shows which notes are waiting, sent, or failed.

**Stack line:** Java 21, Spring Boot, Postgres, JUnit, Next.js, Docker Compose.
