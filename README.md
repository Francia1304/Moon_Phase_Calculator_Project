# Moon Phase Calculator

A Python program that calculates the moon phase, illumination percentage, and moon age for any given date using astronomical algorithms.

## Features

- Calculate moon phase for any date (past, present, or future)
- Get illumination percentage
- Determine moon age (days since last new moon)
- Display phase angle
- Visual representation of the current moon phase
- Interactive command-line interface

## Requirements

Install the required packages:

```bash
pip install astropy numpy pillow matplotlib
```

## Usage

Run the program:

```bash
python moon_phase_calculator.py
```

### Interactive Menu

1. **Get today's moon phase** - Shows current moon information
2. **Get moon phase for specific date** - Enter date in YYYY-MM-DD format
3. **Exit** - Close the program

### Example Output

```
==================================================
MOON PHASE CALCULATOR
==================================================
Date: 2026-04-27
Phase: Waxing Gibbous
Illumination: 78.3%
Phase angle: 112.4°
Moon age: 9.2 days
```

## API Usage (as a module)

```python
from moon_phase_calculator import MoonPhaseCalculator
from datetime import date

# Create calculator instance
calc = MoonPhaseCalculator()

# Get phase for specific date
phase_info = calc.get_moon_phase(date(2026, 4, 27))

print(phase_info['phase_name'])        # e.g., "Waxing Gibbous"
print(phase_info['illumination_percent'])  # 78.3
```

## Important Notes

- Uses Greenwich Observatory as the default location
- Moon phases are based on geometric calculations
- For best accuracy with distant past/future dates, consider using JPL ephemeris
