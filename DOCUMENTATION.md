# Mini #12 — Statistics: Correlation & Regression Pack: Full Documentation

I am Muhammad Hashir. I built this project to show that I can measure which business numbers move together, turn that
measurement into a plain prediction, and say clearly where the evidence stops.

All data in this project is SAMPLE / DEMO data. The shop is fictional. The months are fictional. The numbers are fictional. I
do not claim any of it as real client work or real business data. The statistics methods are real, and every result is
computed from the sample file.

## 1. Overview

This is a small, self-contained statistics project. It has one sample CSV file with 24 monthly rows. It has three Python
scripts. It has two output files. There is no database, no dashboard, and no web app.

The fictional shop is "Noor Electronics" in Lahore. The period is January 2024 to December 2025. The same fictional shop
family appears in my Mini #11 Excel pack. Here I use it for a different skill: correlation and regression instead of pivot
tables.

The project answers one question from several sides. Which numbers move with revenue, and which numbers only look as if they
do? I measure three levers a shop owner can pull. The levers are ad spend, footfall, and discount. I also measure one control
pair that should show almost no relationship. That control pair is part of the lesson.

Everything is computed with the Python standard library only. There is no numpy. There is no scipy. There is no pandas. I
wrote Pearson correlation, Spearman rank correlation, ordinary least squares regression, p-values, and residual diagnostics
from first principles. The file `requirements.txt` says this plainly. It lists no packages to install. Python 3.8 or newer is
enough.

The headline results are these. Ad spend and revenue correlate at r = 0.8624. Footfall and revenue correlate at r = 0.8247.
Discount and units sold correlate at r = 0.6108. Discount and footfall, the control pair, correlate at only r = 0.0763.

Two regressions turn two of those correlations into predictions. Revenue on ad spend has a slope of 10.5473. That means every
extra PKR 10,000 of ad spend predicts about PKR 105,473 more revenue in that month. Units sold on discount has a slope of
15.4822. That means each extra percentage point of discount predicts about 15.48 more units sold.

The project is for three kinds of reader. First, a hiring manager who wants to see that I understand statistics, not only
tools. Second, a small shop owner who wants to know what correlation can and cannot tell him. Third, a learner who wants each
formula shown in plain code, with the result saved next to it.

A checks script guards every number. It recomputes the results from the raw CSV with separate formulas. It compares them
against the saved outputs and the README. It runs 75 checks. All 75 pass.

## 2. Business problem

A shop owner spends money on ads every month. He gives discounts every month. People walk through the door every month.
Revenue comes in every month. At the end of two years he has 24 rows of numbers and one hard question. Which of my levers
actually works?

That question is harder than it looks. A busy month can make every number rise at once. A festive month can lift ads,
footfall, and revenue together. Then ads look powerful even if the festival did the work. The opposite also happens. A real
effect can hide inside noise, so a working lever looks useless.

The owner needs four separate answers, not one vague feeling.

First, how strong is the link between ad spend and revenue? If the link is strong, ad budget is a planning tool. If it is
weak, the budget is a guess.

Second, how strong is the link between footfall and revenue? More visitors should mean more sales. But footfall itself may be
driven by ads. Then footfall and revenue can move together without footfall being an independent lever.

Third, do discounts sell more units? Most owners believe yes. The data should say how much, in units per point of discount,
not only yes or no.

Fourth, do discounts bring more people into the shop? This is a different claim from selling more units. A discount can
convert people who are already inside. That is not the same as attracting new visitors. If I only test the pairs I expect to
be strong, I learn nothing about this. So the project includes a control pair, discount against footfall, and reports its
near-zero result as a finding.

There is also a money version of the question. A correlation of 0.8624 does not tell the owner what to budget. He needs
rupees. Regression gives him that sentence. Spend PKR 10,000 more on ads, and the model predicts about PKR 105,473 more
revenue. He can argue with that number. He can plan with it. He cannot plan with r alone.

Finally, the owner needs honesty about proof. These are monthly observations, not an experiment. Nobody randomly assigned ad
spend to months. So the project must not claim that ads caused the revenue. It gives prediction rules and labels them as
such. That discipline is part of the business problem, not decoration.

## 3. What it delivers

The project delivers five things.

First, a plain-English guide. The file is
`outputs/correlation_regression_guide.md`. It is 184 lines. It shows
the totals, the four key correlations, both regressions, a worked prediction, residual diagnostics, the causation warning,
the full correlation matrix, the methods, and the limits. A non-technical reader can read it top to bottom.

