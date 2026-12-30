# Machine Learning for Marketing: City Segmentation using PCA and K-Means

Which U.S. cities should a consumer website target in its next marketing campaign? This project groups 14 metro areas by who lives there, then looks for cities that resemble the strongest markets but have few users for their size.

## Result

**Expand into Los Angeles, Houston and Washington DC.** Their audiences are similar to the strong markets, but their users per adult are 38% to 70% below the group's rate.

![Users per adult in the core metros, with the segment rate and campaign role](images/target_cities.png)

| Priority | Cities |
|---|---|
| Expand | Los Angeles, Houston, Washington DC |
| Defend and grow | Chicago, Dallas, New York, Atlanta, Boston |
| Watch | Miami |
| Separate plan | San Francisco |
| Lower priority | Cleveland, Detroit, Philadelphia, San Antonio |

## Approach

1. **Explore** users by city, in total and per adult
2. **Screen** 33 demographic and survey traits down to 12 with mutual information
3. **Check correlation** between traits and with user numbers
4. **Reduce** the 12 traits to 3 components with PCA (64% of the variance)
5. **Cluster** cities with K-Means, choosing k with elbow and silhouette scores
6. **Test stability** by removing one trait at a time
7. **Profile** each segment and measure the change in website activity
8. **Recommend** target cities

![City segments on the first two principal components](images/city_segments.png)

## Key findings

- Los Angeles ranks 3rd in total users but 9th on users per adult.
- Population density has the strongest link to user numbers (r = 0.71), but it falls to 0.34 without New York and Los Angeles.
- The core group is stable: its cities stay with New York in at least 92% of the stability runs.
- Activity fell 56% between two 10-week periods, so keeping visitors matters as much as attracting them.

## Limitations

- 14 cities is enough to describe patterns, not to predict user numbers or prove cause.
- Segments overlap somewhat (silhouette score 0.37), and small changes in the data can change the number of segments.
- Users are counted by city while population covers the whole metro area, so rates for spread-out metros may be understated.

## Data

The data combines census demographics, a national consumer survey and website analytics. It is private and not included, so the notebook can be read with its saved outputs but not re-run. User numbers are shown as an index, with the highest city at 100.

## Tools

Python, pandas, scikit-learn, seaborn, matplotlib
