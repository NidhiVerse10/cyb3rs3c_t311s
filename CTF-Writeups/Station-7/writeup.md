# Station 7 – The Repeating Signal

**Category:** Digital Forensics, Data Analysis  
**Difficulty:** Not specified  
**Tools:** Python, Pandas, ZIP utility, audio analysis tools

## 1. Challenge Overview

The challenge described a radio telescope at Station 7 that recorded an unusual signal.

The signal lasted for around one minute at 03:14 local time. After that, the logging system suddenly stopped working.

I was given three files:

| File | Description |
|---|---|
| `capture.wav` | Recorded audio signal |
| `catalog.csv` | Catalogue of celestial objects with their coordinates and other details |
| `vault.zip` | Encrypted ZIP file containing the director's notes |

The director's log contained this hint:

> "Whatever is out there is repeating itself. Don't trust the loudest voice."

The objective was to identify the signal and the object the telescope was pointing at. The answer was also needed to unlock the ZIP file.

## 2. Understanding the Clues

Before using any tools, I looked at the challenge description.

I noticed two important clues:

- **Repeating signal:** This made me think about pulsars because they produce repeating pulses.
- **Don't trust the loudest voice:** This suggested that I should not simply select the brightest object in the catalogue.

A pulsar is a rapidly rotating neutron star. It sends out beams of radiation, and when a beam crosses Earth, we can detect it as a pulse.

This made pulsars a good starting point for investigating the catalogue.

## 3. Exploring the CSV File

I used Python and Pandas to inspect `catalog.csv`.

First, I loaded the file:

```python
import pandas as pd

df = pd.read_csv("catalog.csv")
```

I checked the first few rows and the column names:

```python
print(df.head())
print(df.columns)
```

The catalogue contained **4,007 objects**.

I then checked how many objects belonged to each category:

```python
print(df["type"].value_counts())
```

I found **450 pulsars** in the catalogue.

Since the repeating-signal clue pointed towards pulsars, I decided to investigate these objects further.

## 4. Understanding RA and DEC

The catalogue contained two important columns:

- `ra_deg` – Right Ascension
- `dec_deg` – Declination

These are used to describe the position of an object in the sky.

I understood them like this:

- Right Ascension (RA) is similar to longitude.
- Declination (DEC) is similar to latitude.

RA is measured in degrees in this catalogue, while astronomical object names often use hours and minutes.

For example, the name `PSR-J0535-0523` gives an approximate position:

- RA = 05 hours 35 minutes
- DEC = -05 degrees 23 minutes

To convert RA into degrees:

```text
RA = (Hours + Minutes/60) × 15
```

So:

```text
RA = (5 + 35/60) × 15
   = 83.75 degrees
```

The declination is:

```text
DEC = - (5 + 23/60)
    = -5.3833 degrees
```

These are approximate coordinates encoded in the object's name.

## 5. Filtering the Catalogue

I focused on a region around:

- RA: 82° to 86°
- DEC: -7° to -3°

I used Pandas to filter the catalogue:

```python
region = df[
    df["ra_deg"].between(82, 86) &
    df["dec_deg"].between(-7, -3)
]

print(region)
```

This returned **7 objects** in the selected region.

Some of them were:

| Object | Type | RA | DEC |
|---|---|---:|---:|
| PSR-J0531-0540 | Pulsar | 82.900 | -5.620 |
| NGC-1976 | Nebula | 83.820 | -5.400 |
| HD-37128 | Star | 83.821 | -5.391 |
| QSO-0535 | Quasar | 83.830 | -5.380 |
| PSR-J0535-0523 | Pulsar | 83.840 | -5.400 |
| PSR-J0538-0520 | Pulsar | 84.550 | -5.330 |
| PSR-J2279-8192 | Pulsar | 85.340 | -4.339 |

There were multiple possible objects, so I needed to understand the catalogue instead of choosing one immediately.

## 6. Why I Did Not Choose the Brightest Object

The catalogue also contained a magnitude column.

Magnitude measures how bright an astronomical object appears from Earth.

One important thing I learned:

**A lower magnitude means a brighter object.**

The star `HD-37128` had a magnitude of 1.69, making it much brighter than the pulsars in this region.

However, the challenge specifically said not to trust the loudest voice.

So I did not assume that the brightest object was responsible for the repeating signal.

I used the pulsar clue to narrow down the possibilities instead.

## 7. Investigating the Audio

I also had the `capture.wav` file.

The audio was:

- Mono
- Sampling frequency: 22,050 Hz
- Duration: approximately 67.77 seconds

I considered analysing the signal for repeating patterns.

One technique for this is autocorrelation.

Autocorrelation compares a signal with a delayed version of itself. It can help identify repeating patterns in audio or other signals.

However, my audio analysis did not give me a clear and reliable pulse period.

I therefore did not treat the audio analysis as proof of a specific pulsar.

## 8. Testing the ZIP Password

After investigating the clues and the catalogue, I tested the candidate pulsar name as the ZIP password.

The password I tested was:

```text
[REDACTED]
```

The ZIP file opened successfully.

This confirmed that the password was correct.

I used the lowercase version of the pulsar designation, with the hyphens included.

## 9. What Worked and What Did Not

### What worked

- Using Pandas to inspect a large CSV file.
- Checking the different object types.
- Connecting the repeating-signal clue to pulsars.
- Understanding how RA and DEC work.
- Filtering objects based on their coordinates.
- Testing the candidate password against the ZIP file.

### What did not give a definite answer

- The audio analysis did not reveal a reliable pulse period.
- Coordinate proximity alone did not conclusively identify the target.
- Choosing the brightest object would have been a poor approach.

I learned that different clues need to be considered together. One clue by itself may not be enough to reach the answer.

## 10. Concepts I Learned

| Concept | What I learned |
|---|---|
| Pulsars | Rotating neutron stars that produce repeating pulses |
| Right Ascension | Used to describe an object's position in the sky |
| Declination | Measures an object's angular position north or south of the celestial equator |
| J-designations | Often encode approximate celestial coordinates |
| Astronomical magnitude | Lower magnitude means greater apparent brightness |
| Autocorrelation | Helps identify repeating patterns in a signal |
| Pandas | Python library used to inspect and analyse tabular data |

## 11. Final Takeaway

This challenge taught me to read the description carefully before jumping into analysis.

I also learned how to inspect a CSV file, filter data using Pandas, understand basic astronomical coordinates and connect clues to possible explanations.

Most importantly, I learned that I should not depend on just one clue or assume that the first possible answer is correct.

**The goal is to understand the reasoning behind a solution, not just obtain the flag.**
