---
conversion_metadata:
  converted_at: "2026-11-18T13:48:13Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Hyndman & Koehler, 2006.pdf"
  source_pdf_sha256: "5f991b53ffe499a834bca3f1f95ca8148a0fc30e96af9eb0ab80cc01b19894fa"
  page_count: 10
  markdown_char_count: 92914
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

International Journal of Forecasting 22 (2006) 679 – 688

www.elsevier.com/locate/ijforecast

Another look at measures of forecast accuracy

Rob J. Hyndman a,*, Anne B. Koehler b,1

a Department of Econometrics and Business Statistics, Monash University, VIC 3800, Australia
b Department of Decision Sciences and Management Information Systems, Miami University, Oxford, Ohio 45056, USA

Abstract

We discuss and compare measures of accuracy of univariate time series forecasts. The methods used in the M-competition as
well as the M3-competition, and many of the measures recommended by previous authors on this topic, are found to be
degenerate in commonly occurring situations. Instead, we propose that the mean absolute scaled error become the standard
measure for comparing forecast accuracy across multiple time series.
D 2006 International Institute of Forecasters. Published by Elsevier B.V. All rights reserved.

Keywords: Forecast accuracy; Forecast evaluation; Forecast error measures; M-competition; Mean absolute scaled error

1. Introduction

Many measures of forecast accuracy have been
proposed in the past, and several authors have made
recommendations about what should be used when
comparing the accuracy of forecast methods applied
to univariate time series data. It is our contention that
many of
forecast
these proposed measures of
accuracy are not generally applicable, can be infinite
or undefined, and can produce misleading results.
We provide our own recommendations of what
should be used in empirical comparisons. In partic-
ular, we do not recommend the use of any of the

* Corresponding author. Tel.: +61 3 9905 2358.

E-mail addresses: Rob.Hyndman@buseco.monash.edu

(R.J. Hyndman), koehleab@muohio.edu (A.B. Koehler).

1 Tel.: +1 513 529 4826.

measures that were used in the M-competition or the
M3-competition.

To demonstrate the inadequacy of many measures
of forecast accuracy, we provide three examples of
real data in Fig. 1. These show series N0472 from
the M3-competition,2 monthly log stock returns for
the Walt Disney Corporation, and monthly sales of a
lubricant product sold in large containers. Note that
the Disney return series and the lubricant sales series
both include exact zero observations, and the Disney
series contains negative values. Suppose that we are
interested in comparing the forecast accuracy of four
simple methods: (1) the historical mean using data up
to the most recent observation; (2) the bnaı¨veQ or
random-walk method based on the most
recent
observation; (3) simple exponential smoothing and

2 Data downloaded from http://www.forecasters.org/data/

m3comp/m3comp.htm.

0169-2070/$ - see front matter D 2006 International Institute of Forecasters. Published by Elsevier B.V. All rights reserved.
doi:10.1016/j.ijforecast.2006.03.001

---

<!-- PAGE 2 -->

680

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

(a) M3 series 472

0
0
0
9

0
0
0
7

0
0
0
5

0
1

0

0
2

0
1

8

6

4

2

0

n
r
u
t
e
r

e
g
a
t
n
e
c
r
e
P

l

d
o
s

s
t
i
n
U

1960

1965

1970

1975

1980

1985

1990

1995

(b) Disney monthly log return

Year

1990

1992

1994

1996

1998

2000

Year

(c) Sales of lubricant

0

5

10

15

20

25

30

35

Month

Fig. 1. Example (a): Series 472 from the M3-competition. Example (b): ten years of monthly log stock returns for the Walt Disney Corporation,
1990–1999. Data source: Tsay (2002, chapter 1). Example (c): three years of monthly sales of a lubricant product sold in large containers. Data
source: dProduct CT in Makridakis et al. (1998, chapter 1). The vertical dashed lines indicate the end of the data used for fitting and the start of
the bhold-outQ set used for out-of-sample forecasting.

(4) Holt’s method. We do not suggest that these are
the best methods for these data, but
they are all
simple methods that are widely applied. We compare
the in-sample performance of the methods (based on
one-step-ahead forecasts) and the out-of-sample
performance (based on forecasting the data in the
hold-out period using only information from the
fitting period).

Tables 1–3 show some forecast error measures for
these methods applied to the example data. The
acronyms are defined below and we explicitly define
the measures in Sections 2 and 3. The relative

measures are all computed relative to a naı¨ve (random
walk) method.

In these tables, we have included measures that
have been previously recommended for use in

MAPE
MdAPE
sMAPE
sMdAPE
MdRAE
GMRAE
MASE

Mean Absolute Percentage Error
Median Absolute Percentage Error
Symmetric Mean Absolute Percentage Error
Symmetric Median Absolute Percentage Error
Median Relative Absolute Error
Geometric Mean Relative Absolute Error
Mean Absolute Scaled Error

---

<!-- PAGE 3 -->

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

681

Table 1
Forecast error measures for M3 series N0472

Example A

MAPE
MdAPE
sMAPE
sMdAPE
MdRAE
GMRAE
MASE

Mean

In

14.09
17.44
0.16
0.19
6.50

l

7.88

Out

25.57
26.13
0.29
0.30
4.61
l
17.23

Table 2
Forecast error measures for Disney stocks

Example B

MAPE
MdAPE
sMAPE
sMdAPE
MdRAE
GMRAE
MASE

Mean

In

l
101.61
(cid:2)0.80
0.91
0.71
0.66
0.72

Out

96.56
96.92
(cid:2)2.04
0.35
0.82
1.06
1.01

Random walk

In

2.01
1.61
0.02
0.02
Undefined
Undefined
1.00

Out

5.00
5.71
0.05
0.06
Undefined
Undefined
3.42

SES

In

2.08
1.86
0.02
0.02
1.02
l
1.04

Out

5.03
5.74
0.05
0.06
1.01
l
3.44

Holt

In

1.31
1.04
0.01
0.01
0.50
l
0.66

Random walk

In

l
159.25
l

0.66
1.00
1.00
1.00

Out

125.90
119.19
(cid:2)3.03
0.22
1.00
1.00
1.06

SES

In

l
97.06
(cid:2)1.10
1.01
0.63
0.62
0.70

Out

102.32
98.63
(cid:2)0.57
0.43
0.88
1.01
1.02

Holt

In

l
98.70
(cid:2)0.80
0.91
0.64
0.60
0.70

Out

3.94
4.20
0.04
0.04
0.80
l
2.69

Out

113.90
97.91
(cid:2)1.12
0.48
0.94
1.10
1.04

comparing forecast accuracy across many series. Most
textbooks recommend the use of the MAPE (e.g.,
Hanke & Reitsch, 1995, p.120, and Bowerman,
O’Connell, & Koehler, 2004, p.18) and it was the
primary measure in the M-competition (Makridakis et
al., 1982). In contrast, Makridakis, Wheelwright, and
Hyndman (1998, p. 45) warn against the use of the
MAPE in some circumstances, including those en-
countered in these examples. Armstrong and Collopy
(1992) recommended the use of GMRAE, MdRAE
and MdAPE. Fildes (1992) also recommended the use

of MdAPE and GMRAE (although he described the
latter as the relative geometric root mean square error
or GRMSE). The MdRAE, sMAPE and sMdAPE
were used in the M3-competition (Makridakis &
Hibon, 2000).

The M-competition and M3-competition also used
rankings amongst competing methods. We do not
include those here as they are dependent on the
number of methods being considered. They also give
no indication of
the forecast errors.
Similarly, both competitions included measures based

the size of

Table 3
Forecast error measures for lubricant sales

Example C

Mean

Random walk

MAPE
MdAPE
SMAPE
SMdAPE
MdRAE
GMRAE
MASE

In

l
l
1.73
2.00
0.95
l
0.86

Out

l
l
1.47
2.00
l
l
0.44

In

Undefined
Undefined
Undefined
Undefined
Undefined
Undefined
1.00

Out

Undefined
Undefined
Undefined
Undefined
Undefined
Undefined
0.20

SES

In

l
l
1.64
2.00
0.89
l
0.81

Out

l
l
1.46
2.00
l
l
0.43

Holt

In

l
l
1.66
2.00
0.93
l
0.78

Out

l
l
1.65
2.00
l
l
0.27

---

<!-- PAGE 4 -->

682

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

on the percentage of times one method was better than
a benchmark method. Again, such measures are not
included here as they do not indicate the size of the
errors.

To our knowledge,

the MASE has not been
proposed before. We consider it the best available
measure of forecast accuracy and we argue for it in
Section 3.

Note that there are many infinite values occurring
in Tables 1–3 due to division by zero. Division by
numbers close to zero also results in very large
numbers. The undefined values arise due to the
division of zero by zero. Some of these are due to
computations of
the form Y t / ( Y t (cid:2) Y t (cid:2)1) where
Yt(cid:2)1 = Yt = 0, and others are due to computations of
the form ( Yt (cid:2) Yt(cid:2)1) / ( Yt (cid:2) Yt(cid:2)1) where Yt = Yt(cid:2)1. In
the latter case, it is algebraically possible to cancel the
numerator and denominator, although numerical
results will be undefined. Also note that the sMAPE
can take negative values although it is meant to be an
babsolute percentage errorQ.

Note that with random walk forecasts,

the in-
sample results for MASE and all results for MdRAE
and GMRAE are 1 by definition, as they involve
comparison with naı¨ve forecasts. However, some of
the values for MdRAE and GMRAE are undefined as
explained above.

Of the measures in Tables 1–3, only the MASE
can be used for these series due to the occurrence of
infinite and undefined values. These three series are
not degenerate or unusual—intermittent demand data
often contain zeros and many time series of interest
to forecasters contain negative observations. The
cause of the problems with M3 series N0472 is the
occurrence of consecutive observations which take
the same value, something that very often occurs with
real data.

2. A critical survey of accuracy measures

Let Yt denote the observation at time t and Ft
denote the forecast of Yt. Then define the forecast
error et = Yt (cid:2) Ft. The forecasts may be computed
from a common base time, and be of varying forecast
horizons. Thus, we may compute out-of-sample
forecasts Fn+1,. . ., Fn+m based on data from times
t = 1,. . ., n. Alternatively, the forecasts may be from

varying base times, and be of a consistent forecast
horizon. That is, we may compute forecasts F1+h,. . .,
Fm+h where each Fj+h is based on data from times
t = 1,. . ., j. The in-sample forecasts in the examples
above were based on the second scenario with h = 1. A
third scenario arises when we wish to compare the
accuracy of methods across many series at a single
forecast horizon. Then we compute a single Fn+h
based on data from times t = 1,. . ., n for each of m
different series.