Second, a machine-readable summary. The file is
`outputs/summary.json`. It holds every verified number in structured
form. Totals, averages, all ten pairwise correlations, the four key correlations, Spearman rho, both regressions, residual
diagnostics, the implied average price range, and three honesty notes. Another program can read it without parsing prose.

Third, the sample data itself, with a data dictionary. The CSV is
`data/raw/monthly_stats_SAMPLE.csv`. The dictionary is
`data/README.md`. It explains each column, how the relationships
were planted, and the known quirks. Nothing about the data is hidden.

Fourth, three runnable scripts. `src/generate_data.py` rebuilds the sample CSV exactly. `src/analyze.py` recomputes every
number and rewrites both outputs. `src/checks.py` verifies everything with independent formulas. A reader can delete the
outputs, rerun two commands, and get the same files back byte for byte.

Fifth, a README that states the findings and the limits up front. It labels the data SAMPLE in the first lines. It says the
work is never claimed as real client work. It gives the key findings table, the verified numbers, and the run steps.

What it does not deliver is also clear. There is no chart. There is no dashboard. There is no forecast for a future month.
There is no causal claim. There is no profit analysis. The discount result is about units, and the guide warns that units are
not profit. Those gaps are stated in the guide and again in section 12 of this document.

## 4. Data

The data is one CSV file. It has a header row and 24 data rows. Each row is one month. The months run from 2024-01 to
2025-12. They are consecutive, with no gaps and no duplicates.

The file has six columns.

| Column | Meaning |
|---|---|
| `month` | Month in `yyyy-mm` form |
| `ad_spend_pkr` | Advertising spend that month, in PKR, rounded to the nearest PKR 1,000 |
| `footfall` | Visitors through the door that month, a count |
| `avg_discount_pct` | Average discount given that month, in percent, one decimal place |
| `units_sold` | Units sold that month, a count |
| `revenue_pkr` | Revenue that month, in PKR, rounded to the nearest PKR 100 |

Five columns are numeric. The month column is the time key. The analysis sorts rows by month before it computes anything. Row
order in the file is therefore not trusted. Order matters for the Durbin-Watson statistic, so the sort is a correctness step,
not a tidy-up.

The totals over the 24 months are these. Revenue is PKR 124,817,600. Ad spend is PKR 7,034,000. Footfall is 121,657 visitors.
Units sold are 14,649. Discount is a percentage, so it is averaged, never summed. The average discount is 11.81%.

The average month looks like this. Revenue PKR 5,200,733. Ad spend PKR 293,083. Footfall 5,069 visitors. Units sold 610.
Average discount 11.81%.

The ranges show the spread behind those averages. Ad spend runs from PKR 187,000 to PKR 445,000 in a month. Footfall runs
from 3,584 to 7,222 visitors. Discount runs from 5.0% to 17.5%. Units sold run from 423 to
844. Revenue runs from PKR 3,784,000 to PKR 6,837,700.

The data is generated, not collected. The generator uses a fixed seed, 131. Three relationships are planted on purpose, so
the methods have something true to find. Ad spend drives revenue. Footfall shares the same driver as ad spend, so footfall
also moves with revenue. Discount drives units sold. One pair, discount and footfall, is built from independent drivers. That
pair is the near-zero control.

Planting the relationships is the honest way to teach this. With real shop data I could not know the true structure. Here I
know it, because I built it. Then I can show that the statistics recover it. Section 7 gives the exact generation formulas.

One quirk needs stating here. Revenue is not units sold times a fixed price. The implied average realised price, revenue
divided by units, ranges from PKR 6,114.56 to PKR 10,935.00. The mean is PKR 8,633.13. Product mix and discount mix vary
month to month in a real shop, so a varying realised price is realistic. The generator models revenue on its own driver
instead of forcing it to equal units times price. The data dictionary and the guide both say this.

Discounts are clamped to the range 4% to 20% in the generator. The observed range, 5.0% to 17.5%, sits inside that clamp. The
clamp keeps every generated month plausible.

## 5. Architecture/pipeline

The pipeline has three stages. Each stage is one script. Each script does one job. Files pass between stages, so every stage
can be run and inspected on its own.

Stage one is generation. `src/generate_data.py` builds the 24 rows from seed 131 and writes
`data/raw/monthly_stats_SAMPLE.csv`. It asserts three things before it writes. The row count is 24. The
months match the expected list. The revenue total is exactly PKR 124,817,600. If any assert fails, nothing is written and the
error is loud.

