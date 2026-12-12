# swift-freemealapp-fetch

A SwiftUI coding exercise for Fetch: an iOS app that browses recipes from [TheMealDB](https://themealdb.com) API. It opens on the Dessert list, which can be sorted by name or id, shows each meal's thumbnail, instructions and ingredients, and lets you go back to browse every category. Includes unit tests for the networking and decoding.

Active: 2024.

## What's here

| Path | What it is |
| --- | --- |
| `FreeMealApp-ClaytonSulby-Fetch/api/` | `FreeMealAPI` (categories, filter, lookup endpoints), a generic `Agent` and error types |
| `FreeMealApp-ClaytonSulby-Fetch/model/` | Response DTOs and the `Ingredient` model |
| `FreeMealApp-ClaytonSulby-Fetch/*ViewModel.swift` | View models for categories, meal lists and meal detail |
| `FreeMealApp-ClaytonSulby-Fetch/view/` | Category list, meal list with sorting, meal detail and helper views |
| `FreeMealApp-ClaytonSulby-FetchTests/` | Unit tests |

To run it, open `FreeMealApp-ClaytonSulby-Fetch.xcodeproj` in Xcode and run it on an iOS 17.5 or later simulator. Run the tests with Product, Test.

## How to use it

- **Meals.** The app opens on the "Dessert" meals list. Sort it from the "Name ^" menu at the top right: switch between Ascending and Descending, or sort by Id instead of Name.
- **Details.** Tap a meal to see its name, thumbnail, instructions and ingredients. "Show More >" shows the full instructions.
- **Categories.** "< Categories" at the top left goes back to every meal category, and each one opens its own meal list.

## Status

Archived in December 2026 in a repo cleanup.
