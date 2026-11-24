---
conversion_metadata:
  converted_at: "2026-11-24T10:33:24Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Lin et al., 2025.pdf"
  source_pdf_sha256: "d5aad36f348b3431a8d14d1355e7ab09620e7dc709819905af6514ca951243dd"
  page_count: 30
  markdown_char_count: 145407
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

5
2
0
2

n
u
J

6

]
E
M

.
t
a
t
s
[

1
v
1
9
4
6
0
.
6
0
5
2
:
v
i
X
r
a

When Tukey meets Chauvenet: a new boxplot criterion for

outlier detection

Hongmei Lin1, Riquan Zhang1* and Tiejun Tong2†

1School of Statistics and Data Science, Shanghai University of International Business

and Economics, Shanghai, China

2Department of Mathematics, Hong Kong Baptist University, Hong Kong, China

Abstract

The box-and-whisker plot, introduced by Tukey (1977), is one of the most popular graphical

methods in descriptive statistics. On the other hand, however, Tukey’s boxplot is free of sample

size, yielding the so-called “one-size-fits-all” fences for outlier detection. Although improve-

ments on the sample size adjusted boxplots do exist in the literature, most of them are either

not easy to implement or lack justification. As another common rule for outlier detection,

Chauvenet’s criterion uses the sample mean and standard derivation to perform the test, but it

is often sensitive to the included outliers and hence is not robust. In this paper, by combining

Tukey’s boxplot and Chauvenet’s criterion, we introduce a new boxplot, namely the Chauvenet-

type boxplot, with the fence coefficient determined by an exact control of the outside rate per

observation. Our new outlier criterion not only maintains the simplicity of the boxplot from

a practical perspective, but also serves as a robust Chauvenet’s criterion. Simulation study

and a real data analysis on the civil service pay adjustment in Hong Kong demonstrate that

the Chauvenet-type boxplot performs extremely well regardless of the sample size, and can

therefore be highly recommended for practical use to replace both Tukey’s boxplot and Chau-

venet’s criterion. Lastly, to increase the visibility of the work, a user-friendly R package named

‘ChauBoxplot’ has also been officially released on CRAN.

Keywords: Box-and-whisker plot, Chauvenet’s criterion, Chauvenet-type boxplot, Fence coef-

ficient, Outlier detection, Sample size

*Co-corresponding author
†Co-corresponding author

1

---

<!-- PAGE 2 -->

1

Introduction

The box-and-whisker plot, introduced by Tukey (1977), is also known as Tukey’s boxplot or, sim-

ply, the boxplot. It is one of the most popular graphical methods in descriptive statistics, which

provides a very efficient tool to visualize the distribution of the sample data. The boxplot not only
displays a box ranging from the first quartile (Q1) to the third quartile (Q3) of the data, but also
provides two whiskers extending from the edge of the box to the lower and upper fences for outlier
detection. More specifically, by letting IQR = Q3 − Q1 be the interquartile range of the data, the
lower and upper fences of the boxplot are given as LF = Q1 − k × IQR and UF = Q3 + k × IQR,
where k > 0 is the fence coefficient. Tukey (1977) further referred to the fences with k = 1.5 as the
“inner fences”, and with k = 3 as the “outer fences”. The two visualized whiskers are then drawn
from the smallest value within the inner fences to the first quartile, and from the third quartile to the

largest value within the inner fences. Lastly, the outliers that differ from the majority of the data

will be plotted as individual points beyond the whiskers on the boxplot. According to the degree

of abnormality, Tukey (1977) also declared the observations between the inner and outer fences as

the “outside” outliers, and those beyond the outer fences as the “far out” or “extreme” outliers. For

more details on Tukey’s boxplot and its variants for univariate data, one may refer to Frigge et al.

(1989), Schwertman et al. (2004), Sim et al. (2005), Wickham and Stryjewski (2011), Walker et al.

(2018), Rodu and Kafadar (2022), and the references therein.

Apart from the boxplot, the identification of outliers itself is another important issue in robust

statistics and related areas. Statistically, an outlier may be defined as an abnormal observation

or contaminated data that does not follow the same distribution as the majority of the data.

If

the outliers are not identified and further excluded from the data, they may have an unexpected

impact on the subsequent data analysis, yielding a misleading or erroneous conclusion. Because

of this, there is a vast and growing literature on the identification and accommodation of suspected

outliers since the 19th century. To name a few, the first rigorous test was proposed by Peirce

(1852), which is also known as Peirce’s criterion. Due to its complicated procedure, however,

Peirce’s criterion was soon superseded by an alternative called Chauvenet’s criterion. Given a
sample of data from a normal distribution with ¯X the sample mean and S the sample standard
deviation, Chauvenet (1863) declared an observation as an outlier if its value is outside the interval
[ ¯X − cnS, ¯X + cnS], where cn = Φ−1(1 − 0.25/n) is the upper 0.25/n quantile of the standard
normal distribution. Thanks to its simplicity and effectiveness, Chauvenet’s criterion has been

widely used in different fields including, but not limited to, astronomy, nuclear technology, geology,

epidemiology, molecular biology, radiology and physical science (Ross 2003, Maples et al. 2018,

Vermeesch 2018).

2

---

<!-- PAGE 3 -->

It is noteworthy that there exist many other outlier testing procedures in the literature (Andrews

1974, Andrews and Pregibon 1978, Beckman and Cook 1983, Rosner 1983, Davies and Gather

1993, Fung 1993, Atkinson 1994, Carey et al. 1997, Bates et al. 2023, Bhattacharya et al. 2023),

as well as those being summarized in the monographs (Hawkins 1980, Barnett and Lewis 1994,

Atkinson and Riani 2000, Hawkins 2006). To the best of our knowledge, Tukey’s boxplot and

Chauvenet’s criterion are still among the most popular methods for outlier detection, mainly thanks

to their simplicity as well as the reasonable accuracy (Brant 1990, Milton 1999). Despite their

popularity, each of these two methods has well-known disadvantages. Specifically for Tukey’s
boxplot, we note that the fence coefficient k is free of sample size, yielding the so-called “one-size-
fits-all” fences to label the outliers (McGill et al. 1978, Sim et al. 2005). Although improvements

on the sample size adjusted boxplots do exist in the literature, most of them are either not easy to

implement (Sim et al. 2005, Banerjee and Iglewicz 2007) or lack justification (Barbato et al. 2011).

For more details, see Section 2. On the other hand, Chauvenet’s criterion uses the sample mean and

standard derivation to perform the test, and consequently, it is often very sensitive to the included

outliers and, hence, may not provide a robust method for outlier detection. For further illustration,

see the toy example in Section 3.1.

In this paper, by combining Tukey’s boxplot and Chauvenet’s criterion, we introduce a new
boxplot, namely the Chauvenet-type boxplot, with the fence coefficient determined by an exact
control of the outside rate per observation. Our new outlier criterion not only maintains the sim-

plicity of the boxplot from a practical perspective, but also serves as a robust Chauvenet’s criterion.

Simulation study and a real data analysis on the civil service pay adjustment in Hong Kong also

demonstrate that the Chauvenet-type boxplot performs extremely well regardless of the sample

size, and can therefore be highly recommended for practical use to replace both Tukey’s boxplot

and Chauvenet’s criterion. The remainder of the paper is organized as follows. In Section 2, we

review the existing boxplots for outlier detection that incorporate the sample size into the construc-

tion of the lower and upper fences. In Section 3, we first review Chauvenet’s criterion and then

propose our new boxplot that is a combination of Chauvenet’s criterion and the classic boxplot for

detecting outliers. In Section 4, we conduct simulation study and real data analysis to compare

the performance of the new and existing boxplots as well as Chauvenet’s criterion. In Section 5,

we further extend the Chauvenet-type boxplot to handle non-normal data for outlier detection and

demonstrate by simulations that our new criterion performs also very well. Lastly, the paper is

concluded in Section 6 with some discussion and future directions.

3

---

<!-- PAGE 4 -->

2 Existing boxplots for outlier detection

As is known, Tukey’s box-and-whisker plot is very appealing in descriptive statistics, mainly thanks

to its simplicity and low sensitivity to outlier distortion. On the other hand, however, the whiskers

in Tukey’s boxplot or some of its variants are free, or nearly free, of the sample size of the data so
that they yield a one-size-fits-all rule for outlier detection. In this section, we give a brief review of
the major developments of boxplots that aim to incorporate the sample size into the fences. For ease

of presentation, we will assume the data is normally distributed in the next three sections, whereas

the extensions to non-normal or skewed data will be presented in Section 5.

Let X1, . . . , Xn be a sample of size n from the normal distribution N (µ, σ2), where µ is the
mean and σ2 > 0 is the variance. Let also Q1 and Q3 be the first and third quartiles of the data,
respectively. To construct the boxplot, we define the lower and upper fences as

LFn = Q1 − kn × IQR and UFn = Q3 + kn × IQR,

(1)

where IQR = Q3 − Q1 is the interquartile range and kn is the fence coefficient depending on
the sample size. Hoaglin et al. (1986) termed the some-outside rate per sample, denoted by α, as
the probability that one or more observations in the normal sample will be wrongly classified as

outliers. To control the some-outside rate, the outlier region is then set to satisfy

P (one or more of X1, . . . , Xn ∈ (−∞, LFn) ∪ (UFn, ∞)) = α.

(2)

In other words, if an observation X is either smaller than LFn or larger than UFn, then it will be
labeled as an α-outlier in the boxplot. Hoaglin et al. (1986) further termed the outlier labeling rule
to formally describe Tukey’s outlier flagging procedure.

Observing that the exact solution of kn satisfying Eq. (2) is rather complicated, Hoaglin et al.
(1986) proposed a multistep approximation procedure to determine the choices of kn in the boxplot
for samples with normal data. One main disadvantage of their approximation procedure is that

the statistical expertise and decision are needed in each step, which will unavoidably result in the

propagation of approximation errors. In view of this, Hoaglin and Iglewicz (1987) further applied
the simulation to obtain the numerical values of kn for normal samples. Specifically, by converting
the boxplot outlier labeling rule to a formal outlier identification testing procedure, they found the
value of kn to be close to 2.2 for α = 0.05 and n up to 300.

2.1 Boxplots with exact some-outside rate

For the boxplots with some-outside rate per sample, Sim et al. (2005) made some extra efforts to
(2). Let X(1) = min{X1, . . . , Xn} and X(n) =
derive the exact solution of kn satisfying Eq.

4

---

<!-- PAGE 5 -->

max{X1, . . . , Xn} be the minimum and maximum values of the sample. Note that the event
{one or more of X1, . . . , Xn ∈ (−∞, LFn) ∪ (UFn, ∞)} is the union of two disjoint compound
events A1 = {X(n) > UFn} and A2 = {X(1) < LFn, X(n) ≤ UFn}. Under the exact control
of the some-outside rate, the requirement on (2) implies that P (A1) + P (A2) = α. In addition,
the standardization procedure to X1, . . . , Xn can be further applied so that the sample is free of µ
and σ. In this section, for simplicity of notation, we directly regard X1, . . . , Xn to be the standard
normal data. Finally, by the property that the order statistics of the sample form a Markov chain
(David and Nagaraja 2003), an exact expression for kn satisfying Eq. (2) can be derived as

(cid:90) ∞

(cid:90) ∞

−∞

x1

(cid:8)1 − IGu(yu)(n − u, 1) (cid:2)1 − IGl(yl)(1, l − 1)(cid:3) × fQ1,Q3(x1, x3)(cid:9) dx3dx1 = α,

where Gl(yl) = Φ(yl)/Φ(x1) with yl = x1 − kn(x3 − x1), Gu(yu) = [Φ(yu) − Φ(x3)]/[1 − Φ(x3)]
with yu = x3 + kn(x3 − x1), Ip(a, b) = (cid:82) p
0 ta−1(1 − t)b−1dt/B(a, b) is the incomplete beta function,
and fQ1,Q3(x1, x3) is the joint probability density function of Q1 and Q3. For more details, see Eqs.
(7) and (8) in Sim et al. (2005) together with the associated text.

Next, to solve kn from the above question, Sim et al. (2005) further applied the multivariate
quadrature rule to numerically approximate the double integral, and then applied a direct search
or Monte Carlo integration algorithm to search for the value of kn that yields an exact control of
the some-outside rate per sample. For practical use, they also provided some numerical values of
kn in their Table 1 together with an approximation formula. Taken the normal distribution with
α = 0.05 and n = 4m + 1 with m ∈ {2, 3, . . . , 124} as an example, the fence coefficient with exact
some-outside rate (ER) is approximated as

n ≈ exp{4.01761 − 2.35363 ln(n) + 0.64618 ln2(n) − 0.07893 ln3(n) + 0.00368 ln4(n)}.
kER

(3)

For more numerical approximations with other values of α and n, one may refer to Table A.1 from
their Appendix, in which the maximum absolute deviation δ between the true and approximated
values of kER

n were also given.

2.2 Boxplots with tolerance limits

As an alternative, Sim et al. (2005) further applied the tolerance interval, an important statistical tool

in reliability and quality control, to construct the fences of the boxplot. A tolerance interval is an
interval determined from a random sample in such a way that one may have a specified 100γ% level
of confidence that the interval will cover at least a specified β proportion of the sampled population.
For more on tolerance intervals, one may refer to Guttman (1970), Patel (1986), and Liao and Iyer
(2004). For a certain distribution, let f (x) be the probability density function and F (x) be the

5

---

<!-- PAGE 6 -->

cumulative distribution function. Let also L(X) = L(X1, . . . , Xn) and U (X) = U (X1, . . . , Xn)
be two statistics with L(X) < U (X). Then with the probability coverage of the random interval
W = (cid:82) U (X)
L(X) f (x)dx = F (U (X)) − F (L(X)), the interval [L(X), U (X)] defines a two-sided
(γ, β) tolerance interval if P (W ≥ β) = γ, where γ and β are two specified probability values.

As a good example, the tolerance interval with L(X) = ¯X − kS and U (X) = ¯X + kS has
been widely used in quality control (Guenther 1977), where ¯X is the sample mean and S is the
sample standard deviation. Now with the boxplot, Sim et al. (2005) constructed a (γ, β) tolerance
interval with L(X) and U (X) being the lower and upper fences in (1), respectively. Observations
that fall outside the tolerance limits are labeled as outliers. Then by letting β = 1 − α, the value of
kn is defined to satisfy P (P (all of X1, . . . , Xn ∈ (LFn, UFn) ≥ 1 − α)) = γ, or equivalently,

(cid:18)(cid:90) UFn

P

LFn

f (x)dx ≥ 1 − αn

= γ,

(cid:19)

where αn = 1 − (1 − α)1/n. Moreover, by the symmetry of the normal distribution, the value
of kn can be determined from the equation P (P (X < LFn) ≤ αn/2) = γ. Finally, numerical
approximation using the quadrature rule needs to be implemented for computing the integral, fol-

lowed by a direct search algorithm or Monte Carlo integration algorithm to search for the value
of kn. For practical use, the authors also provided the numerical values of kn in their Table 2 for
different combinations of (α, γ, n), together with the approximation formulas in Table A.2. Taken
the normal distribution with α = 0.05, γ = 0.9 and n = 4m + 1 with m ∈ {2, 3, . . . , 124} as an
example, the fence coefficient with tolerance limits (TL) is approximated as

n ≈ exp{4.45171 − 2.44501 ln(n) + 0.64990 ln2(n) − 0.07851 ln3(n) + 0.00365 ln4(n)}.
kTL

(4)

2.3 Boxplots with asymptotic fences

In view of the complexity in deriving the exact expression of kn satisfying Eq. (2), Iglewicz and
Banerjee (2001) and Banerjee and Iglewicz (2007) proposed an alternative solution based on the
asymptotics. Specifically, they first derived the limiting solution of kn from Eq. (2) when n goes
to infinity, and then regress the fitted values back to smaller sample sizes. By the symmetry of the
normal distribution and the fact that {one or more of X1, . . . , Xn ∈ (−∞, LFn) ∪ (UFn, ∞)} =
{X(1) < LFn or X(n) > UFn}, Banerjee and Iglewicz (2007) thus simplified the solution to Eq.
(2), approximately, as the solution to the equation of

P (cid:0)X(n) ≤ Q3 + kn × IQR(cid:1) = 1 − α/2.

Finally, since P (X(n) ≤ x) = [P (X1 ≤ x)]n, it suffices to solve P (X1 ≤ Q3 + kn × IQR) =
(1 − α/2)1/n for the value of kn.

6

---

<!-- PAGE 7 -->

For normal data, as mentioned in Section 2.1, the solution of kn to the above question does not
depend on µ and σ. Thus for simplicity, we assume that the data is sampled from N (0, 1) with
Φ(x) being the cumulative distribution function. When n is sufficiently large, by replacing Q1 by
Φ−1(0.25) and Q3 by Φ−1(0.75), it leads to the limiting solution as kn = [Φ−1(1 − α/2)1/n) −
Φ−1(0.75)]/(Φ−1(0.75) − Φ−1(0.25)) = [Φ−1(1 − α/2)1/n) − 0.6745]/1.349. Finally, on the basis
of a simulation study for smaller sample sizes, Banerjee and Iglewicz (2007) recommended their

fence coefficient with asymptotic fences (AF) as

kAF
n ≈ an ×

Φ−1 (cid:0)(1 − α/2)1/n(cid:1) − 0.6745
1.349

,

(5)

where an is the smoothed adjustment value with an = 1+8.9764n−1−126.6262n−2+1531.7064n−3−
10729.3439n−4 for n < 2000, and an = 1 for n ≥ 2000.

2.4 Boxplots with empirical considerations

Recall that Tukey’s outlier flagging procedure takes a constant k when constructing the lower and
upper fences, yielding a one-size-fits-all boxplot for labeling the potential outliers. To take into

account the sample size, unlike those complicated procedures in the previous sections that control

either the some-outside rate or the tolerance limit, Barbato et al. (2009) suggested a modified IQR
method based on some empirical considerations (EC). Specifically, by modifying IQR with IQR[1+
0.1 ln(n/10)], their fence coefficient associated with k = 1.5 is given as

kEC
n = 1.5 × [1 + 0.1 ln(n/10)] .

(6)

Note that kEC
is monotonically increasing with n, and so is the interval length consisting of the
two fences, in such a way that the dependence on the sample size is introduced into the boxplot.

n

In addition, as stated by Barbato et al. (2011), their boxplot outlier labeling rule retains its primary

advantages, including simplicity and the lack of need for iteration, thanks to the robust estimate of