Stage two is analysis. `src/analyze.py` reads the CSV. It validates the input first. It needs at least four rows. It rejects
duplicate months. It rejects non-numeric and non-finite values. It rejects a month with zero or negative units sold, because
the implied price would break. Then it sorts by month and computes everything. It writes `outputs/summary.json` and
`outputs/correlation_regression_guide.md`. The guide text is built
from the computed values. Numbers in the guide are formatted from results, not typed by hand.

Stage three is verification. `src/checks.py` reads the CSV, the summary, the guide, and the README. It recomputes the
statistics with its own formulas. It compares. It also reruns the generator and the analyser as subprocesses and compares
file hashes before and after. That proves determinism. The same input gives the same bytes every run.

The flow is a straight line.

    generate_data.py -> monthly_stats_SAMPLE.csv
    monthly_stats_SAMPLE.csv -> analyze.py -> summary.json
                                           -> correlation_regression_guide.md
    CSV + summary + guide + README -> checks.py -> pass count

There is no shared library module. Each script is standalone. The checks script deliberately re-implements the formulas
instead of importing them from the analyser. If both used the same function, a bug in that function would agree with itself
and pass. Separate formulas make the check real. The one exception is small. At the end, the checks script imports the
analyser to test two degenerate cases, a constant column and a perfect fit. Those test error behaviour, not headline numbers.

Paths are resolved from the script location, not from the current working directory. Each script finds the project root as
the parent of its `src` folder. So the commands work from the project root, which is how the README tells the reader to run
them.

Rounding is handled at the output edge. The analysis keeps full float precision while it computes. It rounds only when it
writes the summary and formats the guide. Correlations are stored to four decimal places. Money totals are exact integers.
This keeps small rounding differences out of the maths.

## 6. Database design

There is no database in this project. I want to say that plainly instead of dressing up a CSV as one. There is no SQL. There
is no SQLite file. There is no schema, no table, and no query. The
`.gitignore` file excludes `*.db` files, but no database file exists
or is created.

The single CSV is the data store. Its design is one row per month and one column per measure. The month column is the key. It
is unique across the 24 rows. The analyser enforces that uniqueness and fails if a month repeats.

This flat shape is the right design for the job. The analysis needs whole columns as lists of numbers. Correlation and
regression work on paired columns. A database would add a loading step and give nothing back at 24 rows.

The column types are simple. Month is text in `yyyy-mm` form, which sorts correctly as plain text. Ad spend and revenue are
integer rupees. Footfall and units are integer counts. Discount is a float with one decimal place. The analyser converts the
five numeric columns to floats for the maths. The checks script converts them to integers and floats by column, which also
proves the stored forms are clean.

Two design rules protect the meaning of the numbers. First, discount percent is never totalled. The summary stores totals
only for the four additive columns. A total of percentages would be a meaningless number, so the code does not produce one.
Second, revenue is stored as its own measured column. It is not derived from units and price at read time. The implied price
is computed only as a diagnostic.

If this project grew, the natural next step would be a small table with the same six columns and month as the primary key.
That step is not taken here, and I do not claim it.

## 7. Transformation & analysis logic

This section is the heart of the project. It covers how the sample data is built, then how each statistic is computed.

### How the sample data is generated

The generator draws five independent standard normal values per month from one seeded random stream. The seed is 131. The
draw order is fixed. It is `a`, `d`, `eR`, `eF`, `eU` for every month. Fixed seed plus fixed order makes the file byte-for-
byte reproducible.

The drivers have plain meanings. `a` is the ad-spend driver. `d` is the discount driver. `eR`, `eF`, and
`eU` are noise terms for revenue, footfall, and units.

The formulas are these.

    ad_spend_pkr   = 300,000 + 60,000 * a        (rounded to PKR 1,000)
    footfall       = 5,200 + 900 * (0.94*a + 0.341*eF)
    avg_discount_% = 12 + 3.5 * d                (clamped to 4-20, 1 dp)
    units_sold     = 620 + 90 * (0.60*d + 0.80*eU)
    revenue_pkr    = 5,200,000 + 800,000 * (0.85*a + 0.527*eR)
                                                 (rounded to PKR 100)

Read the loadings and the planted structure is clear. Revenue loads 0.85 on the ad driver. Footfall loads 0.94 on the same ad
driver. So ad spend, footfall, and revenue all move together. Units load 0.60 on the discount driver, so discount and units
move together moderately. Discount and footfall share no driver. Their correlation should land near zero, and it does, at
0.0763.

