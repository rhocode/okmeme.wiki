# Overview
okmeme will need a database of some sort, a way to authenticate users, and content delivery.

## Database
Draft: preferably some sort of relational database.

Proposed strategies:
* Not sure - needs key-value but also support relations between objects - eg. posts by user, posts to tag, posts visible to x tier, etc.

## Authentication
Draft: needs to authenticate with standard providers but also keep track of which users are at which tier for displaying posts

Proposed strategies:
* Firebase auth?

## Content delivery
Draft: Content delivery consists of two parts: the actual data, and the viewport

### Data API
Draft: Data should be served from an API that can be authenticated against and return values for display in your specified View (web browser, others)

Proposed strategies:
* Unsure, but JSON would be a good format for output

### Viewport
Draft: View can either be web based (React frontend) or mobile (Native/React Native) or other (client parses raw API) but should query the data API and display content as requested

Proposed strategies:
* React (for web)
* React Native (for mobile)