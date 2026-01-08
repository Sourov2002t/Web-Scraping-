# 🌐 Web Scraping: FIFA Women’s Rankings

## Overview

This module demonstrates real-world web scraping of dynamically loaded sports data.
The FIFA Women’s Rankings page renders content using JavaScript, so traditional requests + BeautifulSoup does not work. To handle this, Selenium is used to load the page exactly as a browser would, after which BeautifulSoup extracts the structured data.

# Why Selenium Was Required

The website loads ranking data via JavaScript

HTML initially contains placeholder elements

Selenium allows the page to fully render before scraping

Ensures accurate and complete data extraction

# Tech Stack

Python

Selenium (Chrome WebDriver)

BeautifulSoup

webdriver-manager

# Scraping Workflow

Launch Chrome using Selenium

Load the FIFA rankings page

Wait for JavaScript content to render

Capture the rendered HTML

Parse and extract table rows using BeautifulSoup

# Key Challenges Solved

Handled JavaScript-rendered content

Avoided empty or invisible placeholder values

Ensured browser-compatible scraping logic

Managed Selenium session lifecycle safely