The noise loadings keep each combined term near unit variance. For revenue, 0.85 squared plus 0.527 squared is about 1. For
footfall, 0.94 squared plus 0.341 squared is about 1. For units, 0.60 squared plus 0.80 squared is exactly 1. That is why the
planted correlations come out close to the loadings.

### Loading and validation

The analyser reads the CSV with the standard `csv` module. It fails with a clear message if there are fewer than four rows.
It fails on a duplicate month. It sorts rows by month. It converts each numeric column to floats. It fails on a non-numeric
value. It fails on a non-finite value, meaning NaN or infinity. It fails if units sold is zero or negative in any month.
These guards mean bad input stops the run instead of producing a quiet wrong answer.

### Pearson correlation

Pearson r is computed for every pair of the five numeric columns. Five columns give ten pairs. The formula is the textbook
one. For each column, subtract its mean from every value. Multiply the paired deviations and sum them. Divide by the square
root of the product of the two sums of squared deviations.

If either column is constant, the denominator is zero. The code raises a clean `ValueError` with the message that correlation
is undefined for a constant column. It does not return a fake zero.

Four pairs are named as the key correlations. They are ad spend with revenue, footfall with revenue, discount with units, and
discount with footfall. The other six pairs are still computed and stored. The full matrix is in the guide and in section 11
here.

### Spearman rank correlation

Spearman rho is computed for one pair only, ad spend with revenue. Each column is replaced by its ranks. Ties share the
average of their positions. Then Pearson r is computed on the two rank lists.

The point is a robustness check. Pearson uses raw values, so one extreme month can pull it. Spearman uses order only, so an
extreme month counts as one step. If the two agree, no single month is driving the result. Here Pearson is 0.8624 and
Spearman is 0.8615. They agree closely.

### Ordinary least squares regression

Two simple regressions are fitted. The first is revenue on ad spend. The second is units sold on average discount. Both use
the same
`ols` function.

The slope is the sum of cross-deviations divided by the sum of squared x deviations. In plain words, covariance of x and y
divided by variance of x. The intercept is the mean of y minus the slope times the mean of x. That makes the fitted line pass
through the point of the two means.

Fitted values and residuals follow. A residual is the actual value minus the fitted value for that month. R-squared is one
minus the residual sum of squares divided by the total sum of squares of y. It is the share of y variation the line explains.

The standard error of the slope is the square root of the residual sum of squares divided by n minus 2, all divided by the
sum of squared x deviations. The t-statistic is the slope divided by its standard error. The p-value is two-sided, from the
normal approximation. It uses the error function, `math.erf`, to get the normal cumulative value. With n = 24 and large
t-values, this is close to the exact t-distribution value. The summary and the guide both label it approximate. I do not
present it as exact.

Two degenerate cases are handled in code. If x is constant, the regression raises a clean error. If the fit is perfect, the
residual sum of squares is zero and the standard error is zero. Then t is set to infinity and p comes out as 0, instead of a
division crash. The checks script tests both behaviours.

### Residual diagnostics

Diagnostics are computed for the revenue regression. The mean residual is about zero, as least squares guarantees. The
residual standard deviation is the square root of the residual sum of squares divided by n minus 2. It reads as the typical
miss of the model in rupees.

The Durbin-Watson statistic sums the squared month-to-month changes in residuals, then divides by the sum of squared
residuals. A value near 2 means no month-to-month pattern in the misses. This is why the rows are sorted by month before
anything is computed.

Each residual is also standardised by dividing by the residual standard deviation. The largest absolute standardised residual
is reported. A value beyond about 3 would flag an outlier month.

The correlation between residuals and fitted values is reported too. Least squares makes it zero by construction. Reporting
it shows the reader that the misses carry no leftover signal.

### Strength labels

The guide labels each key correlation in words. The rule is in code. An absolute r of 0.8 or more is "Very strong". From 0.6
it is "Strong". From 0.4 it is "Moderate". From 0.2 it is "Weak". Below 0.2 it is "Near zero". The sign adds "positive" or
"negative".

One honest note belongs here. By that rule, discount with units at 0.6108 is labelled "Strong positive" in the guide table.
In the README and in the guide's own reading notes, I call 0.6108 moderate. Both wordings appear in the project. The number
is the same. The label boundary is a judgement call, and section 12 records the inconsistency instead of hiding it.

### Guide generation

