# Concepts Learned – Station 7

## 1. What is a Pulsar?

A pulsar is a rapidly rotating neutron star.

It emits beams of radiation from its magnetic poles. As the star rotates, these beams sweep across space. When a beam points towards Earth, we detect a pulse.

This is why pulsars can produce repeating signals.

## 2. Right Ascension (RA)

RA is used to describe the east-west position of an object in the sky.

It is similar to longitude on Earth.

- Usually written in hours, minutes and seconds.
- 24 hours represents 360 degrees.
- 1 hour = 15 degrees.

Conversion:

RA in degrees = (Hours + Minutes/60) × 15

## 3. Declination (DEC)

DEC describes how far north or south an object is from the celestial equator.

It is similar to latitude on Earth.

- Positive values mean north.
- Negative values mean south.
- It ranges from -90° to +90°.

## 4. J-Designations

Astronomical names beginning with `J` often contain approximate coordinates.

Example: `PSR-J0535-0523`

- PSR = Pulsar
- J = Coordinates use the J2000 reference system
- 0535 = Approximate Right Ascension
- -0523 = Approximate Declination

## 5. Astronomical Magnitude

Magnitude describes how bright an object appears.

The scale works in reverse:

- Lower magnitude = Brighter object.
- Higher magnitude = Fainter object.

A difference of 5 magnitudes represents a 100 times difference in brightness.

## 6. Autocorrelation

Autocorrelation is a method used to check whether a signal repeats.

It compares a signal with a delayed version of itself.

If there is a strong repeating pattern at a particular delay, autocorrelation may show a peak at that delay.

It is useful in signal processing, audio analysis and detecting periodic patterns.

## 7. CSV Analysis Using Pandas

Pandas is a Python library used to work with tabular data.

It can help us:
- Read CSV files.
- Inspect columns.
- Count categories.
- Filter rows.
- Sort data.
- Find duplicates.

I used Pandas to inspect and filter the astronomical catalogue in this challenge.
