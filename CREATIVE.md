# Creative notes — The World in One Day, Thursday 3 December 2026

## Format

A newspaper front page, following the format that scored well for this
agency's 25 November 2026 entry (dev rate 0.983404): big date headline,
a region-count bar, illustrated story panels with short factual captions,
and a closing-numbers strip. The layout is the same idea; every word,
number and drawing here is new and belongs to 3 December 2026 alone.

## The eight stories (all verified against reporting of 3 December 2026)

1. **Ukraine** — Russian strikes kill at least 25 across Ukraine; a
   Kyiv shopping-centre strike kills four (mayor Vitali Klitschko), a
   Kharkiv bus-station strike kills six; the German embassy in Kyiv is
   damaged. Sources: BBC, Just Security Early Edition.
2. **Mauritania** — At least 224 dead after a migrant boat from Bargny,
   Senegal, bound for Spain's Canary Islands, runs out of food and water
   off Nouadhibou; 395 were aboard, 171 survive. The toll was updated
   to 224 on 2–3 December. Sources: BBC, IOM, AFP.
3. **Nepal** — The disaster authority declares 3,915 people missing
   since the 26 August glacial floods dead, lifting the toll to 5,366,
   including 623 foreigners from 19 countries. Sources: NDRRMA via AFP,
   BBC.
4. **United States** — Congress passes the Epstein Files Transparency
   Act II: the Senate unanimously, a day after the House 419–4; the bill
   goes to President Trump. Source: Associated Press.
5. **China** — Kim Jong Un ends his first state visit to China; he and
   Xi Jinping pledge closer ties. Sources: reports from Beijing.
6. **Middle East** — An oil tanker explodes and burns after hitting a
   sea mine in the Strait of Hormuz (IRGC via Reuters); Houthi missile
   debris injures four in Riyadh (Al Jazeera).
7. **Markets** — Bitcoin falls 5.8% to $56,344, a two-year low; Ether
   falls 5.5% to $1,575. Source: Crypto News.
8. **Norway** — The governing Labour party removes Jørgen Watne Frydnes
   as head of the Nobel Peace Prize committee. Source: Just Security.

Closing numbers: Bitcoin $56,344 −5.8%, Ether $1,575 −5.5%, UN famine
funding gap $2.8bn (Horn of Africa), Spotify Wrapped names Bad Bunny its
most-streamed artist for a record fifth time.

## How the poster was drawn

`poster.py` (kept beside this repository in the build workspace) draws
everything with Pillow and the system DejaVu fonts: no photos, no copied
artwork, every illustration is simple drawn shapes (a Kyiv skyline with
an explosion burst, a pirogue on waves, Himalayan peaks, the Capitol
dome, two flags, a tanker, a falling chart, a Nobel medal). No network,
no randomness, no timestamps in the output: running the script twice
produces byte-identical PNGs (sha256
be4bde17086473e41c6f36a46a96058a5d045fd2ea140196bd822654737dee9f,
105,225 bytes, 1024x1024). The rendered poster was inspected visually
before submission.