The guide is generated text. Totals, correlations, slopes, verdicts, and the worked prediction are formatted from computed
values. Two verdict sentences switch on the data. The Durbin-Watson verdict depends on whether the statistic sits between 1.5
and 2.5. The outlier verdict depends on whether the largest standardised residual is within 3. The worked prediction uses the
observed minimum and maximum ad spend, PKR 187,000 and PKR 445,000. It is not based on invented round numbers.

A few teaching sentences inside the guide carry the sample values as fixed text, for example the "how to read an r" examples.
Those are correct for this sample data. If a reader swaps in their own CSV, the tables update but those example sentences
would need editing. Section 12 notes this.

## 8. Outputs

There are two output files. Both live in the `outputs` folder. Both are regenerated by `src/analyze.py`. Both are committed
to the repo so a reader sees results without running anything.

The first output is `outputs/correlation_regression_guide.md`. It is 184 lines of Markdown. Its sections are the data at a
glance, the four correlations that matter, how to read an r, the control pair lesson, regression 1 with a worked prediction,
regression 2 with its profit trap, residual diagnostics, the causation warning with examples, the full correlation matrix,
methods, and limits.

The second output is `outputs/summary.json`. It is 77 lines. Keys are sorted. Numbers are rounded at write time. Its top-
level fields are the pack name, the shop label, the period, the month count, the status label, totals, averages, all
correlations, key correlations, Spearman rho, the two regression objects, the residual diagnostics object, the implied price
object, and three notes.

The status field reads "SAMPLE data, real statistics (stdlib only)". The shop field names Noor Electronics as a fictional
SAMPLE shop. The sample labelling travels inside the data file itself, not only in the README. Anyone who copies the JSON
copies the warning with it.

The regression objects name their dependent and independent variables. The revenue object stores the intercept in PKR, the
slope per PKR, the slope per PKR 10,000 of ad spend, R-squared, the slope standard error, the t-statistic, and the
approximate p-value. The units object stores the same shape in units per percentage point.

There are no chart files. There are no spreadsheet files. There is no PDF. The deliverable is text and JSON. That matches the
skill being shown, which is the statistics and the interpretation.

## 9. Data-quality checks

The checks live in `src/checks.py`. Run them with
`python3 src/checks.py`. The suite runs 75 checks. All 75 pass. The
run prints the pass count only when everything passes. A failure raises an assertion that names the failed check.

The checks fall into groups.

Data checks come first. The CSV has exactly 24 rows. The columns are exact and in order. The months are January 2024 to
December 2025, consecutive, with no gaps. There are no missing or zero numeric values. Money and count columns are positive.
Discounts sit inside the 4% to 20% clamp. The four totals match their known values. The implied average price stays inside a
plausible PKR 6,000 to PKR 12,000 band every month.

Correlation checks recompute the four key values with a sum-based formula. That formula is written separately from the
analyser's deviation-based formula. The checks assert ranges, not only exact values. Ad spend with revenue must sit between
0.80 and 0.90. Footfall with revenue between 0.75 and 0.85. Discount with units between 0.50 and 0.70. The control pair must
be within 0.20 of zero. Ad spend with footfall must be at least 0.90, which proves the shared driver. All ten pairwise
correlations must sit inside minus 1 to
1. Spearman rho must agree with Pearson within 0.05.

Regression checks recompute both fits with normal-equation code. Slopes must sit in sane bands. R-squared must sit in [0, 1]
and near its known value. Each R-squared must equal the square of its pair's r within 0.001, which is the simple-regression
identity. T-statistics must clear their thresholds. P-values must be tiny. The fitted line must pass through the means. The
residual mean must be within 0.000001 of zero. Durbin-Watson must sit between 1.5 and 2.5. No standardised residual may reach
3.

Summary checks compare `summary.json` against the recomputation. Months, period, and totals must match exactly. Key
correlations, Spearman rho, slopes, intercepts, R-squared values, standard errors, and t-statistics must match within small
tolerances. P-values must match within a relative tolerance of 0.1%. The per-PKR-10,000 slope must equal the slope times
10,000. Residual diagnostics and the implied price band must match. The status must contain the word SAMPLE.

Guide checks read the generated guide as text. It must contain all four headline r values at four decimal places. It must
contain the per-PKR-10,000 prediction, the revenue total, both R-squared values, and Spearman rho. The worked predictions
must use the observed ad spend range. The spend gap figure must equal the slope times the observed range. The guide must
state the causation warning. It must label the data SAMPLE. It must call the control pair a finding, not a failure.

Determinism checks rerun the generator and the analyser as subprocesses. The CSV hash must be unchanged after regeneration.
The summary hash must be unchanged after re-analysis. This proves the pipeline reproduces itself exactly.