We do not distinguish these scenarios in this paper.
Rather, we simply look at ways of summarizing
forecast accuracy assuming that we have m forecasts
and that we observe the data at each forecast period.
We use the notation mean(xt) to denote the sample
mean of {xt} over the period of interest (or over the
series of interest). Analogously, we use median(xt) for
the sample median and gmean(xt) for the geometric mean.

2.1. Scale-dependent measures

There are some commonly used accuracy measures
whose scale depends on the scale of the data. These
are useful when comparing different methods applied
to the same set of data, but should not be used, for
example, when comparing across data sets that have
different scales. Nevertheless, the MSE was used by
Makridakis et al. (1982), in the M-competition. This
inappropriate use of the MSE was widely criticized
(e.g., Armstrong & Collopy, 1992; Chatfield, 1988).
The most commonly used scale-dependent meas-
ures are based on the absolute error or squared errors:

(cid:2) (cid:3)
Mean Square Error ðMSEÞ ¼ mean e2
t
p

Root Mean Square Error ðRMSEÞ ¼

ﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃMSE

Mean Absolute Error ðMAEÞ ¼ mean jetj
Þ

ð

Median Absolute Error ðMdAEÞ ¼ median jetj

ð

Þ:

Often, the RMSE is preferred to the MSE as it is on
the same scale as the data. Historically, the RMSE and
MSE have been popular,
largely because of their
theoretical relevance in statistical modelling. Howev-
er, they are more sensitive to outliers than MAE or
MdAE, which has led some authors (e.g., Armstrong,
2001) to recommend against
their use in forecast
accuracy evaluation.

---

<!-- PAGE 5 -->

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

683

2.2. Measures based on percentage errors

Symmetric Median Absolute Percentage Error ðsMdAPEÞ

The percentage error is given by pt = 100et / Yt.
Percentage errors have the advantage of being scale-
independent, and so are frequently used to compare
forecast performance across different data sets. The
most commonly used measures are:

Mean Absolute Percentage Error ðMAPEÞ

¼ mean jptj
Þ

ð

Median Absolute Percentage Error ðMdAPEÞ

¼ median jptj

ð

Þ

Root Mean Square Percentage Error ðRMSPEÞ

q

ﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ
(cid:3)
(cid:2)
mean p2
t

¼

Root Median Square Percentage Error ðRMdSPEÞ

q

ﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ
(cid:3)
median p2
t

(cid:2)

¼

These measures have the disadvantage of being
infinite or undefined if Yt = 0 for any t in the period of
interest, and having an extremely skewed distribution
when any value of Yt is close to zero. This means, for
example, that the MAPE is often substantially larger
than the MdAPE. Where the data involves small
counts (which is common with intermittent demand
data; see Gardner, 1990) it is impossible to use these
measures as zero values of Yt occur
frequently.
Excessively large (or infinite) MAPEs were avoided
in the M3-competition by only including data that
were positive (Makridakis & Hibon, 2000, p.462).
However, this is an artificial solution that is impos-
sible to apply in practical situations.

A further disadvantage of methods based on percent-
age errors is that they assume a meaningful zero. For
example, they make no sense when measuring forecast
error for temperatures on the Fahrenheit or Celsius scales.
The MAPE and MdAPE also have the disadvan-
tage that they put a heavier penalty on positive errors
than on negative errors. This observation led to the
use of the so-called bsymmetricQ measures (Makrida-
kis, 1993) defined by

¼ median 200jYt (cid:2) Ftj= Yt þ Ft

ð

ð

Þ

Þ

The problems arising from small values of Yt may
be less severe for sMAPE and sMdAPE. However,
even there if Yt is close to zero, Ft is also likely to be
close to zero. Thus, the measure still involves division
by a number close to zero.

As was seen in the examples in Section 1, sMAPE
and sMdAPE can take negative values. It would seem
more natural to define them with absolute values in
the denominator, and so avoid this problem, but this is
not what is usually done. Further, these measures are
not as bsymmetricQ as their name suggests. For the
same value of Yt, the value of 2|Yt (cid:2) Ft| / ( Yt + Ft) has
a heavier penalty when forecasts are low compared to
when forecasts are high. See Goodwin and Lawton
(1999) and Koehler (2001) for further discussion on
this point.

Some authors (e.g., Swanson, Tayman, & Barr,
2000) have noted that measures based on percentage
errors are often highly skewed, and therefore trans-
formations (such as logarithms) can make them more
stable. See Coleman and Swanson (2004) for further
discussion.

2.3. Measures based on relative errors

An alternative way of scaling is to divide each
error by the error obtained using another standard
method of forecasting. Let rt = et / et* denote the
relative error, where et* is the forecast error obtained
from the benchmark method. Usually, the benchmark
method is the random walk where Ft is equal to the
last observation; this is what was used in the examples
in Section 1.

Then we can define:

Mean Relative Absolute Error ðMRAEÞ ¼ mean jrtj

ð

Þ

Median Relative Absolute Error ðMdRAEÞ

¼ median jrtj
Þ

ð

Symmetric Mean Absolute Percentage Error ðsMAPEÞ

Geometric Mean Relative Absoluate Error ðGMRAEÞ

¼ mean 200jYt (cid:2) Ftj= Yt þ Ft

ð

ð

Þ

Þ

¼ gmean jrtj

ð

Þ

---

<!-- PAGE 6 -->

684

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

and so on. Armstrong and Collopy (1992) recom-
mended the use of relative absolute errors, especially
the GMRAE and MdRAE. Fildes (1992) also prefers
the GMRAE although he expresses it in an equivalent
(but more complex) form as the square root of the
geometric mean of squared relative errors. This
equivalence does not seem to have been noticed by
any of the discussants in the commentary by Ahlburg
et al. (1992).

A serious deficiency of relative error measures is
that et* can be small. In fact, rt has infinite variance
because et* has positive probability density at 0. One
common special case is when et and et* are normally
distributed, in which case rt has a Cauchy distribution.
Armstrong and Collopy (1992) recommend the use
of bwinsorizingQ to trim extreme values. This will
avoid the difficulties associated with small values of
et*, but adds some complexity to the calculation and a
level of arbitrariness as the amount of trimming must
be specified.

2.4. Relative measures

Rather than use relative errors, one can use relative
measures. For example, let MAEb denote the MAE
from the benchmark method. Then, a relative MAE is
given by

RelMAE ¼ MAE=MAEb:

Similar measures can be defined using RMSEs,
MdAEs, MAPEs, etc. Note that Armstrong and
Collopy refer to the relative MAE as CumRAE.

When the benchmark method is a random walk,
and the forecasts are all one-step forecasts, the relative
RMSE is Theil’s U statistic (Theil, 1966, chapter 2),
sometimes called U2. In fact, Theil’s definition is
ambiguous and the relative RMSPE with the random
walk as a benchmark method is also sometimes called
Theil’s U statistic (e.g., in Makridakis et al., 1998).

Thompson’s (1990) LMR measure is simply
log(RelMSE). While this has some nice statistical
properties,
is not so easily interpreted which is
possibly why it has not been widely used.

it

The random walk or bnaı¨veQ method (where Ft is
equal to the last observation) is the most common
benchmark method for such calculations, although
another frequently used possibility is the mean method
(where Ft is equal to the mean of all observations). For

seasonal data, the bnaı¨ve2Q method is sometimes used
for comparison; this gives forecasts based on the last
observation adjusted for seasonality using classical
decomposition (Makridakis et al., 1998).

An advantage of these methods is their interpret-
ability. For example, relative MAE measures the im-
provement possible from the proposed forecast method
relative to the benchmark forecast method. When
RelMAE b 1, the proposed method is better than the
benchmark method, and when RelMAE N 1, the pro-
posed method is worse than the benchmark method.

However, they require several forecasts on the same
series to enable a MAE (or MSE) to be computed. One
common situation where it is not possible to use such
measures is where one is measuring the out-of-sample
forecast accuracy at a single forecast horizon across
multiple series. It makes no sense to compute the MAE
across series (due to their different scales).

A related approach is to use the percentage of
forecasts for which a given method is more accurate
than the random walk. This is often known as
bPercent BetterQ and can be expressed as

PB MAE
ð
PB MSE
ð

Þ ¼ 100mean I MAEbMAEb
ð
f
Þ ¼ 100mean I MSEbMSEb
ð
g
f

Þ

g
Þ

:

However,

these give no indication about

the
amount of improvement possible. Thus, it is possible
to have one method that performs very slightly better
than the benchmark method for 99 series but much
worse on 1 series, thus giving it a PB score of 99 even
though the benchmark method is preferable.

3. Scaled errors

Relative measures and measures based on relative
errors both try to remove the scale of the data by
comparing the forecasts with those obtained from some
benchmark forecast method, usually the naı¨ve method.
However, they both have problems. Relative errors
have a statistical distribution with undefined mean and
infinite variance. Relative measures can only be
computed when there are several forecasts on the same
series, and so cannot be used to measure out-of-sample
forecast accuracy at a single forecast horizon.

We propose a new but related idea that is suitable
for all three scenarios described earlier, by scaling the
error based on the in-sample MAE from the naı¨ve

---

<!-- PAGE 7 -->

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

685

(random walk) forecast method. Thus, a scaled error is
defined as

qt ¼

1
n(cid:2)1

n
X

i¼2

et

jYi (cid:2) Yi(cid:2)1j

which is clearly independent of the scale of the data.
A scaled error is less than one if it arises from a better
forecast
than the average one-step naı¨ve forecast
computed in-sample. Conversely, it is greater than
one if the forecast is worse than the average one-step
naı¨ve forecast computed in-sample.

The Mean Absolute Scaled Error is simply

MASE ¼ mean jqtj

ð

Þ:

Related measures such as Root Mean Squared
Scaled Error (RMSSE) and Median Absolute Scaled

Error (MdASE) can be defined analogously. Billah,
King, Snyder, and Koehler (2006) used a similar error
measure when they computed the absolute value of the
forecast error as a percentage of the in-sample standard
deviation. However, this approach has the disadvan-
tage that the denominator grows with the sample size
for non-stationary series containing a unit root. Scaling
by the in-sample naı¨ve MAE only assumes that series
has no more than one unit root, which is almost always
true for real data.

When MASE b 1, the proposed method gives, on
average, smaller errors than the one-step errors
from the naı¨ve method. If multi-step forecasts are
being computed, it is possible to scale by the in-
sample MAE computed from multi-step naı¨ve
forecasts.

Annual data

Quarterly data

Theta
Robust-Trend
ForecastPro
HKSG

Theta
Robust-Trend
ForecastPro
HKSG

E
S
A
M

4

3

2

1

1

2

3

4

5

6

1

2

3

4

5

6

7

8

Forecast horizon

Monthly data

Theta
Robust-Trend
ForecastPro
HKSG

Forecast horizon

Other data

Theta
Robust-Trend
ForecastPro
HKSG

E
S
A
M

4

3

2

1

E
S
A
M

E
S
A
M

4

3

2

1

4

3

