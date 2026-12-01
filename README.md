# Travel Journal

**Plan, save for and remember your trips, in a console app built with C# and Spectre.Console.**

A team project from the .NET programme at NBI/Handelsakademin. You add trips, including ones you took years ago, set a budget, save towards a dream trip, rate and review where you've been, and see your travels on a world map.

<p align="center">
  <img src="docs/images/FirstMenu.png" width="420" alt="Main menu: view profile, add trips, show all trips, budget and savings, statistics, edit trips, AI travel assistant, world map, support and log out.">
</p>

## Features

- **Trips.** Add, edit and delete trips with country, city, dates, budget, cost and number of travellers. Past trips can be added afterwards to build a full history.
- **Budget and savings.** A savings overview per destination that flags trips that went over budget.
- **Reviews and statistics.** Rate trips from 1 to 5, write a review and see statistics and top lists.
- **World map.** Generates an HTML map that highlights the countries you have visited.
- **AI travel assistant.** Travel suggestions from the OpenAI API.
- **Accounts.** Registration and login, with two-factor codes sent by email over SMTP.
- **Support and admin.** A support flow for users and an admin menu for managing accounts.

<p align="center">
  <img src="docs/images/TravelSavings.png" width="560" alt="Travel savings account: each destination with budget, cost and a status of over budget, upcoming or within budget.">
</p>

<p align="center">
  <img src="docs/images/WorldMap.png" width="720" alt="World map with the visited countries, Sweden and Norway, highlighted in green, and a counter of visited countries.">
</p>

## Tech stack

| Part | Technology |
|:---|:---|
| **App** | C#, .NET 8, console application |
| **UI** | Spectre.Console: menus, tables, prompts and colours |
| **Storage** | JSON files per user |
| **AI** | OpenAI API (`gpt-4o-mini`) |
| **Email** | SMTP for two-factor codes and notifications |

## Run locally

You need the .NET 8 SDK.

```bash
dotnet run
```

The AI assistant and email need a few environment variables:

| Variable | Used for |
|:---|:---|
| `API_KEY` | OpenAI API key for the travel assistant |
| `SMTP_HOST`, `SMTP_PORT` | Mail server. Defaults to `smtp.gmail.com` and `587`. |
| `SMTP_USER`, `SMTP_PASS` | Mail account that sends the codes |

## Structure

```
Travel-Journal/
├── Models/        Account and Trip
├── Services/      trips, budget, auth, two-factor, AI assistant, world map, support, admin
├── UIServices/    menus and screens built with Spectre.Console
├── Data/          JSON storage, account store and logging
└── map/           HTML template for the world map
```

## Team

| | |
|:---|:---|
| Joakim | [@Jocke-1994](https://github.com/Jocke-1994) |
| André | [@Burra17](https://github.com/Burra17) |
| Bozhidar | [@b1-loop](https://github.com/b1-loop) |
| Georgia | [@geoch4](https://github.com/geoch4) |
| Yousuf | [@youabd123](https://github.com/youabd123) |