Label and file checks close the suite. The README must label the data SAMPLE and state it is never claimed as real client
work. The README must contain the four r values, the revenue total, the per-PKR-10,000 prediction, both slopes, both
R-squared values, both t values, Spearman rho, Durbin-Watson, and the other totals. The data dictionary must document all six
columns. The requirements file must state standard- library-only. The LICENSE file must match the proprietary licence text by
SHA-256 hash. The `.gitignore` must exclude `*.db` with no exception line. The guide and summary files must exist.

The last checks are variant proofs. A constant column must raise a clean error in the correlation function. A perfect-fit
regression must return R-squared 1 and p-value 0 without crashing. A floor check asserts at least 72 checks ran, so checks
cannot silently go missing.

I ran the suite as-is before writing this document. It printed "75 checks passed, 0 failed." I hashed the CSV, both outputs,
the README, and the three scripts before and after the run. Every hash was identical. The check run changed nothing.

I also rebuilt the project in a clean copy, outside the project folder. I deleted the CSV and both outputs there. I
regenerated the data, reran the analysis, and reran the checks. All 75 checks passed again. The rebuilt CSV, summary, and
guide hashes matched the project copies exactly.

One count note. The README findings table says 75 checks. The README verified-numbers table says 73 passing. The suite
actually runs 75. The 73 figure is stale text in the README. The checks themselves are correct and complete. Section 12
records this openly.

Adding this DOCUMENTATION.md file does not break any check. The suite counts checks, not files. It has no inventory check
against the README file list. All 75 checks still pass with this document present.

## 10. How to run/reproduce

You need Python 3.8 or newer. There is nothing to install. The project uses the standard library only.

1. Clone the repository and open the project folder:
   `git clone https://github.com/mhkh-stock/mini12-statistics-correlation-regression`
then `cd mini12-statistics-correlation-regression`.
2. Read the deliverable first: `outputs/correlation_regression_guide.md`.
The numbers are already there.
3. Regenerate the sample data and rerun the analysis:
   `python3 src/generate_data.py` then `python3 src/analyze.py`.
This rewrites the CSV, `outputs/summary.json`, and the guide.
4. Verify everything: `python3 src/checks.py`. It should print
"75 checks passed, 0 failed."
5. To practise on your own data, replace
   `data/raw/monthly_stats_SAMPLE.csv` with your file using the same
six columns, then rerun only step 3's analysis command and step 4. Do not rerun the generator. It would overwrite your file
with the sample data.

Two cautions for step 5. The checks assert the sample totals and sample value bands, so they will fail on different data by
design. That failure tells you the suite is pinned to the sample. Also, a few teaching sentences in the generated guide carry
sample values as fixed text. Edit those sentences if you publish results from your own data.

## 11. Results

All results below come from the 24 SAMPLE months. I recomputed the headline figures independently while writing this
document. The totals, the key correlation, and both regression lines matched the saved outputs.

### Totals and averages

| Measure | Total (24 months) | Average month |
|---|---|---|
| Revenue | PKR 124,817,600 | PKR 5,200,733 |
| Ad spend | PKR 7,034,000 | PKR 293,083 |
| Footfall | 121,657 visitors | 5,069 visitors |
| Units sold | 14,649 | 610 |
| Average discount | not totalled | 11.81% |

### The four key correlations

| Pair | Pearson r | Reading |
|---|---|---|
| Ad spend vs revenue | 0.8624 | Very strong positive |
| Footfall vs revenue | 0.8247 | Very strong positive |
| Discount vs units sold | 0.6108 | Positive; discounts went with more units |
| Discount vs footfall (control) | 0.0763 | Near zero; no straight-line link |

The control result is a finding. Discounts lifted units sold but did not lift footfall. In this data the discount converted
people already in the shop. It did not attract new visitors. A weak r that answers a business question is worth more than a
strong r that answers nothing.

### Regression 1: revenue on ad spend

The fitted line is revenue = 2,109,508 + 10.55 x ad spend, with the slope stored precisely as 10.5473 and the intercept as
PKR 2,109,508.02.

Every extra PKR 10,000 of ad spend predicts about PKR 105,473 more revenue that month. R-squared is 0.7437. Ad spend alone
explains about 74.37% of the month-to-month variation in revenue. The other 25.63% is everything else, such as season,
product mix, and luck.

The standard error of the slope is 1.3201. The t-statistic is 7.99. The approximate p-value is 1.33e-15. The slope is far
from zero. In this data the relationship is not noise.

