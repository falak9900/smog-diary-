# Smog Diary

A simple web tool that helps people in Islamabad understand the air quality around them and see how it affects their own health.

**Live demo:** https://falak9900.github.io/smog-diary-/

## The problem

Islamabad has a smog season every winter, but most people only see a number and don't know what it means for them. An AQI of 150 matters very differently to a healthy adult, a child with asthma, or a grandparent with a heart condition. There is also no easy way to notice whether bad air days match how you feel.

## What it does

- **Converts a PM2.5 reading into an AQI score** (0 to 500) with a colour-coded level.
- **Gives plain-language advice for your group:** healthy adult, asthma or lung condition, heart condition, child, elderly, or pregnant.
- **Symptom diary:** log cough, headache, sore throat, itchy eyes, shortness of breath or tiredness, plus how bad you felt overall (0 to 5).
- **History chart:** shows AQI as bars and symptom severity as a line for the last 14 entries.
- **Personal insight:** once you have enough entries, it compares how you felt on days above AQI 100 with cleaner days.
- **Export:** copy your data as CSV.
- **Local context:** a link to the live Islamabad reading and a note on smog season.

Your data stays in your own browser. Nothing is sent to any server.

## How the AQI is calculated

The app uses the US EPA PM2.5 breakpoints (24-hour averages). A PM2.5 value is placed in its band and the AQI is worked out by linear interpolation between the band's limits:

| PM2.5 (µg/m³) | AQI | Level |
|---|---|---|
| 0 to 9.0 | 0 to 50 | Good |
| 9.1 to 35.4 | 51 to 100 | Moderate |
| 35.5 to 55.4 | 101 to 150 | Unhealthy for sensitive groups |
| 55.5 to 125.4 | 151 to 200 | Unhealthy |
| 125.5 to 225.4 | 201 to 300 | Very unhealthy |
| 225.5 and above | 301 to 500 | Hazardous |

Formula: `AQI = (AQI_high - AQI_low) / (PM_high - PM_low) * (PM - PM_low) + AQI_low`

## How to run it

It is a single HTML file with no installation needed. Download `index.html` and open it in any browser.

## Limitations

- PM2.5 readings are typed in by the user, since the app does not fetch live data.
- The health advice is general guidance, not medical advice.
- The symptom insight is a simple average and shows correlation, not cause.

## Planned next steps

- Pull live PM2.5 data automatically from an open air quality API.
- Add Urdu language support.
- Collect anonymous results to see local patterns across users.

## How it was made

 The app was built with AI assistance (Claude) and then reviewed and customised by falak.

## Feedback

https://forms.gle/r3YbBm8MaGcQoXXU9
