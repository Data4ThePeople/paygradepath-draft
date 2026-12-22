# PaygradePath (draft)

**Draft: work in progress.** The data is still being reviewed, and the numbers may change.

Live page: https://data4thepeople.github.io/paygradepath-draft/

PaygradePath compares careers on what a person keeps over a working life, after taxes and the cost and time of school. It is written for high school students. It offers three views:

- **Compare two careers:** which job leaves you with more money by age 65, and how old you would be when it pulls ahead.
- **Find the best state for one career:** a list of states, adjusted for cost of living.
- **See the top careers in my state:** a list of jobs, with a limit on years of school if you want one.

## What's in this repo

`index.html` is the whole tool in one file, with its data built in. It is a copy of a build from a private repo, with a draft notice added at the top. It needs no server or install.

## Data sources

- Pay levels: Bureau of Labor Statistics, Occupational Employment and Wage Statistics (OEWS).
- How pay changes with age: Census Bureau, American Community Survey.
- School costs and aid: Department of Education, IPEDS.
- Cost of living: Bureau of Economic Analysis, state price levels.
- City and county income tax: Tax Foundation.

## Method notes

- **Career total:** pay after taxes from age 18 to 65, minus what you pay for school. Money that comes later counts a little less: 3% for each year of waiting. All figures are in May 2025 dollars.
- **Taxes:** federal income tax, Social Security and Medicare, state income tax, and each state's average city and county income tax, for a single person with the standard deduction.
- **School:** tuition, fees and books. The tool asks about grants, help from someone else, loans, and borrowing for room and board.

Most figures in the tool open a card with the source and how the number was made. The rest of the method, and the limits, are under "Notes and disclaimers" in the tool.

## Rebuilding

The build lives in a private repo. This page is replaced with each new build.
