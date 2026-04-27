# Moon_Phase_Calculator_Project

A Python program to compute the Moon's phase, illumination, and age for
any given date using Astropy.

## Features

-   Calculate Moon phase (Full Moon, New Moon, etc.)
-   Compute illumination percentage
-   Determine Moon age
-   Display Moon phase images (optional)
-   Interactive CLI menu

## Requirements

Install dependencies:

pip install astropy numpy pillow matplotlib

## Usage

Run the script:

python script.py

### Options

1.  Get today's moon phase
2.  Get moon phase for specific date (YYYY-MM-DD)
3.  Exit

## images 

Place images in:

img_moon/ new_moon.png waxing_crescent.png first_quarter.png
waxing_gibbous.png full_moon.png waning_gibbous.png third_quarter.png
waning_crescent.png

## How It Works

-   Uses Astropy for Sun and Moon positions
-   Computes phase angle
-   Calculates illumination: (1 + cos(angle)) / 2 \* 100
-   Determines phase name and moon age

## Notes

-   Default location: Greenwich
-   Date format: YYYY-MM-DD

