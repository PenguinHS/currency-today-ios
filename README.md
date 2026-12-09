# Currency Today

A small iOS app that shows today's exchange rates against the Armenian dram (AMD) and converts amounts between currencies. Built with **Swift and UIKit**.

<p>
  <img src="screenshots/rates.png" width="220" alt="Exchange rates list">
  <img src="screenshots/convert.png" width="220" alt="Currency picker">
  <img src="screenshots/settings.png" width="220" alt="Settings">
</p>

## Features
- Live exchange rates for 15 currencies (USD, EUR, RUB, JPY, CNY, KZT, GBP, CAD, AUD, CHF, IRR, EGP, AED and more), each with its country flag and the current date
- Converter screen with a custom on-screen number keypad and a currency picker
- Settings screen (about, share, contact, author info)
- Tab-style navigation between rates, converter and settings

## How it works
- Rates are fetched with `URLSession` from the free [open.er-api.com](https://www.exchangerate-api.com/docs/free) API (no API key needed)
- The JSON response is parsed with `Codable` / `JSONDecoder` (see `ExchangeRates.swift`)
- The UI is built with storyboards, table views with custom cells, and a `UIPickerView`

## Run it
1. Open `Currency Today.xcodeproj` in Xcode
2. Choose an iPhone simulator and press **Run** (an internet connection is required for the rates)

## Project info
- Built in July 2025 during a programming workshop (about 1,000 lines of Swift)
- Author: Hrant Safaryan

## Ideas for improvement
- Cache the last rates so the app works offline
- Add error messages when the network request fails
- Add a search bar and a favourites list
