Practice Rmarkdown
================
Abdullahi Auwalu
2026-12-05

- [Individual-level LEAP results, for five
  children](#individual-level-leap-results-for-five-children)

------------------------------------------------------------------------

### Individual-level LEAP results, for five children

``` r
LEAP %>%
  select(participant.ID, treatment.group, overall.V60.outcome) %>%
  slice_head(n = 5) %>% kable(
    caption = "<small>Figure 1.1: Inidvidual level LEAP results, for five children.<small>"
  )
```

| participant.ID | treatment.group    | overall.V60.outcome |
|:---------------|:-------------------|:--------------------|
| LEAP_100522    | Peanut Consumption | PASS OFC            |
| LEAP_103358    | Peanut Consumption | PASS OFC            |
| LEAP_105069    | Peanut Avoidance   | PASS OFC            |
| LEAP_105328    | Peanut Consumption | PASS OFC            |
| LEAP_106377    | Peanut Avoidance   | PASS OFC            |

<small>Figure 1.1: Inidvidual level LEAP results, for five
children.<small>