spread achieved by excluding both tails.

We are not aware of any newer developments for constructing the sample size adjusted boxplots

with univariate normal data, expect for those with non-normal or skewed data for which we will

discuss later in Section 6. It is also noteworthy that, during the last decade, researchers have turned

their main attention to other types of boxplots including, for example, boxplots for functional data

(Hyndman and Shang 2010, Sun and Genton 2011, Dai and Genton 2018, Qu and Genton 2022),

boxplots for circular data (Abuzaid et al. 2012, Buttarazzi et al. 2018), boxplots for contours, curves

and paths (Whitaker et al. 2013, Mirzargar et al. 2014, Raj et al. 2017), and boxplots for large data

(Hofmann et al. 2017).

7

---

<!-- PAGE 8 -->

3 Chauvenet-type boxplot

As reviewed in Section 2, the whiskers in Tukey’s boxplot are free of the sample size of the data,

yielding the so-called “one-size-fits-all” criterion for outlier detection. Although improvements on

the sample size adjusted boxplots do exist in the literature, most of them are either not easy to

implement or lack justification. As another example for illustration, on the basis of Hoaglin et al.

(1986) and Hoaglin and Iglewicz (1987)’s boxplot outlier labeling rules, Frigge et al. (1989) further

conducted a survey on popular software packages to standardize the fence coefficient selection for

boxplot construction. It is noted, however, that they finally recommended to use Tukey (1977)’s
fence constants of 1.5 or 3 as the default value in the boxplot. This, from another perspective,
shows that the sample size adjusted whiskers in their boxplot papers in 1986 and 1987 may not be

very practical for outlier detection.

3.1 Chauvenet’s criterion

Apart from the boxplot that uses the lower and upper quartiles, another common approach is to
construct the outlier regions based on the mean ( ¯X) and standard deviation (S) of the sample data.
Among this category, the 3-sigma limits are the best known in the quality control chart (Pukelsheim
1994, Wheeler and Chambers 2010), by which a data point will be labeled as a suspected outlier if
outside the interval [ ¯X −3S, ¯X +3S]. As can be seen, this method is relatively simple to implement,
and in addition, the constant 3 is not a must as the multiplier of the standard deviation. For instance,
[ ¯X −2S, ¯X +2S], [ ¯X −2.5S, ¯X +2.5S] and [ ¯X −4S, ¯X +4S] are also occasionally used, depending
on whether a more relaxed or strict control is desired. More interestingly, with a constant time of
sigma clipping, we note that the 3-sigma limits work in a similar way as Tukey’s whiskers with a
constant time of IQR as the length. Taking the normal data as an example, Tukey’s outlier labeling
rule with kn = 1.5 or kn = 1.72 is asymptotically equivalent to the 2.62-sigma or 3-sigma clipping,
respectively (Morales et al. 2021).

To incorporate the sample size into the sigma clipping rules, the first rigorous test using the

probability theory was proposed by Peirce in 1852, which is also known as Peirce’s criterion (Peirce
1852, Gould 1855, Peirce 1878). Peirce’s test is based on what are now called the Z-scores, by
which any observations with |Z| > c will be rejected, where c depends on both the sample size
and the number of suspected outliers. Due to the complicated form of c, however, Peirce’s test is
not easy to implement which greatly hinders its popularity for practical use. And in fact, it was
soon superseded by an alternative called Chauvenet’s criterion, which identifies a data point as

an outlier if the probability of obtaining a value at least as extreme as the observed one is less than
0.5/n, where n is the size of the sample. Statistically, by letting X1, . . . , Xn be a random sample

8

---

<!-- PAGE 9 -->

from N (µ, σ2) with ¯X as the sample mean and S as the sample standard deviation, Chauvenet
(1863) first computed the deviation of each data point from the mean as Di = |Xi − ¯X|/S, where
i = 1, . . . , n. He then set cn = Φ−1(1 − 0.25/n) as the threshold, and declared each data point
with deviation Di greater than cn as a suspected outlier. Or equivalently, if we present the criterion
using the sigma clipping, then a data point will be labeled as an outlier if outside the interval

[ ¯X − cnS, ¯X + cnS].

(7)

To summarize, Chauvenet’s criterion will reject, on average, half an observation of genuine data

from the normal distribution regardless of the sample size.

As mentioned in Section 1, Chauvenet’s criterion has been widely used in many different fields

thanks to its simplicity and effectiveness (Ross 2003), as well as its usage spread across government

laboratories, industry, and universities. As a more recent example, Chauvenet’s criterion and its
modified version have been adopted for outlier detection by the very popular toolbox, IsoplotR,
for geochronology (Vermeesch 2018), which has been cited more than 2500 citations in Google

Scholar as of December 2024. Despite its popularity, Chauvenet’s criterion has drawbacks. An

obvious limitation is that it can be very sensitive to the included outliers and, hence, may not

provide a robust method for outlier detection.

To illustrate why Chauvenet’s criterion is lack of robustness, we also consider a toy exam-
ple with n = 9 observations, where X1, . . . , X7 are a random sample of size 7 from the stan-
dard normal distribution and X8 = X9 = 100 are two contaminated data points. For ease
of presentation, we further sort the observations in ascending order so that the whole data set
is X = {−1.938, −1.177, −0.854, −0.353, 0.890, 0.916, 1.741, 100, 100}. Then with the sample
mean ¯X = 22.136 and standard deviation S = 44.160, the deviations of the data are given as

D =

|X − ¯X|
S

= {0.545, 0.528, 0.521, 0.509, 0.481, 0.481, 0.462, 1.763, 1.763}.

Finally, since the maximum deviation Dmax = 1.763 is less than the threshold c9 = Φ−1(1 −
0.25/9) = 1.915, Chauvenet’s criterion will hence declare no data point as suspected outliers,
although the last two are clearly contaminated.

3.2 A new boxplot criterion for outlier detection

As seen from the above toy example, Chauvenet’s criterion, and more generally the sigma clipping

rules, suffer from the included outliers via the contaminated sample mean and standard deviation.

To improve the robustness, better estimates of the mean and standard deviation ought to be con-

sidered, e.g. using the quantile information as given in Tukey’s boxplot. On the other hand, as

9

---

<!-- PAGE 10 -->

reviewed in Section 2, Tukey’s outlier labeling rule and its existing variants are themselves not per-

fect in the way of incorporating the sample size. To further improve boxplots for outlier detection,

effective strategies involving the sample size adjusted sigma clipping can be incorporated.

Inspired by this, we propose to take advantage of both Tukey’s boxplot and Chauvenet’s crite-

rion. More specifically, through the fusion of these two classic technologies, we are able to intro-

duce a new boxplot criterion for more accurately and more robustly labeling the outliers of the data.
By formula (1), recall that the lower and upper fences in Tukey’s boxplot are LFn = Q1 −kn ×IQR
and UFn = Q3 + kn × IQR. Now to apply Chauvenet’s criterion to determine the kn value, we
first transform the boxplot fences from the two quartiles, Q1 and Q3, back to the sample mean and
standard deviation. For normal data, by Tukey (1977) we can apply the midhinge (Q1 + Q3)/2 to
estimate the sample mean, yielding Q1 + Q3 ≈ 2 ¯X; Further by Higgins et al. (2019), we apply
(Q3 − Q1)/1.35 to estimate the sample standard deviation, yielding Q3 − Q1 ≈ 1.35S. Solving the
above two equations, we have Q1 ≈ ¯X − 0.675S and Q3 ≈ ¯X + 0.675S. Finally, by plugging them
into (1), the new lower and upper fences represented by the sample mean and standard deviation
can be expressed as LFn = ¯X − (1.35kn + 0.675)S and UFn = ¯X + (1.35kn + 0.675)S.

Now to fuse Tukey’s boxplot with Chauvenet’s criterion, we apply the upper 0.25/n quantile
of the standard normal distribution, i.e. cn = Φ−1(1 − 0.25/n), as the threshold for labeling
anomalous observations. This leads to 1.35kn + 0.675 = Φ−1(1 − 0.25/n), or equivalently, kn =
Φ−1(1 − 0.25/n)/1.35 − 0.5. Taken together, the lower and upper fences of our new boxplot
criterion for outlier detection are, respectively,

LFChau
n

= Q1 − kChau

n × IQR and UFChau

n

= Q3 + kChau

n × IQR,

where the fence coefficient associated with Chauvenet’s criterion is

kChau
n

=

Φ−1(1 − 0.25/n)
1.35

− 0.5.

(8)

(9)

We refer to the above boxplot with new whiskers as the Chauvenet-type boxplot. With the new
fence coefficient kChau
in (9), the Chauvenet-type boxplot not only provides an exact control of
the outside rate per observation, but also well maintains the simplicity of the boxplot from the

n

perspective of practice.

Lastly, to demonstrate that our new boxplot criterion is more robust for outlier detection than
Chauvenet’s criterion, we revisit the toy example in Section 3.1. We have Q1 = −0.854 and
Q3 = 1.741, which are indeed the 3rd and 7th observations respectively. Further by (8) and (9),
we have kChau
] = [−3.237, 4.124]. Finally, observing
that the two contaminated data points with value 100 are far beyond the upper fence at 4.124,

