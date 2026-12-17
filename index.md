---
layout: default
title: How to Update a Shopify Theme Without Breaking Your Store
description: A step-by-step routine for updating a Shopify theme on a duplicate, testing the paths that make money, and rolling back safely.
---

# How to Update a Shopify Theme Without Breaking Your Store

Theme updates are where most Shopify stores pick up their bugs. A new version of the theme adds features and fixes, but it also overwrites code, and anything a developer customised on the old version has to be carried across by hand. Teams that treat updates as a routine, rather than an emergency, rarely see their checkout break on a Friday night. This guide sets out that routine, the same steps used in [Shopify store maintenance plans](https://theshopninjas.com/services/shopify-maintenance/) where updates are tested before they go live.

## 1. Know what you are updating

Before touching anything, list what has changed since the theme was installed:

- custom sections and snippets added by developers;
- edits to existing Liquid files, such as product or cart templates;
- code injected by apps, including scripts that remained after an app was removed;
- theme settings and content in the theme editor.

If the theme is connected to GitHub, the commit history answers most of this. If not, compare the current theme with a fresh copy of the same version to find the edited files.

## 2. Work on a duplicate, never the live theme

Duplicate the live theme in Online Store > Themes and rename it with the date. All work happens on the copy or on a new version of the theme added to the library. The live store stays untouched until the update has passed testing.

With Shopify CLI, `shopify theme dev` lets a developer preview changes against real store data, and `shopify theme check` flags Liquid errors and deprecated code before anything is uploaded.

## 3. Carry customisations across one at a time

Move each customisation from the old theme to the new version separately, and test after each one. Moving everything at once makes it impossible to tell which change caused a problem. Where the new version already offers a feature that was once custom-built, such as a new section type, prefer the built-in version and retire the custom code.

## 4. Test the paths that make money

A theme can look right and still lose sales. Before publishing, test on desktop and mobile:

1. homepage to collection to product page;
2. variant selection, quantity changes and add to cart;
3. cart drawer or cart page, discount codes and checkout;
4. customer account login and order history;
5. search, filters and any app widgets, such as reviews or upsells.

Run a speed test on the homepage, one collection and one product page, and compare the results with the old theme. A drop usually points to a heavy new section or a duplicated app script.

## 5. Publish at a quiet time, with a rollback plan

Publish the updated theme when traffic is low and never during a sale or a launch. Keep the previous theme in the library so it can be republished in one click if something goes wrong. Watch the first orders closely and check that confirmation emails and app integrations still fire.

## 6. Write down what changed

Keep a short changelog: date, theme version, customisations moved, apps affected and anything left to fix. The next update is much faster when the last one is documented, and it gives any new developer a clear starting point.

## How often to update

There is no single rule, but a few habits work for most stores:

- Review theme and app updates weekly, and read their change notes before accepting them.
- Apply theme version updates when they contain fixes or features you need, not just because they exist.
- Leave a quiet period of at least two weeks before major sales events, with only urgent fixes allowed.
- Audit apps every month and remove those you no longer use, along with their leftover code.

## When to bring in help

A store with a stock theme and a few apps can follow this routine in-house. Stores with heavy customisation, Shopify Plus checkouts or many integrations usually need a developer who knows Liquid and can fix what testing uncovers. Agencies such as [The ShopNinjas](https://theshopninjas.com/) run this process as part of ongoing maintenance, with updates tested on a duplicate theme, backups and monthly reporting.

Whoever does the work, the principle is the same: test on a copy, change one thing at a time, and keep a record.
