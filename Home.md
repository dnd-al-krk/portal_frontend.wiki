Welcome to the portAL wiki!

# Milestones

1. Bootstrap of the project
    - :heavy_check_mark: local setup configuration steps
    - :heavy_check_mark: config for production
    - deployment process and tools setup
    - :heavy_check_mark: create project dirs and first files
    - Hello and 404 pages as a result
1. Users (+ profiles, Characters, DMs)
    - :heavy_check_mark: models, REST API and admin for profiles and different roles in the system
    - :heavy_check_mark: basic permissions for above API
    - :heavy_check_mark: profile change form in the frontend
    - :heavy_check_mark: add login page 
    - :heavy_check_mark: add profile setting page
    - :heavy_check_mark: create signup page (possibly with Facebook auth)
    - :heavy_check_mark: characters (race, class) models, API, permissions and admin
    - :heavy_check_mark: DM notes models, API, permissions and admin
    - :heavy_check_mark: characters add/change in frontend (no DELETE for now!)
    - DM notes for player (create/update) frontend
    - :heavy_check_mark: players list API endpoint
    - :heavy_check_mark: players list frontend list
    - :heavy_check_mark: characters list for player frontend view
1. Events (+ tables, adventures, game sessions)
    - :heavy_check_mark: add proper models for holding events
    - :heavy_check_mark: create admin pages
    - :heavy_check_mark: add appropriate REST API
    - :heavy_check_mark: add page for game session signup for DMs
    - :heavy_check_mark: add page for game session signup for players
1. :heavy_check_mark: Event signup process
1. Event reporting process
1. Contribution tracker
1. :heavy_check_mark: Session signup edit functionality

# Previous worthy notes

**Back-end admin functionality:**
- ModelAdmin views for all models
- bulk publication of events

**List of general features expected in the project front-end:**
- signup and sign in with google or facebook account
- profile edit form for filling data
- list of upcoming events
- signup to event session running for DM
- signup to event session for player (with character pick)
- remove from event session for player
- adding/editing characters for player
- profile view summary
- adding notes on players for DMs
- after-session report form for DM
- report summary view for coordinators
- processing report in counting XP/gold/downtime for DM
- XP/gold/downtime available to DM (and usage)

**Further front-end functionality:**
- filtering events list by chosen adventure
- portAL bot for Discord
- notifications on Discord on changes in the session attendants