2

1

5

10

15

1

2

3

4

5

6

7

8

Forecast horizon

Forecast horizon

Fig. 2. Mean absolute scaled errors at different forecast horizons for four forecasting methods applied to the M3-competition data.

---

<!-- PAGE 8 -->

686

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

We propose that measures based on scaled errors
should become the standard approach in comparing
forecast accuracy across series on different scales. They
have a meaningful scale, are widely applicable, and are
not subject to the degeneracy problems seen in the
examples in Section 1. The only circumstance under
which these measures would be infinite or undefined
is when all historical observations are equal.

Of these measures, we prefer MASE as it is less
sensitive to outliers and more easily interpreted than
RMSSE, and less variable on small samples than
MdASE. If the RMSSE is used, it may be preferable
to use the in-sample RMSE from the naı¨ve method in
the denominator of qt.

in which case some other

In some circumstances an asymmetric loss function
may be preferred (see, e.g., Lawrence & O’Connor,
2005),
(asymmetric)
function of the scaled errors may be appropriate.
Diebold (2001) gives some examples of suitable
asymmetric functions.

4. Application to M3-competition data

We demonstrate the use of MASE using the M3-
competition data (Makridakis & Hibon, 2000). Fig. 2
shows the MASE at each forecast horizon for four
forecasting methods applied to the M3-competition
data. The errors have been scaled by the one-step in-
sample forecast errors from the naı¨ve method, and then
averaged across all series. So a value of 2 indicates that
the out-of-sample forecast errors are, on average, about
twice as large as the in-sample one-step forecast errors
from the naı¨ve method. Because the scaling is based on
one-step forecasts,
the scaled errors for multi-step
forecasts are typically larger than one. The methods
Theta, Robust-Trend and ForecastPro were part of the
M3-competition, and are described in Makridakis and
Hibon (2000). The HKSG method uses the state space
modelling approach of Hyndman, Koehler, Snyder, and
Grose (2002), but only including the additive models.
Table 4 gives the MASE for each of the M3
methods along with the HKSG method. Here, the
absolute scaled errors have been averaged across all
out-of-sample forecast horizons used in the M3
competition, and then averaged across all series. The
best performing method in each category is highlight-
ed with its MASE in bold.

Table 4
Mean absolute scaled error for the M3-forecasting competition

Yearly Quarterly Monthly Other All

2.81
Theta
2.81
Theta-sm
2.63
Robust-Trend
2.88
Comb SHD
2.77
ForecastX
3.03
ForecastPro
3.03
Dampen
3.06
HKSG
2.72
RBF
3.16
BJ automatic
2.94
Flores/Pearce1
3.18
Holt
3.48
ARARMA
3.00
SmartFcs
3.02
PP-autocast
3.58
Pegels
3.02
Flores/Pearce2
Autobox3
3.18
Automatic ANN 3.06
3.18
Winter
3.17
SES
3.68
Autobox1
3.17
Naı¨ve2
2.75
Autobox2

1.97
2.00
2.15
2.05
2.22
2.35
2.10
2.29
2.19
2.21
2.23
2.40
2.29
2.39
2.12
2.30
2.41
2.45
2.35
2.37
2.27
2.61
2.28
2.20

2.08
2.09
2.14
2.12
2.20
2.04
2.18
2.15
2.27
2.21
2.31
2.15
2.07
2.23
2.44
2.13
2.27
2.23
2.34
2.43
2.44
2.20
2.50
3.39

1.95
1.95
1.92
2.09
1.97
1.96
2.08
1.86
2.70
2.30
2.27
2.04
2.05
2.08
2.09
1.85
2.34
2.01
2.13
2.04
3.14
2.12
3.13
1.90

2.20
2.22
2.23
2.26
2.31
2.33
2.34
2.36
2.37
2.42
2.42
2.43
2.43
2.43
2.46
2.47
2.47
2.47
2.49
2.55
2.59
2.62
2.62
2.87

All methods were participants in the M3-competition except for
HKSG which is based on the method of Hyndman et al. (2002).

Comparing Table 4 with the results of the original
M3 analysis (Makridakis & Hibon, 2000) shows that
MASE does not substantially affect the main con-
clusions about the best-performing methods. In par-
ticular, as with the original M3 analysis, the Theta
method (Assimakopoulos & Nikolopoulos, 2000) does
very well. Hyndman and Billah (2003) demonstrated
that this method is equivalent to simple exponential
smoothing (SES) with drift where the drift is half the
value of the slope of a linear regression fitted to the
data. Thus, it provides a form of shrinkage which
limits the ability of the model to produce anything
wildly inaccurate.

5. Conclusion

Despite two decades of papers on measures of
forecast error, we believe that some fundamental
problems have been overlooked. In particular,
the
measures used in the M-competition and the M3-
competition, and the measures recommended by other

---

<!-- PAGE 9 -->

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

687

authors, all have problems—they can give infinite or
undefined values in commonly occurring situations.

We propose that scaled errors become the standard
measure for forecast accuracy, where the forecast error
is scaled by the in-sample mean absolute error
obtained using the naı¨ve forecasting method. This is
widely applicable, and is always defined and finite
except in the irrelevant case where all historical data
are equal. This new measure is also easily interpret-
able: values of MASE greater than one indicate that
the forecasts are worse, on average, than in-sample
one-step forecasts from the naı¨ve method.

Of course, there will be situations where some of
the existing measures may still be preferred. For
example, if all series are on the same scale, then the
is simpler to
MAE may be preferred because it
explain. If all data are positive and much greater than
zero, the MAPE may still be preferred for reasons of
simplicity. However,
in situations where there are
very different scales including data which are close
to zero or negative, we suggest the MASE is the best
available measure of forecast accuracy.

Acknowledgments

We thank Michelle Hibon for kindly providing the
forecasts submitted to the M3-competition, and two
anonymous referees for providing some thoughtful
comments.

References

Ahlburg, D. A., Chatfield, C., Taylor, S. J., Thompson, P. A.,
(1992). A
International Journal of

Winkler, R. L., & Murphy, A. H., et al.
commentary on error measures.
Forecasting, 8, 99 – 111.

Armstrong, J. S. (2001). Evaluating forecasting methods, Chapter
14. In J. S. Armstrong (Ed.), Principles of
forecasting: A
handbook for researchers and practitioners. Norwell, MA7
Kluwer Academic Publishers.
Armstrong, J. S., & Collopy, F.

(1992). Error measures for
generalizing about forecasting methods: Empirical comparisons.
International Journal of Forecasting, 8, 69 – 80.

Assimakopoulos, V., & Nikolopoulos, K. (2000). The theta model:
A decomposition approach to forecasting. International Journal
of Forecasting, 16, 521 – 530.

Billah, B., King, M. L., Snyder, R. D., & Koehler, A. B. (2006).
Exponential smoothing model selection for forecasting. Inter-
national Journal of Forecasting, 22, 239 – 247.

Bowerman, B. L., O’Connell, R. T., & Koehler, A. B. (2004).
Forecasting, time series and regression: An applied approach.
Belmont, CA7 Thomson Brooks/Cole.

Chatfield, C. (1988). Apples, oranges and mean square error.

International Journal of Forecasting, 4, 515 – 518.

Coleman, C. D., & Swanson, D. A. (2004). On MAPE-R as
a measure of estimation and forecast accuracy. Working
paper. Center for Population Studies, University of Missis-
sippi. Accessed 18 May 2005. http://www.olemiss.edu/depts/
population_studies/WorkingPapers.html.

Diebold, F. X. (2001). Elements of forecasting (2nd ed.). Cincinnati,

Ohio7 South-Western.

Fildes, R. (1992). The evaluation of extrapolative forecasting
methods. International Journal of Forecasting, 8, 81 – 98.
Gardner, E. (1990). Evaluating forecast performance in an inventory

control system. Management Science, 36, 490 – 499.

Goodwin, P., & Lawton, R. (1999). On the asymmetry of the
symmetric MAPE. International Journal of Forecasting, 14,
405 – 408.

Hanke, J. E., & Reitsch, A. G. (1995). Business forecasting

(5th ed.). Englewood Cliffs, NJ7 Prentice-Hall.

Hyndman, R. J., & Billah, B. (2003). Unmasking the Theta
Method. International Journal of Forecasting, 19, 287 – 290.
Hyndman, R. J., Koehler, A. B., Snyder, R. D., & Grose, S. (2002).
A state space framework for automatic forecasting using
exponential smoothing methods.
International Journal of
Forecasting, 18(3), 439 – 454.

Koehler, A. B. (2001). The asymmetry of the sAPE measure and
other comments on the M3-competition. International Journal
of Forecasting, 17, 537 – 584.

Lawrence, M., & O’Connor, M. (2005). Judgmental forecasting in
International Journal of

loss functions.

the presence of
Forecasting, 21, 3 – 14.

Makridakis, S.

(1993). Accuracy measures: Theoretical and
practical concerns. International Journal of Forecasting, 9,
527 – 529.

Makridakis, S., Anderson, A., Carbone, R., Fildes, R., Hibon, M., &
Lewandowski, R., et al. (1982). The accuracy of extrapolation
(time series) methods: Results of a forecasting competition.
Journal of Forecasting, 1, 111 – 153.

Makridakis, S., & Hibon, M. (2000). The M3-competition: Results,
conclusions and implications. International Journal of Fore-
casting, 16, 451 – 476.

Makridakis, S., Wheelwright, S., & Hyndman, R. J.

(1998).
Forecasting: Methods and applications (3rd ed.). New York7
John Wiley and Sons.

Swanson, D. A., Tayman, J., & Barr, C. F. (2000). A note on the
measurement of accuracy for subnational demographic esti-
mates. Demography, 2, 193 – 201.

Theil, H. (1966). Applied economic forecasting. Chicago, IL7 Rand

McNally.

Thompson, P. A. (1990). An MSE statistic for comparing forecast
accuracy across series. International Journal of Forecasting, 6,
219 – 227.

Tsay, R. S. (2002). Analysis of financial time series. New York7

John Wiley and Sons.

---

<!-- PAGE 10 -->

688

R.J. Hyndman, A.B. Koehler / International Journal of Forecasting 22 (2006) 679–688

Rob J. Hyndman is a Professor of Statistics in the Department of
Econometrics and Business Statistics at Monash University,
Australia. He has published extensively in leading statistical and
forecasting journals, and is Editor-in-Chief of the International
Journal of Forecasting. He is also co-author of the well-known text
on business forecasting, Forecasting: methods and applications
(Makridakis, Wheelwright & Hyndman, 3rd ed., 1998, Wiley).

Anne B. Koehler is a professor of decision sciences and the
Panuska Professor of Business Administration at Miami University,
Ohio. Professor Koehler has numerous publications, many of which
are on forecasting models for seasonal time series and exponential
smoothing methods. She is co-author of the fourth edition of
Forecasting, time series, and regression: an applied approach,
published by Duxbury in 2005.

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

