<div align="center">

# 🚗 The Long Way East 🌅

### *We could fly it in four hours. We're driving for two weeks.*

**An illustrated road trip plan from Perth to Melbourne, by Tim & D'arcy, taking the least sensible route available.**

[![Live site](https://img.shields.io/website?url=https%3A%2F%2Flong-way-east.vercel.app&up_message=on%20the%20road&down_message=flat%20tyre&label=road%20trip&style=for-the-badge&color=c4632c)](https://long-way-east.vercel.app)
[![Deployed on Vercel](https://img.shields.io/badge/deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://long-way-east.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Frameworks: none](https://img.shields.io/badge/frameworks-none-2e7d32?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/thedalycreative/long-way-east?style=flat-square&color=1f5d54)

![Distance: 5,400 km](https://img.shields.io/badge/distance-5%2C400%20km-8f3a20?style=flat-square)
![Stops: 12](https://img.shields.io/badge/stops-12-c79551?style=flat-square)
![Flat whites: infinite](https://img.shields.io/badge/flat%20whites-%E2%88%9E-4a3d30?style=flat-square)
![Are we there yet: no](https://img.shields.io/badge/are%20we%20there%20yet%3F-no-c4632c?style=flat-square)

**[🌅 Take the trip](https://long-way-east.vercel.app)**

<img src="docs/tour.gif" width="800" alt="Scrolling from Uluru at sunset down to a map of Australia, where the road draws itself from Perth to Melbourne beside photo tiles for each stop">

</div>

---

## 🧭 Map of this README

- [What is this?](#-what-is-this)
- [The route](#-the-route)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [What's in the car (tech stack)](#-whats-in-the-car-tech-stack)
- [Run it locally](#-run-it-locally)
- [Project structure](#-project-structure)
- [Plan your own trip with it](#-plan-your-own-trip-with-it)
- [FAQ (asked from the back seat)](#-faq-asked-from-the-back-seat)
- [Photo credits](#-photo-credits)

---

## 🦘 What is this?

Some couples plan a road trip in a spreadsheet. We built a website.

It's one page with a map of Australia, the actual roads we'd take and a photo tile for each stop. Open a tile for somewhere to stay, something to eat and one thing not to miss.

> [!NOTE]
> This is a plan, not a travel guide. Distances are approximate, and places to stay and eat can change, so check before you go. Much of the Kalgoorlie to Uluru leg is remote, unsealed road that needs permits, fuel planning and a look at current road conditions.

## 🗺 The route

<img src="docs/hover.gif" width="800" alt="Pointing at different roads on the map brings up a green road sign with the start, finish, distance and driving time">

| # | Stop | State | Distance | Driving time |
|:---:|---|:---:|---:|---|
| 1 | Perth | WA | 0 km | Time for one more coffee |
| 2 | Wave Rock | WA | 340 km | About 4 hr |
| 3 | Kalgoorlie | WA | 360 km | About 4½ hr |
| 4 | Uluru | NT | 1,460 km | About 30 hr, so pack snacks |
| 5 | Kata Tjuta | NT | 40 km | About 30 min |
| 6 | Kings Canyon | NT | 340 km | About 4 hr |
| 7 | Coober Pedy | SA | 760 km | About 8½ hr |
| 8 | Flinders Ranges | SA | 700 km | About 8½ hr |
| 9 | Adelaide | SA | 460 km | About 5½ hr |
| 10 | Twelve Apostles | VIC | 670 km | About 8½ hr |
| 11 | Loch Ard Gorge | VIC | 4 km | About 5 min, a welcome change |
| 12 | Melbourne | VIC | 280 km | About 4½ hr on the coast road |

**Total: about 5,400 km and 78 hours at the wheel**, or roughly 2,700 rounds of "I spy".

## ✨ Features

- 🗺️ **A true map of Australia**, with the route following the actual roads
- 🪧 **Road signs on hover**, showing where each leg starts, where it ends, how far and how long
- 🖼️ **Photo tiles** that grow when you pick a number on the map
- 🌇 **A sunset in the background** that fades from red dirt to night sky as you scroll
- 🛣️ **A road along the top of the page**, so you always know how far is left
- 📱 **A zoomed-in map for phones**, with smaller photos for patchy outback reception
- ⌨️ **Full keyboard support**, a skip link and a calmer version for people who prefer less motion

## 📸 Screenshots

### Pick a number, open a stop

<img src="docs/tiles.gif" width="800" alt="Choosing Uluru, the Flinders Ranges and the Twelve Apostles on the map, with each photo tile growing to show its details">

| The map | A stop |
|:---:|:---:|
| <img src="docs/sign.jpg" alt="The map with a green road sign reading Kalgoorlie to Uluru, 1,460 km, about 30 hours"> | <img src="docs/uluru.jpg" alt="The Uluru tile open beside the map, with places to stay and eat"> |

<details>
<summary>📱 <b>On a phone</b> (passenger use only, please)</summary>
<br>
<img src="docs/mobile-map.jpg" width="280" alt="The map on a phone, zoomed in on the route, with photo tiles below"> <img src="docs/mobile-stop.jpg" width="280" alt="The Coober Pedy tile open on a phone">
</details>

## 🧳 What's in the car (tech stack)

| Packed | Why |
|---|---|
| **HTML, CSS and vanilla JavaScript** | One file, no frameworks, plenty of boot space |
| **SVG** | Draws the map, with no map service or API key |
| **View Transitions** | Makes the tiles grow smoothly where the browser supports it |
| **Responsive images** | Sends phones a smaller photo |
| **[Overpass](https://fonts.google.com/specimen/Overpass)** | A typeface based on highway signs, because of course |

**Left at home:** React, a build step and any sense of urgency.

## 🚀 Run it locally

```bash
git clone https://github.com/thedalycreative/long-way-east.git
cd long-way-east
open index.html        # macOS
# start index.html     # Windows
# xdg-open index.html  # Linux
```

No installs and no tolls. The fonts need an internet connection, but everything else works offline.

## 📁 Project structure

```text
long-way-east/
├── index.html      # The whole journey, in one file
├── favicon.svg     # A tiny road into a tiny sunset
├── images/         # Each photo in three sizes, plus the share preview
└── docs/           # Screenshots and GIFs for this README
```

## 🛠 Plan your own trip with it

Every stop lives in one list called `STOPS` near the bottom of `index.html`. To make it yours:

1. Edit the name, text and tips for each stop.
2. Set `at` to its longitude and latitude. If two numbers overlap, nudge one with `push`.
3. Add three photos to `images/`, named after the stop's `key`: `broome-480.jpg`, `broome-960.jpg` and `broome-1920.jpg`.
4. In `ROADS`, add the distance (`km`), driving hours (`hr`) and road shape (`d`) for the leg that ends there.

You can link straight to a stop too, such as [`/#uluru`](https://long-way-east.vercel.app/#uluru).

## ❓ FAQ (asked from the back seat)

<details>
<summary><b>Are we there yet?</b></summary>
<br>
No.
</details>

<details>
<summary><b>Wouldn't it be quicker to fly?</b></summary>
<br>
By about thirteen and a half days. That's not the point.
</details>

<details>
<summary><b>Who's choosing the music?</b></summary>
<br>
This is still under negotiation.
</details>

<details>
<summary><b>Is the car ready?</b></summary>
<br>
The website is ready. One thing at a time.
</details>

## 📷 Photo credits

Map outlines come from [Natural Earth](https://www.naturalearthdata.com/). Route data is © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, routed with [OSRM](https://project-osrm.org/).

All photos come from [Wikimedia Commons](https://commons.wikimedia.org) and were resized, compressed and cropped to fit the page. The photos, and the screenshots that show them, stay under their original licences.

| Photo | Photographer | Licence |
|---|---|---|
| [Uluru at sunset](https://commons.wikimedia.org/wiki/File:Ayers_rock_at_sunset_%2847850034062%29.jpg) | scott1346 from Mechanicsville, MD, USA | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) |
| [Perth](https://commons.wikimedia.org/wiki/File:Golden_reflection_at_dusk.jpg) | Hourann Bosci | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) |
| [Wave Rock](https://commons.wikimedia.org/wiki/File:Wave_Rock_Dam,_Hyden,_October_2020_01.jpg) | Calistemon | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Super Pit, Kalgoorlie](https://commons.wikimedia.org/wiki/File:Super_Pit_Gold_Mine,_Kalgoorlie,_WA,_2023,_02.jpg) | Kgbo | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Uluru](https://commons.wikimedia.org/wiki/File:Petermann_Ranges_%28AU%29,_Uluru-Kata_Tjuta_National_Park,_Uluru,_Kuniya_Walk_--_2019_--_3674.jpg) | Dietmar Rabich | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Kata Tjuta](https://commons.wikimedia.org/wiki/File:Lascar_Kata_Tjuta_%28The_Olgas%29_%284563011892%29.jpg) | Jorge Láscar from Australia | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) |
| [Kings Canyon](https://commons.wikimedia.org/wiki/File:Lascar_View_of_Kings_Canyon_from_one_of_its_walls_%28Rim_Walk%29_-_Trees_on_the_gorge,_over_100m_below_%284562376843%29.jpg) | Jorge Láscar from Australia | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) |
| [The Breakaways, Coober Pedy](https://commons.wikimedia.org/wiki/File:Sunset_at_Breakaways.jpg) | Sliverinverted | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Wilpena Pound](https://commons.wikimedia.org/wiki/File:Wilpena_Pound_-_Aerial_View.jpg) | Cathcartw | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Riverbank Bridge, Adelaide](https://commons.wikimedia.org/wiki/File:Adelaide_Riverbank_Pedestrian_Bridge,_Adelaide,_Australia.jpg) | Stu's Images | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Twelve Apostles](https://commons.wikimedia.org/wiki/File:Princetown_%28AU%29,_Port_Campbell_National_Park,_Twelve_Apostles_--_2019_--_0930.jpg) | Dietmar Rabich | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [Loch Ard Gorge](https://commons.wikimedia.org/wiki/File:Loch_Ard_Gorge_on_the_Great_Ocean_Road_%28500904145%29.jpg) | edwin.11 | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) |
| [Melbourne](https://commons.wikimedia.org/wiki/File:Princes_Bridge_and_Melbourne_skyline,_southwest_view_20230219_1.jpg) | DXR | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |

---

<div align="center">

### 👨🏻‍💻 Made by [The Daly Creative](https://thedalycreative.com/)

Web development and coding training in Perth, WA.

**[🌅 Take the trip](https://long-way-east.vercel.app)**

*Please indicate before merging.*

</div>
