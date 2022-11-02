# Introduction

The spread of a disease can be measured in multiple ways. One way is to examine the counts of how many people get the disease over time. Another way is to calculate the "speed" of the spread of the disease. The reproduction number is one such measure, and it ranges from 0 to infinity. The meaning of the number is the number of people the disease spreads to for every one person who has the disease. 

If the reproduction number were 2, that means 2 new people contract the disease for every 1 person who already has it. If the reproduction were 1, that means 1 person contracts the disease for every 1 person who already has it. Ideally, the reproduction number would be less than 1. If the reproduction number were 0.5, that means 1 new person contracts the disease for every 2 people who already have it. So it takes more infected people to spread it when the reproduction number is less than 1.

| Reproduction Number | Currently Infected | Newly Infected |
|---------------------|--------------------|----------------|
| 3.0                 | 2                  | 6              |
| 2.0                 | 2                  | 4              |
| 1.0                 | 2                  | 2              |
| 0.5                 | 2                  | 1              |

# Method

The case and death counts are sourced from the [Johns Hopkins COVID-19 Data Repository](https://github.com/CSSEGISandData/COVID-19). Specifically, I aggregated cases within 7 days of each date, and then divided by 7. Thus, this is a 7-day average. 

```
select a.date
  , round(sum(b.new_cases) / 7, 0) as new_cases
from cv.new_state a
left join cv.new_state b
on b.date <= a.date
and b.date >= a.date - 6
group by a.date
order by a.date
```

I used the [epyestim](https://pypi.org/project/epyestim/) package to calculate the reproduction numbers, based on the 7-day average calculated from the cases. Specifically, I used a 14-day smoothing window with a 7-day window size: 

`covid19.r_covid(cases_natl, smoothing_window=14, r_window_size=7)`

For some states, this did not work, so I used a 7-day smoothing window instead: 

`covid19.r_covid(state_cases, smoothing_window=7, r_window_size=7)`

# Results

## National

Note that the deaths are plotted on the right y axis, are always less than cases, and lag behind cases.

![United States New Cases and Deaths](https://github.com/chris-swenson/covid19_repnum/blob/main/national_cases.png)

The reproduction number appears to show the future trend in cases.

![United States Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/us_repnum.png)

## All States

The first chart shows all of the state reproduction numbers on top of each other. The point here is to look for unusual patterns. I call this a "rope" chart, since it looks like a bunch of strands of a rope, with, unfortunately, some of them pulled out. On the 16Apr2022 update, it appears there has been quite drastic changes in some states, causing massive increases in the reproduction number. Keep in mind this may be related to data quality issues. The rope is fraying at the end!

![Reproduction Number in All States: "Rope" Plot](https://github.com/chris-swenson/covid19_repnum/blob/main/state_repnum_rope.png)

Here is the same data, but split into mini charts called sparklines.

On the 02Feb2022 update, Alabama had an unusually large trend a few months back. Similarly, on the 24Mar2022 update, Nebraska had a very large trend recently. I changed the y axis on the rope and sparkline charts to limit the impact of these large values. In the 21May2022, 23Aug2022, and 01Nov2022 updates, the reproduction number could not be calculated for several states, likely due to data issues, like repeating case counts from one day to the next.

![Reproduction Number in All States: Sparklines](https://github.com/chris-swenson/covid19_repnum/blob/main/state_repnum_sparks.png)

## Individual States

Note that there are two y axes: the one on the left for the reproduction number, and the one on the right for new cases. The height of the reproduction number axis is limited to 3.0. The dates are required to start on or after 01Mar2020.

### Alabama
![Alabama Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/alabama_repnum.png)

### Alaska 
![Alaska Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/alaska_repnum.png)

### Arizona
![Arizona Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/arizona_repnum.png)

### Arkansas
![Arkansas Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/arkansas_repnum.png)

### California
![California Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/california_repnum.png)

### Colorado
![Colorado Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/colorado_repnum.png)

### Connecticut
![Connecticut Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/connecticut_repnum.png)

### Delaware
![Delaware Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/delaware_repnum.png)

### District of Columbia
![District of Columbia Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/district_of_columbia_repnum.png)

### Florida
![Florida Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/florida_repnum.png)

### Georgia
![Georgia Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/georgia_repnum.png)

### Hawai'i
![Hawai'i Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/hawaii_repnum.png)

### Idaho
![Idaho Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/idaho_repnum.png)

### Illinois
![Illinois Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/illinois_repnum.png)

### Indiana
![Indiana Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/indiana_repnum.png)

### Iowa
![Iowa Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/iowa_repnum.png)

### Kansas
![Kansas Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/kansas_repnum.png)

### Kentucky
![Kentucky Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/kentucky_repnum.png)

### Louisiana
![Louisiana Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/louisiana_repnum.png)

### Maine
![Maine Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/maine_repnum.png)

### Maryland
![Maryland Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/maryland_repnum.png)

### Massachusetts
![Massachusetts Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/massachusetts_repnum.png)

### Michigan
![Michigan Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/michigan_repnum.png)

### Minnesota
![Minnesota Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/minnesota_repnum.png)

### Mississippi
![Mississippi Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/mississippi_repnum.png)

### Missouri
![Missouri Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/missouri_repnum.png)

### Montana
![Montana Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/montana_repnum.png)

### Nebraska
![Nebraska Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/nebraska_repnum.png)

### Nevada
![Nevada Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/nevada_repnum.png)

### New Hampshire
![New Hampshire Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/new_hampshire_repnum.png)

### New Jersey
![New Jersey Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/new_jersey_repnum.png)

### New Mexico
![New Mexico Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/new_mexico_repnum.png)

### New York
![New York Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/new_york_repnum.png)

### North Carolina
![North Carolina Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/north_carolina_repnum.png)

### North Dakota
![North Dakota Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/north_dakota_repnum.png)

### Ohio
![Ohio Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/ohio_repnum.png)

### Oklahoma
![Oklahoma Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/oklahoma_repnum.png)

### Oregon
![Oregon Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/oregon_repnum.png)

### Pennsylvania
![Pennsylvania Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/pennsylvania_repnum.png)

### Rhode Island
![Rhode Island Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/rhode_island_repnum.png)

### South Carolina
![South Carolina Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/south_carolina_repnum.png)

### South Dakota
![South Dakota Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/south_dakota_repnum.png)

### Tennessee
![Tennessee Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/tennessee_repnum.png)

### Texas
![Texas Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/texas_repnum.png)

### Utah
![Utah Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/utah_repnum.png)

### Vermont
![Vermont Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/vermont_repnum.png)

### Virginia
![Virginia Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/virginia_repnum.png)

### Washington
![Washington Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/washington_repnum.png)

### West Virginia
![West Virginia Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/west_virginia_repnum.png)

### Wisconsin
![Wisconsin Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/wisconsin_repnum.png)

### Wyoming
![Wyoming Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/wyoming_repnum.png)

## County Reproduction Numbers

### Dane County, WI Reproduction Number
![Wisconsin Reproduction Number](https://github.com/chris-swenson/covid19_repnum/blob/main/wisconsin_dane_repnum.png)