InternationalJournalofForecasting22(2006)679–688
www.elsevier.com/locate/ijforecast
|     | Another | look | at measures    |     | of forecast |         | accuracy |     |     |
| --- | ------- | ---- | -------------- | --- | ----------- | ------- | -------- | --- | --- |
|     |         | Rob  | J. Hyndmana,*, |     | Anne B.     | Koehler | b,1      |     |     |
a DepartmentofEconometricsandBusinessStatistics,MonashUniversity,VIC3800,Australia
bDepartmentofDecisionSciencesandManagementInformationSystems,MiamiUniversity,Oxford,Ohio45056,USA
Abstract
Wediscussandcomparemeasuresofaccuracyofunivariatetimeseriesforecasts.ThemethodsusedintheM-competitionas
well as the M3-competition, and many of the measures recommended by previous authors on this topic, are found to be
degenerate in commonly occurring situations. Instead, we propose that the mean absolute scaled error become the standard
| measure for comparing | forecast | accuracy | across multiple | timeseries. |     |     |     |     |     |
| --------------------- | -------- | -------- | --------------- | ----------- | --- | --- | --- | --- | --- |
D2006International Institute ofForecasters. Published byElsevier B.V.All rightsreserved.
Keywords:Forecastaccuracy;Forecastevaluation;Forecasterrormeasures;M-competition;Meanabsolutescalederror
1. Introduction measures that were used in the M-competition or the
M3-competition.
Many measures of forecast accuracy have been To demonstrate the inadequacy of many measures
proposed in the past, and several authors have made of forecast accuracy, we provide three examples of
recommendations about what should be used when real data in Fig. 1. These show series N0472 from
comparing the accuracy of forecast methods applied the M3-competition,2 monthly log stock returns for
to univariate time series data. It is our contention that the Walt Disney Corporation, and monthly sales of a
many of these proposed measures of forecast lubricant product sold in large containers. Note that
accuracy are not generally applicable, can be infinite the Disney return series and the lubricant sales series
or undefined, and can produce misleading results. both include exact zero observations, and the Disney
We provide our own recommendations of what series contains negative values. Suppose that we are
should be used in empirical comparisons. In partic- interested in comparing the forecast accuracy of four
ular, we do not recommend the use of any of the simplemethods:(1)thehistoricalmeanusingdataup
bna¨ıveQ
|     |     |     |     |     | to the most  | recent | observation;       | (2) the     | or     |
| --- | --- | --- | --- | --- | ------------ | ------ | ------------------ | ----------- | ------ |
|     |     |     |     |     | random-walk  | method | based              | on the most | recent |
|     |     |     |     |     | observation; | (3)    | simple exponential | smoothing   | and    |
* Correspondingauthor.Tel.:+61399052358.
| E-mailaddresses: | Rob.Hyndman@buseco.monash.edu |     |     |     |     |     |     |     |     |
| ---------------- | ----------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
2
(R.J.Hyndman),koehleab@muohio.edu(A.B.Koehler). Data downloaded from http://www.forecasters.org/data/
1
| Tel.:+15135294826. |     |     |     |     | m3comp/m3comp.htm. |     |     |     |     |
| ------------------ | --- | --- | --- | --- | ------------------ | --- | --- | --- | --- |
0169-2070/$-seefrontmatterD2006InternationalInstituteofForecasters.PublishedbyElsevierB.V.Allrightsreserved.
doi:10.1016/j.ijforecast.2006.03.001

680 R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688
(a) M3 series 472
0009
0007
0005
|     |     | 1960 | 1965 |     | 1970 | 1975 | 1980 | 1985 |     | 1990 | 1995 |
| --- | --- | ---- | ---- | --- | ---- | ---- | ---- | ---- | --- | ---- | ---- |
Year
(b) Disney monthly log return
nruter egatnecreP
01
0
02
|     | 1990 |     |     | 1992 |     | 1994 | 1996 |     | 1998 |     | 2000 |
| --- | ---- | --- | --- | ---- | --- | ---- | ---- | --- | ---- | --- | ---- |
Year
(c) Sales of lubricant
01
dlos stinU 8
6
4
2
0
|     | 0   |     | 5   | 10  |     | 15  | 20  | 25  |     | 30  | 35  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Month
Fig.1.Example(a):Series472fromtheM3-competition.Example(b):tenyearsofmonthlylogstockreturnsfortheWaltDisneyCorporation,
1990–1999.Datasource:Tsay(2002,chapter1).Example(c):threeyearsofmonthlysalesofalubricantproductsoldinlargecontainers.Data
source:dProductCTinMakridakisetal.(1998,chapter1).Theverticaldashedlinesindicatetheendofthedatausedforfittingandthestartof
thebhold-outQsetusedforout-of-sampleforecasting.
(4) Holt’s method. We do not suggest that these are measuresareallcomputedrelativetoana¨ıve(random
| the best | methods | for | these | data, but | they | are all | walk) method. |     |     |     |     |
| -------- | ------- | --- | ----- | --------- | ---- | ------- | ------------- | --- | --- | --- | --- |
simple methods that are widely applied. We compare In these tables, we have included measures that
the in-sample performance of the methods (based on have been previously recommended for use in
| one-step-ahead |        | forecasts) | and         | the         | out-of-sample |        |       |                               |     |     |     |
| -------------- | ------ | ---------- | ----------- | ----------- | ------------- | ------ | ----- | ----------------------------- | --- | --- | --- |
| performance    |        | (based on  | forecasting | the         | data          | in the |       |                               |     |     |     |
|                |        |            |             |             |               |        | MAPE  | MeanAbsolutePercentageError   |     |     |     |
| hold-out       | period | using      | only        | information | from          | the    |       |                               |     |     |     |
|                |        |            |             |             |               |        | MdAPE | MedianAbsolutePercentageError |     |     |     |
fitting period).
|     |     |     |     |     |     |     | sMAPE | SymmetricMeanAbsolutePercentageError |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ----- | ------------------------------------ | --- | --- | --- |
Tables 1–3 show some forecast error measures for sMdAPE SymmetricMedianAbsolutePercentageError
these methods applied to the example data. The MdRAE MedianRelativeAbsoluteError
acronyms are defined below and we explicitly define GMRAE GeometricMeanRelativeAbsoluteError
|              |     |             |     |        |     |          | MASE | MeanAbsoluteScaledError |     |     |     |
| ------------ | --- | ----------- | --- | ------ | --- | -------- | ---- | ----------------------- | --- | --- | --- |
| the measures |     | in Sections | 2   | and 3. | The | relative |      |                         |     |     |     |

R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688 681
Table1
ForecasterrormeasuresforM3seriesN0472
| ExampleA | Mean  |       | Randomwalk |           | SES  |      | Holt |      |
| -------- | ----- | ----- | ---------- | --------- | ---- | ---- | ---- | ---- |
|          | In    | Out   | In         | Out       | In   | Out  | In   | Out  |
| MAPE     | 14.09 | 25.57 | 2.01       | 5.00      | 2.08 | 5.03 | 1.31 | 3.94 |
| MdAPE    | 17.44 | 26.13 | 1.61       | 5.71      | 1.86 | 5.74 | 1.04 | 4.20 |
| sMAPE    | 0.16  | 0.29  | 0.02       | 0.05      | 0.02 | 0.05 | 0.01 | 0.04 |
| sMdAPE   | 0.19  | 0.30  | 0.02       | 0.06      | 0.02 | 0.06 | 0.01 | 0.04 |
| MdRAE    | 6.50  | 4.61  | Undefined  | Undefined | 1.02 | 1.01 | 0.50 | 0.80 |
|          | l     | l     |            |           | l    | l    | l    | l    |
| GMRAE    |       |       | Undefined  | Undefined |      |      |      |      |
| MASE     | 7.88  | 17.23 | 1.00       | 3.42      | 1.04 | 3.44 | 0.66 | 2.69 |
Table2
ForecasterrormeasuresforDisneystocks
| ExampleB | Mean   |       | Randomwalk |        | SES   |        | Holt  |        |
| -------- | ------ | ----- | ---------- | ------ | ----- | ------ | ----- | ------ |
|          | In     | Out   | In         | Out    | In    | Out    | In    | Out    |
| MAPE     | l      | 96.56 | l          | 125.90 | l     | 102.32 | l     | 113.90 |
| MdAPE    | 101.61 | 96.92 | 159.25     | 119.19 | 97.06 | 98.63  | 98.70 | 97.91  |
sMAPE (cid:2)0.80 (cid:2)2.04 l (cid:2)3.03 (cid:2)1.10 (cid:2)0.57 (cid:2)0.80 (cid:2)1.12
| sMdAPE | 0.91 | 0.35 | 0.66 | 0.22 | 1.01 | 0.43 | 0.91 | 0.48 |
| ------ | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| MdRAE  | 0.71 | 0.82 | 1.00 | 1.00 | 0.63 | 0.88 | 0.64 | 0.94 |
| GMRAE  | 0.66 | 1.06 | 1.00 | 1.00 | 0.62 | 1.01 | 0.60 | 1.10 |
| MASE   | 0.72 | 1.01 | 1.00 | 1.06 | 0.70 | 1.02 | 0.70 | 1.04 |
comparingforecastaccuracyacrossmanyseries.Most of MdAPE and GMRAE (although he described the
textbooks recommend the use of the MAPE (e.g., latter as therelative geometricroot mean square error
Hanke & Reitsch, 1995, p.120, and Bowerman, or GRMSE). The MdRAE, sMAPE and sMdAPE
O’Connell, & Koehler, 2004, p.18) and it was the were used in the M3-competition (Makridakis &
| primarymeasureintheM-competition(Makridakiset |     |     |     | Hibon, | 2000). |     |     |     |
| --------------------------------------------- | --- | --- | --- | ------ | ------ | --- | --- | --- |
al., 1982). In contrast, Makridakis, Wheelwright, and The M-competition and M3-competition also used
Hyndman (1998, p. 45) warn against the use of the rankings amongst competing methods. We do not
MAPE in some circumstances, including those en- include those here as they are dependent on the
countered in these examples. Armstrong and Collopy number of methods being considered. They also give
(1992) recommended the use of GMRAE, MdRAE no indication of the size of the forecast errors.
andMdAPE.Fildes(1992)alsorecommendedtheuse Similarly,bothcompetitionsincludedmeasuresbased
Table3
Forecasterrormeasuresforlubricantsales
| ExampleC | Mean |      | Randomwalk |           | SES  |      | Holt |      |
| -------- | ---- | ---- | ---------- | --------- | ---- | ---- | ---- | ---- |
|          | In   | Out  | In         | Out       | In   | Out  | In   | Out  |
| MAPE     | l    | l    | Undefined  | Undefined | l    | l    | l    | l    |
| MdAPE    | l    | l    | Undefined  | Undefined | l    | l    | l    | l    |
| SMAPE    | 1.73 | 1.47 | Undefined  | Undefined | 1.64 | 1.46 | 1.66 | 1.65 |
| SMdAPE   | 2.00 | 2.00 | Undefined  | Undefined | 2.00 | 2.00 | 2.00 | 2.00 |
| MdRAE    | 0.95 | l    | Undefined  | Undefined | 0.89 | l    | 0.93 | l    |
| GMRAE    | l    | l    | Undefined  | Undefined | l    | l    | l    | l    |
| MASE     | 0.86 | 0.44 | 1.00       | 0.20      | 0.81 | 0.43 | 0.78 | 0.27 |

