---
name: weather-fetcher
description: Instructions for fetching current weather temperature data for Dubai, UAE using Playwright browser automation
user-invocable: false
---

# Weather Fetcher Skill

This skill provides instructions for fetching current weather data using Playwright browser automation.

## Task

Fetch the current temperature for Dubai, UAE in the requested unit (Celsius or Fahrenheit).

## Instructions

1. **Navigate to Open-Meteo API**: Use Playwright to navigate to the Open-Meteo API endpoint for Dubai coordinates.

   For **Celsius**:
   ```
   https://api.open-meteo.com/v1/forecast?latitude=25.2048&longitude=55.2708&current=temperature_2m&temperature_unit=celsius
   ```

   For **Fahrenheit**:
   ```
   https://api.open-meteo.com/v1/forecast?latitude=25.2048&longitude=55.2708&current=temperature_2m&temperature_unit=fahrenheit
   ```

2. **Extract Temperature**: Use `browser_snapshot` to get the page content. The response is JSON containing:
   - Field: `current.temperature_2m`
   - Unit label is in: `current_units.temperature_2m`

3. **Close Browser**: After extracting the data, close the browser using `browser_close`.

4. **Return Result**: Return the temperature value and unit clearly.

## Expected Output

After completing this skill's instructions:
```
Current Dubai Temperature: [X]°[C/F]
Unit: [Celsius/Fahrenheit]
```

## Notes

- Only fetch the temperature, do not perform any transformations or write any files
- Dubai coordinates: latitude 25.2048, longitude 55.2708
- Return the numeric temperature value and unit clearly
- Support both Celsius and Fahrenheit based on the caller's request