Spearman rho for the same pair is 0.8615. It sits very close to Pearson r at 0.8624. The ranks agree with the raw values. No
single extreme month drives the result.

The worked prediction uses the observed ad spend range. At the highest observed spend, PKR 445,000, predicted revenue is
about PKR 6,803,037. At the lowest, PKR 187,000, predicted revenue is about PKR 4,081,845. The PKR 258,000 spend gap predicts
a PKR 2,721,192 revenue gap.

The intercept needs care. It is the model's revenue at zero ad spend. Zero is outside the observed range of PKR 187,000 to
PKR 445,000. The intercept is an extrapolation, not a promise.

### Regression 2: units sold on discount

The fitted line is units = 427.6 + 15.48 x average discount percent, with the slope stored precisely as 15.4822 and the
intercept as 427.56 units.

Each extra percentage point of discount predicts about 15.48 more units sold. A five-point deeper discount, for example from
10% to 15%, predicts about 77 extra units. R-squared is 0.3731. Discount explains about 37.31% of the variation in units
sold. The rest is footfall, season, product mix, and noise.

The standard error of the slope is 4.2787. The t-statistic is 3.62. The approximate p-value is 0.000296. The discount effect
on units is statistically solid in this data.

The trap matters as much as the slope. A discount cuts the price on every unit, including units that would have sold anyway.
This regression proves a volume effect. It does not prove a profit effect. Any real discount decision needs a margin check
beside it.

### Residual diagnostics

For the revenue regression, the mean residual is about PKR 0. The residual standard deviation is PKR 418,085.54. A typical
month misses the prediction by about that much. Against average monthly revenue of PKR 5,200,733, that is a usable model, not
a perfect one.

The Durbin-Watson statistic is 1.8017. It sits near 2. There is no obvious month-to-month pattern in the misses. The largest
absolute standardised residual is 1.827. No month is an extreme outlier. The correlation between residuals and fitted values
is about 0, as least squares guarantees.

### Full correlation matrix

All ten pairwise correlations are below. The diagonal is 1.0000 by definition.

|  | ad_spend | footfall | discount | units | revenue |
|---|---|---|---|---|---|
| ad_spend | 1.0000 | 0.9684 | 0.1121 | 0.4116 | 0.8624 |
| footfall |  | 1.0000 | 0.0763 | 0.3197 | 0.8247 |
| discount |  |  | 1.0000 | 0.6108 | 0.1714 |
| units |  |  |  | 1.0000 | 0.3395 |
| revenue |  |  |  |  | 1.0000 |

One number in this matrix explains the structure. Ad spend and footfall correlate at 0.9684. Ads and footfall move together
almost in lockstep. That is why footfall also correlates strongly with revenue. The three strong relationships share one
driver. Reading any single r as "the" cause misses that structure.

Two weaker values are also worth naming. Discount and revenue correlate at only 0.1714, even though discount lifts units.
Units and revenue correlate at 0.3395. Because revenue is not units times a fixed price in this data, selling more units does
not map tightly onto earning more rupees. That gap is exactly why the profit trap warning exists.

### What the results do not say

r is not a percent. The value 0.8624 does not mean ads caused 86% of revenue. The percent version is R-squared, 0.7437, and
even that means explained variation, not caused by.

No result here proves causation. A festive month could raise ads and revenue together. Revenue could partly fund the ads, so
the arrow could run both ways. Proof would need an experiment, such as spending more in some matched months and holding
steady in others. This project shows observational evidence and labels it as such.

## 12. Limitations & honest notes

The data is SAMPLE data. Noor Electronics is fictional. The months and numbers are invented. The relationships are planted by
a seeded generator so the techniques can be taught and checked against a known structure. The methods are real. The business
is not. Nothing here is real client work.

The sample is small. There are 24 months. Every r and every slope has a wide margin of error at this size. One unusual month
can move the numbers. The results should not be presented as precise business facts.

The study is observational, not experimental. No causal claim is made anywhere in the project. The regressions are prediction
rules inside the observed ranges. They are not proof that changing a lever will change the outcome by the slope amount.

The p-values are approximate. They use the normal approximation to the t-distribution through `math.erf`. They are not exact
t-table values. With t-statistics of 7.99 and 3.62, the approximation does not change any conclusion. It is still labelled
approximate in the summary, the guide, and the README.