682 R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688
onthepercentageoftimesonemethodwasbetterthan varying base times, and be of a consistent forecast
a benchmark method. Again, such measures are not horizon. That is, we may compute forecasts F ,...,
1+h
included here as they do not indicate the size of the F where each F is based on data from times
|         |     |     |     | m+h      | j+h                        |                 |
| ------- | --- | --- | --- | -------- | -------------------------- | --------------- |
| errors. |     |     |     | t=1,..., | j. The in-sample forecasts | in the examples |
To our knowledge, the MASE has not been abovewerebasedonthesecondscenariowithh=1.A
proposed before. We consider it the best available third scenario arises when we wish to compare the
measure of forecast accuracy and we argue for it in accuracy of methods across many series at a single
| Section | 3.  |     |     | forecast | horizon. Then we compute | a single F |
| ------- | --- | --- | --- | -------- | ------------------------ | ---------- |
n+h
t=1,...,
Note that there are many infinite values occurring based on data from times n for each of m
in Tables 1–3 due to division by zero. Division by different series.
numbers close to zero also results in very large Wedonotdistinguishthesescenariosinthispaper.
numbers. The undefined values arise due to the Rather, we simply look at ways of summarizing
division of zero by zero. Some of these are due to forecast accuracy assuming that we have m forecasts
computations of the form Y /(Y (cid:2)Y ) where and that we observe the data at each forecast period.
|     |     | t t | t(cid:2)1 |     |     |     |
| --- | --- | --- | --------- | --- | --- | --- |
Y =Y =0, and others are due to computations of We use the notation mean(x) to denote the sample
| t(cid:2)1 | t   |     |     |     | t   |     |
| --------- | --- | --- | --- | --- | --- | --- |
the form (Y (cid:2)Y )/(Y (cid:2)Y ) where Y =Y . In mean of {x} over the period of interest (or over the
|     | t t(cid:2)1 | t t(cid:2)1 | t t(cid:2)1 |     | t   |     |
| --- | ----------- | ----------- | ----------- | --- | --- | --- |
thelattercase,itisalgebraicallypossibletocancelthe series of interest). Analogously, we use median(x) t for
numerator and denominator, although numerical thesamplemedianandg (x)forthegeometricmean.
mean t
| results will | be undefined. | Also note that | the sMAPE |     |     |     |
| ------------ | ------------- | -------------- | --------- | --- | --- | --- |
cantakenegativevaluesalthoughitismeanttobean 2.1. Scale-dependent measures
| babsolute | percentage errorQ. |     |     |     |     |     |
| --------- | ------------------ | --- | --- | --- | --- | --- |
Note that with random walk forecasts, the in- Therearesomecommonlyusedaccuracymeasures
sample results for MASE and all results for MdRAE whose scale depends on the scale of the data. These
and GMRAE are 1 by definition, as they involve are useful when comparing different methods applied
comparison with na¨ıve forecasts. However, some of to the same set of data, but should not be used, for
thevaluesforMdRAEandGMRAEareundefinedas example, when comparing across data sets that have
explained above. different scales. Nevertheless, the MSE was used by
Of the measures in Tables 1–3, only the MASE Makridakis et al. (1982), in the M-competition. This
can be used for these series due to the occurrence of inappropriate use of the MSE was widely criticized
infinite and undefined values. These three series are (e.g., Armstrong & Collopy, 1992; Chatfield, 1988).
not degenerate or unusual—intermittent demand data The most commonly used scale-dependent meas-
often contain zeros and many time series of interest uresarebasedontheabsoluteerrororsquarederrors:
| to forecasters | contain           | negative observations. | The          |             |                  |                   |
| -------------- | ----------------- | ---------------------- | ------------ | ----------- | ---------------- | ----------------- |
|                |                   |                        |              | Mean Square | Error ðMSEÞ¼mean | (cid:2) e2(cid:3) |
| cause of       | the problems with | M3 series              | N0472 is the |             |                  | t                 |
p ffi ffiffiffiffi ffiffi ffiffiffi
occurrence of consecutive observations which take Root Mean Square Error ðRMSEÞ¼ M S E
thesamevalue,somethingthatveryoftenoccurswith
real data.
|     |     |     |     | Mean Absolute | Error ðMAEÞ¼meanðjejÞ              | t   |
| --- | --- | --- | --- | ------------- | ---------------------------------- | --- |
|     |     |     |     | Median        | Absolute Error ðMdAEÞ¼medianðjejÞ: |     |
t
| 2. A critical | survey of accuracy | measures |     |     |     |     |
| ------------- | ------------------ | -------- | --- | --- | --- | --- |
Often,theRMSEispreferredtotheMSEasitison
Let Y denote the observation at time t and F thesamescaleasthedata.Historically,theRMSEand
|     | t   |     | t   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
denote the forecast of Y . Then define the forecast MSE have been popular, largely because of their
t
error e =Y (cid:2)F . The forecasts may be computed theoretical relevance in statistical modelling. Howev-
| t   | t t |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- |
fromacommon basetime,andbeofvaryingforecast er, they are more sensitive to outliers than MAE or
horizons. Thus, we may compute out-of-sample MdAE,whichhasledsome authors(e.g., Armstrong,
forecasts F ,..., F based on data from times 2001) to recommend against their use in forecast
n+1 n+m
t=1,..., n. Alternatively, the forecasts may be from accuracy evaluation.

R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688 683
| 2.2. Measures |     | based on | percentage | errors |     |                 |     |     |          |            |       |          |     |
| ------------- | --- | -------- | ---------- | ------ | --- | --------------- | --- | --- | -------- | ---------- | ----- | -------- | --- |
|               |     |          |            |        |     | SymmetricMedian |     |     | Absolute | Percentage | Error | ðsMdAPEÞ |     |
The percentage error is given by p =100e /Y . ¼medianð200jY t (cid:2)F t j=ðY t þF t ÞÞ
|            |        |      |               |     | t t t        |     |     |     |     |     |     |     |     |
| ---------- | ------ | ---- | ------------- | --- | ------------ | --- | --- | --- | --- | --- | --- | --- | --- |
| Percentage | errors | have | the advantage | of  | being scale- |     |     |     |     |     |     |     |     |
independent, and so are frequently used to compare The problems arising from small values of Y may
t
forecast performance across different data sets. The be less severe for sMAPE and sMdAPE. However,
most commonly used measures are: eventhereifY isclosetozero,F isalsolikelytobe
|     |     |     |     |     |     |     |     | t   |     |     | t   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
closetozero.Thus,themeasurestillinvolvesdivision
| Mean Absolute |     | Percentage | Error | ðMAPEÞ |     |     |                                        |       |          |     |     |     |     |
| ------------- | --- | ---------- | ----- | ------ | --- | --- | -------------------------------------- | ----- | -------- | --- | --- | --- | --- |
|               |     |            |       |        |     | by  | a number                               | close | to zero. |     |     |     |     |
| ¼meanðjpjÞ    |     |            |       |        |     |     | AswasseenintheexamplesinSection1,sMAPE |       |          |     |     |     |     |
t
andsMdAPEcantakenegativevalues.Itwouldseem
| Median | Absolute | Percentage | Error | ðMdAPEÞ |     |      |         |     |             |      |          |        |     |
| ------ | -------- | ---------- | ----- | ------- | --- | ---- | ------- | --- | ----------- | ---- | -------- | ------ | --- |
|        |          |            |       |         |     | more | natural | to  | define them | with | absolute | values | in  |
thedenominator,andsoavoidthisproblem,butthisis
| ¼medianðjpjÞ |        | t          |     |               |     |     |             |            |          |          |           |          |         |
| ------------ | ------ | ---------- | --- | ------------- | --- | --- | ----------- | ---------- | -------- | -------- | --------- | -------- | ------- |
|              |        |            |     |               |     | not | what        | is usually | done.    | Further, | these     | measures | are     |
| Root Mean    | Square | Percentage |     | Error ðRMSPEÞ |     |     | bsymmetricQ |            |          |          |           |          |         |
|              |        |            |     |               |     | not | as          |            | as their | name     | suggests. |          | For the |
qffi ffiffiffi ffiffi ffiffi ffiffiffi ffiffi ffiffi ffiffi ffiffi same value of Y , the value of 2|Y (cid:2)F |/(Y +F ) has
|     | (cid:2) | (cid:3) |     |     |     |                                              |     |     | t   |     | t t | t   | t   |
| --- | ------- | ------- | --- | --- | --- | -------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
| ¼ m | e a n p | 2       |     |     |     |                                              |     |     |     |     |     |     |     |
|     |         | t       |     |     |     | aheavierpenaltywhenforecastsarelowcomparedto |     |     |     |     |     |     |     |
Root Median Square Percentage Error ðRMdSPEÞ when forecasts are high. See Goodwin and Lawton
|     |     |     |     |     |     | (1999) | and | Koehler | (2001) | for | further | discussion | on  |
| --- | --- | --- | --- | --- | --- | ------ | --- | ------- | ------ | --- | ------- | ---------- | --- |
qffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffi
(cid:2) (cid:3)
| ¼ median |     | p2  |     |     |     | this | point. |     |     |     |     |     |     |
| -------- | --- | --- | --- | --- | --- | ---- | ------ | --- | --- | --- | --- | --- | --- |
t
|     |     |     |     |     |     |     | Some | authors | (e.g., Swanson, |     | Tayman, | &   | Barr, |
| --- | --- | --- | --- | --- | --- | --- | ---- | ------- | --------------- | --- | ------- | --- | ----- |
These measures have the disadvantage of being 2000) have noted that measures based on percentage
infiniteorundefinedifY =0foranyt intheperiodof errors are often highly skewed, and therefore trans-
t
|           |            |     |           |        |              | formations |     | (such | as logarithms) |     | can make | them | more |
| --------- | ---------- | --- | --------- | ------ | ------------ | ---------- | --- | ----- | -------------- | --- | -------- | ---- | ---- |
| interest, | and having | an  | extremely | skewed | distribution |            |     |       |                |     |          |      |      |
whenanyvalueofY isclosetozero.Thismeans,for stable. See Coleman and Swanson (2004) for further
t
| example, | that   | the MAPE | is often | substantially | larger | discussion. |     |     |     |     |     |     |     |
| -------- | ------ | -------- | -------- | ------------- | ------ | ----------- | --- | --- | --- | --- | --- | --- | --- |
| than the | MdAPE. | Where    | the      | data involves | small  |             |     |     |     |     |     |     |     |
counts (which is common with intermittent demand 2.3. Measures based on relative errors
| data; see | Gardner, | 1990) | it is impossible |     | to use these |     |     |     |     |     |     |     |     |
| --------- | -------- | ----- | ---------------- | --- | ------------ | --- | --- | --- | --- | --- | --- | --- | --- |
measures as zero values of Y occur frequently. An alternative way of scaling is to divide each
t
Excessively large (or infinite) MAPEs were avoided error by the error obtained using another standard
|                       |     |     |         |           |           | method |     | of forecasting. |     | Let r | =e /e | * denote | the |
| --------------------- | --- | --- | ------- | --------- | --------- | ------ | --- | --------------- | --- | ----- | ----- | -------- | --- |
| in the M3-competition |     |     | by only | including | data that |        |     |                 |     | t     | t t   |          |     |
were positive (Makridakis & Hibon, 2000, p.462). relative error, where e * is the forecast error obtained
t
However, this is an artificial solution that is impos- from the benchmark method. Usually, the benchmark
sible to apply in practical situations. method is the random walk where F t is equal to the
Afurtherdisadvantageofmethodsbasedonpercent- lastobservation;thisiswhatwasusedintheexamples
|            |         |             |     |              |           | in  | Section | 1.  |     |     |     |     |     |
| ---------- | ------- | ----------- | --- | ------------ | --------- | --- | ------- | --- | --- | --- | --- | --- | --- |
| age errors | is that | they assume |     | a meaningful | zero. For |     |         |     |     |     |     |     |     |
example, theymake nosensewhen measuring forecast Then we can define:
errorfortemperaturesontheFahrenheitorCelsiusscales.
The MAPE and MdAPE also have the disadvan- Mean Relative Absolute Error ðMRAEÞ¼meanðjrjÞ
t
| tage that | they | put a heavier | penalty | on positive | errors |     |     |     |     |     |     |     |     |
| --------- | ---- | ------------- | ------- | ----------- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
than on negative errors. This observation led to the Median Relative Absolute Error ðMdRAEÞ
| use of the | so-called | bsymmetricQ |     | measures | (Makrida- |     |              |     |     |     |     |     |     |
| ---------- | --------- | ----------- | --- | -------- | --------- | --- | ------------ | --- | --- | --- | --- | --- | --- |
| kis, 1993) | defined   | by          |     |          |           |     | ¼medianðjrjÞ |     |     |     |     |     |     |
t
Symmetric Mean Absolute Percentage Error ðsMAPEÞ Geometric Mean RelativeAbsoluateErrorðGMRAEÞ
| ¼meanð200jY |     | t (cid:2)Fj=ðY t | t þFÞÞ | t   |     |     | ¼gmeanðjrjÞ | t   |     |     |     |     |     |
| ----------- | --- | ---------------- | ------ | --- | --- | --- | ----------- | --- | --- | --- | --- | --- | --- |

