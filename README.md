# US Bikeshare Data Explorer

An interactive command-line tool that explores bike share trip data from three US cities (Chicago, New York City and Washington). You pick a city and, optionally, a month and a weekday, and the script prints descriptive statistics about when people ride, where they ride, how long they ride and who the riders are.

## Information about how to use your project

### Requirements
- Python 3.8 or newer
- [pandas](https://pandas.pydata.org/) and [NumPy](https://numpy.org/)

```bash
pip install pandas numpy
```

### Data
The city data files (`chicago.csv`, `new_york_city.csv`, `washington.csv`) are **not** part of this repository: they are large and listed in `.gitignore`. Put the files you have next to `bikeshare.py`. Each file has one row per trip with the columns `Start Time`, `End Time`, `Trip Duration`, `Start Station`, `End Station` and `User Type`. Chicago and New York City also have `Gender` and `Birth Year`.

### Run
```bash
python bikeshare.py
```

The script asks three questions:

1. **City**: `chicago`, `new york city` or `washington`
2. **Month**: `all` or `january` … `june`
3. **Day**: `all` or `monday` … `sunday`

Invalid answers are asked again. Afterwards it prints:

- most common month, weekday and start hour
- most common start station, end station and start → end trip
- total and mean trip duration
- counts by user type and gender, and the earliest, most recent and most common birth year

At the end you can restart with `yes`.

### Troubleshooting
- `FileNotFoundError`: the CSV for the chosen city is missing from the project folder.
- `ModuleNotFoundError: No module named 'pandas'`: install the requirements first.

## Files

| File | Purpose |
|---|---|
| `bikeshare.py` | interactive analysis script |
| `README.md` | this documentation |
| `.gitignore` | keeps the `*.csv` data files out of version control |

## Example output

```
Calculating The Most Popular Stations and Trip...

Most commonly used start station: Pershing Square North
Most commonly used end station: Pershing Square North
Most frequent trip: Pershing Square North to W 33 St & 7 Ave
```
(New York City, March, all days)

## Contribution guidelines

Issues and pull requests are welcome. Please create a feature branch, keep commits small and use descriptive commit messages (for example `docs: …`, `refactor: …`).

## Credits

- Project idea and starter code: [Udacity](https://www.udacity.com/) *Introduction to Version Control*
- Data provided by [Motivate International, Inc.](https://www.motivateco.com/)
- [pandas documentation](https://pandas.pydata.org/docs/)

## Date created

Project created on 17 December 2026. This README was created on 17 December 2026.
