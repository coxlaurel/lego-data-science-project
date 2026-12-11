## Lego Data Introduction

**Our Data**

The dataset used in this project is [“LEGO Sets, Themes & Minifigures
(1975-2025)”](https://www.kaggle.com/datasets/abdurrahmanhakanacar/lego-sets-themes-and-minifigures-1975-2025/data)
by Abdurrahman Hakan Acar which we found on Kaggle. It is based on
Rebrickable’s catalog of LEGO sets from 1975 to 2025. This open-source
catalog has been maintained over many years by a “volunteer admin team,
with submissions from thousands of Rebrickable members.” Rebrickable is
primarily used to track specific parts, so that given a set of LEGO sets
and parts, it can tell you what other things you can build with the same
parts. Thus, this dataset includes information about the number of
parts, number of minifigures, and number of unique colors. From the
catalog exports, this dataset filters out non-buildable merchandise to
exclude things like backpacks, such that each set has at least one part.

Offical collection procedure on the Kaggle page:
<https://www.kaggle.com/datasets/abdurrahmanhakanacar/lego-sets-themes-and-minifigures-1975-2025>

**Source Credibility, Uncertainty, and Ambiguity**

This data is a census to our knowledge. LEGO has not released an
official count of the number of sets they have released. While there are
other fan-sourced LEGO datasets similar to Rebrickable with varying
number of total sets, they also hold different criteria for what
constitutes a set. So, we are treating our data as if it were a census
and do not perform confidence or prediction intervals on the data in
general.

However, the documentation on Kaggle points out that this dataset has
the limitation that 254 entries do not have counts for the number of
unique colors in each set, which is around 1.3% of sets. In this case,
the number of unique colors is set to zero for these sets. Thus, we have
lower and upper bounds for the number of unique colors, based on the
extreme cases.

Other errors could come from the Rebrickable catalog not fully
representing all LEGO sets from 1970-2025 due to contributions being
made by community volunteers, rather than by LEGO itself.

Additionally, we coded the marketed gender of the set using our judgment
according to the parent theme. There is potential for error in how we
coded the marketed gender, as it was based on our judgement.
Additionally, we coded the parent theme, rather than the theme or set
itself, due to time constraints. Thus, we lose granularity in how sets
are coded.

## Question/Hypotheses

Our guiding question was to look into how LEGO set marketed towards boys
and girls differed considering the factors number parts per set, number
mini-figures per set, number unique colors per set, number of sets, and
how these vary over time.

- Overall hypothesis: Despite increased effort in marketing to girls,
  LEGO still focuses on creating sets for boys.

  - Null hypothesis (H01): LEGO releases same number of boy sets as girl
    sets over time.

  - Alternative hypothesis (HA1): LEGO releases more boy sets than girl
    sets over time.

  - Null hypothesis 2 (H02): LEGO makes boy sets as complex as girl
    sets.

  - Alternative hypothesis (HA2): LEGO makes more boy sets more complex
    than girl sets.

## Importing Data and Libraries

    library(tidyverse)

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

    df_sets <- read_csv("./data/lego_sets_1975_2025.csv")

    ## Rows: 18540 Columns: 10
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (5): set_num, name, theme_name, parent_theme, img_url
    ## dbl (4): year, num_parts, num_minifigs, num_unique_colors
    ## lgl (1): has_minifigs
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    df_marketed_gender <- read_csv(
      "./data/coding_girl_boy_ambiguous.csv",
      col_names = c(
        "parent_theme",
        "unique_parent_theme",
        "marketed_gender"
      )
    )

    ## Rows: 18541 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (3): parent_theme, unique_parent_theme, marketed_gender
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

### Adding `marketed_gender` Column

We went through the parent themes in df\_sets and coded their marketed
gender as girl, boy, or ambiguous, based on online research and our
firsthand experiences. We used our judgement and looked for signs that
are considered stereotypically masculine or feminine, who were in
advertisements for sets associated with the parent theme, and what types
of minifigures were in sets in the parent theme.

    df_sets_gendered <-
      df_marketed_gender %>%
      select(unique_parent_theme, marketed_gender) %>%
      right_join(df_sets, by = join_by(unique_parent_theme == parent_theme)) %>%
      rename(parent_theme = unique_parent_theme)

## EDA and Basic Checks

    nrow(df_sets_gendered)

    ## [1] 18540

    ncol(df_sets_gendered)

    ## [1] 11

    summary(df_sets_gendered)

    ##     parent_theme    marketed_gender       set_num             name      
    ##  Length   :18540   Length   :18540   Length   :18540   Length   :18540  
    ##  N.unique :  144   N.unique :    3   N.unique :18540   N.unique :15812  
    ##  N.blank  :    0   N.blank  :    0   N.blank  :    0   N.blank  :    0  
    ##  Min.nchar:    4   Min.nchar:    3   Min.nchar:    3   Min.nchar:    2  
    ##  Max.nchar:   32   Max.nchar:    9   Max.nchar:   20   Max.nchar:   93  
    ##                                                                         
    ##       year          theme_name      num_parts        num_minifigs    
    ##  Min.   :1975   Length   :18540   Min.   :    1.0   Min.   :  0.000  
    ##  1st Qu.:2002   N.unique :  400   1st Qu.:   19.0   1st Qu.:  0.000  
    ##  Median :2013   N.blank  :    0   Median :   59.0   Median :  0.000  
    ##  Mean   :2010   Min.nchar:    2   Mean   :  228.4   Mean   :  1.263  
    ##  3rd Qu.:2020   Max.nchar:   42   3rd Qu.:  228.0   3rd Qu.:  2.000  
    ##  Max.   :2025                     Max.   :11695.0   Max.   :100.000  
    ##  num_unique_colors has_minifigs         img_url     
    ##  Min.   : 0.000    Mode :logical   Length   :18540  
    ##  1st Qu.: 4.000    FALSE:9602      N.unique :18540  
    ##  Median : 8.000    TRUE :8938      N.blank  :    0  
    ##  Mean   : 9.901                    Min.nchar:   46  
    ##  3rd Qu.:14.000                    Max.nchar:   63  
    ##  Max.   :57.000

**Observations:**

- This dataset has 11 columns and 18540 rows.
  - Each row represents a unqiue LEGO set.
- There is a mix of numeric, character, and boolean column types.
  - The `has_minifigs` is the only boolean column.
  - The `img_url` routes to a corresponding picture of the LEGO set.
- The data is pretty complete in terms of rows having values in all
  columns.
  - `num_unique_colors` is an exception and has a minimum of 0, which
    tells us that there is some missing data in at least one set.

The variables in this dataset that are are described in the table below.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;"><strong>Column</strong></th>
<th style="text-align: left;"><strong>Type</strong></th>
<th style="text-align: left;"><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><code>set_num</code></td>
<td style="text-align: left;">String</td>
<td style="text-align: left;">Unique set identifier (e.g.,
<code>10333-1</code>)</td>
</tr>
<tr>
<td style="text-align: left;"><code>name</code></td>
<td style="text-align: left;">String</td>
<td style="text-align: left;">Official commercial set name</td>
</tr>
<tr>
<td style="text-align: left;"><code>year</code></td>
<td style="text-align: left;">Integer</td>
<td style="text-align: left;">Release year (1975–2025)</td>
</tr>
<tr>
<td style="text-align: left;"><code>theme_name</code></td>
<td style="text-align: left;">String</td>
<td style="text-align: left;">Specific sub-theme name</td>
</tr>
<tr>
<td style="text-align: left;"><code>parent_theme</code></td>
<td style="text-align: left;">String</td>
<td style="text-align: left;">Resolved top-level root theme (e.g.,
<em>Star Wars, Icons, Technic</em>)</td>
</tr>
<tr>
<td style="text-align: left;"><code>num_parts</code></td>
<td style="text-align: left;">Integer</td>
<td style="text-align: left;">Total official piece count</td>
</tr>
<tr>
<td style="text-align: left;"><code>num_minifigs</code></td>
<td style="text-align: left;">Integer</td>
<td style="text-align: left;">Total count of minifigures included in the
set</td>
</tr>
<tr>
<td style="text-align: left;"><code>num_unique_colors</code></td>
<td style="text-align: left;">Integer</td>
<td style="text-align: left;">Count of distinct part colors used
(excluding spare parts)</td>
</tr>
<tr>
<td style="text-align: left;"><code>has_minifigs</code></td>
<td style="text-align: left;">Boolean</td>
<td style="text-align: left;"><code>True</code> if set includes at least
1 minifigure, else <code>False</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>img_url</code></td>
<td style="text-align: left;">String</td>
<td style="text-align: left;">Direct high-resolution box/set image
URL</td>
</tr>
</tbody>
</table>

#### Breakdown of Number of Gendered Sets

    df_sets_gendered %>%
      count(marketed_gender) %>%
      ggplot(aes(marketed_gender, n, fill = marketed_gender)) +
      geom_col() +
      geom_text(aes(x = marketed_gender, y = n, label=n), vjust = -0.3) +
      labs(
        title = "Number of Sets by Marketed Gender"
      ) +
      theme_minimal()

![](report_files/figure-markdown_strict/unnamed-chunk-4-1.png)

*“Number of Sets by Marketed Gender”*

**Observations:**

- Out of all sets categorized by gender in our dataset, ambiguous has
  the highest number of sets. Ambiguous sets almost double boy sets
  which is the second highest group. Girl sets have the least amount of
  total sets and are a sixth of the number of boy sets.

## Analysis

### Number of Sets

    df_sets_gendered %>%
      group_by(year) %>%
      count(marketed_gender) %>%
      ggplot(aes(year, n, color = marketed_gender)) +
      geom_line(linewidth = 1) +
      labs(
        title = "Number of Sets Released Over Years For Marketed Genders"
      ) +
      theme_minimal()

![](report_files/figure-markdown_strict/unnamed-chunk-5-1.png)

*“Number of Sets Released Over Years For Marketed Genders”*

**Observations:**

- LEGO set releases have an overall increasing trend. The release rate
  grew got steeper starting around 2010 compared to previous 30 years.
- There’s a spike around 2002 for sets marketed toward boys and
  ambiguously, but not for sets marketed toward girls.
- There seem like there are years where no sets marketed toward girls
  were released, but this visualization does not show it clearly.

<!-- -->

    df_sets_gendered %>%
      group_by(year) %>%
      count(marketed_gender)

    ## # A tibble: 136 × 3
    ## # Groups:   year [51]
    ##     year marketed_gender     n
    ##    <dbl> <chr>           <int>
    ##  1  1975 ambiguous          37
    ##  2  1975 boy                 3
    ##  3  1976 ambiguous          71
    ##  4  1976 boy                 4
    ##  5  1977 ambiguous         105
    ##  6  1977 boy                 7
    ##  7  1977 girl                3
    ##  8  1978 ambiguous          60
    ##  9  1978 boy                11
    ## 10  1978 girl                5
    ## # ℹ 126 more rows

**Observations:**

- From a closer look into the dataset, there are no sets marketed toward
  girls in 1975-1976, 1981, 1983-1993, and 2009-2011.

### Number of Minifigures

    df_sets_gendered %>%
      ggplot(aes(marketed_gender, num_minifigs, color = marketed_gender)) +
      geom_boxplot() +
      scale_y_log10(trans = "log1p") +
      labs(
        title = "Number of Minifigures Per Set (Log Scale) For Marketed Genders"
      ) +
      theme_minimal()

![](report_files/figure-markdown_strict/unnamed-chunk-7-1.png)

*“Number of Minifigures Per Set For Marketed Genders (Log Scale)”*

**Observations:**

- Ambiguous sets have the lowest average number of minifigures, the
  median is 0! But it also has the set with the most number of
  minifigures.

- Sets marketed toward girls have the same median number of minifigures
  as sets marketed toward boys, but with a narrower distribution.

### Number of Unique Colors

As mentioned above, 1.3% of sets have num\_unique\_colors incorrectly
set to 0, as it’s impossible to have no unique colors when there is at
least 1 part. We quantified this uncertainty by creating high and low
extreme cases, where we assign num\_unique\_colors for these sets to the
maximum and minimum num\_unique\_colors.

    convert_lower <- function(colors) {
      if_else(colors == 0, 1, colors)
    }
    convert_upper <- function(colors, upper) {
      if_else(colors == 0, upper, colors)
    }

    # functions for making upper and lower bounds
    upper <- df_sets_gendered %>%
      pull(num_unique_colors) %>%
      max()

    df_sets_gendered_color_intervals <-
      df_sets_gendered %>%
      mutate(
        lo_colors = convert_lower(num_unique_colors),
        hi_colors = convert_upper(num_unique_colors, upper)
      )

    # apply functions to make new dataframe
    df_sets_gendered_color_intervals_longer <-
      df_sets_gendered_color_intervals %>%
      pivot_longer(
        names_to = "interval",
        values_to = "unique_colors",
        cols = c(num_unique_colors, hi_colors, lo_colors)
      ) %>%
      mutate(
        interval = fct_relevel(interval, "lo_colors", "num_unique_colors", "hi_colors")
      )

    # visualize dataframe
    df_sets_gendered_color_intervals_longer %>%
      ggplot() +
      geom_boxplot(aes(interval, unique_colors, color = marketed_gender)) +
      facet_grid(marketed_gender~.) +
      theme_minimal() +
      scale_y_log10(trans = "log1p") +
      coord_flip() +
      labs(
        title = "Number of Unique Colors Per Set (Log Scale) \nFor Marketed Genders with Bounds"
      )

![](report_files/figure-markdown_strict/unnamed-chunk-8-1.png)

*“Number of Unique Colors Per Set (Log Scale) For Marketed Genders with
Bounds”*

**Observations:**

- Even while considering the extreme cases, sets marketed toward girls
  have more unique colors on average compared to those marketed toward
  boys and those marketed ambiguously.
- There seems to be more variation in the number of unique colors for
  sets marketed ambiguously, compared to those marketed toward girls and
  boys.

### Number of Parts

    df_sets_gendered %>%
      group_by(marketed_gender) %>%
      ggplot(aes(marketed_gender, num_parts, color = marketed_gender)) +
      geom_boxplot() +
      scale_y_log10() +
      labs(
        title = "Number of Parts Per Set For Marketed Genders (Log Scale)"
      ) +
      theme_minimal()

![](report_files/figure-markdown_strict/unnamed-chunk-9-1.png)

*“Number of Parts Per Set For Marketed Genders (Log Scale)”*

**Observations:**

- The ambiguous group has the lowest average number of parts. This
  visualization does not tell us conclusively why this is the case, but
  it may be due to promotional sets, which are meant to be accessible to
  a wide audience. It would make sense for sets designed to be
  accessible to have no clear gender marketing, and to also have few
  parts so people of all skill levels can build them.
- Sets marketed toward boys and girls have a similar median number of
  parts, however, the distribution within the 1st and 3rd quartiles are
  closer to the median for the girl group.

<!-- -->

## Conclusions and Remaining Questions

We investigated the overarching hypothesis “Despite increased effort in
marketing to girls, LEGO still focuses on creating sets for boys.”

- Alternative hypothesis (HA1): LEGO releases more boy sets than girl
  sets over time.

  - Null hypothesis (H01): LEGO releases the same number of boy sets as
    girl sets over time.

- Alternative hypothesis (HA2): LEGO makes boy sets more complex than
  girl sets.

  - Null hypothesis (H02): LEGO makes boy sets as complex as girl sets.

### Conclusions

From our data analysis, we reject the null hypothesis H01 and fail to
reject the null hypothesis H02. Despite girl-marketed sets having more
unique colors, LEGO releases more sets with a wider range of options for
those marketed toward boys than girls; thus, LEGO seems more focused on
sets for boys than girls.From our data analysis, we reject the null
hypothesis H01 and fail to reject the null hypothesis H02. Despite
girl-marketed sets having more unique colors, LEGO releases more sets
with a wider range of options for those marketed toward boys than girls;
thus, LEGO seems more focused on sets for boys than girls.

#### Reject H01

From the visualization “Number of Sets Released Over Years For Marketed
Genders,” we reject the null hypothesis H01 “LEGO releases the same
number of boy sets as girl sets over time.” The graph shows that across
all the years, the number of boy sets released was consistently more
than the number of girl sets released. This difference was further
highlighted in the years 1975, 1976, 1981, 1983-1993, and 2009-2011,
when no sets marketed to girls were released.

**Fail to Reject H02**

We define complexity as a function of the number of parts per set,
number of minifigures per set, and number of unique colors per set. From
the visualization “Number of Parts Per Set For Marketed Genders (Log
Scale),” while boy and girl groups hover around a similar median number
of parts, the girl group has narrower quartiles. This indicates that the
distribution between the 1st and 3rd quartiles is closer to the median
and that LEGO sets marketed towards boys have a wider range of options
when it comes to set size than girls. Additionally, from the
visualization “Average Number of Minifigures Per Set (Log Scale) For
Marketed Genders,” sets marketed toward girls have the same median
number of minifigures as sets marketed toward boys, but with a narrower
distribution. Thus, there are less diverse options for the number of
minifigures available in sets marketed toward girls compared to those
marketed toward boys. Finally, from the visualization “Unique Colors Per
Set (Log Scale) For Marketed Genders with Bounds,” even while
considering the extreme cases, sets marketed toward girls have more
unique colors on average.

Overall, sets marketed toward girls are not clearly less complex.
However, there is a narrower distribution for the number of parts and
minifigures per set, which suggests that there are fewer options for
sets marketed to girls with a number of parts or minifigures far from
the median, and thus fewer diverse options. 

The number of unique colors per set does not suggest that sets marketed
toward girls are less complex. This may be due to stereotypically
feminine color palettes having more variation, and thus more unique
colors.

Addressing our overarching hypothesis, LEGO consistently released more
sets marketed toward boys than girls (HA1). However, LEGO does not
create sets for girls with less complexity than those for boys (H02),
rather, there is greater complexity with the number of unique colors in
sets marketed to girls. Additionally, while the number of minifigures
and parts per set are similar for girl- and boy-marketed sets, the
distribution is marrower for girl-marketed sets. In conclusion, despite
girl-marketed sets having more unique colors, LEGO releases more sets
with a wider range of options for those marketed toward boys than girls;
thus, LEGO seems more focused on sets for boys than girls.

### Remaining Questions

We’re curious how the results would change if we coded the marketed
gender by theme or set, rather than parent theme. It is possible that
there are many more sets marketed toward girls within parent families
that are ambiguous or boy-marketed.

Additionally, we would want to set more clear standards for what is
considered marketed toward boys and girls. The coding was based on two
people’s judgement, so we could also have other people code the same
dataset to see if we have similar results.