684 R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688
and so on. Armstrong and Collopy (1992) recom- seasonaldata,thebna¨ıve2Qmethodissometimesused
mended the use of relative absolute errors, especially for comparison; this gives forecasts based on the last
the GMRAE and MdRAE. Fildes (1992) also prefers observation adjusted for seasonality using classical
theGMRAEalthoughheexpressesitinanequivalent decomposition (Makridakis etal.,1998).
(but more complex) form as the square root of the An advantage of these methods is their interpret-
geometric mean of squared relative errors. This ability. For example, relative MAE measures the im-
equivalence does not seem to have been noticed by provementpossiblefromtheproposedforecastmethod
any ofthe discussants in thecommentary by Ahlburg relative to the benchmark forecast method. When
RelMAEb1,
| et al. (1992). |                 |         |             |              |              |        |                                              | the     | proposed | method    | is better | than the |
| -------------- | --------------- | ------- | ----------- | ------------ | ------------ | ------ | -------------------------------------------- | ------- | -------- | --------- | --------- | -------- |
| A serious      | deficiency      |         | of relative | error        | measures     | is     |                                              |         |          | RelMAEN1, |           |          |
|                |                 |         |             |              |              |        | benchmark                                    | method, | and      | when      |           | the pro- |
| that e* can    | be small.       | In      | fact, r     | has infinite | variance     |        |                                              |         |          |           |           |          |
| t              |                 |         |             | t            |              |        | posedmethodisworsethanthebenchmarkmethod.    |         |          |           |           |          |
| because        | e* has positive |         | probability | density      | at           | 0. One |                                              |         |          |           |           |          |
|                | t               |         |             |              |              |        | However,theyrequireseveralforecastsonthesame |         |          |           |           |          |
| common         | special         | case is | when e      | and e*       | are normally |        |                                              |         |          |           |           |          |
|                |                 |         |             | t t          |              |        | seriestoenableaMAE(orMSE)tobecomputed.One    |         |          |           |           |          |
distributed,inwhichcaser hasaCauchydistribution. commonsituationwhereitisnotpossibletousesuch
t
ArmstrongandCollopy(1992)recommendtheuse
measuresiswhereoneismeasuringtheout-of-sample
| of bwinsorizingQ |              | to trim    | extreme | values.    | This   | will |          |          |      |                 |         |        |
| ---------------- | ------------ | ---------- | ------- | ---------- | ------ | ---- | -------- | -------- | ---- | --------------- | ------- | ------ |
|                  |              |            |         |            |        |      | forecast | accuracy | at a | single forecast | horizon | across |
| avoid the        | difficulties | associated |         | with small | values | of   |          |          |      |                 |         |        |
multipleseries.ItmakesnosensetocomputetheMAE
e*,butaddssomecomplexitytothecalculationanda
| t   |     |     |     |     |     |     | acrossseries(duetotheirdifferentscales). |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ---------------------------------------- | --- | --- | --- | --- | --- |
level of arbitrariness as the amount of trimming must A related approach is to use the percentage of
be specified.
|                                               |          |     |     |     |     |     | forecasts                 | for which | a given | method       | is more  | accurate |
| --------------------------------------------- | -------- | --- | --- | --- | --- | --- | ------------------------- | --------- | ------- | ------------ | -------- | -------- |
|                                               |          |     |     |     |     |     | than the                  | random    | walk.   | This         | is often | known as |
| 2.4. Relative                                 | measures |     |     |     |     |     | bPercent                  | BetterQ   |         |              |          |          |
|                                               |          |     |     |     |     |     |                           |           | and can | be expressed | as       |          |
|                                               |          |     |     |     |     |     | PBðMAEÞ¼100meanðIfMAEbMAE |           |         |              | gÞ       |          |
| Ratherthanuserelativeerrors,onecanuserelative |          |     |     |     |     |     |                           |           |         |              | b        | :        |
PBðMSEÞ¼100meanðIfMSEbMSE
| measures. | For example, |     | let MAE | denote | the | MAE |     |     |     |     | b gÞ |     |
| --------- | ------------ | --- | ------- | ------ | --- | --- | --- | --- | --- | --- | ---- | --- |
b
fromthebenchmarkmethod.Then,arelativeMAEis
|     |     |     |     |     |     |     | However, | these | give | no indication |     | about the |
| --- | --- | --- | --- | --- | --- | --- | -------- | ----- | ---- | ------------- | --- | --------- |
given by
|                |     |     |     |     |     |     | amount   | of improvement |        | possible. | Thus,         | it is possible |
| -------------- | --- | --- | --- | --- | --- | --- | -------- | -------------- | ------ | --------- | ------------- | -------------- |
|                |     |     |     |     |     |     | to have  | one method     | that   | performs  | very slightly | better         |
| RelMAE¼MAE=MAE |     |     | :   |     |     |     |          |                |        |           |               |                |
|                |     |     | b   |     |     |     | than the | benchmark      | method | for       | 99 series     | but much       |
Similar measures can be defined using RMSEs, worseon1series,thusgivingitaPBscoreof99even
MdAEs, MAPEs, etc. Note that Armstrong and though the benchmark method is preferable.
| Collopy | refer to      | the relative | MAE    | as CumRAE. |        |       |     |     |     |     |     |     |
| ------- | ------------- | ------------ | ------ | ---------- | ------ | ----- | --- | --- | --- | --- | --- | --- |
| When    | the benchmark |              | method | is a       | random | walk, |     |     |     |     |     |     |
andtheforecastsareallone-stepforecasts,therelative 3. Scaled errors
| RMSE is | Theil’s | U statistic | (Theil, | 1966, | chapter | 2), |     |     |     |     |     |     |
| ------- | ------- | ----------- | ------- | ----- | ------- | --- | --- | --- | --- | --- | --- | --- |
sometimes called U2. In fact, Theil’s definition is Relative measures and measures based on relative
ambiguous and the relative RMSPE with the random errors both try to remove the scale of the data by
walkasabenchmarkmethodisalsosometimescalled comparingtheforecastswiththoseobtainedfromsome
Theil’s U statistic (e.g., in Makridakis et al., 1998). benchmarkforecastmethod,usuallythena¨ıvemethod.
Thompson’s (1990) LMR measure is simply However, they both have problems. Relative errors
log(RelMSE). While this has some nice statistical haveastatisticaldistributionwithundefinedmeanand
properties, it is not so easily interpreted which is infinite variance. Relative measures can only be
possibly why it has not been widely used. computedwhenthereareseveralforecastsonthesame
The random walk or bna¨ıveQ method (where F is series,andsocannotbeusedtomeasureout-of-sample
t
equal to the last observation) is the most common forecastaccuracyatasingleforecasthorizon.
benchmark method for such calculations, although We propose a new but related idea that is suitable
anotherfrequentlyusedpossibilityisthemeanmethod forallthreescenariosdescribedearlier,byscalingthe
(whereF isequaltothemeanofallobservations).For error based on the in-sample MAE from the na¨ıve
t