= 0.918, and consequently, [LFChau

, UFChau
n

n

n

our new boxplot criterion for outlier detection will thus declare them as extreme outliers. On the

10

---

<!-- PAGE 11 -->

other hand, the lower and upper limits using Chauvenet’s criterion are given as ¯X ± 1.915S =
[−62.430, 106.702], providing a very wide interval that contains all 9 observations, and hence fail
to declare any anomalous data points. To conclude, it is evident that our new boxplot criterion has

provided a robust version of Chauvenet’s criterion, in such a way that the lower and upper fences

will no longer be sensitive to the extreme values when they present.

3.3 Further exploration

When the data is normal, the following theorem establishes an asymptotic equivalence between our

new boxplot criterion and Chauvenet’s criterion for outlier detection, with the proof being relegated

to Section S1 of the online Supplementary Material.

Theorem 1. For normal data, the outlier region of the Chauvenet-type boxplot is asymptotically
equivalent to that of Chauvenet’s criterion. More specifically by (7) and (8), we have

¯X − cnS ≃ Q1 − kChau
¯X + cnS ≃ Q3 + kChau

n × IQR,
n × IQR,

(10)

(11)

where ≃ denotes the asymptotic equivalence such that if an ≃ bn, then an/bn → 1 as n → ∞.

By Theorem 1, the Chauvenet-type boxplot provides a comparable performance to Chauvenet’s
criterion when the normal data is not contaminated. But when the data contains outliers, both ¯X
and S may be dramatically affected so that the lower and upper thresholds of Chauvenet’s criterion
in (7) tends be wider, or much wider, than is expected. In contrast, our new boxplot criterion will

be statistically resistant to the presence of outliers. Specifically by the definition in Huber (2004),
the breakdown point of our new boxplot criterion will be as large as 25% of the whole data. In
other words, when the number of outliers do not exceed 25%, the lower and upper fences in (8)
for our new boxplot criterion will remain unchanged. Taking the toy example for illustration, with
two contaminated data being 100, the percentage of the outliers is 2/9 = 22.2% < 25% and so
they will not affect the outlier region. This explains why our new boxplot criterion can successfully

detect the two anomalous data points, whereas Chauvenet’s criterion fails to do so due to the very

wide interval (7) caused by the contaminated sample mean and standard deviation.

Next, to explore the finite sample performance of the Chauvenet-type boxplot, we further plot

n

in Figure 1 with the sample size ranging from 8 to 2000. And for comparison,

the values of kChau
the existing fence coefficients reviewed in Section 2 are also ploted, including the fence coefficient
kER
n in (4), the fence coefficient kAF
in (3), the fence coefficient kTL
n in (5), and the fence coefficient
n
kEC
in (6). By Figure 1, it is evident that the existing sample size adjusted methods all provide a
n

11

---

<!-- PAGE 12 -->

Figure 1: The sample size adjusted fence coefficients for the new and existing boxplots, where n
ranges from 8 to 2000. The dotted line represents the fence coefficient kER
in (3), the dashed line
n in (4), the dash-dotted line represents the fence coefficient kAF
represents the fence coefficient kTL
n
in (5), the long-dashed line represents the fence coefficient kEC
in (6), and the solid line represents
our new fence coefficient kChau
in (9). Lastly, the fence constant of k = 1.5 in Tukey’s boxplot is
also given for reference.

n

n

n

longer whisker, and hence a more stringent criterion, than our new boxplot criterion for labeling

the suspected outliers. We also note that our new fence coefficient is much closer to Tukey’s fence
constant with k = 1.5, and in particular, the two fence coefficients will be the same when n = 72.
In other words, with the sample size less than 72, we recommend a whisker even shorter than that

in Tukey’s boxplot for outlier detection, in a way to more effectively increase the detection power

in (3) and kTL
n

for outliers. In contrast, we observe that the two fence coefficients in Sim et al. (2005), including
kER
in (4), both display a decreasing pattern when n is small which may not be
n
reasonable. While for the fence coefficient kAF
in (5), it has a rapidly increasing trend when n is
less than 20, thus yielding a less-smooth function of the sample size.

n

12

---

<!-- PAGE 13 -->

3.4 R package

To increase the visibility of the work, a user-friendly R package named ‘ChauBoxplot’ has also

been officially released on CRAN. To install and load the package, one may enter the following

commands in the R console:

> install.packages("ChauBoxplot")
> library(ChauBoxplot)

The new package consists of two main functions, chau boxplot() and geom chau boxplot(), for
graphically drawing the Chauvenet-type boxplot. For the first function, it can be operated the same
way as boxplot() in ‘base R’, except that the new fence coefficient kChau
in (9) is now adopted
rather than the default k = 1.5. For the second function, it can also be operated the same way as
geom boxplot() in ‘ggplot2’. Lastly, for reference, the source files and example codes are freely
accessible on GitHub at https://github.com/tiejuntong/ChauBoxplot.

n

4 Comparison of the boxplots

We compare the performance of the new and existing boxplots for outlier detection using normal

data in Section 4.1, non-normal data in Section 4.2, and real data in Section 4.3. Note that the sam-

ple size adjusted whiskers, as reviewed in Section 2, are seldom used in practice due to the difficulty

to implement or lack of justification. Thus to save space, we will only present the comparison re-
sults for the Chauvenet-type boxplot with the fence coefficient kChau
in (9) and the classic Tukey’s
boxplot with the fence coefficient k = 1.5. We will demonstrate that our new boxplot criterion
associated with the Chauvenet-type boxplot is not only simple and practical, but also more accurate

n

and robust in labeling outliers.

4.1 Normal data

Given a total sample size of n, we generate the first n − 2 observations as a random sample from
the standard normal distribution, and designate the last two observations as contaminated data with
Xn−1 = 5 and Xn = 6. Then with n = 50, 500, 5000 and 50000, we plot the simulated data in
Figure 2 using Tukey’s boxplot (T.boxplot) and the Chauvenet-type boxplot (C.boxplot). From the

figure, we note that Tukey’s boxplot will label more and more genuine data mistakenly as outliers
when the sample size becomes larger. As an example, with set.seed(1863) in R, Tukey’s boxplot
will label a total of 3, 48 and 357 suspected outliers when n = 500, 5000 and 50000, respectively.
By excluding the two contaminated data, the remaining 1, 46 and 355 outliers are indeed genuine

data from the standard normal distribution and so are wrongly labeled, which coincides with the

13

---

<!-- PAGE 14 -->

well-known statement that “if the data is sampled from the normal distribution, then about 0.7% of
them will lie outside the two fences of the boxplot” (Hubert and Vandervieren 2008). While for the
Chauvenet-type boxplot, it labels a total of 2, 2, 2 and 3 suspected outliers for the simulated data

with 4 different sample sizes, respectively. If we further exclude the two contaminated data, it then

only labels 0, 0, 0 and 1 genuine data as outliers by mistake for each boxplot. This coincides with

Chauvenet’s criterion that it will reject, on average, half an observation of genuine data from the

normal distribution, regardless of how large the sample size is.

4.2 Non-normal data

For non-normal data, we first consider two common distributions. One is the chi-square distribu-
tion, which is right skewed, and the other is Student’s t distribution, which is symmetric but heavy
tailed. We also consider 8 and 30 to represent the small and large degrees of freedom associated

with each distribution, but to save space, we only present the simulation results for 8 degrees of
freedom in the main text. Then with n = 50, 500, 5000 and 50000, we generate sample data from
the two distributions and then plot them in Figures 3 and 4, respectively, using Tukey’s boxplot

(T.boxplot) and the Chauvenet-type boxplot (C.boxplot). As is seen, there is no contaminated data

involved in this simulation; in other words, this study does not suffer from any real outliers. Nev-

ertheless, the two figures show that both Tukey’s boxplot and the Chauvenet-type boxplot have

wrongly labelled many outliers, especially when the sample size is large. Notably, a similar pattern

has also been observed from other skewed or heavy tailed distributions, including, but not limited

to, the beta, exponential, gamma, and log-normal distributions. Fore more details, please refer to

the boxplots in the online Supplementary Material.

For a closer comparison, we note that the two boxplots perform similarly when n = 50, mainly
because the fence coefficient by Chauvenet’s criterion, kChau
= 1.41, is very close to Tukey’s
coefficient at k = 1.5. When the sample size becomes larger, both of the boxplots will increasingly
label more genuine data as outliers, but our new boxplot criterion is relatively much better. Taking
set.seed(1863) again in R, for the χ2
8 distribution with n = 500, 5000 and 50000 respectively,
Tukey’s boxplot labels a total of 13, 102 and 1102 suspected outliers, whereas our new boxplot
only labels 4, 18 and 106 suspected outliers. And for the t8 distribution with n = 500, 5000 and
50000 respectively, Tukey’s boxplot labels a total of 8, 117 and 1104 suspected outliers, whereas

50

our new boxplot only labels 3, 18 and 90 suspected outliers. To conclude, although not perfect, our

newly developed Chauvenet-type boxplot has the capacity of labeling less “false positive” outliers

thanks to the sample size adjusted fences, especially for large sample sizes.

14

---

<!-- PAGE 15 -->

Figure 2: Outlier detection for normal data using Tukey’s boxplot (T.boxplot) and the Chauvenet-

type boxplot (C.boxplot), where the data is generated from the standard normal distribution with
two contaminated data as 5 and 6. With set.seed(1863) in R, Tukey’s boxplot labels a total of 2,
3, 48 and 357 suspected outliers, and the Chauvenet-type boxplot labels a total of 2, 2, 2 and 3
suspected outliers, for the simulated data with n = 50, 500, 5000 and 50000, respectively. Lastly,
the double glyph, consisting of a cross and a dot, indicates that the observation is both contaminated

data and labeled as an outlier.

15

---

<!-- PAGE 16 -->

Figure 3: Outlier detection for skewed data using Tukey’s boxplot (T.boxplot) and the Chauvenet-

type boxplot (C.boxplot), where the data is generated from the chi-square distribution with 8 de-
grees of freedom. With set.seed(1863) in R, Tukey’s boxplot labels a total of 0, 13, 102 and 1102
suspected outliers, and the Chauvenet-type boxplot labels a total of 0, 4, 18 and 106 suspected
outliers, for the simulated data with n = 50, 500, 5000 and 50000, respectively.

16

---

<!-- PAGE 17 -->

Figure 4: Outlier detection for heavy tailed data using Tukey’s boxplot (T.boxplot) and the
Chauvenet-type boxplot (C.boxplot), where the data is generated from Student’s t distribution with
8 degrees of freedom. With set.seed(1863) in R, Tukey’s boxplot labels a total of 1, 8, 117 and
1104 suspected outliers, and the Chauvenet-type boxplot labels a total of 1, 3, 18 and 90 suspected
outliers, for the simulated data with n = 50, 500, 5000 and 50000, respectively.

17

---

<!-- PAGE 18 -->

4.3 Real data

For real data, we consider the civil service pay adjustment in Hong Kong, where the data can be
downloaded from https://www.csb.gov.hk/english/admin/pay/55.html for the
annual tax year which runs from April 1 to March 31 of the following year. In the twenty-four tax

years since 2001, civil servants in Hong Kong had their pay frozen or cut a total of eight times. In

particular, as a consequence of the SARS outbreak, they suffered from two immediate pay cuts in

2003-2004 and 2004-2005, followed by two pay freezes in 2005-2006 and 2006-2007. Since 2007,

the economic situation of Hong Kong has improved significantly, but still encountered two adverse

events thereafter. The first was the global financial crisis between mid 2007 and early 2009, which

resulted in a pay cut of 5.38% for the upper-level staff and a pay freeze for the lower and mid-

level staff in the tax year of 2009-2010. And the second was the economic turmoil following the

COVID-19 pandemic, which also prompted a pay freeze for two consecutive years in 2020-2021

and 2021-2022.

As can be seen, the annual rate of pay adjustment serves as an important index for the economic

development of Hong Kong.

In arriving at this pay adjustment rate, a thorough consideration

was often taken into account including six key factors under the established annual civil service

pay adjustment mechanism. In this study, using the annual pay adjustment, we are interested in

examining whether the existing or new outlier criteria can identify the pay freeze or pay cut, caused

by the global financial crisis or the COVID-19 pandemic, as contaminated data. Noting that the pay

adjustment for the lower and mid-level staff are always the same, we thus combine these two bands

and refer to them as the “junior civil servants” for simplicity. While for the staff in the upper band,

we refer to them as the “senior civil servants”. Lastly, for outlier detection using the three criteria,

we report the pay adjustment rates since 2007 in Table 1 for both the junior and senior groups, each
with n = 18 annual observations.

For junior civil servants, the rates of pay adjustment range from 0% to 6.16%, together with
Q1 = 2.61%, Q3 = 4.70%, and n = 18. The lower and upper fences of Tukey’s boxplot with k =
1.5 are LF = Q1 − k × IQR = −0.53% and UF = Q3 + k × IQR = 7.84%. Since no rate is outside
the interval [LF, UF], Tukey’s boxplot fails to detect the 3 pay freezes with rate 0% as contaminated
= Φ−1(1 − 0.25/n)/1.35 − 0.5 =
data. Next, to apply the Chauvenet-type boxplot, with kChau
1.13, the lower and upper fences are given as

n

LFChau
n
UFChau
n

= Q1 − kChau
= Q3 + kChau

n × IQR = 0.25%,
n × IQR = 7.07%.

Noting that the rate 0% is below the lower fence, we therefore claim the 3 pay freezes in 2009-2010,

18

---

<!-- PAGE 19 -->

Table 1: The annual rates of pay adjustment in Hong Kong for the lower and mid-level staff (Junior

civil servants) and the upper-level staff (Senior civil servants) since 2007. Among the 18 tax years,

junior civil servants had suffered a total of 3 pay freezes in 2009-2010, 2020-2021 and 2021-2022.

And senior civil servants had suffered a pay cut of 5.38% in 2009-2010, followed by 2 pay freezes

in 2020-2021 and 2021-2022.

Tax year

Junior civil servants Senior civil servants

2024-2025

2023-2024

2022-2023

2021-2022

2020-2021

2019-2020

2018-2019

2017-2018

2016-2017

2015-2016

2014-2015

2013-2014

2012-2013

2011-2012

2010-2011

2009-2010

2008-2009

2007-2008

3.00%

4.65%

2.50%

0.00%

0.00%

5.26%

4.51%

2.94%

4.68%

4.62%

4.71%

3.92%

5.80%

6.16%

0.56%

0.00%

5.29%

4.62%

3.00%

2.87%

2.50%

0.00%

0.00%

4.75%

4.06%

1.88%

4.19%

3.96%

5.96%

2.55%

5.26%

7.24%

1.60%

-5.38%

6.30%

4.96%

2020-2021 and 2021-2022 as contaminated data, or suspected outliers, that were caused by either

the global financial crisis or the COVID-19 pandemic. One main reason for this success is that, due
to the small sample size of n = 18, we are able to apply a smaller fence coefficient kChau
= 1.13 to
construct the outlier region. Finally, it is also interesting to point out that, if Chauvenet’s criterion
is considered, then ¯X = 3.51%, S = 2.08%, and cn = Φ−1(1 − 0.25/n) = 2.20. Further by (7),
the sigma clipping interval is given as [ ¯X − cnS, ¯X + cnS] = [−1.07%, 8.09%], which also fails to
detect 0% as a suspected outlier due to its sensitivity to the included outliers.

n

For senior civil servants, the rates of pay adjustment range from -5.38% to 7.24%. In addition,
we have Q1 = 2.04%, Q3 = 4.91%, ¯X = 3.09%, S = 2.92%, and n = 18. For Tukey’s boxplot,
the lower and upper fences are LF = −2.27% and UF = 9.22%. For the Chauvenet-type boxplot,

19

---

<!-- PAGE 20 -->

Figure 5: Tukey’s boxplot and the Chauvenet-type boxplot of the civil service pay adjustment in

Hong Kong since 2007. The left two panels are for junior civil servants, where the 3 outliers with

jitter in the second boxplot represent the 3 pay freezes in 2009-2010, 2020-2021 and 2021-2022.

The right two panels are for senior civil servants, with the outlier in both the boxplots represents

the pay cut in 2009-2010.

the lower and upper fences are LFChau
criterion, the sigma clipping interval is given as [ ¯X − cnS, ¯X + cnS] = [−3.33%, 9.52%].
is evident that all three criteria can detect the pay cut with rate -5.38% as an outlier of the pay

= 8.15%. And for Chauvenet’s
It

= −1.20% and UFChau

n

n

adjustment data, but none of them identifies the 3 pay freezes as suspected outliers. To clarify, with

the range from -5.38% to 7.24%, a rate of 0% is indeed close to the mid-range and hence does not

look abnormal. In other words, as also seen in Figure 5, the question of whether or not the rate 0%

is contaminated has largely been overshadowed by the abnormal rate -5.38%. Lastly, it is worth
pointing out that our lower fence LFChau
= −1.20% is much closer to 0% compared to the lower
fence LF = −2.27% and the lower limit ¯X − cnS = −3.33%. This shows that, among the three
criteria, our new boxplot criterion does have the greatest potential to label the pay freeze as unusual

n

pay adjustment for the civil servants in Hong Kong.

20

---

<!-- PAGE 21 -->

5 Chauvenet-type boxplot for non-normal data

In this section, we extend the Chauvenet-type boxplot to handle non-normal data for outlier detec-

tion. We first show how to construct the lower and upper fences of the boxplot using the gamma

distribution as an example, chosen to illustrate the method on a two-parameter distribution. Let
{X1, . . . , Xn} be a random sample of size n from Gamma(α, β), where α is the shape parameter
and β is the scale parameter (Casella and Berger 2002). This leads to the method of moments
estimates of the two parameters as
n ¯X 2
i=1(Xi − ¯X)2

i=1(Xi − ¯X)2
n ¯X

ˆβ =

ˆα =

and

(cid:80)n

(cid:80)n

.

We then treat Gamma(ˆα, ˆβ) as the distribution of the data, and let ˆF −1(·) represent its quantile
function. Note that ˆF −1(·) is a generic notation that also applies to other non-normal distributions,
as long as the distribution parameters can be properly estimated from the data.

5.1 A new boxplot criterion for non-normal data

Now to construct the new boxplot criterion for non-normal data, we let the lower and upper fences
n × IQR and UFn = Q3 + k′′
of the boxplot be LFn = Q1 − k′
n are the
fence coefficients. By the same spirit of Chauvenet’s criterion, we further set ˆF −1(0.25/n) and
ˆF −1(1 − 0.25/n) as the lower and upper thresholds for outlier detection, respectively. In other
words, Chauvenet’s criterion suggests to set the lower fence as LFn = ˆF −1(0.25/n) and the upper
fence as UFn = ˆF −1(1 − 0.25/n). By doing so, our new criterion will wrongly reject, on average,
a quarter observation from the upper tail and another quarter observation from the lower tail. In
addition, noting that Q1 ≈ ˆF −1(0.25) and Q3 ≈ ˆF −1(0.75), we can derive that

n × IQR, where k′

n and k′′

k′
n ≈

ˆF −1(0.25) − ˆF −1(0.25/n)
ˆF −1(0.75) − ˆF −1(0.25)

and

k′′
n ≈

ˆF −1(1 − 0.25/n) − ˆF −1(0.75)
ˆF −1(0.75) − ˆF −1(0.25)

.

(12)

In the special case when the data is normal, it is easy to verify that k′
= Φ−1(1 −
0.25/n)/1.35 − 0.5. Lastly, with the fence coefficients in (12), the lower and upper fences of our
new boxplot criterion can be constructed as

n = kChau
n

n = k′′

and

LFChau
n

= Q1 −

ˆF −1(0.25) − ˆF −1(0.25/n)
ˆF −1(0.75) − ˆF −1(0.25)

× IQR,

UFChau
n

= Q3 +

ˆF −1(1 − 0.25/n) − ˆF −1(0.75)
ˆF −1(0.75) − ˆF −1(0.25)

× IQR.

(13)

(14)

Lastly, to distinguish it with the Chauvenet-type boxplot in Section 3.2, we refer to the new boxplot
with fences (13) and (14) as the Chauvenet-type boxplot for non-normal data.

21

---

<!-- PAGE 22 -->

5.2 Simulation study

To evaluate the performance of the new boxplot for non-normal data, we revisit the two distribu-
tions in Section 4.2. We first consider the chi-square distribution with ν degrees of freedom. Let
{X1, . . . , Xn} be the sample data of size n, with ¯X being the sample mean and Q1 and Q3 being
the first and third quartiles. Then by the method of moments, we have

ˆν = ¯X.

n and k′′

Letting also ˆF −1(·) be the quantile function of the χ2
ˆν distribution, we can obtain the fence co-
efficients k′
n in (12), yielding further the outlier region of the Chauvenet-type boxplot as
(−∞, Q1 − k′
n × IQR) ∪ (Q3 + k′′
n × IQR, ∞). Finally, with ν = 8 and n = 50000, we gen-
erate the sample data from the χ2
8 distribution without contaminated data, and then plot the data
in Figure 6 using Tukey’s boxplot (T.boxplot), the Chauvenet-type boxplot (C.boxplot), Tukey’s

boxplot for non-normal data (T.boxplot.NN), and the Chauvenet-type boxplot for non-normal data

(C.boxplot.NN). More specifically for T.boxplot.NN, it is implemented using the ‘litteR’ package

in CRAN as the adjusted boxplot for skewed distributions by Hubert and Vandervieren (2008). Now
if we take set.seed(1863) in R, the simulated data will range from 0.22 to 43.09, with Q1 = 5.08,
Q3 = 10.24 and ˆν = ¯X = 8.02. Further by (12)-(14), it leads to k′
n = 5.58, and
[LFChau
] = [0.20, 39.02]. Lastly, observing that there are only two observations (39.66
n
and 43.09) above the upper fence and no observation below the lower fence, C.boxplot.NN thus

n = 0.94, k′′

, UFChau
n

only labels two suspected outliers among a total of 50000 observations. Among the other three

boxplots, however, the Chauvenet-type boxplot performs the best since it only labels 106 suspected

outliers as already seen in Section 4.2.

For the second simulation, we consider Student’s t distribution with ν degrees of freedom. Let
{X1, . . . , Xn} be the sample data with S2 being the sample variance and Q1 and Q3 being the first
and third quartiles. By equating the sample variance to the population variance, i.e. ν/(ν −2) = S2,
we have the estimated degrees of freedom as

ˆν = 2S2/(S2 − 1).

Letting also ˆF −1(·) be the quantile function of the tˆν distribution, we can thus have the outlier
region of the Chauvenet-type boxplot as (−∞, Q1 − k′
n × IQR, ∞). Finally,
with ν = 8 and n = 50000, we generate data from the t8 distribution and also plot the four boxplots
in Figure 6 as in the previous simulation. Taking set.seed(1863) in R again, the simulated data
ranges from −8.13 to 7.34, with Q1 = −0.70, Q3 = 0.71, ˆν = 2S2/(S2 − 1) = 8.02 and k′
n =
n = 6.41. This leads to [LFChau
k′′
] = [−9.77, 9.78], thus explaining why C.boxplot.NN
labels no outlier. Lastly, we note that the comparison results among the other three boxplots remain

n × IQR) ∪ (Q3 + k′′

, UFChau
n

n

22

---

<!-- PAGE 23 -->

Figure 6: Outlier detection for non-normal data using Tukey’s boxplot (T.boxplot), the Chauvenet-

type boxplot (C.boxplot), Tukey’s boxplot for non-normal data (T.boxplot.NN), and the Chauvenet-
type boxplot for non-normal data (C.boxplot.NN), where the data is generated from the χ2
8 and t8
distributions, respectively. With n = 50000 and set.seed(1863) in R, the Chauvenet-type boxplot
for non-normal data labels only 2 and 0 suspected outliers for each distribution. Among the other

three boxplots, the Chauvenet-type boxplot labels the least number of observations as outliers.

23

---

<!-- PAGE 24 -->

the same. For additional results on the boxplots with n = 50, 500 and 5000 from the χ2
distributions, please refer to the online Supplementary Material.

8 and t8

6 Conclusion

Tukey’s box-and-whisker plot is one of the most popular methods used for descriptive statistics,

but it is also known to be free of sample size, yielding the so-called “one-size-fits-all” fences for

outlier detection. The main purpose of this paper was to introduce a new boxplot criterion that can

more accurately, or more robustly, label the suspected outliers or contaminated data. In contrast to
Tukey’s boxplot with the whiskers being 1.5 or 3 times of the interquartile range (IQR), our new
boxplot tailored the whiskers’ length as kChau

n × IQR, where

kChau
n

=

Φ−1(1 − 0.25/n)
1.35

− 0.5

is the sample size adjusted fence coefficient determined by Chauvenet’s criterion, with n being the
sample size and Φ−1 being the quantile function of the standard normal distribution. Observing that
our new boxplot takes advantage of both Tukey’s boxplot and Chauvenet’s criterion, we referred
to it as the Chauvenet-type boxplot, with the lower and upper fences being specified as LFChau
=
n × IQR and UFChau
Q1 − kChau
n × IQR as in (8). In addition, we noted that kChau
= 1.5 when n = 72, and kChau
is an increasing function of n, with kChau
= 3 when n = 217, 282.
And in particular, when the sample size is less than 72, we even recommended a whisker shorter
than 1.5 × IQR for outlier detection, in a way to more effectively increase the detection power
of outliers. With the fence coefficient kChau
, the Chauvenet-type boxplot not only provides an
exact control of the outside rate per observation, but also maintains the simplicity of the boxplot

= Q3 + kChau

n

n

n

n

n

n

from a practical perspective. Moreover, from the perspective of Chauvenet’s criterion, our new

boxplot criterion can also serve as a robust Chauvenet’s criterion. Simulation study and a real data

analysis on the civil service pay adjustment in Hong Kong also demonstrated that the Chauvenet-

type boxplot performs extremely well regardless of the sample size, and can therefore be highly

recommended for practical use to replace both Tukey’s boxplot and Chauvenet’s criterion.

Lastly, we also presented in Section 5 that the Chauvenet-type boxplot can be further extended

to handle non-normal data for outlier detection. By numerical studies with the data generated from
the chi-square and t distributions, the Chauvenet-type boxplot for non-normal data can perfectly
do its job, and in particular by providing two different whiskers, our new criterion also effectively

prevents to label too many outliers from one side of the skewed data. On the other hand, we
noted that the fence coefficients k′
n derived in (12) require the non-normal distribution to
be known, which however may not be realistic in practice. If the underlying distribution of the

n and k′′

24

---

<!-- PAGE 25 -->

sample data is unknown, one may need to apply other statistical techniques, e.g. the nonparametric

methods, to estimate the distribution function. As another alternative, one may also apply some

existing techniques in the literature to label outliers for non-normal and in particular for skewed

data (Schwertman et al. 2004, D¨umbgen and Riedwyl 2007, Schwertman and de Silva 2007, Hubert

and Vandervieren 2008, Bruffaerts et al. 2014, Dovoedo and Chakrabort 2015, Shein and Fitrianto

2017, Walker et al. 2018, Zhao and Yang 2019, Rodu and Kafadar 2022). In particular, we noted

that Kimber (1990) applied the semi-interquartile ranges to construct the lower and upper fences,
yielding LF = Q1 −k(M −Q1) and UF = Q3 +k(Q3 −M ), and Carling (2000) further constructed
the lower and upper fences as a form of LF = M − k × IQR and UF = M + k × IQR, where M
is the sample median and k is the fence coefficient. Further research is warranted in this direction
to build more robust Chauvenet-type boxplots.

Supplementary Material

The online Supplementary Material gives the proof of Theorem 1 together with a supporting lemma

from the literature. It also provides a total of nine additional figures for non-normal boxplots with

other skewed or heavy tailed distributions to supplement the simulation studies in the main text.

Acknowledgments

The authors thank the editor, the associate editor, and the two reviewers for their constructive

comments that have led to a significant improvement of the paper, in particular on the quality of

the figures and the user-friendly R package ‘ChauBoxplot’ for implementing the Chauvenet-type

boxplot. Hongmei Lin’s research was supported in part by the National Natural Science Foundation

of China (12171310), the Shanghai “Project Dawn 2022” (22SG52), and the Basic Research Project

of Shanghai Science and Technology Commission (22JC1400800). Riquan Zhang’s research was

supported in part by the National Natural Science Foundation of China (12371272) and the Basic

Research Project of Shanghai Science and Technology Commission (22JC1400800). Tiejun Tong’s

research was supported in part by the General Research Fund of Hong Kong (HKBU12300123 and

HKBU12303421) and the Initiation Grant for Faculty Niche Research Areas of Hong Kong Baptist

University (RC-FNRA-IG/23-24/SCI/03).

25

---

<!-- PAGE 26 -->

Disclosure Statement

The authors report there are no competing interests to declare.

References

Abuzaid, A. H., Mohamed, I. B. and Hussin, A. G. (2012). Boxplot for circular variables, Stat

27: 381–392.

Andrews, D. F. (1974). A robust method for multiple linear regression, Technometrics 16: 523–531.

Andrews, D. F. and Pregibon, D. (1978). Finding the outliers that matter, Journal of the Royal

Statistical Society: Series B 44: 1–36.

Atkinson, A. C. (1994). Fast very robust methods for the detection of multiple outliers, Journal of

the American Statistical Association 89: 1329–1339.

Atkinson, A. C. and Riani, M. (2000). Robust Diagnostic Regression Analysis, New York: Springer.

Banerjee, S. and Iglewicz, B. (2007). A simple univariate outlier identification procedure designed

for large samples, Communications in Statistics–Simulation and Computation 36: 249–263.

Barbato, G., Barini, E. M., Genta, G. and Levi, R. (2011). Features and performance of some

outlier detection methods, Journal of Applied Statistics 38: 2133–2149.

Barbato, G., Genta, G. and Levi, R. (2009). Outlier Detection, CIRP STC P – Precision Engineering

and Metrology, Paris.

Barnett, V. and Lewis, T. (1994). Outliers in Statistical Data, 3rd Edition, Chichester: John Wiley.

Bates, S., Cand`es, E., Lei, L., Romano, Y. and Sesia, M. (2023). Testing for outliers with conformal

p-values, Annals of Statistics 51: 149–178.

Beckman, R. J. and Cook, R. D. (1983). Outliers..........s, Technometrics 25: 119–149.

Bhattacharya, S., Kamper, F. and Beirlant, J. (2023). Outlier detection based on extreme value

theory and applications, Scandinavian Journal of Statistics 50: 1466–1502.

Brant, R. (1990). Comparing classical and resistant outlier rules, Journal of the American Statistical

Association 85: 1083–1090.

26

---

<!-- PAGE 27 -->

Bruffaerts, C., Verardi, V. and Vermandele, C. (2014). A generalized boxplot for skewed and

heavy-tailed distributions, Statistics and Probability Letters 95: 110–117.

Buttarazzi, D., Pandolfo, G. and Porzio, G. C. (2018). A boxplot for circular data, Stat 74: 1492–

1501.

Carey, V. J., Walters, E. E., Wager, C. G. and Rosner, B. A. (1997). Resistant and test-based outlier
rejection: effect on Gaussian one- and two-sample inference, Technometrics 39: 320–330.

Carling, K. (2000). Resistant outlier rules and the non-Gaussian case, Computational Statistics and

Data Analysis 33: 249–258.

Casella, G. and Berger, R. L. (2002). Statistical Inference, Duxbury, Pacific Grove.

Chauvenet, W. (1863). A Manual of Spherical and Practical Astronomy, Philadelphia: J. B. Lip-

pincott Company.

Dai, W. and Genton, M. G. (2018). Functional boxplots for multivariate curves, Stat 7: e190.

David, H. A. and Nagaraja, H. N. (2003). Order Statistics, 3rd Edition, New York: Wiley.

Davies, L. and Gather, U. (1993). The identification of multiple outliers, Journal of the American

Statistical Association 88: 782–792.

Dovoedo, Y. H. and Chakrabort, S. (2015). Boxplot-based outlier detection for the location-scale

family, Communications in Statistics–Simulation and Computation 44: 1492–1513.

D¨umbgen, L. and Riedwyl, H. (2007). On fences and asymmetry in box-and-whiskers plots, The

American Statistician 61: 356–359.

Frigge, M., Hoaglin, D. C. and Iglewicz, B. (1989). Some implementation of the boxplot, The

American Statistician 43: 50–54.

Fung, W. (1993). Unmasking outliers and leverage points: a confirmation, Journal of the American

Statistical Association 88: 515–519.

Gould, B. A. (1855). On Peirce’s criterion for the rejection of doubtful observations, with tables

for facilitating its application, Astronomical Journal 4: 81–87.

Guenther, W. C. (1977). Sampling Inspection in Statistical Quality Control, London: Charles

Griffin.

27

---

<!-- PAGE 28 -->

Guttman, I. (1970). Statistical Tolerance Regions: Classical and Bayesian, London: Charles Grif-

fin.

Hawkins, D. M. (1980). Identification of Outliers, London: Chapman and Hall.

Hawkins, D. M. (2006). Outliers. Encyclopedia of Statistical Sciences, New York: John Wiley.

Higgins, J. P., Thomas, J., Chandler, J., Cumpston, M., Li, T., Page, M. J. and Welch, V. A. (2019).
Cochrane Handbook for Systematic Reviews of Interventions, 2nd Edition, Chichester: John
Wiley and Sons.

Hoaglin, D. C. and Iglewicz, B. (1987). Fine-tuning some resistant rules for outlier labelling,

Journal of the American Statistical Association 82: 1147–1149.

Hoaglin, D. C., Iglewicz, B. and Tukey, J. W. (1986). Performance of some resistant rules for

outlier labelling, Journal of the American Statistical Association 81: 991–999.

Hofmann, H., Wickham, H. and Kafadar, K. (2017). Letter-value plots: boxplots for large data,

Journal of Computational and Graphical Statistics 26: 469–477.

Huber, P. J. (2004). Robust Statistics, New York: Wiley-Interscience.

Hubert, M. and Vandervieren, E. (2008). An adjusted boxplot for skewed distributions, Computa-

tional Statistics and Data Analysis 52: 5186–5201.

Hyndman, R. J. and Shang, H. L. (2010). Rainbow plots, bagplots, and boxplots for functional

data, Journal of Computational and Graphical Statistics 19: 29–45.

Iglewicz, B. and Banerjee, S. (2001). A simple univariate outlier identification procedure, Proceed-

ings of the American Statistical Association, Section on Statistical Computing [CD-ROM].

Kimber, A. C. (1990). Exploratory data analysis for possibly censored data from skew distributions,

Applied Statistics 39: 21–30.

Liao, C. T. and Iyer, H. K. (2004). A tolerance interval for the normal distribution with several
variance components, Communications in Statistics - Theory and Methods 14: 217–229.

Maples, M. P., Reichart, D. E., Konz, N. C., Berger, T. A., Trotter, A. S., Martin, J. R., Dutton,

D. A., Paggen, M. L., Joyner, R. E. and Salemi, C. P. (2018). Robust Chauvenet outlier
rejection, The Astrophysical Journal Supplement Series 238: 2.

McGill, R., Tukey, J. W. and Larsen, W. A. (1978). Variations of box plots, The American Statisti-

cian 32: 12–16.

28

---

<!-- PAGE 29 -->

Milton, J. S. (1999). Statistical Methods in the Biological and Health Sciences, New York:

WCB/McGraw-Hill.

Mirzargar, M., Whitaker, R. T. and Kirby, R. M. (2014). Curve boxplot: generalization of box-
plot for ensembles of curves, IEEE Transactions on Visualization and Computer Graphics
20: 2654–2663.

Morales, C., Giraldo, R. and Torres, M. (2021). Boxplot fences in proficiency testing, Accreditation

and Quality Assurance 26: 193–200.

Patel, J. K. (1986). Tolerance limits - a review, Communications in Statistics - Theory and Methods

15: 2719–2762.

Peirce, B. (1852). Criterion for the rejection of doubtful observations, Astronomical Journal 2: 161–

163.

Peirce, B. (1878). On Peirce’s criterion, Proceedings of the American Academy of Arts and Sciences

13: 348–351.

Pukelsheim, F. (1994). The three sigma rule, The American Statistician 48: 88–91.

Qu, Z. and Genton, M. G. (2022). Sparse functional boxplots for multivariate curves, Journal of

Computational and Graphical Statistics 31: 976–989.

Raj, M., Mirzargar, M., Ricci, R., Kirby, R. M. and Whitaker, R. T. (2017). Path boxplots: a method
for characterizing uncertainty in path ensembles on a graph, Journal of Computational and
Graphical Statistics 26: 243–252.

Rodu, J. and Kafadar, K. (2022). The q–q boxplot, Journal of Computational and Graphical

Statistics 31: 26–39.

Rosner, B. (1983). Percentage points for a generalized ESD many-outlier procedure, Technometrics

25: 165–172.

Ross, S. M. (2003). Peirce’s criterion for the elimination of suspect experimental data, Journal of

Engineering Technology 20: 38–41.

Schwertman, N. C. and de Silva, R. (2007). Identifying outliers with sequential fences, Computa-

tional Statistics and Data Analysis 51: 3800–3810.

Schwertman, N. C., Owens, M. A. and Adnan, R. (2004). A simple more general boxplot method

for identifying outliers, Computational Statistics and Data Analysis 47: 165–174.

29

---

<!-- PAGE 30 -->

Shein, W. H. and Fitrianto, A. (2017). A comparative study of outliers identification methods in

univariate data set, Advanced Science Letters 23: 1422–1427.

Sim, C. H., Gan, F. F. and Chang, T. C. (2005). Outlier labeling with boxplot procedures, Journal

of the American Statistical Association 100: 642–652.

Sun, Y. and Genton, M. G. (2011). Functional boxplots, Journal of Computational and Graphical

Statistics 20: 316–334.

Tukey, J. W. (1977). Exploratory Data Analysis, Reading, MA: Addison-Wesley.

Vermeesch, P. (2018). IsoplotR: a free and open toolbox for geochronology, Geoscience Frontiers

9: 1479–1493.

Walker, M. L., Dovoedo, Y. H., Chakraborti, S. and Hilton, C. W. (2018). An improved boxplot for

univariate data, The American Statistician 72: 348–353.

Wheeler, D. J. and Chambers, D. S. (2010). Understanding Statistical Process Control, 3rd Edition,

Knoxville: SPC Press.

Whitaker, R. T., Mirzargar, M. and Kirby, R. M. (2013). Contour boxplots: a method for charac-
terizing uncertainty in feature sets from simulation ensembles, IEEE Transactions on Visual-
ization and Computer Graphics 19: 2713–2722.

Wickham, H. and Stryjewski, L. (2011).

40 years of boxplots, Technical Report. https://

vita.had.co.nz/papers/boxplots.pdf.

Zhao, C. and Yang, J. (2019). A robust skewed boxplot for detecting outliers in rainfall observations

in real-time flood forecasting, Advances in Meteorology 2019: 1795673.

30

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

5202
nuJ
6
]EM.tats[
1v19460.6052:viXra
When Tukey meets Chauvenet: a new boxplot criterion for
outlier detection
Hongmei Lin1, Riquan Zhang1*and Tiejun Tong2†
1SchoolofStatisticsandDataScience,ShanghaiUniversityofInternationalBusiness
andEconomics,Shanghai,China
2DepartmentofMathematics,HongKongBaptistUniversity,HongKong,China
Abstract
The box-and-whisker plot, introduced by Tukey (1977), is one of the most popular graphical
methodsindescriptivestatistics. Ontheotherhand,however,Tukey’sboxplotisfreeofsample
size, yielding the so-called “one-size-fits-all” fences for outlier detection. Although improve-
ments on the sample size adjusted boxplots do exist in the literature, most of them are either
not easy to implement or lack justification. As another common rule for outlier detection,
Chauvenet’s criterion uses the sample mean and standard derivation to perform the test, but it
is often sensitive to the included outliers and hence is not robust. In this paper, by combining
Tukey’sboxplotandChauvenet’scriterion,weintroduceanewboxplot,namelytheChauvenet-
type boxplot, with the fence coefficient determined by an exact control of the outside rate per
observation. Our new outlier criterion not only maintains the simplicity of the boxplot from
a practical perspective, but also serves as a robust Chauvenet’s criterion. Simulation study
and a real data analysis on the civil service pay adjustment in Hong Kong demonstrate that
the Chauvenet-type boxplot performs extremely well regardless of the sample size, and can
thereforebehighlyrecommendedforpracticalusetoreplacebothTukey’sboxplotandChau-
venet’scriterion. Lastly,toincreasethevisibilityofthework,auser-friendlyRpackagenamed
‘ChauBoxplot’hasalsobeenofficiallyreleasedonCRAN.
Keywords: Box-and-whiskerplot,Chauvenet’scriterion,Chauvenet-typeboxplot,Fencecoef-
ficient,Outlierdetection,Samplesize
*Co-correspondingauthor
†Co-correspondingauthor
1

1 Introduction
The box-and-whisker plot, introduced by Tukey (1977), is also known as Tukey’s boxplot or, sim-
ply, the boxplot. It is one of the most popular graphical methods in descriptive statistics, which
provides a very efficient tool to visualize the distribution of the sample data. The boxplot not only
displays a box ranging from the first quartile (Q ) to the third quartile (Q ) of the data, but also
1 3
providestwowhiskersextendingfromtheedgeoftheboxtothelowerandupperfencesforoutlier
detection. More specifically, by letting IQR = Q −Q be the interquartile range of the data, the
3 1
lowerandupperfencesoftheboxplotaregivenasLF = Q −k×IQRandUF = Q +k×IQR,
1 3
wherek > 0isthefencecoefficient. Tukey(1977)furtherreferredtothefenceswithk = 1.5asthe
“inner fences”, and with k = 3 as the “outer fences”. The two visualized whiskers are then drawn
fromthesmallestvaluewithintheinnerfencestothefirstquartile,andfromthethirdquartiletothe
largest value within the inner fences. Lastly, the outliers that differ from the majority of the data
will be plotted as individual points beyond the whiskers on the boxplot. According to the degree
of abnormality, Tukey (1977) also declared the observations between the inner and outer fences as
the“outside”outliers,andthosebeyondtheouterfencesasthe“farout”or“extreme”outliers. For
more details on Tukey’s boxplot and its variants for univariate data, one may refer to Frigge et al.
(1989),Schwertmanetal.(2004),Simetal.(2005),WickhamandStryjewski(2011),Walkeretal.
(2018),RoduandKafadar(2022),andthereferencestherein.
Apart from the boxplot, the identification of outliers itself is another important issue in robust
statistics and related areas. Statistically, an outlier may be defined as an abnormal observation
or contaminated data that does not follow the same distribution as the majority of the data. If
the outliers are not identified and further excluded from the data, they may have an unexpected
impact on the subsequent data analysis, yielding a misleading or erroneous conclusion. Because
ofthis,thereisavastandgrowingliteratureontheidentificationandaccommodationofsuspected
outliers since the 19th century. To name a few, the first rigorous test was proposed by Peirce
(1852), which is also known as Peirce’s criterion. Due to its complicated procedure, however,
Peirce’s criterion was soon superseded by an alternative called Chauvenet’s criterion. Given a
¯
sample of data from a normal distribution with X the sample mean and S the sample standard
deviation,Chauvenet(1863)declaredanobservationasanoutlierifitsvalueisoutsidetheinterval
[X ¯ − c S,X ¯ + c S], where c = Φ−1(1 − 0.25/n) is the upper 0.25/n quantile of the standard
n n n
normal distribution. Thanks to its simplicity and effectiveness, Chauvenet’s criterion has been
widelyusedindifferentfieldsincluding,butnotlimitedto,astronomy,nucleartechnology,geology,
epidemiology, molecular biology, radiology and physical science (Ross 2003, Maples et al. 2018,
Vermeesch2018).
2

Itisnoteworthythatthereexistmanyotheroutliertestingproceduresintheliterature(Andrews
1974, Andrews and Pregibon 1978, Beckman and Cook 1983, Rosner 1983, Davies and Gather
1993, Fung 1993, Atkinson 1994, Carey et al. 1997, Bates et al. 2023, Bhattacharya et al. 2023),
as well as those being summarized in the monographs (Hawkins 1980, Barnett and Lewis 1994,
Atkinson and Riani 2000, Hawkins 2006). To the best of our knowledge, Tukey’s boxplot and
Chauvenet’scriterionarestillamongthemostpopularmethodsforoutlierdetection,mainlythanks
to their simplicity as well as the reasonable accuracy (Brant 1990, Milton 1999). Despite their
popularity, each of these two methods has well-known disadvantages. Specifically for Tukey’s
boxplot,wenotethatthefencecoefficientk isfreeofsamplesize,yieldingtheso-called“one-size-
fits-all” fences to label the outliers (McGill et al. 1978, Sim et al. 2005). Although improvements
on the sample size adjusted boxplots do exist in the literature, most of them are either not easy to
implement(Simetal.2005,BanerjeeandIglewicz2007)orlackjustification(Barbatoetal.2011).
Formoredetails,seeSection2. Ontheotherhand,Chauvenet’scriterionusesthesamplemeanand
standard derivation to perform the test, and consequently, it is often very sensitive to the included
outliers and, hence, may not provide a robust method for outlier detection. For further illustration,
seethetoyexampleinSection3.1.
In this paper, by combining Tukey’s boxplot and Chauvenet’s criterion, we introduce a new
boxplot, namely the Chauvenet-type boxplot, with the fence coefficient determined by an exact
control of the outside rate per observation. Our new outlier criterion not only maintains the sim-
plicityoftheboxplotfromapracticalperspective,butalsoservesasarobustChauvenet’scriterion.
Simulation study and a real data analysis on the civil service pay adjustment in Hong Kong also
demonstrate that the Chauvenet-type boxplot performs extremely well regardless of the sample
size, and can therefore be highly recommended for practical use to replace both Tukey’s boxplot
and Chauvenet’s criterion. The remainder of the paper is organized as follows. In Section 2, we
reviewtheexistingboxplotsforoutlierdetectionthatincorporatethesamplesizeintotheconstruc-
tion of the lower and upper fences. In Section 3, we first review Chauvenet’s criterion and then
propose our new boxplot that is a combination of Chauvenet’s criterion and the classic boxplot for
detecting outliers. In Section 4, we conduct simulation study and real data analysis to compare
the performance of the new and existing boxplots as well as Chauvenet’s criterion. In Section 5,
we further extend the Chauvenet-type boxplot to handle non-normal data for outlier detection and
demonstrate by simulations that our new criterion performs also very well. Lastly, the paper is
concludedinSection6withsomediscussionandfuturedirections.
3

| 2 Existing |     | boxplots |     | for outlier | detection |     |     |     |     |
| ---------- | --- | -------- | --- | ----------- | --------- | --- | --- | --- | --- |
Asisknown,Tukey’sbox-and-whiskerplotisveryappealingindescriptivestatistics,mainlythanks
to its simplicity and low sensitivity to outlier distortion. On the other hand, however, the whiskers
in Tukey’s boxplot or some of its variants are free, or nearly free, of the sample size of the data so
thattheyyieldaone-size-fits-allruleforoutlierdetection. Inthissection,wegiveabriefreviewof
themajordevelopmentsofboxplotsthataimtoincorporatethesamplesizeintothefences. Forease
of presentation, we will assume the data is normally distributed in the next three sections, whereas
theextensionstonon-normalorskeweddatawillbepresentedinSection5.
Let X ,...,X be a sample of size n from the normal distribution N(µ,σ2), where µ is the
1 n
mean and σ2 > 0 is the variance. Let also Q and Q be the first and third quartiles of the data,
|     |     |     |     |     | 1   | 3   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
respectively. Toconstructtheboxplot,wedefinethelowerandupperfencesas
|     |     | LF = | Q −k | ×IQR | and | UF = Q | +k ×IQR, |     | (1) |
| --- | --- | ---- | ---- | ---- | --- | ------ | -------- | --- | --- |
|     |     | n    | 1    | n    |     | n 3    | n        |     |     |
where IQR = Q − Q is the interquartile range and k is the fence coefficient depending on
|     |     | 3 1 |     |     |     | n   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
the sample size. Hoaglin et al. (1986) termed the some-outside rate per sample, denoted by α, as
the probability that one or more observations in the normal sample will be wrongly classified as
outliers. Tocontrolthesome-outsiderate,theoutlierregionisthensettosatisfy
|     |     | P (oneormoreofX |     | ,...,X | ∈ (−∞,LF | )∪(UF | ,∞)) | = α. | (2) |
| --- | --- | --------------- | --- | ------ | -------- | ----- | ---- | ---- | --- |
|     |     |                 |     | 1      | n        | n     | n    |      |     |
In other words, if an observation X is either smaller than LF or larger than UF , then it will be
|     |     |     |     |     |     | n   |     | n   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
labeledasanα-outlierintheboxplot. Hoaglinetal.(1986)furthertermedtheoutlierlabelingrule
toformallydescribeTukey’soutlierflaggingprocedure.
Observing that the exact solution of k satisfying Eq. (2) is rather complicated, Hoaglin et al.
n
(1986)proposedamultistepapproximationproceduretodeterminethechoicesofk intheboxplot
n
for samples with normal data. One main disadvantage of their approximation procedure is that
the statistical expertise and decision are needed in each step, which will unavoidably result in the
propagation of approximation errors. In view of this, Hoaglin and Iglewicz (1987) further applied
thesimulationtoobtainthenumericalvaluesofk fornormalsamples. Specifically,byconverting
n
the boxplot outlier labeling rule to a formal outlier identification testing procedure, they found the
| valueofk | tobecloseto2.2forα |     |     | = 0.05andnupto300. |     |     |     |     |     |
| -------- | ------------------ | --- | --- | ------------------ | --- | --- | --- | --- | --- |
n
| 2.1 Boxplots |     | with | exact | some-outside | rate |     |     |     |     |
| ------------ | --- | ---- | ----- | ------------ | ---- | --- | --- | --- | --- |
For the boxplots with some-outside rate per sample, Sim et al. (2005) made some extra efforts to
derive the exact solution of k satisfying Eq. (2). Let X = min{X ,...,X } and X =
|     |     |     | n   |     |     | (1) |     | 1 n | (n) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
4

max{X ,...,X } be the minimum and maximum values of the sample. Note that the event
|               | 1   |     | n      |     |          |     |              |     |              |                 |          |     |
| ------------- | --- | --- | ------ | --- | -------- | --- | ------------ | --- | ------------ | --------------- | -------- | --- |
| {oneormoreofX |     |     | ,...,X |     | ∈ (−∞,LF |     | ) ∪ (UF ,∞)} |     |              |                 |          |     |
|               |     |     | 1      | n   |          |     | n n          |     | is the union | of two disjoint | compound |     |
events A = {X > UF } and A = {X < LF , X ≤ UF }. Under the exact control
|     | 1   |     | (n) | n   |     | 2   | (1) | n   | (n) | n   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
of the some-outside rate, the requirement on (2) implies that P(A ) + P(A ) = α. In addition,
|     |     |     |     |     |     |     |     |     |     | 1 2 |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
the standardization procedure to X ,...,X can be further applied so that the sample is free of µ
|     |     |     |     |     |     | 1   | n   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
and σ. In this section, for simplicity of notation, we directly regard X ,...,X to be the standard
|     |     |     |     |     |     |     |     |     |     | 1 n |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
normal data. Finally, by the property that the order statistics of the sample form a Markov chain
(DavidandNagaraja2003),anexactexpressionfork satisfyingEq. (2)canbederivedas
n
|     | (cid:90) (cid:90) |         |        |         |     |         |            |         |       |               |      |     |
| --- | ----------------- | ------- | ------ | ------- | --- | ------- | ---------- | ------- | ----- | ------------- | ---- | --- |
|     | ∞                 | ∞       |        |         |     |         |            |         |       |               |      |     |
|     |                   | (cid:8) |        |         |     | (cid:2) |            | (cid:3) |       | (cid:9)       |      |     |
|     |                   | 1−I     |        | (n−u,1) |     | 1−I     | (1,l−1)    |         | ×f    | (x ,x ) dx dx | = α, |     |
|     |                   |         | Gu(yu) |         |     |         | G l (y l ) |         | Q1,Q3 | 1 3 3         | 1    |     |
|     | −∞                | x1      |        |         |     |         |            |         |       |               |      |     |
whereG (y ) = Φ(y )/Φ(x )withy = x −k (x −x ),G (y ) = [Φ(y )−Φ(x )]/[1−Φ(x )]
|     | l   | l   | l   | 1   |     | l   | 1 n 3 | 1   | u u | u   | 3   | 3   |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | --- | --- |
(cid:82)p
withy = x +k (x −x ),I (a,b) = ta−1(1−t)b−1dt/B(a,b)istheincompletebetafunction,
|     | u   | 3   | n 3 | 1   | p   |     | 0   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
andf (x ,x )isthejointprobabilitydensityfunctionofQ andQ . Formoredetails,seeEqs.
|     | Q1,Q3 | 1   | 3   |     |     |     |     |     | 1   | 3   |     |     |
| --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
(7)and(8)inSimetal.(2005)togetherwiththeassociatedtext.
Next, to solve k from the above question, Sim et al. (2005) further applied the multivariate
n
quadrature rule to numerically approximate the double integral, and then applied a direct search
or Monte Carlo integration algorithm to search for the value of k that yields an exact control of
n
the some-outside rate per sample. For practical use, they also provided some numerical values of
k in their Table 1 together with an approximation formula. Taken the normal distribution with
n
α = 0.05andn = 4m+1withm ∈ {2,3,...,124}asanexample,thefencecoefficientwithexact
some-outsiderate(ER)isapproximatedas
kER exp{4.01761−2.35363ln(n)+0.64618ln2(n)−0.07893ln3(n)+0.00368ln4(n)}.
|     | ≈   |     |     |     |     |     |     |     |     |     |     | (3) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
n
Formorenumericalapproximationswithothervaluesofα andn,onemayrefertoTableA.1from
their Appendix, in which the maximum absolute deviation δ between the true and approximated
| valuesofkER |     | werealsogiven. |     |     |     |     |     |     |     |     |     |     |
| ----------- | --- | -------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
n
| 2.2 | Boxplots |     | with | tolerance |     | limits |     |     |     |     |     |     |
| --- | -------- | --- | ---- | --------- | --- | ------ | --- | --- | --- | --- | --- | --- |
Asanalternative,Simetal.(2005)furtherappliedthetoleranceinterval,animportantstatisticaltool
in reliability and quality control, to construct the fences of the boxplot. A tolerance interval is an
intervaldeterminedfromarandomsampleinsuchawaythatonemayhaveaspecified100γ%level
ofconfidencethattheintervalwillcoveratleastaspecifiedβ proportionofthesampledpopulation.
For more on tolerance intervals, one may refer to Guttman (1970), Patel (1986), and Liao and Iyer
(2004). For a certain distribution, let f(x) be the probability density function and F(x) be the
5

cumulative distribution function. Let also L(X) = L(X ,...,X ) and U(X) = U(X ,...,X )
|     |     |      |     |         |     |     | 1   |     | n   |     | 1   | n   |
| --- | --- | ---- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |     | L(X) |     | < U(X). |     |     |     |     |     |     |     |     |
be two statistics with Then with the probability coverage of the random interval
(cid:82)U(X)
W = f(x)dx = F(U(X)) − F(L(X)), the interval [L(X),U(X)] defines a two-sided
L(X)
(γ,β)toleranceintervalifP(W ≥ β) = γ,whereγ andβ aretwospecifiedprobabilityvalues.
|     |     |     |     |     |     |     |     | ¯   |     |     | ¯   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
As a good example, the tolerance interval with L(X) = X − kS and U(X) = X + kS has
been widely used in quality control (Guenther 1977), where X ¯ is the sample mean and S is the
sample standard deviation. Now with the boxplot, Sim et al. (2005) constructed a (γ,β) tolerance
interval with L(X) and U(X) being the lower and upper fences in (1), respectively. Observations
thatfalloutsidethetolerancelimitsarelabeledasoutliers. Thenbylettingβ = 1−α,thevalueof
k isdefinedtosatisfyP(P(allofX ,...,X ∈ (LF ,UF ) ≥ 1−α)) = γ,orequivalently,
| n   |     |     |     |                  | 1 n |     | n        | n   |     |     |     |     |
| --- | --- | --- | --- | ---------------- | --- | --- | -------- | --- | --- | --- | --- | --- |
|     |     |     |     | (cid:18)(cid:90) |     |     | (cid:19) |     |     |     |     |     |
UFn
|     |     |     |     | P   | f(x)dx | ≥ 1−α |     | = γ, |     |     |     |     |
| --- | --- | --- | --- | --- | ------ | ----- | --- | ---- | --- | --- | --- | --- |
n
LFn
where α = 1 − (1 − α)1/n. Moreover, by the symmetry of the normal distribution, the value
n
| k   |     |     |     |     | P(P(X |     | < LF | ) ≤ | α /2) = | γ.  |     |     |
| --- | --- | --- | --- | --- | ----- | --- | ---- | --- | ------- | --- | --- | --- |
of n can be determined from the equation n n Finally, numerical
approximation using the quadrature rule needs to be implemented for computing the integral, fol-
lowed by a direct search algorithm or Monte Carlo integration algorithm to search for the value
of k . For practical use, the authors also provided the numerical values of k in their Table 2 for
| n   |     |     |     |     |     |     |     |     |     | n   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
different combinations of (α,γ,n), together with the approximation formulas in Table A.2. Taken
the normal distribution with α = 0.05, γ = 0.9 and n = 4m+1 with m ∈ {2,3,...,124} as an
example,thefencecoefficientwithtolerancelimits(TL)isapproximatedas
kTL ≈ exp{4.45171−2.44501ln(n)+0.64990ln2(n)−0.07851ln3(n)+0.00365ln4(n)}. (4)
n
| 2.3 Boxplots |     | with | asymptotic |     | fences |     |     |     |     |     |     |     |
| ------------ | --- | ---- | ---------- | --- | ------ | --- | --- | --- | --- | --- | --- | --- |
In view of the complexity in deriving the exact expression of k satisfying Eq. (2), Iglewicz and
n
Banerjee (2001) and Banerjee and Iglewicz (2007) proposed an alternative solution based on the
asymptotics. Specifically, they first derived the limiting solution of k from Eq. (2) when n goes
n
to infinity, and then regress the fitted values back to smaller sample sizes. By the symmetry of the
|                     |     |     |          |      | {oneormoreofX |     | ,...,X |     | ∈ (−∞,LF | )   | ∪ (UF ,∞)} | =   |
| ------------------- | --- | --- | -------- | ---- | ------------- | --- | ------ | --- | -------- | --- | ---------- | --- |
| normal distribution |     | and | the fact | that |               |     | 1      | n   |          | n   | n          |     |
{X < LF or X > UF }, Banerjee and Iglewicz (2007) thus simplified the solution to Eq.
| (1) | n   | (n) |     | n   |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
(2),approximately,asthesolutiontotheequationof
|     |     |     |     | (cid:0) |      |      | (cid:1)  |     |     |     |     |     |
| --- | --- | --- | --- | ------- | ---- | ---- | -------- | --- | --- | --- | --- | --- |
|     |     |     | P   | X ≤     | Q +k | ×IQR | = 1−α/2. |     |     |     |     |     |
|     |     |     |     | (n)     | 3 n  |      |          |     |     |     |     |     |
Finally, since P(X ≤ x) = [P(X ≤ x)]n, it suffices to solve P(X ≤ Q + k × IQR) =
|            |                | (n) |     |     | 1   |     |     |     | 1   | 3   | n   |     |
| ---------- | -------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| (1−α/2)1/n | forthevalueofk |     |     | .   |     |     |     |     |     |     |     |     |
n
6

For normal data, as mentioned in Section 2.1, the solution of k to the above question does not
n
|     | µ σ. |     |     |     |     |     | N(0,1) |     |
| --- | ---- | --- | --- | --- | --- | --- | ------ | --- |
depend on and Thus for simplicity, we assume that the data is sampled from with
Φ(x) being the cumulative distribution function. When n is sufficiently large, by replacing Q by
1
| Φ−1(0.25) |       | Φ−1(0.75), |          |                 |          | [Φ−1(1 | α/2)1/n) |     |
| --------- | ----- | ---------- | -------- | --------------- | -------- | ------ | -------- | --- |
|           | and Q | by         | it leads | to the limiting | solution | as k = | −        | −   |
|           | 3     |            |          |                 |          | n      |          |     |
Φ−1(0.75)]/(Φ−1(0.75)−Φ−1(0.25)) = [Φ−1(1−α/2)1/n)−0.6745]/1.349. Finally,onthebasis
of a simulation study for smaller sample sizes, Banerjee and Iglewicz (2007) recommended their
fencecoefficientwithasymptoticfences(AF)as
|     |     |     | Φ−1 | (cid:0) (1−α/2)1/n | (cid:1) |     |     |     |
| --- | --- | --- | --- | ------------------ | ------- | --- | --- | --- |
−0.6745
|     |     | kAF ≈ | a × |       |     | ,   |     |     |
| --- | --- | ----- | --- | ----- | --- | --- | --- | --- |
|     |     |       | n   |       |     |     |     | (5) |
|     |     | n     |     | 1.349 |     |     |     |     |
wherea isthesmoothedadjustmentvaluewitha = 1+8.9764n−1−126.6262n−2+1531.7064n−3−
|               | n    |             |         | n       |     |     |     |     |
| ------------- | ---- | ----------- | ------- | ------- | --- | --- | --- | --- |
| 10729.3439n−4 | forn | < 2000,anda | = 1forn | ≥ 2000. |     |     |     |     |
n
| 2.4 Boxplots |     | with empirical | considerations |     |     |     |     |     |
| ------------ | --- | -------------- | -------------- | --- | --- | --- | --- | --- |
Recall that Tukey’s outlier flagging procedure takes a constant k when constructing the lower and
upper fences, yielding a one-size-fits-all boxplot for labeling the potential outliers. To take into
account the sample size, unlike those complicated procedures in the previous sections that control
either the some-outside rate or the tolerance limit, Barbato et al. (2009) suggested a modified IQR
methodbasedonsomeempiricalconsiderations(EC).Specifically,bymodifyingIQRwithIQR[1+
0.1ln(n/10)],theirfencecoefficientassociatedwithk = 1.5isgivenas
|     |     |     | kEC = 1.5×[1+0.1ln(n/10)]. |     |     |     |     | (6) |
| --- | --- | --- | -------------------------- | --- | --- | --- | --- | --- |
n
Note that kEC is monotonically increasing with n, and so is the interval length consisting of the
n
two fences, in such a way that the dependence on the sample size is introduced into the boxplot.
Inaddition,as statedbyBarbatoetal.(2011), theirboxplotoutlierlabelingruleretainsits primary
advantages, including simplicity and the lack of need for iteration, thanks to the robust estimate of
spreadachievedbyexcludingbothtails.
Wearenotawareofanynewerdevelopmentsforconstructingthesamplesizeadjustedboxplots
with univariate normal data, expect for those with non-normal or skewed data for which we will
discusslaterinSection6. Itisalsonoteworthythat,duringthelastdecade,researchershaveturned
their main attention to other types of boxplots including, for example, boxplots for functional data
(Hyndman and Shang 2010, Sun and Genton 2011, Dai and Genton 2018, Qu and Genton 2022),
boxplotsforcirculardata(Abuzaidetal.2012,Buttarazzietal.2018),boxplotsforcontours,curves
and paths (Whitaker et al. 2013, Mirzargar et al. 2014, Raj et al. 2017), and boxplots for large data
(Hofmannetal.2017).
7

3 Chauvenet-type boxplot
As reviewed in Section 2, the whiskers in Tukey’s boxplot are free of the sample size of the data,
yielding the so-called “one-size-fits-all” criterion for outlier detection. Although improvements on
the sample size adjusted boxplots do exist in the literature, most of them are either not easy to
implement or lack justification. As another example for illustration, on the basis of Hoaglin et al.
(1986)andHoaglinandIglewicz(1987)’sboxplotoutlierlabelingrules,Friggeetal.(1989)further
conducted a survey on popular software packages to standardize the fence coefficient selection for
boxplot construction. It is noted, however, that they finally recommended to use Tukey (1977)’s
fence constants of 1.5 or 3 as the default value in the boxplot. This, from another perspective,
shows that the sample size adjusted whiskers in their boxplot papers in 1986 and 1987 may not be
verypracticalforoutlierdetection.
3.1 Chauvenet’s criterion
Apart from the boxplot that uses the lower and upper quartiles, another common approach is to
¯
construct the outlier regions based on the mean (X) and standard deviation (S) of the sample data.
Amongthiscategory,the3-sigmalimitsarethebestknowninthequalitycontrolchart(Pukelsheim
1994,Wheeler andChambers2010), bywhicha datapointwill belabeledas asuspectedoutlier if
¯ ¯
outsidetheinterval[X−3S,X+3S]. Ascanbeseen,thismethodisrelativelysimpletoimplement,
andinaddition,theconstant3isnotamustasthemultiplierofthestandarddeviation. Forinstance,
¯ ¯ ¯ ¯ ¯ ¯
[X−2S,X+2S],[X−2.5S,X+2.5S]and[X−4S,X+4S]arealsooccasionallyused,depending
on whether a more relaxed or strict control is desired. More interestingly, with a constant time of
sigma clipping, we note that the 3-sigma limits work in a similar way as Tukey’s whiskers with a
constanttimeofIQRasthelength. Takingthenormaldataasanexample,Tukey’soutlierlabeling
rulewithk = 1.5ork = 1.72isasymptoticallyequivalenttothe2.62-sigmaor3-sigmaclipping,
n n
respectively(Moralesetal.2021).
To incorporate the sample size into the sigma clipping rules, the first rigorous test using the
probabilitytheorywasproposedbyPeircein1852,whichisalsoknownasPeirce’scriterion(Peirce
1852, Gould 1855, Peirce 1878). Peirce’s test is based on what are now called the Z-scores, by
which any observations with |Z| > c will be rejected, where c depends on both the sample size
and the number of suspected outliers. Due to the complicated form of c, however, Peirce’s test is
not easy to implement which greatly hinders its popularity for practical use. And in fact, it was
soon superseded by an alternative called Chauvenet’s criterion, which identifies a data point as
an outlier if the probability of obtaining a value at least as extreme as the observed one is less than
0.5/n, where n is the size of the sample. Statistically, by letting X ,...,X be a random sample
1 n
8

from N(µ,σ2) with X ¯ as the sample mean and S as the sample standard deviation, Chauvenet
¯
(1863) first computed the deviation of each data point from the mean as D = |X −X|/S, where
i i
i = 1,...,n. He then set c = Φ−1(1 − 0.25/n) as the threshold, and declared each data point
n
withdeviationD greaterthanc asasuspectedoutlier. Orequivalently,ifwepresentthecriterion
i n
usingthesigmaclipping,thenadatapointwillbelabeledasanoutlierifoutsidetheinterval
¯ ¯
[X −c S,X +c S]. (7)
n n
To summarize, Chauvenet’s criterion will reject, on average, half an observation of genuine data
fromthenormaldistributionregardlessofthesamplesize.
AsmentionedinSection1,Chauvenet’scriterionhasbeenwidelyusedinmanydifferentfields
thankstoitssimplicityandeffectiveness(Ross2003),aswellasitsusagespreadacrossgovernment
laboratories, industry, and universities. As a more recent example, Chauvenet’s criterion and its
modified version have been adopted for outlier detection by the very popular toolbox, IsoplotR,
for geochronology (Vermeesch 2018), which has been cited more than 2500 citations in Google
Scholar as of December 2024. Despite its popularity, Chauvenet’s criterion has drawbacks. An
obvious limitation is that it can be very sensitive to the included outliers and, hence, may not
providearobustmethodforoutlierdetection.
To illustrate why Chauvenet’s criterion is lack of robustness, we also consider a toy exam-
ple with n = 9 observations, where X ,...,X are a random sample of size 7 from the stan-
1 7
dard normal distribution and X = X = 100 are two contaminated data points. For ease
8 9
of presentation, we further sort the observations in ascending order so that the whole data set
is X = {−1.938,−1.177,−0.854,−0.353,0.890,0.916,1.741,100,100}. Then with the sample
¯
meanX = 22.136andstandarddeviationS = 44.160,thedeviationsofthedataaregivenas
¯
|X −X|
D = = {0.545,0.528,0.521,0.509,0.481,0.481,0.462,1.763,1.763}.
S
Finally, since the maximum deviation D = 1.763 is less than the threshold c = Φ−1(1 −
max 9
0.25/9) = 1.915, Chauvenet’s criterion will hence declare no data point as suspected outliers,
althoughthelasttwoareclearlycontaminated.
3.2 A new boxplot criterion for outlier detection
Asseenfromtheabovetoyexample,Chauvenet’scriterion,andmoregenerallythesigmaclipping
rules, suffer from the included outliers via the contaminated sample mean and standard deviation.
To improve the robustness, better estimates of the mean and standard deviation ought to be con-
sidered, e.g. using the quantile information as given in Tukey’s boxplot. On the other hand, as
9

reviewedinSection2,Tukey’soutlierlabelingruleanditsexistingvariantsarethemselvesnotper-
fect in the way of incorporating the sample size. To further improve boxplots for outlier detection,
effectivestrategiesinvolvingthesamplesizeadjustedsigmaclippingcanbeincorporated.
Inspired by this, we propose to take advantage of both Tukey’s boxplot and Chauvenet’s crite-
rion. More specifically, through the fusion of these two classic technologies, we are able to intro-
duceanewboxplotcriterionformoreaccuratelyandmorerobustlylabelingtheoutliersofthedata.
Byformula(1),recallthatthelowerandupperfencesinTukey’sboxplotareLF = Q −k ×IQR
|     |     |     |     |     |     |     |     | n   | 1 n |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
and UF = Q + k × IQR. Now to apply Chauvenet’s criterion to determine the k value, we
| n   | 3   | n   |     |     |     |     |     |     | n   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
first transform the boxplot fences from the two quartiles, Q and Q , back to the sample mean and
|     |     |     |     |     |     | 1   | 3   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
standard deviation. For normal data, by Tukey (1977) we can apply the midhinge (Q +Q )/2 to
1 3
estimate the sample mean, yielding Q + Q ≈ 2X; ¯ Further by Higgins et al. (2019), we apply
1 3
(Q −Q )/1.35toestimatethesamplestandarddeviation,yieldingQ −Q ≈ 1.35S. Solvingthe
| 3 1 |     |     |     |     |     |     | 3   | 1   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
abovetwoequations,wehaveQ ≈ X−0.675S ¯ andQ ≈ X+0.675S. ¯ Finally,bypluggingthem
|     |     |     | 1   |     | 3   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
into (1), the new lower and upper fences represented by the sample mean and standard deviation
|     |     |     | ¯   |     |     | ¯   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
canbeexpressedasLF = X −(1.35k +0.675)S andUF = X +(1.35k +0.675)S.
|     |     | n   |     | n   |     | n   |     | n   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Now to fuse Tukey’s boxplot with Chauvenet’s criterion, we apply the upper 0.25/n quantile
of the standard normal distribution, i.e. c = Φ−1(1 − 0.25/n), as the threshold for labeling
n
Φ−1(1−0.25/n),
anomalous observations. This leads to 1.35k +0.675 = or equivalently, k =
|     |     |     |     | n   |     |     |     |     |     | n   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Φ−1(1 − 0.25/n)/1.35 − 0.5. Taken together, the lower and upper fences of our new boxplot
criterionforoutlierdetectionare,respectively,
|     | LFChau | = Q | −kChau ×IQR | and | UFChau | = Q | +kChau | ×IQR, |     | (8) |
| --- | ------ | --- | ----------- | --- | ------ | --- | ------ | ----- | --- | --- |
|     |        | 1   |             |     |        | 3   |        |       |     |     |
|     | n      |     | n           |     | n      |     | n      |       |     |     |
wherethefencecoefficientassociatedwithChauvenet’scriterionis
Φ−1(1−0.25/n)
|     |     |     | kChau | =   |     | −0.5. |     |     |     |     |
| --- | --- | --- | ----- | --- | --- | ----- | --- | --- | --- | --- |
(9)
|     |     |     | n   | 1.35 |     |     |     |     |     |     |
| --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- |
We refer to the above boxplot with new whiskers as the Chauvenet-type boxplot. With the new
kChau
fence coefficient in (9), the Chauvenet-type boxplot not only provides an exact control of
n
the outside rate per observation, but also well maintains the simplicity of the boxplot from the
perspectiveofpractice.
Lastly, to demonstrate that our new boxplot criterion is more robust for outlier detection than
Chauvenet’s criterion, we revisit the toy example in Section 3.1. We have Q = −0.854 and
1
Q = 1.741, which are indeed the 3rd and 7th observations respectively. Further by (8) and (9),
3
| wehavekChau |     | 0.918,andconsequently,[LFChau,UFChau] |     |     |     |                   |     |                   |     |     |
| ----------- | --- | ------------------------------------- | --- | --- | --- | ----------------- | --- | ----------------- | --- | --- |
|             | =   |                                       |     |     |     | = [−3.237,4.124]. |     | Finally,observing |     |     |
| n           |     |                                       |     | n   | n   |                   |     |                   |     |     |
that the two contaminated data points with value 100 are far beyond the upper fence at 4.124,
our new boxplot criterion for outlier detection will thus declare them as extreme outliers. On the
10

¯
other hand, the lower and upper limits using Chauvenet’s criterion are given as X ± 1.915S =
[−62.430,106.702], providing a very wide interval that contains all 9 observations, and hence fail
to declare any anomalous data points. To conclude, it is evident that our new boxplot criterion has
provided a robust version of Chauvenet’s criterion, in such a way that the lower and upper fences
willnolongerbesensitivetotheextremevalueswhentheypresent.
3.3 Further exploration
Whenthedataisnormal,thefollowingtheoremestablishesanasymptoticequivalencebetweenour
newboxplotcriterionandChauvenet’scriterionforoutlierdetection,withtheproofbeingrelegated
toSectionS1oftheonlineSupplementaryMaterial.
Theorem 1. For normal data, the outlier region of the Chauvenet-type boxplot is asymptotically
equivalenttothatofChauvenet’scriterion. Morespecificallyby(7)and(8),wehave
X ¯ −c S ≃ Q −kChau ×IQR, (10)
n 1 n
X ¯ +c S ≃ Q +kChau ×IQR, (11)
n 3 n
where≃denotestheasymptoticequivalencesuchthatifa ≃ b ,thena /b → 1asn → ∞.
n n n n
ByTheorem1,theChauvenet-typeboxplotprovidesacomparableperformancetoChauvenet’s
¯
criterion when the normal data is not contaminated. But when the data contains outliers, both X
andS maybedramaticallyaffectedsothatthelowerandupperthresholdsofChauvenet’scriterion
in (7) tends be wider, or much wider, than is expected. In contrast, our new boxplot criterion will
be statistically resistant to the presence of outliers. Specifically by the definition in Huber (2004),
the breakdown point of our new boxplot criterion will be as large as 25% of the whole data. In
other words, when the number of outliers do not exceed 25%, the lower and upper fences in (8)
for our new boxplot criterion will remain unchanged. Taking the toy example for illustration, with
two contaminated data being 100, the percentage of the outliers is 2/9 = 22.2% < 25% and so
theywillnotaffecttheoutlierregion. Thisexplainswhyournewboxplotcriterioncansuccessfully
detect the two anomalous data points, whereas Chauvenet’s criterion fails to do so due to the very
wideinterval(7)causedbythecontaminatedsamplemeanandstandarddeviation.
Next, to explore the finite sample performance of the Chauvenet-type boxplot, we further plot
the values of kChau in Figure 1 with the sample size ranging from 8 to 2000. And for comparison,
n
theexistingfencecoefficientsreviewedinSection2arealsoploted,includingthefencecoefficient
kER in(3),thefencecoefficientkTL in(4),thefencecoefficientkAF in(5),andthefencecoefficient
n n n
kEC in (6). By Figure 1, it is evident that the existing sample size adjusted methods all provide a
n
11

kTL in ( 4 )
n
3.0
kER in ( 3 )
n
kAF in ( 5 )
2.5 n
kEC in ( 6 )
n
kChau in ( 9 )
n
2.0
1.5
k = 1.5
1.0
0 500 1000 1500 2000
n
stneiciffeoc
ecneF
Figure 1: The sample size adjusted fence coefficients for the new and existing boxplots, where n
ranges from 8 to 2000. The dotted line represents the fence coefficient kER in (3), the dashed line
n
representsthefencecoefficientkTL in(4),thedash-dottedlinerepresentsthefencecoefficientkAF
n n
in(5),thelong-dashedlinerepresentsthefencecoefficientkEC in(6),andthesolidlinerepresents
n
our new fence coefficient kChau in (9). Lastly, the fence constant of k = 1.5 in Tukey’s boxplot is
n
alsogivenforreference.
longer whisker, and hence a more stringent criterion, than our new boxplot criterion for labeling
the suspected outliers. We also note that our new fence coefficient is much closer to Tukey’s fence
constant with k = 1.5, and in particular, the two fence coefficients will be the same when n = 72.
In other words, with the sample size less than 72, we recommend a whisker even shorter than that
in Tukey’s boxplot for outlier detection, in a way to more effectively increase the detection power
for outliers. In contrast, we observe that the two fence coefficients in Sim et al. (2005), including
kER in (3) and kTL in (4), both display a decreasing pattern when n is small which may not be
n n
reasonable. While for the fence coefficient kAF in (5), it has a rapidly increasing trend when n is
n
lessthan20,thusyieldingaless-smoothfunctionofthesamplesize.
12

3.4 R package
To increase the visibility of the work, a user-friendly R package named ‘ChauBoxplot’ has also
been officially released on CRAN. To install and load the package, one may enter the following
commandsintheRconsole:
>install.packages("ChauBoxplot")
>library(ChauBoxplot)
The new package consists of two main functions, chau boxplot() and geom chau boxplot(), for
graphicallydrawingtheChauvenet-typeboxplot. Forthefirstfunction,itcanbeoperatedthesame
way as boxplot() in ‘base R’, except that the new fence coefficient kChau in (9) is now adopted
n
rather than the default k = 1.5. For the second function, it can also be operated the same way as
geom boxplot() in ‘ggplot2’. Lastly, for reference, the source files and example codes are freely
accessibleonGitHubathttps://github.com/tiejuntong/ChauBoxplot.
4 Comparison of the boxplots
We compare the performance of the new and existing boxplots for outlier detection using normal
datainSection4.1,non-normaldatainSection4.2,andrealdatainSection4.3. Notethatthesam-
plesizeadjustedwhiskers,asreviewedinSection2,areseldomusedinpracticeduetothedifficulty
to implement or lack of justification. Thus to save space, we will only present the comparison re-
sultsfortheChauvenet-typeboxplotwiththefencecoefficientkChau in(9)andtheclassicTukey’s
n
boxplot with the fence coefficient k = 1.5. We will demonstrate that our new boxplot criterion
associatedwiththeChauvenet-typeboxplotisnotonlysimpleandpractical,butalsomoreaccurate
androbustinlabelingoutliers.
4.1 Normal data
Given a total sample size of n, we generate the first n−2 observations as a random sample from
thestandardnormaldistribution,anddesignatethelasttwoobservationsascontaminateddatawith
X = 5 and X = 6. Then with n = 50, 500, 5000 and 50000, we plot the simulated data in
n−1 n
Figure2usingTukey’sboxplot(T.boxplot)andtheChauvenet-typeboxplot(C.boxplot). Fromthe
figure, we note that Tukey’s boxplot will label more and more genuine data mistakenly as outliers
when the sample size becomes larger. As an example, with set.seed(1863) in R, Tukey’s boxplot
will label a total of 3, 48 and 357 suspected outliers when n = 500, 5000 and 50000, respectively.
By excluding the two contaminated data, the remaining 1, 46 and 355 outliers are indeed genuine
data from the standard normal distribution and so are wrongly labeled, which coincides with the
13

well-knownstatementthat“ifthedataissampledfromthenormaldistribution,thenabout0.7%of
them will lie outside the two fences of the boxplot” (Hubert and Vandervieren 2008). While for the
Chauvenet-type boxplot, it labels a total of 2, 2, 2 and 3 suspected outliers for the simulated data
with4differentsamplesizes,respectively. Ifwefurtherexcludethetwocontaminateddata,itthen
only labels 0, 0, 0 and 1 genuine data as outliers by mistake for each boxplot. This coincides with
Chauvenet’s criterion that it will reject, on average, half an observation of genuine data from the
normaldistribution,regardlessofhowlargethesamplesizeis.
4.2 Non-normal data
For non-normal data, we first consider two common distributions. One is the chi-square distribu-
tion, which is right skewed, and the other is Student’s t distribution, which is symmetric but heavy
tailed. We also consider 8 and 30 to represent the small and large degrees of freedom associated
with each distribution, but to save space, we only present the simulation results for 8 degrees of
freedom in the main text. Then with n = 50, 500, 5000 and 50000, we generate sample data from
the two distributions and then plot them in Figures 3 and 4, respectively, using Tukey’s boxplot
(T.boxplot) and the Chauvenet-type boxplot (C.boxplot). As is seen, there is no contaminated data
involved in this simulation; in other words, this study does not suffer from any real outliers. Nev-
ertheless, the two figures show that both Tukey’s boxplot and the Chauvenet-type boxplot have
wronglylabelledmanyoutliers,especiallywhenthesamplesizeislarge. Notably,asimilarpattern
has also been observed from other skewed or heavy tailed distributions, including, but not limited
to, the beta, exponential, gamma, and log-normal distributions. Fore more details, please refer to
theboxplotsintheonlineSupplementaryMaterial.
Foraclosercomparison,wenotethatthetwoboxplotsperformsimilarlywhenn = 50,mainly
because the fence coefficient by Chauvenet’s criterion, kChau = 1.41, is very close to Tukey’s
50
coefficientatk = 1.5. Whenthesamplesizebecomeslarger,bothoftheboxplotswillincreasingly
label more genuine data as outliers, but our new boxplot criterion is relatively much better. Taking
set.seed(1863) again in R, for the χ2 distribution with n = 500, 5000 and 50000 respectively,
8
Tukey’s boxplot labels a total of 13, 102 and 1102 suspected outliers, whereas our new boxplot
only labels 4, 18 and 106 suspected outliers. And for the t distribution with n = 500, 5000 and
8
50000 respectively, Tukey’s boxplot labels a total of 8, 117 and 1104 suspected outliers, whereas
ournewboxplotonlylabels3,18and90suspectedoutliers. Toconclude,althoughnotperfect,our
newly developed Chauvenet-type boxplot has the capacity of labeling less “false positive” outliers
thankstothesamplesizeadjustedfences,especiallyforlargesamplesizes.
14

| T.boxplot | T.boxplot | T.boxplot | T.boxplot |
| --------- | --------- | --------- | --------- |
{N ( 0, 1 ) , n=50} {N ( 0, 1 ) , n=500} {N ( 0, 1 ) , n=5000} {N ( 0, 1 ) , n=50000}
| 6          | 6           | 6            | 6             |
| ---------- | ----------- | ------------ | ------------- |
| 4          | 4           | 4            | 4             |
| 2          | 2           | 2            | 2             |
| 0          | 0           | 0            | 0             |
| −2         | −2          | −2           | −2            |
| −4         | −4          | −4           | −4            |
| C.boxplot  | C.boxplot   | C.boxplot    | C.boxplot     |
| ( 0, 1 )   | ( 0, 1 )    | ( 0, 1 )     | ( 0, 1 )      |
| {N , n=50} | {N , n=500} | {N , n=5000} | {N , n=50000} |
| 6          | 6           | 6            | 6             |
| 4          | 4           | 4            | 4             |
| 2          | 2           | 2            | 2             |
| 0          | 0           | 0            | 0             |
| −2         | −2          | −2           | −2            |
| −4         | −4          | −4           | −4            |
Figure 2: Outlier detection for normal data using Tukey’s boxplot (T.boxplot) and the Chauvenet-
type boxplot (C.boxplot), where the data is generated from the standard normal distribution with
two contaminated data as 5 and 6. With set.seed(1863) in R, Tukey’s boxplot labels a total of 2,
3, 48 and 357 suspected outliers, and the Chauvenet-type boxplot labels a total of 2, 2, 2 and 3
n = 50,
suspected outliers, for the simulated data with 500, 5000 and 50000, respectively. Lastly,
thedoubleglyph,consistingofacrossandadot,indicatesthattheobservationisbothcontaminated
dataandlabeledasanoutlier.
15

| T.boxplot   | T.boxplot    | T.boxplot     | T.boxplot      |
| ----------- | ------------ | ------------- | -------------- |
| {c 2, n=50} | {c 2, n=500} | {c 2, n=5000} | {c 2, n=50000} |
| 8           | 8            | 8             | 8              |
| 40          | 40           | 40            | 40             |
| 30          | 30           | 30            | 30             |
| 20          | 20           | 20            | 20             |
| 10          | 10           | 10            | 10             |
| 0           | 0            | 0             | 0              |
| C.boxplot   | C.boxplot    | C.boxplot     | C.boxplot      |
| {c 2, n=50} | {c 2, n=500} | {c 2, n=5000} | {c 2, n=50000} |
| 8           | 8            | 8             | 8              |
| 40          | 40           | 40            | 40             |
| 30          | 30           | 30            | 30             |
| 20          | 20           | 20            | 20             |
| 10          | 10           | 10            | 10             |
| 0           | 0            | 0             | 0              |
Figure 3: Outlier detection for skewed data using Tukey’s boxplot (T.boxplot) and the Chauvenet-
type boxplot (C.boxplot), where the data is generated from the chi-square distribution with 8 de-
grees of freedom. With set.seed(1863) in R, Tukey’s boxplot labels a total of 0, 13, 102 and 1102
suspected outliers, and the Chauvenet-type boxplot labels a total of 0, 4, 18 and 106 suspected
outliers,forthesimulateddatawithn = 50,500,5000and50000,respectively.
16

| T.boxplot  | T.boxplot   | T.boxplot    | T.boxplot     |
| ---------- | ----------- | ------------ | ------------- |
| {t , n=50} | {t , n=500} | {t , n=5000} | {t , n=50000} |
| 8          | 8           | 8            | 8             |
| 5          | 5           | 5            | 5             |
| 0          | 0           | 0            | 0             |
| −5         | −5          | −5           | −5            |
| C.boxplot  | C.boxplot   | C.boxplot    | C.boxplot     |
| {t , n=50} | {t , n=500} | {t , n=5000} | {t , n=50000} |
| 8          | 8           | 8            | 8             |
| 5          | 5           | 5            | 5             |
| 0          | 0           | 0            | 0             |
| −5         | −5          | −5           | −5            |
Figure 4: Outlier detection for heavy tailed data using Tukey’s boxplot (T.boxplot) and the
Chauvenet-typeboxplot(C.boxplot),wherethedataisgeneratedfromStudent’stdistributionwith
8 degrees of freedom. With set.seed(1863) in R, Tukey’s boxplot labels a total of 1, 8, 117 and
1104suspectedoutliers,andtheChauvenet-typeboxplotlabelsatotalof1,3,18and90suspected
outliers,forthesimulateddatawithn = 50,500,5000and50000,respectively.
17

4.3 Real data
For real data, we consider the civil service pay adjustment in Hong Kong, where the data can be
downloaded from https://www.csb.gov.hk/english/admin/pay/55.html for the
annual tax year which runs from April 1 to March 31 of the following year. In the twenty-four tax
years since 2001, civil servants in Hong Kong had their pay frozen or cut a total of eight times. In
particular, as a consequence of the SARS outbreak, they suffered from two immediate pay cuts in
2003-2004and2004-2005,followedbytwopayfreezesin2005-2006and2006-2007. Since2007,
theeconomicsituationofHongKonghasimprovedsignificantly,butstillencounteredtwoadverse
events thereafter. The first was the global financial crisis between mid 2007 and early 2009, which
resulted in a pay cut of 5.38% for the upper-level staff and a pay freeze for the lower and mid-
level staff in the tax year of 2009-2010. And the second was the economic turmoil following the
COVID-19 pandemic, which also prompted a pay freeze for two consecutive years in 2020-2021
and2021-2022.
Ascanbeseen,theannualrateofpayadjustmentservesasanimportantindexfortheeconomic
development of Hong Kong. In arriving at this pay adjustment rate, a thorough consideration
was often taken into account including six key factors under the established annual civil service
pay adjustment mechanism. In this study, using the annual pay adjustment, we are interested in
examiningwhethertheexistingornewoutliercriteriacanidentifythepayfreezeorpaycut,caused
bytheglobalfinancialcrisisortheCOVID-19pandemic,ascontaminateddata. Notingthatthepay
adjustmentforthelowerandmid-levelstaffarealwaysthesame,wethuscombinethesetwobands
andrefertothemasthe“juniorcivilservants”forsimplicity. Whileforthestaffintheupperband,
we refer to them as the “senior civil servants”. Lastly, for outlier detection using the three criteria,
wereportthepayadjustmentratessince2007inTable1forboththejuniorandseniorgroups,each
withn = 18annualobservations.
For junior civil servants, the rates of pay adjustment range from 0% to 6.16%, together with
Q = 2.61%, Q = 4.70%, and n = 18. The lower and upper fences of Tukey’s boxplot with k =
1 3
1.5areLF = Q −k×IQR = −0.53%andUF = Q +k×IQR = 7.84%. Sincenorateisoutside
1 3
theinterval[LF,UF],Tukey’sboxplotfailstodetectthe3payfreezeswithrate0%ascontaminated
data. Next, to apply the Chauvenet-type boxplot, with kChau = Φ−1(1−0.25/n)/1.35 − 0.5 =
n
1.13,thelowerandupperfencesaregivenas
LFChau = Q −kChau ×IQR = 0.25%,
n 1 n
UFChau = Q +kChau ×IQR = 7.07%.
n 3 n
Notingthattherate0%isbelowthelowerfence,wethereforeclaimthe3payfreezesin2009-2010,
18

Table1: TheannualratesofpayadjustmentinHongKongforthelowerandmid-levelstaff(Junior
civilservants)andtheupper-levelstaff(Seniorcivilservants)since2007. Amongthe18taxyears,
juniorcivilservantshadsufferedatotalof3payfreezesin2009-2010,2020-2021and2021-2022.
And senior civil servants had suffered a pay cut of 5.38% in 2009-2010, followed by 2 pay freezes
in2020-2021and2021-2022.
| Tax year  | Junior civil | servants | Senior | civil servants |
| --------- | ------------ | -------- | ------ | -------------- |
| 2024-2025 | 3.00%        |          |        | 3.00%          |
| 2023-2024 | 4.65%        |          |        | 2.87%          |
| 2022-2023 | 2.50%        |          |        | 2.50%          |
| 2021-2022 | 0.00%        |          |        | 0.00%          |
| 2020-2021 | 0.00%        |          |        | 0.00%          |
| 2019-2020 | 5.26%        |          |        | 4.75%          |
| 2018-2019 | 4.51%        |          |        | 4.06%          |
| 2017-2018 | 2.94%        |          |        | 1.88%          |
| 2016-2017 | 4.68%        |          |        | 4.19%          |
| 2015-2016 | 4.62%        |          |        | 3.96%          |
| 2014-2015 | 4.71%        |          |        | 5.96%          |
| 2013-2014 | 3.92%        |          |        | 2.55%          |
| 2012-2013 | 5.80%        |          |        | 5.26%          |
| 2011-2012 | 6.16%        |          |        | 7.24%          |
| 2010-2011 | 0.56%        |          |        | 1.60%          |
| 2009-2010 | 0.00%        |          |        | -5.38%         |
| 2008-2009 | 5.29%        |          |        | 6.30%          |
| 2007-2008 | 4.62%        |          |        | 4.96%          |
2020-2021 and 2021-2022 as contaminated data, or suspected outliers, that were caused by either
theglobalfinancialcrisisortheCOVID-19pandemic. Onemainreasonforthissuccessisthat,due
tothesmallsamplesizeofn = 18,weareabletoapplyasmallerfencecoefficientkChau = 1.13to
n
construct the outlier region. Finally, it is also interesting to point out that, if Chauvenet’s criterion
is considered, then X ¯ = 3.51%, S = 2.08%, and c = Φ−1(1−0.25/n) = 2.20. Further by (7),
n
|     | ¯   | ¯   |     |     |
| --- | --- | --- | --- | --- |
thesigmaclippingintervalisgivenas[X −c S,X +c S] = [−1.07%,8.09%],whichalsofailsto
n n
detect0%asasuspectedoutlierduetoitssensitivitytotheincludedoutliers.
For senior civil servants, the rates of pay adjustment range from -5.38% to 7.24%. In addition,
¯
we have Q = 2.04%, Q = 4.91%, X = 3.09%, S = 2.92%, and n = 18. For Tukey’s boxplot,
1 3
the lower and upper fences are LF = −2.27% and UF = 9.22%. For the Chauvenet-type boxplot,
19

| T.boxplot | C.boxplot | T.boxplot | C.boxplot |
| --------- | --------- | --------- | --------- |
Junior civil servants Junior civil servants Senior civil servants Senior civil servants
|      |       | 0.08  | 0.08 |
| ---- | ----- | ----- | ---- |
| 0.06 | 0.06  |       |      |
|      |       | 0.04  | 0.04 |
| 0.04 | 0.04  |       |      |
|      |       | 0.00  | 0.00 |
| 0.02 | 0.02  |       |      |
|      | −0.04 | −0.04 |      |
| 0.00 | 0.00  |       |      |
Figure 5: Tukey’s boxplot and the Chauvenet-type boxplot of the civil service pay adjustment in
Hong Kong since 2007. The left two panels are for junior civil servants, where the 3 outliers with
jitter in the second boxplot represent the 3 pay freezes in 2009-2010, 2020-2021 and 2021-2022.
The right two panels are for senior civil servants, with the outlier in both the boxplots represents
thepaycutin2009-2010.
|     | LFChau | UFChau |     |
| --- | ------ | ------ | --- |
the lower and upper fences are = −1.20% and = 8.15%. And for Chauvenet’s
|     | n   | n   |     |
| --- | --- | --- | --- |
criterion, the sigma clipping interval is given as [X ¯ − c S,X ¯ + c S] = [−3.33%,9.52%]. It
n n
is evident that all three criteria can detect the pay cut with rate -5.38% as an outlier of the pay
adjustmentdata,butnoneofthemidentifiesthe3payfreezesassuspectedoutliers. Toclarify,with
the range from -5.38% to 7.24%, a rate of 0% is indeed close to the mid-range and hence does not
lookabnormal. Inotherwords,asalsoseeninFigure5,thequestionofwhetherornottherate0%
is contaminated has largely been overshadowed by the abnormal rate -5.38%. Lastly, it is worth
LFChau
pointing out that our lower fence = −1.20% is much closer to 0% compared to the lower
n
fence LF = −2.27% and the lower limit X ¯ − c S = −3.33%. This shows that, among the three
n
criteria,ournewboxplotcriteriondoeshavethegreatestpotentialtolabelthepayfreezeasunusual
payadjustmentforthecivilservantsinHongKong.
20

5 Chauvenet-type boxplot for non-normal data
In this section, we extend the Chauvenet-type boxplot to handle non-normal data for outlier detec-
tion. We first show how to construct the lower and upper fences of the boxplot using the gamma
distribution as an example, chosen to illustrate the method on a two-parameter distribution. Let
{X ,...,X } be a random sample of size n from Gamma(α,β), where α is the shape parameter
1 n
and β is the scale parameter (Casella and Berger 2002). This leads to the method of moments
estimatesofthetwoparametersas
nX ¯2 (cid:80)n (X −X ¯ )2
αˆ = and β ˆ = i=1 i .
(cid:80)n (X −X ¯ )2 nX ¯
i=1 i
We then treat Gamma(αˆ,β
ˆ
) as the distribution of the data, and let F
ˆ−1(·)
represent its quantile
function. Note thatF
ˆ−1(·)is
ageneric notation thatalso applies toother non-normal distributions,
aslongasthedistributionparameterscanbeproperlyestimatedfromthedata.
5.1 A new boxplot criterion for non-normal data
Now to construct the new boxplot criterion for non-normal data, we let the lower and upper fences
of the boxplot be LF = Q − k′ × IQR and UF = Q + k′′ × IQR, where k′ and k′′ are the
n 1 n n 3 n n n
fence coefficients. By the same spirit of Chauvenet’s criterion, we further set F
ˆ−1(0.25/n)
and
F
ˆ−1(1
− 0.25/n) as the lower and upper thresholds for outlier detection, respectively. In other
words, Chauvenet’s criterion suggests to set the lower fence as LF = F
ˆ−1(0.25/n)
and the upper
n
fenceasUF = F
ˆ−1(1−0.25/n).
Bydoingso, ournewcriterionwill wronglyreject,onaverage,
n
a quarter observation from the upper tail and another quarter observation from the lower tail. In
addition,notingthatQ ≈ F
ˆ−1(0.25)andQ
≈ F
ˆ−1(0.75),wecanderivethat
1 3
F
ˆ−1(0.25)−F ˆ−1(0.25/n)
F
ˆ−1(1−0.25/n)−F ˆ−1(0.75)
k′ ≈ and k′′ ≈ . (12)
n
F
ˆ−1(0.75)−F ˆ−1(0.25) n
F
ˆ−1(0.75)−F ˆ−1(0.25)
In the special case when the data is normal, it is easy to verify that k′ = k′′ = kChau = Φ−1(1−
n n n
0.25/n)/1.35−0.5. Lastly, with the fence coefficients in (12), the lower and upper fences of our
newboxplotcriterioncanbeconstructedas
F
ˆ−1(0.25)−F ˆ−1(0.25/n)
LFChau = Q − ×IQR, (13)
n 1
F
ˆ−1(0.75)−F ˆ−1(0.25)
and
F
ˆ−1(1−0.25/n)−F ˆ−1(0.75)
UFChau = Q + ×IQR. (14)
n 3
F
ˆ−1(0.75)−F ˆ−1(0.25)
Lastly,todistinguishitwiththeChauvenet-typeboxplotinSection3.2,werefertothenewboxplot
withfences(13)and(14)astheChauvenet-typeboxplotfornon-normaldata.
21

5.2 Simulation study
To evaluate the performance of the new boxplot for non-normal data, we revisit the two distribu-
tions in Section 4.2. We first consider the chi-square distribution with ν degrees of freedom. Let
{X ,...,X } be the sample data of size n, with X ¯ being the sample mean and Q and Q being
| 1 n                                                        |     |     |     | 1   | 3   |
| ---------------------------------------------------------- | --- | --- | --- | --- | --- |
| thefirstandthirdquartiles. Thenbythemethodofmoments,wehave |     |     |     |     |     |
¯
|     | νˆ = | X.  |     |     |     |
| --- | ---- | --- | --- | --- | --- |
Letting also F ˆ−1(·) be the quantile function of the χ2 distribution, we can obtain the fence co-
νˆ
efficients k′ and k′′ in (12), yielding further the outlier region of the Chauvenet-type boxplot as
n n
| −k′ +k′′ |     |     |     |     |     |
| -------- | --- | --- | --- | --- | --- |
(−∞,Q ×IQR) ∪ (Q ×IQR,∞). Finally, with ν = 8 and n = 50000, we gen-
| 1 n 3 | n   |     |     |     |     |
| ----- | --- | --- | --- | --- | --- |
erate the sample data from the χ2 distribution without contaminated data, and then plot the data
8
in Figure 6 using Tukey’s boxplot (T.boxplot), the Chauvenet-type boxplot (C.boxplot), Tukey’s
boxplot for non-normal data (T.boxplot.NN), and the Chauvenet-type boxplot for non-normal data
(C.boxplot.NN). More specifically for T.boxplot.NN, it is implemented using the ‘litteR’ package
inCRANastheadjustedboxplotforskeweddistributionsbyHubertandVandervieren(2008). Now
if we take set.seed(1863) in R, the simulated data will range from 0.22 to 43.09, with Q = 5.08,
1
¯
Q = 10.24 and νˆ = X = 8.02. Further by (12)-(14), it leads to k′ = 0.94, k′′ = 5.58, and
| 3   |     |     | n   | n   |     |
| --- | --- | --- | --- | --- | --- |
[LFChau,UFChau]
= [0.20,39.02]. Lastly, observing that there are only two observations (39.66
n n
and 43.09) above the upper fence and no observation below the lower fence, C.boxplot.NN thus
only labels two suspected outliers among a total of 50000 observations. Among the other three
boxplots,however,theChauvenet-typeboxplotperformsthebestsinceitonlylabels106suspected
outliersasalreadyseeninSection4.2.
For the second simulation, we consider Student’s t distribution with ν degrees of freedom. Let
{X ,...,X } be the sample data with S2 being the sample variance and Q and Q being the first
| 1 n |     |     | 1   | 3   |     |
| --- | --- | --- | --- | --- | --- |
andthirdquartiles. Byequatingthesamplevariancetothepopulationvariance,i.e. ν/(ν−2) = S2,
wehavetheestimateddegreesoffreedomas
|     | νˆ = 2S2/(S2 | −1). |     |     |     |
| --- | ------------ | ---- | --- | --- | --- |
ˆ−1(·)
Letting also F be the quantile function of the t distribution, we can thus have the outlier
νˆ
|     |     | −k′ | +k′′ |     |     |
| --- | --- | --- | ---- | --- | --- |
region of the Chauvenet-type boxplot as (−∞,Q ×IQR)∪(Q ×IQR,∞). Finally,
|     |     | 1 n | 3 n |     |     |
| --- | --- | --- | --- | --- | --- |
withν = 8andn = 50000,wegeneratedatafromthet distributionandalsoplotthefourboxplots
8
in Figure 6 as in the previous simulation. Taking set.seed(1863) in R again, the simulated data
|     |     | 2S2/(S2 |     |     | k′  |
| --- | --- | ------- | --- | --- | --- |
ranges from −8.13 to 7.34, with Q = −0.70, Q = 0.71, νˆ = −1) = 8.02 and =
|     | 1   | 3   |     |     | n   |
| --- | --- | --- | --- | --- | --- |
k′′ = 6.41. This leads to [LFChau,UFChau] = [−9.77,9.78], thus explaining why C.boxplot.NN
| n n | n   |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
labelsnooutlier. Lastly,wenotethatthecomparisonresultsamongtheotherthreeboxplotsremain
22

| T.boxplot      | C.boxplot      | T.boxplot.NN   | C.boxplot.NN   |
| -------------- | -------------- | -------------- | -------------- |
| {c 2, n=50000} | {c 2, n=50000} | {c 2, n=50000} | {c 2, n=50000} |
| 8              | 8              | 8              | 8              |
| 40             | 40             | 40             | 40             |
| 30             | 30             | 30             | 30             |
| 20             | 20             | 20             | 20             |
| 10             | 10             | 10             | 10             |
| 0              | 0              | 0              | 0              |
| T.boxplot      | C.boxplot      | T.boxplot.NN   | C.boxplot.NN   |
{t 8 , n=50000} {t 8 , n=50000} {t 8 , n=50000} {t 8 , n=50000}
| 5   | 5   | 5   | 5   |
| --- | --- | --- | --- |
| 0   | 0   | 0   | 0   |
| −5  | −5  | −5  | −5  |
Figure6: Outlierdetectionfornon-normaldatausingTukey’sboxplot(T.boxplot),theChauvenet-
typeboxplot(C.boxplot),Tukey’sboxplotfornon-normaldata(T.boxplot.NN),andtheChauvenet-
type boxplot for non-normal data (C.boxplot.NN), where the data is generated from the χ2 and t
8 8
distributions, respectively. With n = 50000 and set.seed(1863) in R, the Chauvenet-type boxplot
for non-normal data labels only 2 and 0 suspected outliers for each distribution. Among the other
threeboxplots,theChauvenet-typeboxplotlabelstheleastnumberofobservationsasoutliers.
23

the same. For additional results on the boxplots with n = 50, 500 and 5000 from the χ2 and t
8 8
distributions,pleaserefertotheonlineSupplementaryMaterial.
6 Conclusion
Tukey’s box-and-whisker plot is one of the most popular methods used for descriptive statistics,
but it is also known to be free of sample size, yielding the so-called “one-size-fits-all” fences for
outlier detection. The main purpose of this paper was to introduce a new boxplot criterion that can
more accurately, or more robustly, label the suspected outliers or contaminated data. In contrast to
Tukey’s boxplot with the whiskers being 1.5 or 3 times of the interquartile range (IQR), our new
boxplottailoredthewhiskers’lengthaskChau ×IQR,where
n
Φ−1(1−0.25/n)
kChau = −0.5
n 1.35
is the sample size adjusted fence coefficient determined by Chauvenet’s criterion, withn being the
samplesizeandΦ−1 beingthequantilefunctionofthestandardnormaldistribution. Observingthat
our new boxplot takes advantage of both Tukey’s boxplot and Chauvenet’s criterion, we referred
to it as the Chauvenet-type boxplot, with the lower and upper fences being specified as LFChau =
n
Q −kChau ×IQR and UFChau = Q +kChau ×IQR as in (8). In addition, we noted that kChau
1 n n 3 n n
is an increasing function of n, with kChau = 1.5 when n = 72, and kChau = 3 when n = 217,282.
n n
And in particular, when the sample size is less than 72, we even recommended a whisker shorter
than 1.5 × IQR for outlier detection, in a way to more effectively increase the detection power
of outliers. With the fence coefficient kChau, the Chauvenet-type boxplot not only provides an
n
exact control of the outside rate per observation, but also maintains the simplicity of the boxplot
from a practical perspective. Moreover, from the perspective of Chauvenet’s criterion, our new
boxplot criterion can also serve as a robust Chauvenet’s criterion. Simulation study and a real data
analysis on the civil service pay adjustment in Hong Kong also demonstrated that the Chauvenet-
type boxplot performs extremely well regardless of the sample size, and can therefore be highly
recommendedforpracticalusetoreplacebothTukey’sboxplotandChauvenet’scriterion.
Lastly, we also presented in Section 5 that the Chauvenet-type boxplot can be further extended
tohandlenon-normaldataforoutlierdetection. Bynumericalstudieswiththedatageneratedfrom
the chi-square and t distributions, the Chauvenet-type boxplot for non-normal data can perfectly
do its job, and in particular by providing two different whiskers, our new criterion also effectively
prevents to label too many outliers from one side of the skewed data. On the other hand, we
noted that the fence coefficients k′ and k′′ derived in (12) require the non-normal distribution to
n n
be known, which however may not be realistic in practice. If the underlying distribution of the
24

sampledataisunknown,onemayneedtoapplyotherstatisticaltechniques,e.g. thenonparametric
methods, to estimate the distribution function. As another alternative, one may also apply some
existing techniques in the literature to label outliers for non-normal and in particular for skewed
data(Schwertmanetal.2004,Du¨mbgenandRiedwyl2007,SchwertmananddeSilva2007,Hubert
and Vandervieren 2008, Bruffaerts et al. 2014, Dovoedo and Chakrabort 2015, Shein and Fitrianto
2017, Walker et al. 2018, Zhao and Yang 2019, Rodu and Kafadar 2022). In particular, we noted
that Kimber (1990) applied the semi-interquartile ranges to construct the lower and upper fences,
yieldingLF = Q −k(M−Q )andUF = Q +k(Q −M),andCarling(2000)furtherconstructed
1 1 3 3
the lower and upper fences as a form of LF = M −k ×IQR and UF = M +k ×IQR, where M
is the sample median and k is the fence coefficient. Further research is warranted in this direction
tobuildmorerobustChauvenet-typeboxplots.
Supplementary Material
TheonlineSupplementaryMaterialgivestheproofofTheorem1togetherwithasupportinglemma
from the literature. It also provides a total of nine additional figures for non-normal boxplots with
otherskewedorheavytaileddistributionstosupplementthesimulationstudiesinthemaintext.
Acknowledgments
The authors thank the editor, the associate editor, and the two reviewers for their constructive
comments that have led to a significant improvement of the paper, in particular on the quality of
the figures and the user-friendly R package ‘ChauBoxplot’ for implementing the Chauvenet-type
boxplot. HongmeiLin’sresearchwassupportedinpartbytheNationalNaturalScienceFoundation
ofChina(12171310),theShanghai“ProjectDawn2022”(22SG52),andtheBasicResearchProject
of Shanghai Science and Technology Commission (22JC1400800). Riquan Zhang’s research was
supported in part by the National Natural Science Foundation of China (12371272) and the Basic
ResearchProjectofShanghaiScienceandTechnologyCommission(22JC1400800). TiejunTong’s
researchwassupportedinpartbytheGeneralResearchFundofHongKong(HKBU12300123and
HKBU12303421)andtheInitiationGrantforFacultyNicheResearchAreasofHongKongBaptist
University(RC-FNRA-IG/23-24/SCI/03).
25

Disclosure Statement
Theauthorsreporttherearenocompetingintereststodeclare.
References
Abuzaid, A. H., Mohamed, I. B. and Hussin, A. G. (2012). Boxplot for circular variables, Stat
27:381–392.
Andrews,D.F.(1974). Arobustmethodformultiplelinearregression,Technometrics16:523–531.
Andrews, D. F. and Pregibon, D. (1978). Finding the outliers that matter, Journal of the Royal
StatisticalSociety: SeriesB44:1–36.
Atkinson, A. C. (1994). Fast very robust methods for the detection of multiple outliers, Journal of
theAmericanStatisticalAssociation89:1329–1339.
Atkinson,A.C.andRiani,M.(2000). RobustDiagnosticRegressionAnalysis,NewYork: Springer.
Banerjee,S.andIglewicz,B.(2007). Asimpleunivariateoutlieridentificationproceduredesigned
forlargesamples,CommunicationsinStatistics–SimulationandComputation36:249–263.
Barbato, G., Barini, E. M., Genta, G. and Levi, R. (2011). Features and performance of some
outlierdetectionmethods,JournalofAppliedStatistics38:2133–2149.
Barbato,G.,Genta,G.andLevi,R.(2009).OutlierDetection,CIRPSTCP–PrecisionEngineering
andMetrology,Paris.
Barnett,V.andLewis,T.(1994). OutliersinStatisticalData,3rdEdition,Chichester: JohnWiley.
Bates,S.,Cande`s,E.,Lei,L.,Romano,Y.andSesia,M.(2023). Testingforoutlierswithconformal
p-values,AnnalsofStatistics51:149–178.
Beckman,R.J.andCook,R.D.(1983). Outliers..........s,Technometrics25:119–149.
Bhattacharya, S., Kamper, F. and Beirlant, J. (2023). Outlier detection based on extreme value
theoryandapplications,ScandinavianJournalofStatistics50:1466–1502.
Brant,R.(1990).Comparingclassicalandresistantoutlierrules,JournaloftheAmericanStatistical
Association85:1083–1090.
26

Bruffaerts, C., Verardi, V. and Vermandele, C. (2014). A generalized boxplot for skewed and
heavy-taileddistributions,StatisticsandProbabilityLetters95:110–117.
Buttarazzi, D., Pandolfo, G. and Porzio, G. C. (2018). A boxplot for circular data, Stat 74: 1492–
1501.
Carey,V.J.,Walters,E.E.,Wager,C.G.andRosner,B.A.(1997). Resistantandtest-basedoutlier
rejection: effectonGaussianone-andtwo-sampleinference,Technometrics39:320–330.
Carling,K.(2000). Resistantoutlierrulesandthenon-Gaussiancase,ComputationalStatisticsand
DataAnalysis33:249–258.
Casella,G.andBerger,R.L.(2002). StatisticalInference,Duxbury,PacificGrove.
Chauvenet, W. (1863). A Manual of Spherical and Practical Astronomy, Philadelphia: J. B. Lip-
pincottCompany.
Dai,W.andGenton,M.G.(2018). Functionalboxplotsformultivariatecurves,Stat7:e190.
David,H.A.andNagaraja,H.N.(2003). OrderStatistics,3rdEdition,NewYork: Wiley.
Davies, L. and Gather, U. (1993). The identification of multiple outliers, Journal of the American
StatisticalAssociation88:782–792.
Dovoedo, Y. H. and Chakrabort, S. (2015). Boxplot-based outlier detection for the location-scale
family,CommunicationsinStatistics–SimulationandComputation44:1492–1513.
Du¨mbgen, L. and Riedwyl, H. (2007). On fences and asymmetry in box-and-whiskers plots, The
AmericanStatistician61:356–359.
Frigge, M., Hoaglin, D. C. and Iglewicz, B. (1989). Some implementation of the boxplot, The
AmericanStatistician43:50–54.
Fung,W.(1993). Unmaskingoutliersandleveragepoints: aconfirmation,JournaloftheAmerican
StatisticalAssociation88:515–519.
Gould, B. A. (1855). On Peirce’s criterion for the rejection of doubtful observations, with tables
forfacilitatingitsapplication,AstronomicalJournal4:81–87.
Guenther, W. C. (1977). Sampling Inspection in Statistical Quality Control, London: Charles
Griffin.
27

Guttman, I. (1970). Statistical Tolerance Regions: Classical and Bayesian, London: Charles Grif-
fin.
Hawkins,D.M.(1980). IdentificationofOutliers,London: ChapmanandHall.
Hawkins,D.M.(2006). Outliers.EncyclopediaofStatisticalSciences,NewYork: JohnWiley.
Higgins,J.P.,Thomas,J.,Chandler,J.,Cumpston,M.,Li,T.,Page,M.J.andWelch,V.A.(2019).
Cochrane Handbook for Systematic Reviews of Interventions, 2nd Edition, Chichester: John
WileyandSons.
Hoaglin, D. C. and Iglewicz, B. (1987). Fine-tuning some resistant rules for outlier labelling,
JournaloftheAmericanStatisticalAssociation82:1147–1149.
Hoaglin, D. C., Iglewicz, B. and Tukey, J. W. (1986). Performance of some resistant rules for
outlierlabelling,JournaloftheAmericanStatisticalAssociation81:991–999.
Hofmann, H., Wickham, H. and Kafadar, K. (2017). Letter-value plots: boxplots for large data,
JournalofComputationalandGraphicalStatistics26:469–477.
Huber,P.J.(2004). RobustStatistics,NewYork: Wiley-Interscience.
Hubert, M. and Vandervieren, E. (2008). An adjusted boxplot for skewed distributions, Computa-
tionalStatisticsandDataAnalysis52:5186–5201.
Hyndman, R. J. and Shang, H. L. (2010). Rainbow plots, bagplots, and boxplots for functional
data,JournalofComputationalandGraphicalStatistics19:29–45.
Iglewicz,B.andBanerjee,S.(2001). Asimpleunivariateoutlieridentificationprocedure,Proceed-
ingsoftheAmericanStatisticalAssociation,SectiononStatisticalComputing[CD-ROM].
Kimber,A.C.(1990). Exploratorydataanalysisforpossiblycensoreddatafromskewdistributions,
AppliedStatistics39:21–30.
Liao, C. T. and Iyer, H. K. (2004). A tolerance interval for the normal distribution with several
variancecomponents,CommunicationsinStatistics-TheoryandMethods14:217–229.
Maples, M. P., Reichart, D. E., Konz, N. C., Berger, T. A., Trotter, A. S., Martin, J. R., Dutton,
D. A., Paggen, M. L., Joyner, R. E. and Salemi, C. P. (2018). Robust Chauvenet outlier
rejection,TheAstrophysicalJournalSupplementSeries238:2.
McGill, R., Tukey, J. W. and Larsen, W. A. (1978). Variations of box plots, The American Statisti-
cian32:12–16.
28

Milton, J. S. (1999). Statistical Methods in the Biological and Health Sciences, New York:
WCB/McGraw-Hill.
Mirzargar, M., Whitaker, R. T. and Kirby, R. M. (2014). Curve boxplot: generalization of box-
plot for ensembles of curves, IEEE Transactions on Visualization and Computer Graphics
20:2654–2663.
Morales,C.,Giraldo,R.andTorres,M.(2021). Boxplotfencesinproficiencytesting,Accreditation
andQualityAssurance26:193–200.
Patel,J.K.(1986). Tolerancelimits-areview,CommunicationsinStatistics-TheoryandMethods
15:2719–2762.
Peirce,B.(1852).Criterionfortherejectionofdoubtfulobservations,AstronomicalJournal2:161–
163.
Peirce,B.(1878).OnPeirce’scriterion,ProceedingsoftheAmericanAcademyofArtsandSciences
13:348–351.
Pukelsheim,F.(1994). Thethreesigmarule,TheAmericanStatistician48:88–91.
Qu, Z. and Genton, M. G. (2022). Sparse functional boxplots for multivariate curves, Journal of
ComputationalandGraphicalStatistics31:976–989.
Raj,M.,Mirzargar,M.,Ricci,R.,Kirby,R.M.andWhitaker,R.T.(2017). Pathboxplots: amethod
for characterizing uncertainty in path ensembles on a graph, Journal of Computational and
GraphicalStatistics26:243–252.
Rodu, J. and Kafadar, K. (2022). The q–q boxplot, Journal of Computational and Graphical
Statistics31:26–39.
Rosner,B.(1983). PercentagepointsforageneralizedESDmany-outlierprocedure,Technometrics
25:165–172.
Ross, S. M. (2003). Peirce’s criterion for the elimination of suspect experimental data, Journal of
EngineeringTechnology20:38–41.
Schwertman, N. C. and de Silva, R. (2007). Identifying outliers with sequential fences, Computa-
tionalStatisticsandDataAnalysis51:3800–3810.
Schwertman, N. C., Owens, M. A. and Adnan, R. (2004). A simple more general boxplot method
foridentifyingoutliers,ComputationalStatisticsandDataAnalysis47:165–174.
29

Shein, W. H. and Fitrianto, A. (2017). A comparative study of outliers identification methods in
univariatedataset,AdvancedScienceLetters23:1422–1427.
Sim, C. H., Gan, F. F. and Chang, T. C. (2005). Outlier labeling with boxplot procedures, Journal
oftheAmericanStatisticalAssociation100:642–652.
Sun, Y. and Genton, M. G. (2011). Functional boxplots, Journal of Computational and Graphical
Statistics20:316–334.
Tukey,J.W.(1977). ExploratoryDataAnalysis,Reading,MA:Addison-Wesley.
Vermeesch, P. (2018). IsoplotR: a free and open toolbox for geochronology, Geoscience Frontiers
9:1479–1493.
Walker,M.L.,Dovoedo,Y.H.,Chakraborti,S.andHilton,C.W.(2018). Animprovedboxplotfor
univariatedata,TheAmericanStatistician72:348–353.
Wheeler,D.J.andChambers,D.S.(2010). UnderstandingStatisticalProcessControl,3rdEdition,
Knoxville: SPCPress.
Whitaker, R. T., Mirzargar, M. and Kirby, R. M. (2013). Contour boxplots: a method for charac-
terizing uncertainty in feature sets from simulation ensembles, IEEE Transactions on Visual-
izationandComputerGraphics19:2713–2722.
Wickham, H. and Stryjewski, L. (2011). 40 years of boxplots, Technical Report. https://
vita.had.co.nz/papers/boxplots.pdf.
Zhao,C.andYang,J.(2019). Arobustskewedboxplotfordetectingoutliersinrainfallobservations
inreal-timefloodforecasting,AdvancesinMeteorology2019:1795673.
30