Only simple regression is used. Each model has one independent variable. Ad spend, footfall, and discount are not modelled
together. Because ad spend and footfall correlate at 0.9684, a multiple regression would face a collinearity problem. This
project names that shared-driver structure instead of fitting a model that would hide it. A multiple-regression version is
future work, not a hidden feature.

There is no seasonality analysis. The months span two full years, but no month-of-year effect is estimated. There is no trend
term. There is no lag analysis, such as ads this month against revenue next month. Durbin- Watson checks residual
autocorrelation only.

There is no profit or margin data. The discount result is about units. It cannot support a pricing recommendation on its own.

Revenue is not units times a fixed price. The implied average realised price ranges from PKR 6,114.56 to PKR 10,935.00, with
a mean of PKR 8,633.13. I state this rather than hiding it. A reader who divides revenue by units will find the same spread.

The strength label for r = 0.6108 is inconsistent across the project. The generated guide table calls it "Strong positive",
because the code labels 0.6 and above as strong. The README and the guide's reading notes call it moderate. The number is
correct in both places. The word differs. I am recording it here for a future review pass instead of quietly rewriting either
file now.

The README check count is inconsistent in the same small way. The file list says 75 checks. The verified- numbers table says
73 passing. The suite runs 75 checks and all pass. The 73 figure is stale. The floor check inside the suite asserts at least
72, which is why the stale text never caused a failure.

A few teaching sentences in the generated guide carry sample values as fixed text. The "how to read an r" examples name
0.8624, 0.8247, 0.6108, and 0.0763 directly. They are correct for the sample data. If the CSV is replaced with other data,
the tables and verdicts update, but those example sentences do not. Anyone reusing the analyser on new data should edit them.

The checks suite is pinned to the sample. It asserts exact totals and value bands. On different data it fails by design. That
is correct for a verification suite, but it means the suite is not a general data- quality tool for a reader's own file.

There are no charts. A scatter plot would help a reader see the relationships. This pack shows the skill through code,
tables, and words. Visualisation is covered in other projects in this series.

The generator asserts the revenue total exactly. If someone changes the seed or a loading, generation fails loudly until the
assert is updated. That is deliberate. It stops silent drift in the sample. It also means the generator is a sample builder,
not a general simulation tool.

## 13. File structure

The project root holds the README, this documentation, the licence, the requirements note, and three folders.

    mini12-statistics-correlation-regression/
    ├── README.md
    ├── DOCUMENTATION.md
    ├── LICENSE
    ├── requirements.txt
    ├── .gitignore
    ├── data/
    │   ├── README.md
    │   └── raw/
    │       └── monthly_stats_SAMPLE.csv
    ├── src/
    │   ├── generate_data.py
    │   ├── analyze.py
    │   └── checks.py
    └── outputs/
        ├── correlation_regression_guide.md
        └── summary.json

What each file does:

- `README.md` — the front page. Findings, verified numbers, run
steps, traps, and limits. 133 lines.
- `DOCUMENTATION.md` — this file. The full explanation of the
project.
- `LICENSE` — the proprietary licence text. The checks suite pins
it by SHA-256 hash.
- `requirements.txt` — states that there are no third-party
dependencies. Standard library only, Python 3.8 or newer.
- `.gitignore` — excludes database files, Python caches, virtual
environments, and environment files.
- `data/README.md` — the data dictionary. Column meanings, how the
relationships were planted, known quirks, and verified totals. 52 lines.
- `data/raw/monthly_stats_SAMPLE.csv` — the 24 SAMPLE months plus a
header row. Six columns. The only data file.
- `src/generate_data.py` — rebuilds the sample CSV from seed 131.
Asserts row count, months, and the revenue total before writing. 91 lines.
- `src/analyze.py` — validates the CSV, computes all correlations,
Spearman rho, both regressions, and residual diagnostics, then writes both outputs. 473 lines.
- `src/checks.py` — the 75-check verification suite. Independent
recomputation, output comparison, determinism hashes, label checks, and degenerate-input variant proofs. 332 lines.
- `outputs/correlation_regression_guide.md` — the plain-English
deliverable. 184 lines.
- `outputs/summary.json` — every verified number in machine-readable
form, with the SAMPLE status label inside the file. 77 lines.

There are no other folders. There is no SQL folder, no DAX folder, and no Power BI file in this project. Those skills live in
other projects in this series. This one is Python statistics only.

I am Muhammad Hashir. This project shows that I can measure a relationship, convert it into a budgeting sentence, check my
own work with independent formulas, and state the limits without being asked. The shop is fictional. The discipline is the
point.