R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688 685
(randomwalk)forecastmethod.Thus,ascalederroris Error (MdASE) can be defined analogously. Billah,
| defined | as  |             |     |     |     | King,Snyder,andKoehler(2006)usedasimilarerror    |     |     |     |     |     |     |
| ------- | --- | ----------- | --- | --- | --- | ------------------------------------------------ | --- | --- | --- | --- | --- | --- |
|         |     | e           |     |     |     | measurewhentheycomputedtheabsolutevalueofthe     |     |     |     |     |     |     |
| q ¼     |     | t           |     |     |     |                                                  |     |     |     |     |     |     |
| t       | n   |             |     |     |     |                                                  |     |     |     |     |     |     |
|         | X   |             |     |     |     | forecasterrorasapercentageofthein-samplestandard |     |     |     |     |     |     |
|         | 1   | jY (cid:2)Y | j   |     |     |                                                  |     |     |     |     |     |     |
n(cid:2)1 i i(cid:2)1 deviation. However, this approach has the disadvan-
|       | i¼2        |             |     |              |              | tage that | the denominator |     | grows | with | the sample | size |
| ----- | ---------- | ----------- | --- | ------------ | ------------ | --------- | --------------- | --- | ----- | ---- | ---------- | ---- |
| which | is clearly | independent |     | of the scale | of the data. |           |                 |     |       |      |            |      |
fornon-stationaryseriescontainingaunitroot.Scaling
Ascalederrorislessthanoneifitarisesfromabetter
bythein-samplena¨ıveMAEonlyassumesthatseries
| forecast | than | the | average | one-step na¨ıve | forecast |     |     |     |     |     |     |     |
| -------- | ---- | --- | ------- | --------------- | -------- | --- | --- | --- | --- | --- | --- | --- |
hasnomorethanoneunitroot,whichisalmostalways
| computed | in-sample.   |          | Conversely,   | it is           | greater than |          |            |         |              |            |           |           |
| -------- | ------------ | -------- | ------------- | --------------- | ------------ | -------- | ---------- | ------- | ------------ | ---------- | --------- | --------- |
|          |              |          |               |                 |              | true for | real data. |         |              |            |           |           |
| one if   | the forecast |          | is worse than | the average     | one-step     |          |            |         |              |            |           |           |
|          |              |          |               |                 |              | When     | MASEb1,    |         | the proposed |            | method    | gives, on |
| na¨ıve   | forecast     | computed | in-sample.    |                 |              |          |            |         |              |            |           |           |
|          |              |          |               |                 |              | average, | smaller    | errors  | than         | the        | one-step  | errors    |
| The      | Mean         | Absolute | Scaled        | Error is simply |              |          |            |         |              |            |           |           |
|          |              |          |               |                 |              | from the | na¨ıve     | method. | If           | multi-step | forecasts | are       |
MASE¼meanðjq jÞ: being computed, it is possible to scale by the in-
t
Related measures such as Root Mean Squared sample MAE computed from multi-step na¨ıve
| Scaled | Error | (RMSSE) | and          | Median Absolute  | Scaled | forecasts. |              |                  |     |     |     |     |
| ------ | ----- | ------- | ------------ | ---------------- | ------ | ---------- | ------------ | ---------------- | --- | --- | --- | --- |
|        |       |         |              | Annual data      |        |            |              | Quarterly data   |     |     |     |     |
|        |       |         | Theta        |                  |        |            | Theta        |                  |     |     |     |     |
|        |       |         | Robust-Trend |                  |        |            | Robust-Trend |                  |     |     |     |     |
|        |       | 4       |              |                  |        | 4          |              |                  |     |     |     |     |
|        |       |         | ForecastPro  |                  |        |            | ForecastPro  |                  |     |     |     |     |
|        |       |         | HKSG         |                  |        |            | HKSG         |                  |     |     |     |     |
|        |       | 3       |              |                  |        | 3          |              |                  |     |     |     |     |
|        |       | ESAM    |              |                  |        | ESAM       |              |                  |     |     |     |     |
|        |       | 2       |              |                  |        | 2          |              |                  |     |     |     |     |
|        |       | 1       |              |                  |        | 1          |              |                  |     |     |     |     |
|        |       |         | 1            | 2 3              | 4 5 6  | 1          | 2            | 3 4              | 5   | 6 7 | 8   |     |
|        |       |         |              | Forecast horizon |        |            |              | Forecast horizon |     |     |     |     |
|        |       |         |              | Monthly data     |        |            |              | Other data       |     |     |     |     |
|        |       |         | Theta        |                  |        |            | Theta        |                  |     |     |     |     |
|        |       |         | Robust-Trend |                  |        |            | Robust-Trend |                  |     |     |     |     |
|        |       | 4       | ForecastPro  |                  |        | 4          | ForecastPro  |                  |     |     |     |     |
|        |       |         | HKSG         |                  |        |            | HKSG         |                  |     |     |     |     |
|        |       | ESAM 3  |              |                  |        | ESAM 3     |              |                  |     |     |     |     |
|        |       | 2       |              |                  |        | 2          |              |                  |     |     |     |     |
|        |       | 1       |              |                  |        | 1          |              |                  |     |     |     |     |
|        |       |         |              | 5 10             | 15     | 1          | 2            | 3 4              | 5   | 6 7 | 8   |     |
|        |       |         |              | Forecast horizon |        |            |              | Forecast horizon |     |     |     |     |
Fig.2.MeanabsolutescalederrorsatdifferentforecasthorizonsforfourforecastingmethodsappliedtotheM3-competitiondata.

686 R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688
| We propose |     | that measures | based on | scaled | errors | Table4 |     |     |     |
| ---------- | --- | ------------- | -------- | ------ | ------ | ------ | --- | --- | --- |
MeanabsolutescalederrorfortheM3-forecastingcompetition
| should | become | the standard | approach | in comparing |     |     |     |     |     |
| ------ | ------ | ------------ | -------- | ------------ | --- | --- | --- | --- | --- |
forecastaccuracyacrossseriesondifferentscales.They Yearly Quarterly Monthly Other All
haveameaningfulscale,arewidelyapplicable,andare Theta 2.81 1.97 2.08 1.95 2.20
not subject to the degeneracy problems seen in the Theta-sm 2.81 2.00 2.09 1.95 2.22
examples in Section 1. The only circumstance under Robust-Trend 2.63 2.15 2.14 1.92 2.23
|             |                |              |             |              |     | CombSHD     | 2.88 | 2.05 2.12 | 2.09 2.26 |
| ----------- | -------------- | ------------ | ----------- | ------------ | --- | ----------- | ---- | --------- | --------- |
| which these | measures       | would        | be infinite | or undefined |     |             |      |           |           |
|             |                |              |             |              |     | ForecastX   | 2.77 | 2.22 2.20 | 1.97 2.31 |
| is when     | all historical | observations | are         | equal.       |     |             |      |           |           |
|             |                |              |             |              |     | ForecastPro | 3.03 | 2.35 2.04 | 1.96 2.33 |
Of these measures, we prefer MASE as it is less Dampen 3.03 2.10 2.18 2.08 2.34
sensitive to outliers and more easily interpreted than HKSG 3.06 2.29 2.15 1.86 2.36
RMSSE, and less variable on small samples than RBF 2.72 2.19 2.27 2.70 2.37
|                   |        |                           |              |               |     | BJautomatic    | 3.16 | 2.21 2.21 | 2.30 2.42 |
| ----------------- | ------ | ------------------------- | ------------ | ------------- | --- | -------------- | ---- | --------- | --------- |
| MdASE.            | If the | RMSSE is                  | used, it may | be preferable |     |                |      |           |           |
|                   |        |                           |              |               |     | Flores/Pearce1 | 2.94 | 2.23 2.31 | 2.27 2.42 |
| tousethein-sample |        | RMSEfromthena¨ıvemethodin |              |               |     |                |      |           |           |
|                   |        |                           |              |               |     | Holt           | 3.18 | 2.40 2.15 | 2.04 2.43 |
| the denominator   |        | of q .                    |              |               |     |                |      |           |           |
|                   |        | t                         |              |               |     | ARARMA         | 3.48 | 2.29 2.07 | 2.05 2.43 |
Insomecircumstancesanasymmetriclossfunction SmartFcs 3.00 2.39 2.23 2.08 2.43
may be preferred (see, e.g., Lawrence & O’Connor, PP-autocast 3.02 2.12 2.44 2.09 2.46
|                |            |                   |               |              |          | Pegels         | 3.58              | 2.30 2.13             | 1.85 2.47  |
| -------------- | ---------- | ----------------- | ------------- | ------------ | -------- | -------------- | ----------------- | --------------------- | ---------- |
| 2005),         | in which   | case              | some other    | (asymmetric) |          |                |                   |                       |            |
|                |            |                   |               |              |          | Flores/Pearce2 | 3.02              | 2.41 2.27             | 2.34 2.47  |
| function       | of the     | scaled            | errors may be | appropriate. |          |                |                   |                       |            |
|                |            |                   |               |              |          | Autobox3       | 3.18              | 2.45 2.23             | 2.01 2.47  |
| Diebold        | (2001)     | gives some        | examples      | of           | suitable |                |                   |                       |            |
|                |            |                   |               |              |          | AutomaticANN   | 3.06              | 2.35 2.34             | 2.13 2.49  |
| asymmetric     | functions. |                   |               |              |          | Winter         | 3.18              | 2.37 2.43             | 2.04 2.55  |
|                |            |                   |               |              |          | SES            | 3.17              | 2.27 2.44             | 3.14 2.59  |
|                |            |                   |               |              |          | Autobox1       | 3.68              | 2.61 2.20             | 2.12 2.62  |
|                |            |                   |               |              |          | Na¨ıve2        | 3.17              | 2.28 2.50             | 3.13 2.62  |
| 4. Application |            | to M3-competition | data          |              |          |                |                   |                       |            |
|                |            |                   |               |              |          | Autobox2       | 2.75              | 2.20 3.39             | 1.90 2.87  |
|                |            |                   |               |              |          | All methods    | were participants | in the M3-competition | except for |
We demonstrate the use of MASE using the M3- HKSGwhichisbasedonthemethodofHyndmanetal.(2002).
| competition | data | (Makridakis | & Hibon, | 2000). | Fig. 2 |     |     |     |     |
| ----------- | ---- | ----------- | -------- | ------ | ------ | --- | --- | --- | --- |
shows the MASE at each forecast horizon for four Comparing Table 4 with the results of the original
forecasting methods applied to the M3-competition M3 analysis (Makridakis & Hibon, 2000) shows that
| data. The | errors | have been | scaled by the | one-step | in- |      |                        |            |           |
| --------- | ------ | --------- | ------------- | -------- | --- | ---- | ---------------------- | ---------- | --------- |
|           |        |           |               |          |     | MASE | does not substantially | affect the | main con- |
sampleforecasterrorsfromthena¨ıvemethod,andthen clusions about the best-performing methods. In par-
averagedacrossallseries.Soavalueof2indicatesthat ticular, as with the original M3 analysis, the Theta
theout-of-sampleforecasterrorsare,onaverage,about method(Assimakopoulos&Nikolopoulos,2000)does
twiceaslargeasthein-sampleone-stepforecasterrors very well. Hyndman and Billah (2003) demonstrated
fromthena¨ıvemethod.Becausethescalingisbasedon
|     |     |     |     |     |     | that this | method is equivalent | to simple | exponential |
| --- | --- | --- | --- | --- | --- | --------- | -------------------- | --------- | ----------- |
one-step forecasts, the scaled errors for multi-step smoothing (SES) with drift where the drift is half the
forecasts are typically larger than one. The methods value of the slope of a linear regression fitted to the
Theta,Robust-TrendandForecastProwerepartofthe
|     |     |     |     |     |     | data. Thus, | it provides | a form of shrinkage | which |
| --- | --- | --- | --- | --- | --- | ----------- | ----------- | ------------------- | ----- |
M3-competition,andaredescribedinMakridakisand limits the ability of the model to produce anything
Hibon(2000).TheHKSGmethodusesthestatespace wildly inaccurate.
modellingapproachofHyndman,Koehler,Snyder,and
Grose(2002),butonlyincludingtheadditivemodels.
| Table   | 4 gives | the MASE | for each     | of    | the M3 | 5. Conclusion |     |     |     |
| ------- | ------- | -------- | ------------ | ----- | ------ | ------------- | --- | --- | --- |
| methods | along   | with the | HKSG method. | Here, | the    |               |     |     |     |
absolute scaled errors have been averaged across all Despite two decades of papers on measures of
out-of-sample forecast horizons used in the M3 forecast error, we believe that some fundamental
competition, and then averaged across all series. The problems have been overlooked. In particular, the
bestperformingmethodineachcategoryishighlight- measures used in the M-competition and the M3-
ed with its MASE in bold. competition,andthemeasuresrecommendedbyother

R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688 687
authors, all have problems—they can give infinite or Bowerman, B. L., O’Connell, R. T., & Koehler, A. B. (2004).
Forecasting,timeseriesandregression:Anappliedapproach.
| undefined | values | in commonly |     | occurring | situations. |     |     |     |     |     |     |     |     |
| --------- | ------ | ----------- | --- | --------- | ----------- | --- | --- | --- | --- | --- | --- | --- | --- |
Belmont,CA7ThomsonBrooks/Cole.
Weproposethatscalederrorsbecomethestandard
|     |     |     |     |     |     |     | Chatfield, | C. (1988). | Apples, | oranges | and mean | square | error. |
| --- | --- | --- | --- | --- | --- | --- | ---------- | ---------- | ------- | ------- | -------- | ------ | ------ |
measureforforecastaccuracy,wheretheforecasterror InternationalJournalofForecasting,4,515–518.
is scaled by the in-sample mean absolute error Coleman, C. D., & Swanson, D. A. (2004). On MAPE-R as
obtained using the na¨ıve forecasting method. This is a measure of estimation and forecast accuracy. Working
|                    |                |     |           |           |            |        | paper. | Center   | for Population | Studies, | University                    | of  | Missis- |
| ------------------ | -------------- | --- | --------- | --------- | ---------- | ------ | ------ | -------- | -------------- | -------- | ----------------------------- | --- | ------- |
| widely applicable, |                | and | is always | defined   | and        | finite |        |          |                |          |                               |     |         |
|                    |                |     |           |           |            |        | sippi. | Accessed | 18 May         | 2005.    | http://www.olemiss.edu/depts/ |     |         |
| except in          | the irrelevant |     | case      | where all | historical | data   |        |          |                |          |                               |     |         |
population_studies/WorkingPapers.html.
are equal. This new measure is also easily interpret- Diebold,F.X.(2001).Elementsofforecasting(2nded.).Cincinnati,
able: values of MASE greater than one indicate that Ohio7South-Western.
the forecasts are worse, on average, than in-sample Fildes, R. (1992). The evaluation of extrapolative forecasting
methods.InternationalJournalofForecasting,8,81–98.
| one-step | forecasts | from | the na¨ıve | method. |     |     |     |     |     |     |     |     |     |
| -------- | --------- | ---- | ---------- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Gardner,E.(1990).Evaluatingforecastperformanceinaninventory
| Of course, | there | will | be situations |     | where | some of |     |     |     |     |     |     |     |
| ---------- | ----- | ---- | ------------- | --- | ----- | ------- | --- | --- | --- | --- | --- | --- | --- |
controlsystem.ManagementScience,36,490–499.
| the existing | measures |     | may | still be | preferred. | For |          |       |         |            |                  |     |        |
| ------------ | -------- | --- | --- | -------- | ---------- | --- | -------- | ----- | ------- | ---------- | ---------------- | --- | ------ |
|              |          |     |     |          |            |     | Goodwin, | P., & | Lawton, | R. (1999). | On the asymmetry |     | of the |
example, if all series are on the same scale, then the symmetric MAPE. International Journal of Forecasting, 14,
| MAE may     | be       | preferred | because       | it        | is simpler  | to   | 405–408.   |           |           |             |                  |             |       |
| ----------- | -------- | --------- | ------------- | --------- | ----------- | ---- | ---------- | --------- | --------- | ----------- | ---------------- | ----------- | ----- |
|             |          |           |               |           |             |      | Hanke, J.  | E., &     | Reitsch,  | A. G.       | (1995). Business | forecasting |       |
| explain.If  | all data | are       | positive      | and much  | greater     | than |            |           |           |             |                  |             |       |
|             |          |           |               |           |             |      | (5th ed.). | Englewood |           | Cliffs, NJ7 | Prentice-Hall.   |             |       |
| zero, the   | MAPE     | may still | be            | preferred | for reasons | of   |            |           |           |             |                  |             |       |
|             |          |           |               |           |             |      | Hyndman,   | R. J.,    | & Billah, | B. (2003).  | Unmasking        | the         | Theta |
| simplicity. | However, |           | in situations | where     | there       | are  |            |           |           |             |                  |             |       |
Method.InternationalJournalofForecasting,19,287–290.
very different scales including data which are close Hyndman,R.J.,Koehler,A.B.,Snyder,R.D.,&Grose,S.(2002).
to zero or negative, we suggest the MASE is the best A state space framework for automatic forecasting using
|           |         |             |     |           |     |     | exponential | smoothing |     | methods. | International | Journal | of  |
| --------- | ------- | ----------- | --- | --------- | --- | --- | ----------- | --------- | --- | -------- | ------------- | ------- | --- |
| available | measure | of forecast |     | accuracy. |     |     |             |           |     |          |               |         |     |
Forecasting,18(3),439–454.
|     |     |     |     |     |     |     | Koehler, A.                                    | B. (2001). | The | asymmetry | of the sAPE | measure | and     |
| --- | --- | --- | --- | --- | --- | --- | ---------------------------------------------- | ---------- | --- | --------- | ----------- | ------- | ------- |
|     |     |     |     |     |     |     | othercommentsontheM3-competition.International |            |     |           |             |         | Journal |
Acknowledgments
ofForecasting,17,537–584.
Lawrence,M.,&O’Connor,M.(2005).Judgmentalforecastingin
| We thank | Michelle |     | Hibon | for kindly | providing | the |              |     |         |            |               |         |     |
| -------- | -------- | --- | ----- | ---------- | --------- | --- | ------------ | --- | ------- | ---------- | ------------- | ------- | --- |
|          |          |     |       |            |           |     | the presence |     | of loss | functions. | International | Journal | of  |
forecasts submitted to the M3-competition, and two Forecasting,21,3–14.
anonymous referees for providing some thoughtful Makridakis, S. (1993). Accuracy measures: Theoretical and
|     |     |     |     |     |     |     | practical | concerns. | International |     | Journal of | Forecasting, | 9,  |
| --- | --- | --- | --- | --- | --- | --- | --------- | --------- | ------------- | --- | ---------- | ------------ | --- |
comments.
527–529.
Makridakis,S.,Anderson,A.,Carbone,R.,Fildes,R.,Hibon,M.,&
Lewandowski,R.,etal.(1982).Theaccuracyofextrapolation
References (time series) methods: Results of a forecasting competition.
JournalofForecasting,1,111–153.
Ahlburg, D. A., Chatfield, C., Taylor, S. J., Thompson, P. A., Makridakis,S.,&Hibon,M.(2000).TheM3-competition:Results,
Winkler, R. L., & Murphy, A. H., et al. (1992). A conclusions and implications. International Journal of Fore-
commentary on error measures. International Journal of casting,16,451–476.
Forecasting,8,99–111. Makridakis, S., Wheelwright, S., & Hyndman, R. J. (1998).
Armstrong, J. S. (2001). Evaluating forecasting methods, Chapter Forecasting: Methods and applications (3rd ed.). New York7
14. In J. S. Armstrong (Ed.), Principles of forecasting: A JohnWileyandSons.
handbook for researchers and practitioners. Norwell, MA7 Swanson,D.A.,Tayman,J.,&Barr,C.F.(2000).Anoteonthe
KluwerAcademicPublishers. measurement of accuracy for subnational demographic esti-
Armstrong, J. S., & Collopy, F. (1992). Error measures for mates.Demography,2,193–201.
generalizingaboutforecastingmethods:Empiricalcomparisons. Theil,H.(1966).Appliedeconomicforecasting.Chicago,IL7Rand
| InternationalJournalofForecasting,8,69–80. |     |     |     |     |     |     | McNally. |     |     |     |     |     |     |
| ------------------------------------------ | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- | --- | --- | --- |
Assimakopoulos,V.,&Nikolopoulos,K.(2000).Thethetamodel: Thompson,P.A.(1990).AnMSEstatisticforcomparingforecast
Adecompositionapproachtoforecasting.InternationalJournal accuracyacrossseries.InternationalJournalofForecasting,6,
| ofForecasting,16,521–530. |     |     |     |     |     |     | 219–227. |     |     |     |     |     |     |
| ------------------------- | --- | --- | --- | --- | --- | --- | -------- | --- | --- | --- | --- | --- | --- |
Billah, B., King, M. L., Snyder, R. D., & Koehler, A. B. (2006). Tsay, R. S. (2002). Analysis of financial time series. New York7
Exponential smoothing model selection for forecasting. Inter- JohnWileyandSons.
nationalJournalofForecasting,22,239–247.

688 R.J.Hyndman,A.B.Koehler/InternationalJournalofForecasting22(2006)679–688
RobJ.HyndmanisaProfessorofStatisticsintheDepartmentof Anne B. Koehler is a professor of decision sciences and the
Econometrics and Business Statistics at Monash University, PanuskaProfessorofBusinessAdministrationatMiamiUniversity,
Australia. He has published extensively in leading statistical and Ohio.ProfessorKoehlerhasnumerouspublications,manyofwhich
forecasting journals, and is Editor-in-Chief of the International areonforecastingmodelsforseasonaltimeseriesandexponential
JournalofForecasting.Heisalsoco-authorofthewell-knowntext smoothing methods. She is co-author of the fourth edition of
on business forecasting, Forecasting: methods and applications Forecasting, time series, and regression: an applied approach,
(Makridakis,Wheelwright&Hyndman,3rded.,1998,Wiley). publishedbyDuxburyin2005.