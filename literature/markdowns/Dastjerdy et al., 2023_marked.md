---
conversion_metadata:
  converted_at: "2026-11-24T10:31:05Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Dastjerdy et al., 2023.pdf"
  source_pdf_sha256: "cb6785d1d149b07024aa1a91e8a352199fee9be8707503b7afdda557fd18a771"
  page_count: 22
  markdown_char_count: 173022
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

Review
Review of Applicable Outlier Detection Methods to Treat
Geomechanical Data

Behzad Dastjerdy 1,*

, Ali Saeidi 1

and Shahriyar Heidarzadeh 2

1 Department of Applied Sciences, University of Quebec at Chicoutimi, Saguenay, QC G7H 2B1, Canada;

ali_saeidi@uqac.ca

2 Rock Mechanics Engineer at SNC-Lavalin, Montreal, QC H2Z 1Z3, Canada;

shahriyar.heidarzadeh@snclgroup.com
* Correspondence: behzad.dastjerdy2@uqac.ca

Abstract: The reliability of geomechanical models and engineering designs depend heavily on
high-quality data. In geomechanical projects, collecting and analyzing laboratory data is crucial
in characterizing the mechanical properties of soils and rocks. However, insufﬁcient lab data or
underestimating data treatment can lead to unreliable data being used in the design stage, causing
safety hazards, delays, or failures. Hence, detecting outliers or extreme values is signiﬁcant for
ensuring accurate geomechanical analysis. This study reviews and categorizes applicable outlier
detection methods for geomechanical data into fence labeling methods and statistical tests. Using real
geomechanical data, the applicability of these methods was examined based on four elements: data
distribution, sensitivity to extreme values, sample size, and data skewness. The results indicated that
statistical tests were less effective than fence labeling methods in detecting outliers in geomechanical
data due to limitations in handling skewed data and small sample sizes. Thus, the best outlier
detection method should consider this matter. Fence labeling methods, speciﬁcally, the medcouple
boxplot and semi-interquartile range rule, were identiﬁed as the most accurate outlier detection
methods for geomechanical data but may necessitate more advanced statistical techniques. Moreover,
Tukey’s boxplot was found unsuitable for geomechanical data due to negative conﬁdence intervals
that conﬂicted with geomechanical principles.

Keywords: geomechanical uncertainties; statistical data treatment; outlier detection methods;
natural variability

1. Introduction

The process of data analysis is a crucial step in experimental studies because the
results signiﬁcantly inﬂuence engineering decisions. In geotechnical engineering, natural
materials such as soil or rock exhibit inherent variability, which can lead to signiﬁcant
uncertainties in data analysis. These natural uncertainties arise from the formation process
and alterations over time, with the primary source varying depending on the type of
geomechanical parameter being measured [1,2]. For example, intact rock strength can be
affected by variations in petrographic characteristics, such as mineral composition, texture,
microstructures, and degree of chemical alteration. Meanwhile, deformability parameters
such as Young’s modulus can be affected by water content, degree of jointing, and blasting
near mining areas [3]. The variation in laboratory data must also be statistically examined
to exclude any possible abnormalities. As a result, even when the samples are properly
prepared and the testing protocols strictly followed, their test ﬁndings are undoubtedly
dispersed, and they should be taken as raw data with certain abnormal datapoints that
distort the geomechanical analysis conclusions. Some laboratory measurements appear to
be signiﬁcantly outside of the expected range. These extreme values are known as outliers
and can have a detrimental impact on data analysis [4–6]. An appropriate procedure must
be applied to address the cause of this anomaly [7]. According to Peirce [8], outliers are

Citation: Dastjerdy, B.; Saeidi, A.;

Heidarzadeh, S. Review of

Applicable Outlier Detection

Methods to Treat Geomechanical

Data. Geotechnics 2023, 3, 375–396.

https://doi.org/10.3390/

geotechnics3020022

Academic Editor: Wenzhuo Cao

Received: 29 March 2023

Revised: 9 May 2023

Accepted: 15 May 2023

Published: 17 May 2023

Copyright: © 2023 by the authors.

Licensee MDPI, Basel, Switzerland.

This article is an open access article

distributed under

the terms and

conditions of the Creative Commons

Attribution (CC BY) license (https://

creativecommons.org/licenses/by/

4.0/).

Geotechnics 2023, 3, 375–396. https://doi.org/10.3390/geotechnics3020022

https://www.mdpi.com/journal/geotechnics

---

<!-- PAGE 2 -->

Geotechnics 2023, 3

376

observations in a dataset that show patterns differing from the bulk of observations in
the sample and can signiﬁcantly violate the distribution assumptions, such as analysis of
variance (ANOVA) and regression. Hence, before any decisions are made, the outliers
should be detected and dealt with in the dataset, because doing so results in a better ﬁt for
parametric statistical models.

The methods of identifying outliers in engineering are mostly case speciﬁc and depend
on the conditions and objectives of the analysis. In fact, the selection of the most appropriate
methods for detecting outliers is crucial and requires the engineering judgment to be
considered because the identiﬁed outliers should also be reasonable from the viewpoint
of geomechanics. Some well-known approaches for outlier detection in the literature
are frequently utilized. Peirce [8] was the ﬁrst to develop a criterion for identifying the
outliers in a dataset, based on regression analysis, but this test is less well known than other
methods [8]. The most widely used outlier method is boxplots, which has been applied in
numerous ﬁelds of study. The boxplot has gained popularity in analyzing geomechanical
data due to its simplicity and visual appeal. This technique has been utilized in a range of
applications such as assessing the variability of rock strength and deformability parameters,
as demonstrated by Tiryaki [9], Heidarzadeh et al. [10], Shirani Faradonbeh et al. [11], and
Bozorgzadeh et al. [12], and also in several rockburst analyses conducted by Xue et al. [13],
Roy et al. [14], and Zhang et al. [15]. Additionally, some researchers utilized boxplots to
ﬁnd the outlier of machine learning analysis conducted to study slope stability [16–18].
Boxplots have some limitations, such as their inapplicability in greatly skewed data, which
was later improved. Even though modiﬁcations have been made to address this limitation,
no known geomechanical studies have utilized the modiﬁed boxplot to identify outliers.
Another useful outlier detection method is Grubbs’ test, which is commonly used in
various engineering ﬁelds, particularly in quality control and industrial engineering [19].
In civil engineering, Grubbs’ test was used to identify outliers in geotechnical data, such
as soil properties, rock mechanics, and foundation performance [20,21]. Several studies
applied Grubbs’ test to ﬁnd the possible outliers in the shear strength data of rock at the
5% conﬁdence level [22,23]. Grubbs’ test assumes that the data are normally distributed,
which is why it may not be appropriate for datasets that are not normally distributed.
Apart from these methods, which were mostly applied on lab data, Chauvenet’s test was
used to ﬁnd the irregular data of the Schmidt hammer test, which was conﬁrmed by the
International Society of Rock Mechanics [24–27]. Dixon’s test is another method that can
be used to identify outliers and has been rarely utilized in geomechanics [28]. Overall,
employing these methods helps engineers eliminate datapoints that are not representative
of the underlying population and may skew the results of their analyses, thus improving
the accuracy and reliability of the results.

The choice of an appropriate outlier detection method depends on the type and
distribution of the data being analyzed and the objectives of the analysis. Some methods
may be better suited for certain types of data, while others may be more appropriate for
speciﬁc distributions. In general, a combination of methods should be used to detect outliers
in geomechanical investigations because each method has its own strengths and limitations.
Geomechanical data tend to be skewed because of a range of potential biases, including
observer bias, instrument error, sampling bias, and inaccuracies in data interpretation. For
this purpose, robust methods such as boxplots may be a proper choice because they are
not sensitive to the shape of the data distribution and extreme values. However, some
important tasks include the careful consideration of the assumptions and limitations of
each method and the validation of the results by using multiple methods, especially when
the dataset is small or when outliers have important implications.

The objective of this study is to improve the understanding of outlier detection meth-
ods in the geomechanical ﬁeld by addressing two important goals. Firstly, we conduct a
comprehensive overview of different outlier detection methods and evaluate their advan-
tages and drawbacks in geomechanical domain; secondly, we determine the applicability of
certain appropriate methods on real geomechanical data. For this purpose, an innovative

---

<!-- PAGE 3 -->

Geotechnics 2023, 3

377

methodology is developed to compare the applied methods. To further guide practitioners,
some informative ﬁgures and ﬂowcharts were created to provide a better understanding of
the outlier detection process.

This study involved the collection and classiﬁcation of all available outlier identiﬁ-
cation techniques in the literature. The methods were categorized based on their ability
to analyze different types of data and the statistical assumptions used in each method. It
aimed to provide a clear explanation of the mathematical formulation of each method and
then select the most appropriate outlier detection methods for the geomechanical data by
assessing their suitability using speciﬁc statistical principles, which had not been applied in
previous studies. This approach would help engineers select the best detection technique
for their speciﬁc needs. Through a critical analysis of existing literature and a comparison
of the performance of different methods, this paper will provide valuable insights into
the context of outlier detection and foster the development of more effective strategies for
detecting outliers in engineering applications.

2. Methodology

An appropriate methodology is developed to classify outlier detection methods such
that their suitability in geomechanics is examined to help engineers obtain more accurate
and reliable results. This methodology comprises four steps (Figure 1). First, a thorough
review of various outlier detection techniques, including traditional statistical methods
and more recent techniques, is conducted. Collecting and reviewing different methods can
establish a comprehensive understanding of various techniques and their capabilities. Sec-
ond, the applicable outlier detection techniques for the ﬁeld of geomechanics are classiﬁed.
This step is crucial because geomechanical data can vary signiﬁcantly in terms of their dis-
tribution, size, and complexity. Therefore, the choice of outlier detection technique should
be based on factors such as the nature of the data and the computational requirements of
each method. Third, the applicability of each method is evaluated based on its practical
consideration (i.e., robustness and ease of implementation). The assessment procedure
considers four elements: the capability of the methods to handle non-normal distributions
of data, their responsiveness toward extreme values, their appropriateness for managing
large datasets, and their recognition of skewness in the data. Finally, the strengths and
weaknesses of each method are discussed by highlighting their pros and cons, thus pro-
viding a proper framework for informed decision-making in the ﬁeld of geomechanics.

Figure 1. Proposed methodology for classiﬁcation and assessment of outlier detection methods
in geomechanics.

---

<!-- PAGE 4 -->

Geotechnics 2023, 3

378

3. Classiﬁcation of Outlier Detection Methods in Geomechanics

We conducted a comprehensive literature review to gather information about existing
methods proposed for identifying outliers. Each outlier test and its application domains
were studied in detail, which includes understanding the mathematical formulation of the
method, the assumptions made, and the types of data that each method is designed to
work with, as well as the speciﬁc requirements of the problem that the method is designed
to solve.

In statistics, outliers are typically detected using both univariate and multivariate
methods. Univariate methods are designed to identify outliers in a single-variable dataset,
while multivariate methods can detect outliers in multiple variables simultaneously, where
outliers in one variable may impact other variables. Multivariate data often have a problem
of swamping, which means that the presence of an outlier in one variable can swamp the
presence of an outlier in another variable.

In geomechanical studies, the data can be taken as univariate because of their practical-
ity and ease of implementation. In fact, these data include mechanical properties of rocks,
such as rock strength or deformability values, in which the outliers are usually identiﬁed
based on several statistical measures such as mean, standard deviation, and percentiles. In
this study, we classify the outlier methods in geomechanics into two groups: fence labeling
methods and statistical tests (illustrated in Figure 2).

Figure 2. Classiﬁcation of applicable outlier detection methods in geomechanics.

3.1. Fence Labeling Methods

In the fence labeling approach, two fences should be created in the lower and upper
thresholds of the dataset as a ﬁrst step in identifying the possible outliers. Then, a range
of observations is distinguished from the rest of the data such that the datapoints outside
this range are considered outliers. This range can be speciﬁed through several approaches,
classiﬁed in four groups: interquartile range (IQR)-, median-, SD-, and distribution-based
methods [4,29].

3.1.1. IQR-Based Methods

The box and whisker plot (often known as boxplot), introduced by Tukey [30], is
an outlier detection method based on IQR. The boxplot is popular among researchers in
various engineering ﬁelds because of its relative efﬁcacy, simplicity, and ease of interpre-
tation [31–34]. It is a data visualization technique for quickly displaying data dispersion
and identifying the outliers by means of two fences in the lower and upper bounds. This
method utilizes robust statistical tools such as the IQR and the ﬁrst (Q1) and third (Q3)
quartiles. These tools are designed to be less sensitive to extreme values in data. If data are
sorted in ascending order, then Q1 represents the value below which 25% of the datapoints

---

<!-- PAGE 5 -->

Geotechnics 2023, 3

379

lie, while Q3 is the value below which 75% of the observations are situated, and IQR is the
difference between Q1 and Q3 (see Figure 3). Outliers are detected by building the upper
and lower fences using Equation (1), beyond which the values are considered as outliers.

Figure 3. The schematic representation of outlier detection by Tukey’s boxplot.

Tukey proposed k = 1.5 to identify mild outliers between the inner and outer fences
and k = 3.0 to label extreme outliers beyond the outer fences. Hoaglin and Iglewicz [35]
stated that using k = 1.5 may detect extra outliers [36]. Gignac [37] suggested k = 2.2 for
sample sizes between 20 and 300. Table 1 represents proposed formulas for IQR-based
methods, such as Tukey’s boxplot, and related techniques. Their timeline-based summary
is brieﬂy presented in Figure 4.

Table 1. Summary of suggested IQR-based methods along with corresponding formulas ( fL and fU
are fences in the lower and upper thresholds, respectively).

Author (Year)

Method

Formula

Equation

Tukey (1977) [30]

Traditional boxplot

Barbato et al. (2011) [4]

Log boxplot

Schwertman and de Silva
(2007) [38]

Sequential fences

Carling (2000) [39]

Median rule

Kimber (1990) [40]

SIQR rule

Walker et al. (2018) [31]

Mix of
SIQR and IQR

Hubert and Vandervieren
(2008) [41]

MC boxplot

(cid:26) fL = Q1 − k × IQR
fU = Q3 + k × IQR

(cid:26) fL = Q1 − 1.5 × IQR[1 + 0.1 log(n/10)]
fU = Q3 − 1.5 × IQR[1 + 0.1 log(n/10)]
fL = Q2 − td f ,αnm
kn
fU = Q2 + td f ,αnm
kn

(IQR)
(IQR)

(cid:40)

d f = 7.6809524 + 0.5294156n − 0.00237n2
(cid:26) fL = Q2 − 2.3 (IQR)
fU = Q2 + 2.3 (IQR)
(cid:26) fL = Q1 − 1.5 [2 × SIQRL]
fU = Q3 + 1.5 [2 × SIQRU]

(cid:26) SIQRL = (Q2 − Q1)
SIQRU = (Q3 − Q2)




fL = Q1 − 1.5
fU = Q3 + 1.5

Bc = SIQRU −SIQRL
SIQRU +SIQRL

(cid:104)

IQR × 1−Bc
1+Bc
(cid:104)
IQR × 1+Bc
1−Bc

(cid:105)

(cid:105)

i f MC > 0 →

i f MC < 0 →

(cid:26) fL = Q1 − 1.5e−4MC IQR
fU = Q3 + 1.5e+3MC IQR
(cid:26) fL = Q1 − 1.5e−3MC IQR
fU = Q3 + 1.5e+4MC IQR
(cid:17)

(cid:16)




MC =

(cid:16)



h

xi, xj

h

median
xi ≤ Q2 ≤ xj
(cid:17)

xi, xj
(xj−Q2)−(Q2−xi)
xj−xi

=

(1)

(2)

(3)

(4)

(5)

(6)

(7)

(8)

(9)

(10)

(11)

(12)

---

<!-- PAGE 6 -->

Geotechnics 2023, 3

380

Figure 4. The timeline of IQR-based methods [4,30,31,38–41].

Tukey’s boxplot did not consider the effect of sample size on fences, although it has a
crucial effect, particularly in small sample sizes. Barbato et al. [4] added the sample size
(n) in a logarithmic relationship (Equation (2)). In this modiﬁed boxplot, the data should
follow a normal distribution.

Schwertman and de Silva [38] proposed a more advanced approach called sequential
fences, which divides the dataset into subgroups to consider the effect of sample size. Each
subgroup has its own fences (Figure 5). The method creates a sequence of fences in the data,
where the ﬁrst fence (m = 1) is checked for minimum and maximum values, and if labeled
as an outlier, then the second fence (m = 2) is focused on the second most extreme values.
This process can proceed up to six fences [38]. However, the sequential fences are valid only
for a sample size between 20 and 100. In this method, the second quartile (Q2) is utilized in
creating fences, presented in Equations (3) and (4) (to calculate αnm and kn in Equation (3);
see Schwertman and de Silva [38]). Even though it can identify outliers very accurately, the
sequential fences method remains relatively obscure in the civil engineering literature.

Figure 5. The schematic illustration of sequential fences method.

Carling [39] modiﬁed Tukey’s boxplot by replacing the median with quartiles to
improve its accuracy for skewed data (see Equation (5)), but it has not gained as much pop-
ularity as the original boxplot. In skewed data, applying Tukey’s boxplot may label some
normal datapoints as outliers and violate the assumption of a symmetric or nearly symmet-
ric distribution. Several studies have attempted to adjust the boxplot to be applicable for
skewed datasets. The most signiﬁcant methods are discussed below.

Kimber [40] introduced the idea of semi-interquartile (SIQR) ranges (lower = SIQRL
and upper = SIQRU) to construct the fences for skewed data (see Equations (6) and (7)).
Figure 6 illustrates the SIQRs in left and right skewed data. If the samples are distributed
symmetrically, then both SIQRs will become equal and similar to Tukey’s fences.

---

<!-- PAGE 7 -->

Geotechnics 2023, 3

381

Figure 6. The SIQR rule of Kimber for right- and left-skewed data.

However, some studies showed that Kimber’s SIQR rule may not be widely used due
to its slight effectiveness in detecting outliers in skewed data [39,42,43]. Recently, Walker
et al. [31] combined Kimber’s SIQR with Tukey’s IQR such that the fences are constructed
by means of a sample quartile-based measure of skewness (Bc), which uses quartiles to
assess the degree of asymmetry in a dataset (see Equations (8) and (9)). In the literature, no
geomechanical study has applied the SIQR rule or Walker’s boxplot.

Hubert and Vandervieren [41] enhanced Tukey’s method by incorporating the med-
couple (MC) function to measure the skewness, resulting in a more robust statistical tool.
The constructed fences depend on the MC value, ranging from −1 to +1 (right-skewed data
MC > 0 and left-skewed data MC < 0). The relationships for MC boxplot are summarized
in Equations (10)–(12). The MC boxplot technique applies to civil engineering research,
particularly for analyzing data from rebound hammer and ultrasonic pulse velocity tests to
conduct in situ strength assessments of concrete [44]. It is also a valuable tool for reducing
errors and noise in surface displacement control data in remote sensing applications [45].
Moreover, it detects uncertain data in digital shoreline analysis systems, contributing to the
enhanced precision of results [46].

3.1.2. Median-Based Methods

Median-based methods are robust statistic techniques for locating potential outliers,
and they utilize the fence labeling approach [47]. One commonly used tool is the median
absolute deviation (MAD), which serves as a reliable indicator of data dispersion that is less
inﬂuenced by extreme values and non-normality (Equation (13)). Two methods, namely,
2MADe and 3MADe, classify values outside the fences as outliers. The lower and upper
fences are deﬁned in Equations (14)–(16) [29].

MAD = [median (|Xi − median|)]

2MADe method :

3MADe method :

(cid:26) fL = median − 2MADe
fU = median + 2MADe
(cid:26) fL = median − 3MADe
fU = median + 3MADe

MADe = 1.483 × MAD

(13)

(14)

(15)

(16)

Median-based outlier detection methods are utilized in various ﬁelds of civil engineer-
ing, such as correcting tunnel measurement data, improving hydrological data analysis,
and correcting reference points in geodetic and surveying applications [48–50].

3.1.3. SD-Based Methods

SD-based methods are basic, straightforward, and simple statistical approaches to
detect outliers, and they are considered fence labeling methods. The outliers are screened

---

<!-- PAGE 8 -->

Geotechnics 2023, 3

382

by calculating the lower and upper cut-off values depending on the mean and standard
deviation as deﬁned in Equations (17) and (18) [29,47].

2SD Method :

3SD Method :

(cid:26) fl = Xm − 2S
fU = Xm + 2S

(cid:26) fl = Xm − 3S
fU = Xm + 3S

(17)

(18)

Another SD-based method is the Z-score method, which shows how many standard
deviations a suspicious extreme value is away from the mean value. However, unlike other
methods, all datapoints should have their Z-scores calculated ﬁrst, and those with a Z-score
of ±3 are labeled as outliers (Equation (19)).

Zscore =

xi − Xm
S

(19)

For it to be utilized in greatly dispersed datasets, the Z-score was modiﬁed such that
the mean and standard deviation were replaced by the median and the MAD, which can
now be considered a median-based method [51]. In this method, the datapoints with
modiﬁed Z-scores that exceed ±3.5 are outliers (Equation (20)).

Modi f ied Zscore =

0.6745 (xi − median)
MAD

(20)

While the SD-based methods can be sensitive to extremities, they have been employed
across various disciplines, including civil and petroleum engineering, to accurately identify
structural damage via the estimation of signal probability distribution and identiﬁcation
of anomalies [46,52]. These techniques have also been utilized in geotechnical projects
to precisely calculate soil parameter uncertainties and treat operational data of tunnel-
boring machines [53–55]. In petroleum engineering, SD-based methods have successfully
identiﬁed anomalies in experimental wax deposition values [56]. The modiﬁed Z-score
method is extensively used in the oil industry to eliminate noise from ﬁeld test data and
reduce input data errors during directional drilling operations in offshore gas ﬁelds [57,58].

3.1.4. Distribution-Based Approach

Gumbel [59] devised a technique to detect outliers in heavily skewed data where
extreme values are far from the majority of datapoints. In this method, the maximum
values are assumed to follow the Gumbel distribution [59,60]. To identify outliers, the
cumulative distribution function (CDF) of the Gumbel distribution is calculated, and
thresholds are speciﬁed for the upper and lower fences of the data. Any datapoint that
falls outside these fences is considered an outlier and may be investigated further or
removed from the dataset (Figure 7). The thresholds are typically based on a desired
level of signiﬁcance or conﬁdence level, such as a probability of 0.05. The approach was
later extended to other extreme value distributions, such as the Fréchet, Weibull, and
generalized extreme value distributions, by ﬁtting the proper distribution to the data and
calculating the related CDF. The method can be used for geomechanical datasets that
follow extreme distributions. Choosing the appropriate distribution requires analyzing
the data and conducting goodness-of-ﬁt tests such as the Anderson–Darling test or the
Kolmogorov–Smirnov test. Although implementing this method may be complex, it
indirectly addresses the inﬂuence of data skewness by concentrating on the tails of the
extreme value distributions.

---

<!-- PAGE 9 -->

Geotechnics 2023, 3

383

Figure 7. The ﬂowchart of outlier detection by distribution-based approach.

3.2. Statistical Tests

These methods identify the outliers through statistical hypothesis tests, which are
involved with null hypothesis and alternative hypothesis. In general, null hypothesis
claims a statement about the data population, while the alternative hypothesis rejects
it [4,5,29]. Examining whether an outlier is present in the dataset is possible by using
this strategy. Test-based methods mostly rely on standard deviation and assume that the
data follow a relatively normal distribution. In this paper, most applicable tests, including
Doerffel, Peirce, Chauvenet, Dixon, and Grubbs, are reviewed, which can be applied on
geomechanical data.

3.2.1. Doerffel’s Test

Doerffel’s test was developed by Doerffel in 1967 to identify high extreme outliers.
This test may be less applicable in geomechanical studies because it identiﬁes high extreme
outliers only [61]. The method starts by calculating the mean and standard deviation of the
dataset regardless of the maximum value (Xn). Then, whether Xn is the outlier or not is
checked by determining the threshold value (XA) (Figure 8). If Xn is identiﬁed as an outlier,
then the test is re-run, focusing on the second highest value (Xn−1), to identify the next
outlier, as illustrated in Figure 6. The “g” parameter of Doerffel’s test can be calculated
based on sample size, as shown in Figure 9.

---

<!-- PAGE 10 -->

Geotechnics 2023, 3

384

Figure 8. Procedure of outlier detection by use of Doerffel’s test.

Figure 9. Doerffel’s diagram for the “g” parameter in two conﬁdence levels (5% and 1%) adopted
from Doerffel [61].

Doerffel’s test is useful in civil and mining engineering across numerous applications.
Afraei et al. [62] utilized the technique to treat their rockburst database with conﬁdence in
two different scenarios. Moreover, the test has provided a reliable method for determining
uncertainty and correcting soil parameters [34]. In mining engineering, this method has
also been instrumental in conducting geological data analysis to identify areas that have a
high likelihood of containing valuable metal deposits, as evidenced in a study conducted
in Iran’s Kivi region [63].

3.2.2. Peirce’s Test

The Peirce criterion is widely acknowledged as the pioneering outlier detection method
in the history of statistics for univariate data. It relies on the absolute difference between the
extreme value (xi) and the mean. If the absolute difference is greater than the (R × S), spec-
iﬁed in Equation (21), then xi is an outlier [8]. This test is applicable up to 60 samples only,
which was adopted in various ﬁelds of study [64]. The relevant equation is shown below:

i f : |xi − Xm| > R × S → xi is an outlier

(21)

---

<!-- PAGE 11 -->

Geotechnics 2023, 3

385

where “R” is the ratio of the maximum allowable deviation of a datapoint from the mean
to the standard deviation (S), which can be obtained from Peirce’s table [65]. Peirce’s
test is not commonly utilized in civil and mining engineering, and the literature on the
subject is scarce. However, Borosnyói [66] examined the variability of in situ rebound
hardness testing of concrete by using Peirce’s test. Additionally, Retamales et al. [67]
utilized Peirce’s test to improve fragility curves in a seismic study of a building with
cold-formed steel-framed gypsum partition walls.

3.2.3. Chauvenet’s Test

Similar to Peirce’s test, this method uses mean and standard deviation. However,
this test is applicable for up to 1000 samples [68]. Chauvenet’s test allows only one run
per dataset and involves calculating the standardized deviation from the mean (τ) for an
extreme value and comparing it with the critical value (T) of Chauvenet’s table, which is
based on the sample size (see Gul et al. [69]). If τ is greater than T, then this value is ﬂagged
as an outlier (Equation (22)) [70].

i f : τ =

|xi − Xm|
S

> T → xi is an outlier

(22)

Chauvenet’s test is widely used in geotechnical engineering to distinguish and elimi-
nate faulty or inconsistent data, such as anomalies of rock strength measurements obtained
using the Schmidt hammer test [24–26] and reinforced concrete data in laboratory fatigue
studies [71–73]. The test is also employed in seismic studies to identify and remove out-
liers from a set of ground motion records (accelerograms) [74], thus making it critical to
achieving accurate and reliable results in these applications.

3.2.4. Dixon’s Test

Dixon’s outlier tests have been rarely applied due to the sample size limitation (up
to 30) [75]. Verma et al. [76] enhanced these tests by extending the applicability for larger
sample sizes up to 1000. The tests are classiﬁed in two groups: the ratio of ranges and the
truncated means [76]. Figure 10 shows the procedure of Dixon’s tests based on the number
of suspicious values. As shown in Table 2, the test statistics (TS) in each test is determined
and compared with the associated critical values, as calculated by Appendix in Verma
et al. [76]. Similar to other test-based methods, if the TS is greater than the critical value,
then the suspicious value is an outlier.

Figure 10. The ﬂowchart of outlier detection by means of Dixon’s test.

---

<!-- PAGE 12 -->

Geotechnics 2023, 3

386

Test
Code

T7

T9

T10

T11

T12

T13

T4

Lower
bound

Upper
bound

Table 2. The proposed relationships for determining the upper- and lower-bound Dixon’s test
statistics: the ratio of ranges method (T7, T9-T12) and the truncated means method (T4) [76].

Upper-Bound Test Statistic (TS)

Lower-Bound Test Statistic (TS)

Tested Values

TS7 = Xn−X(n−1)
Xn−X1
TS9u = Xn−X(n−1)
Xn−X2
TS10u = Xn−X(n−1)
Xn−X3
TS11up = Xn−X(n−2)
Xn−X1
TS12up = Xn−X(n−2)
Xn−X2
TS13up = Xn−X(n−2)
Xn−X3

Not Applicable

TS9l = X2−X1
X(n−1)−X1
TS10l = X2−X1
Xn−2−X1
TS11l p = X3−X1
Xn−X1
TS12l p = X3−X1
X(n−1)−X1
TS12l p = X3−X1
X(n−2)−X1

(cid:105)

1

TS41l = S2
∑n

S2 , S2 = ∑n−1
i=1
(cid:104)
X = ∑n
(cid:1)2
,

i=2

(cid:0)Xi − X1
S2
(1, 2)
S2

TS42l =

, S2

(1, 2) = ∑n

i=3

(cid:0)Xi − X(cid:1)2
i=1 Xi
n

, S2
1 =
, X1 = ∑n
(cid:16)

i=2 Xi
n−1

TS43l =

S2
(1, 2,3)
S2

, S2

(1, 2, 3) = ∑n

i=4

Xi − X(1,2,3)

,

X(1,2,3) = ∑n

i=4 Xi
n−3

(cid:105)

(cid:104)

(cid:17)2

,

Xi − X(1,2)
(cid:16)

X(1, 2) =
(cid:104)
(cid:17)2

(cid:105)

∑n

i=3 Xi
n−2

,

(cid:16)

S2
(1, 2,3,4)
TS44l =
S2
(1, 2,3,4) = ∑n
S2
TS41u = S2

i=5

Xi − X(1,2,3,4)

(cid:17)2

(cid:104)

,

X(1,2,3,4) =

(cid:105)

∑n

i=5 Xi
n−4

n

S2 , S2 = ∑n−1
i=1
(cid:0)Xi − Xn

= ∑n−1
i=1

(cid:0)Xi − X(cid:1)2
(cid:20)
X = ∑n
(cid:1)2

, S2
n
i=1 Xi
n

,

, Xn =

(cid:21)

∑n−1
i=1 Xi
n−1

TS42u =

S2
(n, n−1)
S2

, S2

(n, n−1) = ∑n−2
i=1

(cid:16)

Xi − X(n,n−1)

(cid:20)

(cid:17)2

,

X(n, n−1) =

(cid:21)

∑n−2
i=1 Xi
n−2

TS43u =

S2
(n, n−1,n−2)
S2
= ∑n−3
i=1

(cid:16)

, , S2

(n, n−1, n−2)
Xi − X(n,n−1,n−2)

(cid:20)

(cid:17)2

,

X(n, n−1,n−2) =

(cid:21)

∑n−3
i=1 Xi
n−3

Xn

Xn, X1

Xn, X1

X1, X2, Xn, Xn−1

X1, X2, Xn, Xn−1

X1, X2, Xn, Xn−1

X1

X1, X2

X1, X2, X3

X1, X2, X3, X4

Xn

Xn, Xn−1

Xn, Xn−1, Xn−2

TS44u =

S2
(n, n−1,n−2,n−3)
S2
(cid:16)
Xi − X(n,n−1,n−2,n−3)

, , S2

(n, n−1, n−2,n−3)

(cid:17)2

,

= ∑n−4
i=1

(cid:20)

X(n, n−1,n−2,n−3) =

(cid:21)

∑n−4
i=1 Xi
n−4

Xn, Xn−1, Xn−2, Xn−3

The presented subscripts u, l, up, and l p are upper, lower, upper pair, and lower pair values, respectively.

Dixon’s test is not commonly used in civil and mining engineering, but it can effec-
tively identify and remove outliers in water engineering data, particularly in piezometric
measurements [77]. Kim et al. [78] evaluated soil data accuracy by using this test, thus
facilitating statistical adjustments that help improve engineering decisions.

3.2.5. Grubbs’ Test

Grubbs [79] introduced a deviation-based approach that assumes a normality for the
data, which is why it may be less appropriate for non-normal datasets. The outliers are
detected by calculating the test statistics (Gstatistics) for the lower and upper bounds by
using mean and standard deviation. As shown in Equations (23) and (24), x1 and xn are
minimum and maximum values in the dataset, respectively, which are called outliers if their
Gstatistics are greater than the associated critical values. Grubbs’ test does not have a sample
size limitation for calculating the critical values (Gcritical), and they can be determined for
various conﬁdence levels (α) so that the datasets can be analyzed by considering different

---

<!-- PAGE 13 -->

Geotechnics 2023, 3

387

probabilities (see Equation (25)) [79]. In Equation (25), “t” and n are the value of the
Student’s t-distribution and the sample size, respectively.

For lower bound → Gstatistic =

For upper bound → Gstatistic =

Xm − x1
S

xn − Xm
S

GCritical =

(cid:118)
(cid:117)
(cid:117)
(cid:116)

(n − 1)
√
n

t2
(α/n,n−2)

n − 2 + t2

(α/n,n−2)

(23)

(24)

(25)

Several geomechanical studies applied Grubbs’ test [80]. In the underground mining
ﬁeld, this test was conducted to treat the hang-up and secondary breaking vulnerability
data collected for drawpoints in a mining operation, ensuring more accurate results [81]. In
addition, this method was successfully utilized to correct in situ cone geotechnical tests
and evaluate the shear strength parameters in triaxial testing [82,83].

4. Evaluation of Applicability of Outlier Methods in Geomechanics

In geomechanical data, the selection of best outlier detection method should be ac-
companied by an engineering judgment considering the characteristics of the data and the
desired outcome of the analysis. As illustrated in Figure 11, when the suitability of using
outlier detection methods for analyzing geomechanical data is assessed, several key factors
should be taken into consideration.
• An important factor to consider in the suitability of outlier detection methods is the
shape of data distribution. Geomechanical data are generally assumed to be normally
distributed. In reality, however, laboratory test results such as UCS values naturally
show large variations, which leads them to be greatly skewed. Thus, the visual
shape of the data frequencies should be primarily analyzed. Certain outlier detection
methods, such as Doerffel, Chauvenet, and Grubbs, are suitable for symmetrically
distributed data only [38,68,79]. Many of the most applicable methods can be used for
either symmetric or asymmetric distributions. Although most fence labeling methods
do not explicitly consider the data distribution, they rely on several statistics that are
related to the distribution. Therefore, methods with no distribution limitations may be
better suited for geomechanical data.

•

• When outlier detection methods are evaluated, their sensitivity to extreme values is
an important detail to consider. Deviation-based outlier methods, which incorporate
standard deviation in their formulas, are more sensitive to the presence of extreme
values in the dataset [4,37]. Thus, they may not be suitable for analyzing geomechani-
cal data. However, some approaches such as IQR-based methods exhibit robustness
against outliers. In addition, methods that use the median value instead of the mean
value are generally less susceptible to violations of the dataset [35].
The number of samples in a geomechanical dataset also affects the applicability of
outlier detection methods. While geomechanical datasets may not have a large number
of samples, certain statistical tests such as Peirce’s test cannot be applied to sample
sizes greater than 60 [29]. For larger datasets, IQR- and median-based methods are
more suitable because they can be applied to any sample size without being inﬂuenced
by extreme datapoints [36].
Geomechanical data tend to be skewed because of their signiﬁcant inherent variability,
which is why a proper outlier method should address the effect of skewness. However,
there are a few methods such as MC boxplot, SIQR rule, and the mix of the SIQR and
IQR methods which consider the skewness by modifying the fences [31,41]. Further-
more, the distribution-based approach indirectly takes the data skewness into account
because it focuses on the distribution tails and can identify extreme outliers that are

•

---

<!-- PAGE 14 -->

Geotechnics 2023, 3

388

far away from the rest of the data. However, many outlier methods are still used for
heavily skewed data.

Figure 11. Flowchart of applicability of outlier detection methods for geomechanical data.

Comparison of Various Outlier Detection Methods

To compare the performance of the methods, we applied the reviewed outlier detec-
tion methods on actual data of the uniaxial compressive strength (UCS) of rock samples
extracted from Westwood Mine in Quebec, Canada. Figure 12 represents the process of
the UCS test on a rock sample. The dataset comprised 157 samples with a wide range of
values, spanning from 32.10 MPa to 371.10 MPa. In the selection of an appropriate outlier
detection method for UCS data, an important detail to consider is the expected mechanical
behavior of the rock type in the dataset, which in this case consists of metamorphic rocks.
Table 3 presents the results of all outlier detection methods applied on the UCS data. After
applying all outlier methods on the UCS data, we have utilized the conﬁdence interval of
each method to draw a comparison among the various methods. The conﬁdence interval
indicates a reliable range of UCS values, with any values falling outside this range being
considered as outliers. Methods such as Peirce and sequential fences were unsuitable for
the UCS data because of the large sample size. However, in the selection of appropriate
methods for the UCS data, the lower and upper threshold values should be aligned with
rock mechanics principles because negative UCS values are meaningless. As illustrated in
Figure 13, certain methods, such as Tukey’s boxplot (using 3 IQR and 2.2 IQR), 3MADe,
and 3SD, may not be able to detect outliers in the lower threshold due to their negative
value. Therefore, rock mechanics principles are of great importance in determining the
more suitable methods for the geomechanical data. In addition, the suggested lower
threshold of the UCS value (0.78) estimated by the modiﬁed boxplot (mix of SIQR and IQR
method) may not represent a reasonable UCS value for a rock sample. However, the MC
boxplot, 2MADe, and 2SD methods provided reasonable thresholds, namely, 32.29 < UCS
< 271.04, 49.85 < UCS < 249.75, and 40.86 < UCS < 270.30, respectively. We also applied
the distribution-based method on the UCS data. In this method, we ﬁrst conducted the
Anderson–Darling goodness-of-ﬁt test to determine the most ﬁtted distributions for the
dataset. The test showed that the data follow normal and logistic distributions. Then, we
determined the associated CDF graphs, as illustrated in Figure 14. The threshold values
of UCS (fences) should be computed based on the conﬁdence level (0.05) to identify the
outliers, and datapoints beyond this range were assumed as outliers, as presented in Ta-
ble 3. The calculated conﬁdence interval of the distribution-based method seems logical. In
statistical tests, we may only use the number of detected outliers of each method to select
the most appropriate outlier technique. However, we observed that Doerffel’s test was

---

<!-- PAGE 15 -->

Geotechnics 2023, 3

389

not able to detect outliers in the lower threshold, which is a vital limitation for an outlier
method to treat the geomechanical data. Several methods, such as Dixon (ratio of ranges),
Chauvenet, Z-score, and modiﬁed Z-score, were too conservative in labeling the outliers,
as they rarely considered the extreme UCS values as outliers.

Figure 12. The rock sample extracted from the Westwood Mine: (a) received sample; (b) sample after
the preparation; (c,d) before and after the UCS test.

Figure 13. The estimated conﬁdence ranges for the UCS data calculated by various outlier detec-
tion methods.

---

<!-- PAGE 16 -->

Geotechnics 2023, 3

390

Table 3. The results of outlier detection methods applied on the actual UCS dataset (note: LB and UB
are the lower and upper bounds of the dataset, respectively).

Number of Outliers

Outlier Detection Method

Conﬁdence Interval (MPa)

Tukey’s boxplot (1.5 IQR)

Tukey’s boxplot (3.0 IQR)

Tukey’s boxplot (2.2 IQR)

Log boxplot

Sequential fences

Median rule

MC boxplot

SIQR rule

Mix of SIQR and IQR

2MADe method

3MADe method

2SD method

3SD method

Z-score

26.10 < UCS < 266.10

−63.90 < UCS < 356.10

−15.90 < UCS < 308.10

15.34 < UCS < 276.86

NA *

11.80 < UCS < 287.80

32.29 < UCS < 271.04

15.00 < UCS < 255.00

0.78 < UCS < 246.34

49.85 < UCS < 249.75

−0.13 < UCS < 349.71

40.86 < UCS < 270.30

−16.50 < UCS < 327.67

−3.00 < Z-score < +3.00

Modiﬁed Z-score

−3.50 < modiﬁed Z-score < +3.50

Distribution-based approach

43.15 < UCS < 268.00

Doerffel’s test

Peirce’s test

Chauvenet’s test

Dixon’s test (ratio of ranges)

Dixon’s test (truncated means)

Grubbs’ test

Statistical tests identify outliers based
on statistical hypotheses

* Not applicable.

LB

0

0

0

0

NA

0

0

0

0

3

0

1

0

0

0

1

NA

NA

0

0

4

NA

UB

10

1

2

5

NA

4

8

11

13

12

1

8

2

2

2

9

1

NA

1

0

0

NA

Figure 14. The CDF diagram of most ﬁtted distributions on the UCS data.

---

<!-- PAGE 17 -->

Geotechnics 2023, 3

391

Notably, the selection of appropriate software for identifying outliers in geomechanical
datasets depends on the practitioner’s speciﬁc requirements and preferences, as well as
the complexity of the data and the outlier detection method employed. Various computer
programs offer built-in functions for outlier detection, such as boxplots, Z-scores, and
modiﬁed Z-scores, which can facilitate the data treatment process and aid geomechanical
practitioners in identifying outliers in their laboratory or ﬁeld data. Popular software
options in geomechanics include Microsoft Excel and its @Risk add-in tool, Minitab, SPSS,
and MATLAB [84–87].

5. Discussion

Data treatment processes and outlier detection methods can sometimes be underval-
ued in geomechanical projects where there may not be a signiﬁcant amount of lab data to
analyze. However, inaccurate or unreliable data can lead to faulty design decisions that
increase the risk of safety hazards, project delays, and catastrophic failure. Conducting tests
on rock samples is costly, but making design decisions on inaccurate data can incur even
higher costs. Therefore, an essential step for engineers and practitioners is to prioritize the
data treatment process, including the selection of appropriate outlier detection methods
in geomechanical projects. By using appropriate outlier detection methods, engineers can
obtain a more accurate representation of the true range of variation in their data and make
more informed design decisions. This approach can lead to more efﬁcient designs and cost
savings without compromising safety or reliability.

The selection of an appropriate outlier detection method in geomechanical projects
depends on various factors such as data distribution, sample size, and other considerations.
Each method has its own advantages and disadvantages. Statistical methods rely on a
statistical model of the data and hypothesis testing to determine whether a data point is an
outlier or not. One of the main advantages of statistical methods is their ability to provide a
clear statistical basis for identifying outliers, which is particularly useful when dealing with
large datasets. However, certain statistical tests such as Peirce and Grubbs are not suitable
for large sample sizes, while Doerffel’s test cannot detect outliers in the lower bound, which
can be a signiﬁcant drawback. In addition, statistical techniques have limitations with
non-symmetrical or skewed data distribution, thus posing challenges to the selection of an
appropriate statistical model, which may result in misidentifying outliers.

Conversely, fence labeling methods are often popular among geomechanical practition-
ers because they mostly provide graphical representations, such as boxplots or scatterplots,
rather than relying solely on statistical methods. These methods can also be robust to
large data variations, especially the ones that use the median and MAD as tools to deﬁne
the fences.

Geomechanical datasets can often exhibit signiﬁcant uncertainties because of the
complex nature of rock formation, making IQR- and median-based methods particularly
suitable for identifying outliers. Accurate analysis and characterization of rock properties
depend on the identiﬁcation and treatment of outliers, making outlier detection methods
an essential part of geomechanical data analysis. When dealing with normally distributed
data, SD-based methods are simple and user-friendly options for detecting outliers in
geomechanical data. However, if the data do not follow a normal distribution, then
distribution-based methods may be more effective because they identify outliers on the
basis of the behavior of extreme values and are thus a useful tool for datasets with skewed
or heavy-tailed distributions.

The IQR-based methods are well known in geomechanics, with Tukey’s boxplot
being a popular tool because of its ability to provide a visual representation of the data
distribution, which makes identifying outliers and understanding the overall pattern of the
data easier. However, Tukey’s boxplot has limitations because it relies on a single fence to
identify outliers, which may not be suitable for certain geomechanical datasets. Modiﬁed
boxplots such as the sequential fences method have been developed to address this issue.

---

<!-- PAGE 18 -->

Geotechnics 2023, 3

392

The sequential fences method facilitates the creation of multiple fences for the data,
potentially providing more reliable identiﬁcation of outliers. By utilizing a sequence of
fences, the sequential fences method can better capture the distribution of the data and
identify outliers that may be missed by other methods. However, the sequential fences
method is limited to datasets with a sample size of less than 100.

Furthermore, the traditional boxplot has a limitation in heavily skewed data because it
does not consider the skewness. Modiﬁed boxplots are designed to address the limitations
of traditional boxplots by incorporating robust tools such as the SIQR or MC function,
which allow the skewness and deﬁnition of fence limits to be computed. This approach is
particularly beneﬁcial in the case of heavily skewed data because it can provide practitioners
with more accurate results. Modiﬁed boxplots are more sensitive to outliers than traditional
boxplots because they can identify outliers located far from the median or in the tails of the
distribution. However, constructing and interpreting modiﬁed boxplots may require more
advanced statistical techniques.

6. Conclusions

In this review, we thoroughly analyzed various outlier detection methods available in
the literature and proposed a methodology for categorizing and assessing their suitability
for geomechanical data. We classiﬁed the outlier detection methods into two main cate-
gories: fence labeling methods and statistical tests. Fence labeling methods identify outliers
by deﬁning upper and lower thresholds and by considering any data point outside this
range as an outlier. Statistical tests utilize hypothesis testing by comparing the test statistics
with the corresponding critical value to identify outliers.

An important detail to note is that the effectiveness of these methods largely depends
on the nature of geomechanical data and requires engineering judgment to determine the
most appropriate method. Therefore, a recommended approach when choosing an appro-
priate outlier detection method is to consider the speciﬁc characteristics of the data. We also
developed a ﬂowchart to guide geomechanical practitioners in selecting the appropriate
outlier detection method based on their speciﬁc needs and the complexity of their data.
This ﬂowchart takes into account important considerations for geomechanical data and
can be used as a helpful tool for practitioners in identifying outliers in their laboratory or
ﬁeld data.

The applicability of these methods in geomechanical data has been evaluated, and
we found that statistical tests are not as effective in detecting outliers, because of their
inability to handle skewed data and limited sample sizes. However, modiﬁed IQR-based
methods, such as the MC boxplot and SIQR rule, appear to be the most accurate outlier
detection methods in geomechanical data because they take into account the signiﬁcant
impact of skewness in outlier detection. This review paper provides valuable insights into
the selection and application of outlier detection methods for geomechanical data, thus
possibly facilitating accurate data analysis and interpretation. Future research can further
investigate and improve upon these ﬁndings to develop more robust and effective outlier
detection methods for geomechanical data.

Author Contributions: Conceptualization, B.D. and A.S.; methodology, B.D. and A.S.; software, B.D.;
validation, B.D., A.S. and S.H.; investigation, B.D.; writing—original draft preparation, B.D.; review
and editing, B.D., S.H. and A.S.; supervision, A.S. and S.H. All authors have read and agreed to the
published version of the manuscript.

Funding: The authors would like to thank the Natural Sciences and Engineering Research Council of
Canada (NSERC), IAMGOLD Corporation, and Westwood mine for supporting and funding this
research (NSERC grant number: RDCPJ 520428–17), and the authors are also thankful for NSERC
discovery funding: RGPIN-2019-06693.

Data Availability Statement: Not applicable.

Conﬂicts of Interest: The authors declare no conﬂict of interest.

---

<!-- PAGE 19 -->

Geotechnics 2023, 3

393

Nomenclature

Xm
S
n
IQR
SIQRL
SIQRU
fL
fU
Q1
Q2
Q3
t
df
αnm
MC
MAD
UCS
CDF

Mean
Standard deviation
Sample size
Interquartile range
Semi-interquartile range for lower threshold
Semi-interquartile range for upper threshold
Lower fence
Upper fence
First quartile
Second quartile or median
Third quartile
Student’s t-distribution
Degree of freedom
Probability
Medcouple
Median absolute deviation
Uniaxial compressive strength
Cumulative distribution function

References

1. Mazraehli, M.; Zare, S. An application of uncertainty analysis to rock mass properties characterization at porphyry copper mines.

4.

2.

3.

Bull. Eng. Geol. Environ. 2020, 79, 3721–3739. [CrossRef]
Han, L.; Wang, L.; Zhang, W. Quantiﬁcation of statistical uncertainties of rock strength parameters using Bayesian-based Markov
Chain Monte Carlo method. In Proceedings of the IOP Conference Series: Earth and Environmental Science, Beijing, China,
19–21 November 2020; IOP Publishing: Bristol, UK, 2020; Volume 570, p. 032051.
Connor Langford, J.; Diederichs, M.S. Quantifying uncertainty in Hoek–Brown intact strength envelopes. Int. J. Rock Mech. Min.
Sci. 2015, 74, 91–102. [CrossRef]
Barbato, G.; Barini, E.; Genta, G.; Levi, R. Features and performance of some outlier detection methods. J. Appl. Stat. 2011, 38,
2133–2149. [CrossRef]
Saleem, S.; Aslam, M.; Shaukat, M.R. A review and empirical comparison of univariate outlier detection methods. Pak. J. Stat.
2021, 37, 447–462.
Kannan, K.S.; Manoj, K.; Arumugam, S. Labeling methods for identifying outliers. Int. J. Stat. Syst. 2015, 10, 231–238.
6.
7. Hadi, A.S.; Imon, A.R.; Werner, M. Detection of outliers. Wiley Interdiscip. Rev. Comput. Stat. 2009, 1, 57–70. [CrossRef]
8.
9.

Peirce, B. Criterion for the rejection of doubtful observations. Astron. J. 1852, 2, 161–163. [CrossRef]
Tiryaki, B. Predicting intact rock strength for mechanical excavation using multivariate statistics, artiﬁcial neural networks, and
regression trees. Eng. Geol. 2008, 99, 51–60. [CrossRef]

5.

10. Heidarzadeh, S.; Saeidi, A.; Lavoie, C.; Rouleau, A. Geomechanical characterization of a heterogenous rock mass using geological

11.

and laboratory test results: A case study of the Niobec Mine, Quebec (Canada). SN Appl. Sci. 2021, 3, 640. [CrossRef]
Shirani Faradonbeh, R.; Taheri, A.; Karakus, M. The propensity of the over-stressed rock masses to different failure mechanisms
based on a hybrid probabilistic approach. Tunn. Undergr. Space Technol. 2022, 119, 104214. [CrossRef]

12. Bozorgzadeh, N.; Dolowy-Busch, M.; Harrison, J.P. Obtaining Robust Estimates of Rock Strength for Rock Engineering Design. In

Proceedings of the 13th ISRM International Congress of Rock Mechanics, Montreal, QC, Canada, 10–13 May 2015.

13. Xue, Y.; Bai, C.; Qiu, D.; Kong, F.; Li, Z. Predicting rockburst with database using particle swarm optimization and extreme

learning machine. Tunn. Undergr. Space Technol. 2020, 98, 103287. [CrossRef]

14. Roy, J.; Eberhardt, E.; Bewick, R.; Campbell, R. Application of Data Analysis Techniques to Identify Rockburst Mechanisms,

Triggers, and Contributing Factors in Cave Mining. Rock Mech. Rock Eng. 2023, 56, 2967–3002. [CrossRef]

15. Zhang, Q.; Liu, C.; Guo, S.; Wang, W.; Luo, H. Evaluation of rock burst intensity of cloud model based on CRITIC method and

order relation analysis method. Res. Sq. 2022. [CrossRef]

16. Lin, S.; Zheng, H.; Han, C.; Han, B.; Li, W. Evaluation and prediction of slope stability using machine learning approaches. Front.

Struct. Civ. Eng. 2021, 15, 821–833. [CrossRef]

17. Manouchehrian, A.; Gholamnejad, J.; Sharifzadeh, M. Development of a model for analysis of slope stability for circular mode

failure using genetic algorithm. Environ. Earth Sci. 2014, 71, 1267–1277. [CrossRef]

18. Zhou, J.; Li, E.; Yang, S.; Wang, M.; Shi, X.; Yao, S.; Mitri, H.S. Slope stability prediction for circular mode failure using gradient

boosting machine approach based on an updated database of case histories. Saf. Sci. 2019, 118, 505–518. [CrossRef]

19. Tomaszewski, D.; Rapi ´nski, J.; Stolecki, L.; ´Smieja, M. Switching Edge Detector as a tool for seismic events detection based on

GNSS timeseries. Arch. Min. Sci. 2022, 67, 317–332.

---

<!-- PAGE 20 -->

Geotechnics 2023, 3

394

20. Hunt, R.E. Geotechnical Engineering Investigation Handbook; CRC Press: Boca Raton, FL, USA, 2005.
21. Pan, J.; Bai, Z.; Cao, Y.; Zhou, W.; Wang, J. Inﬂuence of soil physical properties and vegetation coverage at different slope aspects

22.

in a reclaimed dump. Environ. Sci. Pollut. Res. 2017, 24, 23953–23965. [CrossRef]
Shao, Z.; Armaghani, D.J.; Bejarbaneh, B.Y.; Mu’azu, M.; Mohamad, E.T. Estimating the friction angle of black shale core specimens
with hybrid-ANN approaches. Measurement 2019, 145, 744–755. [CrossRef]

23. Li, S.; Wang, Y.; Xie, X. Prediction of Uniaxial Compression Strength of Limestone Based on the Point Load Strength and SVM

Model. Minerals 2021, 11, 1387. [CrossRef]

24. Bolla, A.; Paronuzzi, P. UCS ﬁeld estimation of intact rock using the Schmidt hammer: A new empirical approach. In Proceedings

of the IOP Conference Series: Earth and Environmental Science, Turin, Italy, 20–25 September 2021; p. 012014.

25. Goktan, R.; Gunes, N. A comparative study of Schmidt hammer testing procedures with reference to rock cutting machine

performance prediction. Int. J. Rock Mech. Min. Sci. 2005, 42, 466–472. [CrossRef]

26. Goktan, R.; Ayday, C. A suggested improvement to the Schmidt rebound hardness ISRM suggested method with particular

reference to rock machineability. Int. J. Rock Mech. Min. Sci. 1993, 30, 321–322. [CrossRef]

27. Dindarloo, S.R.; Siami-Irdemoosa, E. Maximum surface settlement based classiﬁcation of shallow tunnels in soft ground. Tunn.

Undergr. Space Technol. 2015, 49, 320–327. [CrossRef]

28. Carmona, S.; Molins, C.; Aguado, A.; Mora, F. Distribution of ﬁbers in SFRC segments for tunnel linings. Tunn. Undergr. Space

29.

Technol. 2016, 51, 238–249. [CrossRef]
Seo, S. A Review and Comparison of Methods for Detecting Outliers in Univariate Data Sets. Master’s Thesis, University of
Pittsburgh, Pittsburgh, PA, USA, 2006.

30. Tukey, J.W. Exploratory Data Analysis; Addison-wesley series in behavioral science-quantitative methods; Addison-Wesley:

Reading, MA, USA, 1977.

31. Walker, M.L.; Dovoedo, Y.H.; Chakraborti, S.; Hilton, C.W. An Improved Boxplot for Univariate Data. Am. Stat. 2018, 72, 348–353.

[CrossRef]

32. Petrone, P.; Allocca, V.; Fusco, F.; Incontri, P.; De Vita, P. Engineering geological 3D modeling and geotechnical characterization in
the framework of technical rules for geotechnical design: The case study of the Nola’s logistic plant (southern Italy). Bull. Eng.
Geol. Environ. 2023, 82, 12. [CrossRef]

33. Almeida, A.P.; Liu, J. Statistical evaluation of design methods for micropiles in Ontario soils. DFI J. J. Deep Found. Inst. 2018, 12,

34.

133–146. [CrossRef]
Sanou, A.-G.; Saeidi, A.; Heidarzadeh, S.; Chavali, R.V.P.; Samti, H.E.; Rouleau, A. Geotechnical Parameters of Landslide-Prone
Laﬂamme Sea Deposits, Canada: Uncertainties and Correlations. Geosciences 2022, 12, 297. [CrossRef]

35. Hoaglin, D.C.; Iglewicz, B. Fine-Tuning Some Resistant Rules for Outlier Labeling. J. Am. Stat. Assoc. 1987, 82, 1147–1149.

[CrossRef]

36. Dawson, R. How signiﬁcant is a boxplot outlier? J. Stat. Educ. 2011. [CrossRef]
37. Gignac, G. How2statsbook (Online Edition 1), Chapter 2; Perth, Australia. 2019. Available online: https://www.how2statsbook.

com (accessed on 29 March 2023).
Schwertman, N.C.; de Silva, R. Identifying outliers with sequential fences. Comput. Stat. Data Anal. 2007, 51, 3800–3810. [CrossRef]

38.
39. Carling, K. Resistant outlier rules and the non-Gaussian case. Comput. Stat. Data Anal. 2000, 33, 249–258. [CrossRef]
40. Kimber, A. Exploratory data analysis for possibly censored data from skewed distributions. J. R. Stat. Soc. Ser. C Appl. Stat. 1990,

39, 21–30. [CrossRef]

41. Hubert, M.; Vandervieren, E. An adjusted boxplot for skewed distributions. Comput. Stat. Data Anal. 2008, 52, 5186–5201.

[CrossRef]

42. Barnett, O.; Cohen, A. The histogram and boxplot for the display of lifetime data. J. Comput. Graph. Stat. 2000, 9, 759–778.
43. Dovoedo, Y.; Chakraborti, S. Boxplot-based outlier detection for the location-scale family. Commun. Stat. Simul. Comput. 2015, 44,

1492–1513. [CrossRef]

44. Romão, X.; Vasanelli, E. Identiﬁcation and Processing of Outliers. In Non-Destructive In Situ Strength Assessment of Concrete:
Practical Application of the RILEM TC 249-ISC Recommendations; Springer: Berlin/Heidelberg, Germany, 2021; pp. 161–180.
45. Yang, M.; Wang, R.; Li, M.; Liao, M. A PSI targets characterization approach to interpreting surface displacement signals: A case

study of the Shanghai metro tunnels. Remote Sens. Environ. 2022, 280, 113150. [CrossRef]

46. Azad, S.T.; Moghaddassi, N.; Sayehbani, M. Digital Shoreline Analysis System improvement for uncertain data detection in

measurements. Environ. Monit. Assess. 2022, 194, 646. [CrossRef]

47. Olewuezi, N. Note on the comparison of some outlier labeling techniques. J. Math. Stat. 2011, 7, 353–355.
48. Duchnowski, R. Median-based estimates and their application in controlling reference mark stability. J. Surv. Eng. 2010, 136,

47–52. [CrossRef]

49. Hussain, I.; Uddin, M. Functional and multivariate hydrological data visualization and outlier detection of Sukkur Barrage. Int. J.

Comput. Appl. 2019, 178, 20–29. [CrossRef]

50. Choi, S.-I.; Shim, S.; Kong, S.-M.; Kim, Y.B.; Lee, S.-W. Efﬁciency Analysis of Filter-Based Calibration Technique to Improve Tunnel

Measurement Reliability. KSCE J. Civ. Eng. 2022, 26, 2926–2938. [CrossRef]
Iglewicz, B.; Hoaglin, D.C. How to Detect and Handle Outliers; Asq Press: Milwaukee, WI, USA, 1993; Volume 16.

51.

---

<!-- PAGE 21 -->

Geotechnics 2023, 3

395

52. Wah, W.S.L.; Owen, J.S.; Chen, Y.-T.; Elamin, A.; Roberts, G.W. Removal of masking effect for damage detection of structures. Eng.

Struct. 2019, 183, 646–661.

53. Kottegoda, N.T.; Rosso, R. Applied Statistics for Civil and Environmental Engineers; Blackwell Publishing: Hoboken, NJ, USA, 2008.
54. Kor, K.; Ertekin, S.; Yamanlar, S.; Altun, G. Penetration rate prediction in heterogeneous formations: A geomechanical approach

through machine learning. J. Pet. Sci. Eng. 2021, 207, 109138. [CrossRef]

55. Yang, H.; Song, K.; Zhou, J. Automated recognition model of geomechanical information based on operational data of tunneling

boring machines. Rock Mech. Rock Eng. 2022, 55, 1499–1516. [CrossRef]

56. Kamari, A.; Khaksar-Manshad, A.; Gharagheizi, F.; Mohammadi, A.H.; Ashoori, S. Robust model for the determination of wax

deposition in oil systems. Ind. Eng. Chem. Res. 2013, 52, 15664–15672. [CrossRef]

57. Monteiro, D.D.; Duque, M.M.; Chaves, G.S.; Ferreira Filho, V.M.; Baioco, J.S. Using data analytics to quantify the impact of

58.

production test uncertainty on oil ﬂow rate forecast. Oil Gas Sci. Technol. Rev. D’ifp Energ. Nouv. 2020, 75, 7. [CrossRef]
Shaygan, K.; Jamshidi, S. Prediction of rate of penetration in directional drilling using data mining techniques. Geoenergy Sci. Eng.
2023, 221, 111293. [CrossRef]

59. Gumbel, E. Statistics of Extremes; Columbia University Press: New York, NY, USA, 1958.
60. Barnett, V.; Lewis, T. Outliers in Statistical Data; Wiley: New York, NY, USA, 1994; Volume 3.
61. Doerffel, K. Die Statistische Auswertung von Analysenergebnissen; Springer: Berlin, Germany, 1967; Volume 2.
62. Afraei, S.; Shahriar, K.; Madani, S.H. Statistical analysis of rock-burst events in underground mines and excavations to present

reasonable data-driven predictors. J. Stat. Comput. Simul. 2017, 87, 3336–3376. [CrossRef]

63. Adel, S.; Mansour, Z.; Ardeshir, H. Geochemical behavior investigation based on k-means and artiﬁcial neural network prediction

for titanium and zinc, Kivi region, Iran. Bull. Tomsk Polytech. Univ. Geo Assets Eng. 2021, 332, 113–125.

64. Rochim, A.F.R.F. Chauvenet’s Criterion, Peirce’s Criterion, and Thompson’s Criterion (Literatures Review). Available online:

https://www.researchgate.net/publication/299829851 (accessed on 21 March 2016).

65. Ross, S.M. Peirce’s criterion for the elimination of suspect experimental data. J. Eng. Technol. 2003, 20, 38–41.
66. Borosnyói, A. Variability case study based on in-situ rebound hardness testing of concrete: Part 1. Statistical analysis of inherent

variability parameters. Építöanyag (Online) 2014, 66, 85. [CrossRef]

67. Retamales, R.; Davies, R.; Mosqueda, G.; Filiatrault, A. Experimental seismic fragility of cold-formed steel framed gypsum

partition walls. J. Struct. Eng. 2013, 139, 1285–1293. [CrossRef]

68. Chauvenet, W. A Manual of Spherical and Practical Astronomy, (Spherical Astronomy), 5th ed.; Dover Publication: New York, NY,

USA, 1960; Volume 1.

69. Gul, M.; Kotak, Y.; Muneer, T.; Ivanova, S. Enhancement of albedo for solar energy gain with particular emphasis on overcast

skies. Energies 2018, 11, 2881. [CrossRef]

70. Limb, B.J.; Work, D.G.; Hodson, J.; Smith, B.L. The Inefﬁcacy of Chauvenet’s Criterion for Elimination of Data Points. J. Fluids

Eng. 2017, 139, 054501. [CrossRef]

71. García, A.; Castro-Fresno, D.; Polanco, J.; Thomas, C. Abrasive wear evolution in concrete pavements. Road Mater. Pavement Des.

2012, 13, 534–548. [CrossRef]

72. Mohammadi, Y.; Kaushik, S. Flexural fatigue-life distributions of plain and ﬁbrous concrete at various stress levels. J. Mater. Civ.

Eng. 2005, 17, 650–658. [CrossRef]

73. Bawa, S.; Singh, S.P. Analysis of fatigue life of hybrid ﬁbre reinforced self-compacting concrete. Proc. Inst. Civ. Eng. 2020, 173,

251–260. [CrossRef]

74. Muscolino, G.; Genovese, F.; Soﬁ, A. Reliability bounds for structural systems subjected to a set of recorded accelerograms leading

to imprecise seismic power spectrum. ASCE-ASME J. Risk Uncertain. Eng. Syst. Part A Civ. Eng. 2022, 8, 04022009. [CrossRef]

75. Dixon, W.J. Analysis of extreme values. Ann. Math. Stat. 1950, 21, 488–506. [CrossRef]
76. Verma, S.P.; Quiroz-Ruiz, A.; Díaz-González, L. Critical values for 33 discordancy test variants for outliers in normal samples up

to sizes 1000, and applications in quality control in Earth Sciences. Rev. Mex. De Cienc. Geológicas 2008, 25, 82–96.

77. Lach, S. The application of selected statistical tests in the detection and removal of outliers in water engineering data based on
the example of piezometric measurements at the Dobczyce dam over the period 2012–2016. In Proceedings of the E3S Web of
Conferences, Krakow, Poland, 7–8 June 2018.

78. Kim, H.-S.; Kim, H.-K.; Shin, S.-Y.; Chung, C.-K. Application of statistical geo-spatial information technology to soil stratiﬁcation

in the Seoul metropolitan area. Georisk Assess. Manag. Risk Eng. Syst. Geohazards 2012, 6, 221–228. [CrossRef]
79. Grubbs, F.E. Sample Criteria for Testing Outlying Observations. Ann. Math. Stat. 1950, 21, 27–58. [CrossRef]
80. Bao, Y.; Song, C.; Wang, W.; Ye, T.; Wang, L.; Yu, L. Damage Detection of Bridge Structure Based on SVM. Math. Probl. Eng. 2013,

2013, 490372. [CrossRef]

81. Garces, D.; Rebolledo, H.; Miranda, P. Incorporating vulnerability of hang-ups and secondary breaking to drawpoints availability
for short-term cave plans, El Teniente mine. In Proceedings of the MassMin 2020: Proceedings of the Eighth International
Conference & Exhibition on Mass Mining, Santiago, Chile, 9–12 December 2020; pp. 988–1001.

82. Wei, F. Gross error elimination and index determination of shearing strength parameters in triaxial test. In Proceedings of the
Applied Mechanics and Materials, Wuhan, China, 24–25 August 2013; Trans Tech Publications: Stafa-Zurich, Switzerland, 2013;
Volume 353, pp. 152–158.

---

<!-- PAGE 22 -->

Geotechnics 2023, 3

396

83. Lu, H.; Li, H.; Meng, X. Spatial Variability of the Mechanical Parameters of High-Water-Content Soil Based on a Dual-Bridge CPT

Test. Water 2022, 14, 343. [CrossRef]

84. @Risk; Palisade Corporation, 2022. Available online: https://www.palisade.com/risk/ (accessed on 29 March 2023).
85. Minitab; Minitab, LLC, 2021. Available online: https://www.minitab.com/ (accessed on 29 March 2023).
86.
87. MATLAB R2022a; MathWorks: Natick, MA, USA, 2022.

IBM SPSS Statistics for Windows; IBM Corp: New York, NY, USA, 2022.

Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to
people or property resulting from any ideas, methods, instructions or products referred to in the content.

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

Review
Review of Applicable Outlier Detection Methods to Treat
Geomechanical Data
BehzadDastjerdy1,* ,AliSaeidi1 andShahriyarHeidarzadeh2
1 DepartmentofAppliedSciences,UniversityofQuebecatChicoutimi,Saguenay,QCG7H2B1,Canada;
ali_saeidi@uqac.ca
2 RockMechanicsEngineeratSNC-Lavalin,Montreal,QCH2Z1Z3,Canada;
shahriyar.heidarzadeh@snclgroup.com
* Correspondence:behzad.dastjerdy2@uqac.ca
Abstract: The reliability of geomechanical models and engineering designs depend heavily on
high-qualitydata. Ingeomechanicalprojects,collectingandanalyzinglaboratorydataiscrucial
incharacterizingthemechanicalpropertiesofsoilsandrocks. However, insufficientlabdataor
underestimatingdatatreatmentcanleadtounreliabledatabeingusedinthedesignstage,causing
safety hazards, delays, or failures. Hence, detecting outliers or extreme values is significant for
ensuringaccurategeomechanicalanalysis. Thisstudyreviewsandcategorizesapplicableoutlier
detectionmethodsforgeomechanicaldataintofencelabelingmethodsandstatisticaltests.Usingreal
geomechanicaldata,theapplicabilityofthesemethodswasexaminedbasedonfourelements:data
distribution,sensitivitytoextremevalues,samplesize,anddataskewness.Theresultsindicatedthat
statisticaltestswerelesseffectivethanfencelabelingmethodsindetectingoutliersingeomechanical
data due to limitations in handling skewed data and small sample sizes. Thus, the best outlier
detectionmethodshouldconsiderthismatter.Fencelabelingmethods,specifically,themedcouple
boxplotandsemi-interquartilerangerule, wereidentifiedasthemostaccurateoutlierdetection
methodsforgeomechanicaldatabutmaynecessitatemoreadvancedstatisticaltechniques.Moreover,
Tukey’sboxplotwasfoundunsuitableforgeomechanicaldataduetonegativeconfidenceintervals
thatconflictedwithgeomechanicalprinciples.
Keywords: geomechanical uncertainties; statistical data treatment; outlier detection methods;
Citation:Dastjerdy,B.;Saeidi,A.;
naturalvariability
Heidarzadeh,S.Reviewof
ApplicableOutlierDetection
MethodstoTreatGeomechanical
Data.Geotechnics2023,3,375–396.
1. Introduction
https://doi.org/10.3390/
geotechnics3020022 The process of data analysis is a crucial step in experimental studies because the
resultssignificantlyinfluenceengineeringdecisions. Ingeotechnicalengineering,natural
AcademicEditor:WenzhuoCao
materials such as soil or rock exhibit inherent variability, which can lead to significant
Received:29March2023 uncertaintiesindataanalysis. Thesenaturaluncertaintiesarisefromtheformationprocess
Revised:9May2023 and alterations over time, with the primary source varying depending on the type of
Accepted:15May2023 geomechanicalparameterbeingmeasured[1,2]. Forexample,intactrockstrengthcanbe
Published:17May2023
affectedbyvariationsinpetrographiccharacteristics,suchasmineralcomposition,texture,
microstructures,anddegreeofchemicalalteration. Meanwhile,deformabilityparameters
suchasYoung’smoduluscanbeaffectedbywatercontent,degreeofjointing,andblasting
nearminingareas[3]. Thevariationinlaboratorydatamustalsobestatisticallyexamined
Copyright: © 2023 by the authors.
toexcludeanypossibleabnormalities. Asaresult,evenwhenthesamplesareproperly
Licensee MDPI, Basel, Switzerland.
preparedandthetestingprotocolsstrictlyfollowed,theirtestfindingsareundoubtedly
This article is an open access article
dispersed,andtheyshouldbetakenasrawdatawithcertainabnormaldatapointsthat
distributed under the terms and
distortthegeomechanicalanalysisconclusions. Somelaboratorymeasurementsappearto
conditionsoftheCreativeCommons
Attribution(CCBY)license(https:// besignificantlyoutsideoftheexpectedrange. Theseextremevaluesareknownasoutliers
creativecommons.org/licenses/by/ andcanhaveadetrimentalimpactondataanalysis[4–6]. Anappropriateproceduremust
4.0/). beappliedtoaddressthecauseofthisanomaly[7]. AccordingtoPeirce[8],outliersare
Geotechnics2023,3,375–396.https://doi.org/10.3390/geotechnics3020022 https://www.mdpi.com/journal/geotechnics

Geotechnics2023,3 376
observations in a dataset that show patterns differing from the bulk of observations in
thesampleandcansignificantlyviolatethedistributionassumptions,suchasanalysisof
variance (ANOVA) and regression. Hence, before any decisions are made, the outliers
shouldbedetectedanddealtwithinthedataset,becausedoingsoresultsinabetterfitfor
parametricstatisticalmodels.
Themethodsofidentifyingoutliersinengineeringaremostlycasespecificanddepend
ontheconditionsandobjectivesoftheanalysis.Infact,theselectionofthemostappropriate
methods for detecting outliers is crucial and requires the engineering judgment to be
consideredbecausetheidentifiedoutliersshouldalsobereasonablefromtheviewpoint
of geomechanics. Some well-known approaches for outlier detection in the literature
arefrequentlyutilized. Peirce[8]wasthefirsttodevelopacriterionforidentifyingthe
outliersinadataset,basedonregressionanalysis,butthistestislesswellknownthanother
methods[8]. Themostwidelyusedoutliermethodisboxplots,whichhasbeenappliedin
numerousfieldsofstudy. Theboxplothasgainedpopularityinanalyzinggeomechanical
dataduetoitssimplicityandvisualappeal. Thistechniquehasbeenutilizedinarangeof
applicationssuchasassessingthevariabilityofrockstrengthanddeformabilityparameters,
asdemonstratedbyTiryaki[9],Heidarzadehetal.[10],ShiraniFaradonbehetal.[11],and
Bozorgzadehetal.[12],andalsoinseveralrockburstanalysesconductedbyXueetal.[13],
Royetal.[14],andZhangetal.[15]. Additionally,someresearchersutilizedboxplotsto
find the outlier of machine learning analysis conducted to study slope stability[16–18].
Boxplotshavesomelimitations,suchastheirinapplicabilityingreatlyskeweddata,which
waslaterimproved. Eventhoughmodificationshavebeenmadetoaddressthislimitation,
noknowngeomechanicalstudieshaveutilizedthemodifiedboxplottoidentifyoutliers.
Another useful outlier detection method is Grubbs’ test, which is commonly used in
variousengineeringfields,particularlyinqualitycontrolandindustrialengineering[19].
Incivilengineering,Grubbs’testwasusedtoidentifyoutliersingeotechnicaldata,such
assoilproperties,rockmechanics,andfoundationperformance[20,21]. Severalstudies
appliedGrubbs’testtofindthepossibleoutliersintheshearstrengthdataofrockatthe
5%confidencelevel[22,23]. Grubbs’testassumesthatthedataarenormallydistributed,
which is why it may not be appropriate for datasets that are not normally distributed.
Apartfromthesemethods,whichweremostlyappliedonlabdata,Chauvenet’stestwas
usedtofindtheirregulardataoftheSchmidthammertest,whichwasconfirmedbythe
InternationalSocietyofRockMechanics[24–27]. Dixon’stestisanothermethodthatcan
be used to identify outliers and has been rarely utilized in geomechanics [28]. Overall,
employingthesemethodshelpsengineerseliminatedatapointsthatarenotrepresentative
oftheunderlyingpopulationandmayskewtheresultsoftheiranalyses,thusimproving
theaccuracyandreliabilityoftheresults.
The choice of an appropriate outlier detection method depends on the type and
distributionofthedatabeinganalyzedandtheobjectivesoftheanalysis. Somemethods
maybebettersuitedforcertaintypesofdata,whileothersmaybemoreappropriatefor
specificdistributions.Ingeneral,acombinationofmethodsshouldbeusedtodetectoutliers
ingeomechanicalinvestigationsbecauseeachmethodhasitsownstrengthsandlimitations.
Geomechanicaldatatendtobeskewedbecauseofarangeofpotentialbiases,including
observerbias,instrumenterror,samplingbias,andinaccuraciesindatainterpretation. For
thispurpose,robustmethodssuchasboxplotsmaybeaproperchoicebecausetheyare
not sensitive to the shape of the data distribution and extreme values. However, some
importanttasksincludethecarefulconsiderationoftheassumptionsandlimitationsof
eachmethodandthevalidationoftheresultsbyusingmultiplemethods,especiallywhen
thedatasetissmallorwhenoutliershaveimportantimplications.
Theobjectiveofthisstudyistoimprovetheunderstandingofoutlierdetectionmeth-
odsinthegeomechanicalfieldbyaddressingtwoimportantgoals. Firstly,weconducta
comprehensiveoverviewofdifferentoutlierdetectionmethodsandevaluatetheiradvan-
tagesanddrawbacksingeomechanicaldomain;secondly,wedeterminetheapplicabilityof
certainappropriatemethodsonrealgeomechanicaldata. Forthispurpose,aninnovative

Geotechnics 2023, 3, FOR PEER REVIEW 3
Geotechnics2023,3 applicability of certain appropriate methods on real geomechanical data. For this purpos3e7,7
an innovative methodology is developed to compare the applied methods. To further
guide practitioners, some informative figures and flowcharts were created to provide a
bmettetehro udnodloegrsytaisnddeinvgel oopf ethdet oouctolmierp dareetetchteioanp pplrioecdemsse. thods. Tofurtherguidepractitioners,
someTihnifso srtmudatyi vinevfiogluvreeds tahned cflololweccthioanrt asnwde crleacsrseifiatceadtioton porfo avlild aevaaiblaebttleer ouuntldieerrs itdaenndtiinfigcao-f
ttihoen oteucthlineriqdueetse citnio tnhep rliotceerasstu. re. The methods were categorized based on their ability to
analyTzeh idsisfftuerdeynti ntyvpolevse odf tdhaetcao allnedct itohne asntadtisctliacsasli fiacsasutimonpotifonalsl uavseadil aibnl eeaocuht lmieretihdoedn.t iIfit -
aciamtieodn ttoe cphronviqiduee sa icnletahre elxitpelraantautrieo.nT ohf ethme emthaothdesmwaetirceacl afotergmourilzaetidonb aosfe edacohn mtheethiroadb ailnitdy
tthoeann saellyezcet tdhieff meroenstt atyppperosporfiadtaet aouatnldiert hdeetsetacttiiostnic maleatshsoudms pfotrio tnhse ugseeodmiencehaacnhicmale dthaotad b.yIt
aasismesesdintog pthroeivri dsueiatacblielaitrye uxspilnagn astpioecnifiocf tshtaetmistaitchael mpraitniccaipllfeosr,m wuhliacthio hnaodf neaoct hbemeent hapodplaiendd
itnh epnresveiloeuctst hsteumdioesst. aTphpisr oapprpiaroteacohu twlieorudlde thecetlipo nenmgeintheoerdss sfeolrectht ethgee obmesetc dheatneicctaiolnd atteachb-y
naisqsueses finorg tthheeiirr sspueitcaibfiicli ntyeeudsisn. gThsproecuigfihc sat actriistticicaall apnrainlycsipisl eosf, ewxhisitcihngh alidtenroattubreee nanadp pal iceodmin-
pparreivsioonu osfs tthued pieesr.fTorhmisaanpcper oofa dchiffweroeunltd mheetlhpoednsg, itnheise rpsaspeelre cwtitlhl eprboevsitddee vteacltuiaobnlete icnhsnigiqhutse
ifnotrot thheei rcospnetecxifit cofn oeuedtlsie.rT dheroteucgtihona acnridti cfoalstaenra tlhyes idseovfeeloxpismtinengtl oitfe mraoturere eaffnedctaivceo smtrpataergisioesn
foofr tdheetepcetirnfogr omuatnliceerso ifnd einffgeirneenetrimnge tahpopdlsic,athtiiosnps.a per will provide valuable insights into
thecontextofoutlierdetectionandfosterthedevelopmentofmoreeffectivestrategiesfor
2d. eMteectthinogdooulotlgieyr sinengineeringapplications.
An appropriate methodology is developed to classify outlier detection methods such
2. Methodology
that their suitability in geomechanics is examined to help engineers obtain more accurate
Anappropriatemethodologyisdevelopedtoclassifyoutlierdetectionmethodssuch
and reliable results. This methodology comprises four steps (Figure 1). First, a thorough
thattheirsuitabilityingeomechanicsisexaminedtohelpengineersobtainmoreaccurate
review of various outlier detection techniques, including traditional statistical methods
andreliableresults. Thismethodologycomprisesfoursteps(Figure1). First,athorough
and more recent techniques, is conducted. Collecting and reviewing different methods
reviewofvariousoutlierdetectiontechniques,includingtraditionalstatisticalmethods
can establish a comprehensive understanding of various techniques and their capabilities.
andmorerecenttechniques,isconducted. Collectingandreviewingdifferentmethodscan
Second, the applicable outlier detection techniques for the field of geomechanics are clas-
establishacomprehensiveunderstandingofvarioustechniquesandtheircapabilities. Sec-
sified. This step is crucial because geomechanical data can vary significantly in terms of
ond,theapplicableoutlierdetectiontechniquesforthefieldofgeomechanicsareclassified.
their distribution, size, and complexity. Therefore, the choice of outlier detection tech-
Thisstepiscrucialbecausegeomechanicaldatacanvarysignificantlyintermsoftheirdis-
nique should be based on factors such as the nature of the data and the computational
tribution,size,andcomplexity. Therefore,thechoiceofoutlierdetectiontechniqueshould
requirements of each method. Third, the applicability of each method is evaluated based
bebasedonfactorssuchasthenatureofthedataandthecomputationalrequirementsof
on its practical consideration (i.e., robustness and ease of implementation). The assess-
eachmethod. Third,theapplicabilityofeachmethodisevaluatedbasedonitspractical
ment procedure considers four elements: the capability of the methods to handle non-
consideration(i.e., robustnessandeaseofimplementation). Theassessmentprocedure
normal distributions of data, their responsiveness toward extreme values, their appropri-
considersfourelements: thecapabilityofthemethodstohandlenon-normaldistributions
ateness for managing large datasets, and their recognition of skewness in the data. Finally,
ofdata,theirresponsivenesstowardextremevalues,theirappropriatenessformanaging
the strengths and weaknesses of each method are discussed by highlighting their pros and
largedatasets, andtheirrecognitionofskewnessinthedata. Finally, thestrengthsand
cons, thus providing a proper framework for informed decision-making in the field of
weaknessesofeachmethodarediscussedbyhighlightingtheirprosandcons,thuspro-
geomechanics.
vidingaproperframeworkforinformeddecision-makinginthefieldofgeomechanics.
Figure 1. Proposed methodology for classification and assessment of outlier detection methods
Figure 1. Proposed methodology for classification and assessment of outlier detection methods in
gineogmeoemcheacnhiacsn.i cs.

Geotechnics 2023, 3, FOR PEER REVIEW 4
Geotechnics2023,3 378
3. Classification of Outlier Detection Methods in Geomechanics
3. ClassificationofOutlierDetectionMethodsinGeomechanics
We conducted a comprehensive literature review to gather information about exist-
Weconductedacomprehensiveliteraturereviewtogatherinformationaboutexisting
ing methods proposed for identifying outliers. Each outlier test and its application do-
methodsproposedforidentifyingoutliers. Eachoutliertestanditsapplicationdomains
mains were studied in detail, which includes understanding the mathematical formula-
werestudiedindetail,whichincludesunderstandingthemathematicalformulationofthe
tion of the method, the assumptions made, and the types of data that each method is de-
method, the assumptions made, and the types of data that each method is designed to
signed to work with, as well as the specific requirements of the problem that the method
workwith,aswellasthespecificrequirementsoftheproblemthatthemethodisdesigned
is designed to solve.
tosolve.
In statistics, outliers are typically detected using both univariate and multivariate
In statistics, outliers are typically detected using both univariate and multivariate
methods. Univariate methods are designed to identify outliers in a single-variable dataset,
methods. Univariatemethodsaredesignedtoidentifyoutliersinasingle-variabledataset,
while multivariate methods can detect outliers in multiple variables simultaneously,
whilemultivariatemethodscandetectoutliersinmultiplevariablessimultaneously,where
where outliers in one variable may impact other variables. Multivariate data often have a
outliersinonevariablemayimpactothervariables. Multivariatedataoftenhaveaproblem
problem of swamping, which means that the presence of an outlier in one variable can
ofswamping,whichmeansthatthepresenceofanoutlierinonevariablecanswampthe
swamp the presence of an outlier in another variable.
presenceofanoutlierinanothervariable.
In geomechanical studies, the data can be taken as univariate because of their practi-
Ingeomechanicalstudies,thedatacanbetakenasunivariatebecauseoftheirpractical-
cality and ease of implementation. In fact, these data include mechanical properties of
ityandeaseofimplementation. Infact,thesedataincludemechanicalpropertiesofrocks,
rocks, such as rock strength or deformability values, in which the outliers are usually iden-
suchasrockstrengthordeformabilityvalues,inwhichtheoutliersareusuallyidentified
tified based on several statistical measures such as mean, standard deviation, and percen-
basedonseveralstatisticalmeasuressuchasmean,standarddeviation,andpercentiles. In
tiles. In this study, we classify the outlier methods in geomechanics into two groups: fence
thisstudy,weclassifytheoutliermethodsingeomechanicsintotwogroups: fencelabeling
labeling methods and statistical tests (illustrated in Figure 2).
methodsandstatisticaltests(illustratedinFigure2).
FFiigguurree 22.. CCllaassssiifificcaattiioonn ooff aapppplliiccaabbllee oouuttlliieerr ddeetteeccttiioonn mmeetthhooddss iinn ggeeoommeecchhaanniiccss..
3.1. FenceLabelingMethods
3.1. Fence Labeling Methods
Inthefencelabelingapproach,twofencesshouldbecreatedinthelowerandupper
In the fence labeling approach, two fences should be created in the lower and upper
thresholdsofthedatasetasafirststepinidentifyingthepossibleoutliers. Then,arange
thresholds of the dataset as a first step in identifying the possible outliers. Then, a range
ofobservationsisdistinguishedfromtherestofthedatasuchthatthedatapointsoutside
of observations is distinguished from the rest of the data such that the datapoints outside
thisrangeareconsideredoutliers. Thisrangecanbespecifiedthroughseveralapproaches,
this range are considered outliers. This range can be specified through several approaches,
classifiedinfourgroups: interquartilerange(IQR)-,median-,SD-,anddistribution-based
classified in four groups: interquartile range (IQR)-, median-, SD-, and distribution-based
methods[4,29].
methods [4,29].
3.1.1. IQR-BasedMethods
3.1.1. IQR-Based Methods
The box and whisker plot (often known as boxplot), introduced by Tukey [30], is
The box and whisker plot (often known as boxplot), introduced by Tukey [30], is an
anoutlierdetectionmethodbasedonIQR.Theboxplotispopularamongresearchersin
outlier detection method based on IQR. The boxplot is popular among researchers in var-
variousengineeringfieldsbecauseofitsrelativeefficacy,simplicity,andeaseofinterpre-
ious engineering fields because of its relative efficacy, simplicity, and ease of interpreta-
tation[31–34]. Itisadatavisualizationtechniqueforquicklydisplayingdatadispersion
tion [31–34]. It is a data visualization technique for quickly displaying data dispersion and
andidentifyingtheoutliersbymeansoftwofencesinthelowerandupperbounds. This
m
id
e
e
t
n
h
t
o
if
d
yi
u
n
t
g
il i
t
z
h
e
e
s
o
ro
u
b
tl
u
ie
s
r
t
s
s t
b
a
y
t is
m
ti
e
c
a
a
n
l
s
to
o
o
f
l s
tw
su
o
c h
fe
a
n
s
ce
th
s
e
inIQ thRe
a
l
n
o
d
w
t
e
h
r
e
a
fi
n
r
d
s t
u
(
pQpe
)
r
a n
b
d
ou
t
n
h
d
ir
s
d
.
(
TQhis
)
1 3
qmueatrhtioleds .uTtihliezseest orooblsuasrt estdaetsisigtinceadl ttoooblse sleuscshs eans stihtiev eIQtoRe axntrde mtheev fiarluste s(Qin1)d aantad. Itfhdiradt a(Qar3e)
sqouraterdtiliens.a sTcheensdei ntogoolsr daerre, tdheesnigQnedre ptor ebsee nletssst hseenvsailtuiveeb teolo ewxtwrehmiceh v2a5l%ueosf itnh edadtaat.a Ipfo dinattsa
1

| Geotechnics 2023, 3, FOR PEER REVIEW   |     |     |     |     |     |     |     |     | 5   |
| -------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| Geotechnics2023,3 |     |     |     |     |     |     |     |     | 379 |
| ----------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
are sorted in ascending order, then Q1 represents the value below which 25% of the data-
points lie, while Q3 is the value below which 75% of the observations are situated, and
IQR is the difference between Q1 and Q3 (see Figure 3). Outliers are detected by building
lie,whileQ isthevaluebelowwhich75%oftheobservationsaresituated,andIQRisthe
the upper a3nd lower fences using Equation (1), beyond which the values are considered
differencebetweenQ andQ (seeFigure3). Outliersaredetectedbybuildingtheupper
| as outliers.  |     | 1   | 3   |     |     |     |     |     |     |
| ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
andlowerfencesusingEquation(1),beyondwhichthevaluesareconsideredasoutliers.

Figure3.TheschematicrepresentationofoutlierdetectionbyTukey’sboxplot.
Figure 3. The schematic representation of outlier detection by Tukey’s boxplot.
Tukeyproposedk=1.5toidentifymildoutliersbetweentheinnerandouterfences
Tukey proposed k = 1.5 to identify mild outliers between the inner and outer fences
andk=3.0tolabelextremeoutliersbeyondtheouterfences. HoaglinandIglewicz[35]
and k = 3.0 to label extreme outliers beyond the outer fences. Hoaglin and Iglewicz [35]
statedthatusingk=1.5maydetectextraoutliers[36]. Gignac[37]suggestedk=2.2for
stated that using k = 1.5 may detect extra outliers [36]. Gignac [37] suggested k = 2.2 for
samplesizesbetween20and300. Table1representsproposedformulasforIQR-based
sample sizes between 20 and 300. Table 1 represents proposed formulas for IQR-based
methods,suchasTukey’sboxplot,andrelatedtechniques. Theirtimeline-basedsummary
methods, such as Tukey’s boxplot, and related techniques. Their timeline-based summary
isbrieflypresentedinFigure4.
is briefly presented in Figure 4.
Table1.SummaryofsuggestedIQR-basedmethodsalongwithcorrespondingformulas(f L and f U
Table 1. Summary of suggested IQR-based methods along with corresponding formulas (𝑓 and
arefencesinthelowerandupperthresholds,respectively). (cid:3013)
𝑓  are fences in the lower and upper thresholds, respectively).
(cid:3022)
AutAhuorth(Yoera (rY)ear)  MethModethod  FFoormrmuluala  EEqquuaattiioonn
(cid:26)
𝑓f(cid:3013)L ==𝑄Q(cid:2869)1 −−𝑘k ××I𝐼Q𝑄R𝑅
TukTeuyk(e1y97 (71)9[7307]) [30]  TradTitriaondaitliboonxapll obtoxplot  (cid:3420)   ((11))
|     |     |     | 𝑓f  | ==𝑄Q | ++k𝑘××I𝐼Q𝑄R𝑅 |     |     |     |     |
| --- | --- | --- | --- | ---- | ------------ | --- | --- | --- | --- |
(cid:3022)U (cid:2871)3
(cid:26)𝑓 =𝑄 −1.5×𝐼𝑄𝑅(cid:4670)1+0.1 log(𝑛/10)(cid:4671)
|     |     |     | f (cid:3013) | = Q (cid:2869) | − 1 . 5 × | I Q R [ 1 | + 0 . 1 l o g | ( n / 1 0 ) ] |     |
| --- | --- | --- | ------------ | -------------- | --------- | --------- | ------------- | ------------- | --- |
BarBbaartobaettoa le.t( 2a0l.1 1(2)0[41]1) [4]  LogbLooxgp lbootxplot  (cid:3420) L 1   ((22))
|     |     |     | 𝑓            | = = 𝑄Q       | −− 11 .. 55 ×× | I𝐼 Q𝑄 R𝑅 [ (cid:4670) 11 | ++ 0. 1.1  o lgo | (g ( /𝑛 1/ 01 ) 0])(cid:4671) |     |
| --- | --- | --- | ------------ | ------------ | -------------- | ------------------------ | ---------------- | ----------------------------- | --- |
|     |     |     | f (cid:3022) | U (cid:2871) | 3              |                          | 0 l              | n                             |     |
𝑡
|     |     |     | (cid:40) |                             | t (cid:3031) (cid:3033) , (cid:3080) | (cid:3289) (cid:3288)   |         |     |     |
| --- | --- | --- | -------- | --------------------------- | ------------------------------------ | ----------------------- | ------- | --- | --- |
|     |     |     | ⎧𝑓f      | (cid:3013)== Q𝑄 2(cid:2870) | −− d f , α n m                       | ( I Q ( 𝐼R 𝑄            | ) 𝑅 )   |     |     |
|     |     |     |          | L                           | k 𝑘                                  |                         |         |     |     |
S ch w e rt m a n a n d d e S i lv a t n (cid:3041)   ( ( 3 3 ) )
|     | Sequ e n t | ia l fe n c e s | f   | = Q | + 𝑡 d f , α n m | ( I Q R | )   |     |     |
| --- | ---------- | --------------- | --- | --- | --------------- | ------- | --- | --- | --- |
Sch w e rt m (a 2n0  0a 7n) d[ 3  8d] e  S il v a  (2007) [38]  S e q u e n t ia l   fences  ⎨ U 2 (cid:3031) k (cid:3033) n ,(cid:3080)
|     |     |     | 𝑓   | = 𝑄                | +                                                | (cid:3289) (cid:3288) ( 𝐼 𝑄 | 𝑅 ) |     |     |
| --- | --- | --- | --- | ------------------ | ------------------------------------------------ | --------------------------- | --- | --- | --- |
|     |     |     | d⎩  | = (cid:3022) 7.680 | (cid:2870) 9524+𝑘 (cid:3041)0.5294156n−0.00237n2 |                             |     |     | (4) |
f
.5294156𝑛−0.00237𝑛(cid:2870)
|     |     |     | (cid:26)𝑑 (cid:3033)f | = 7 .68 | 09 5 2 4    | + 0 |     |     | (4)  |
| --- | --- | --- | --------------------- | ------- | ----------- | --- | --- | --- | ---- |
|     |     |     |                       | L = Q 2 | − 2 .3 ( IQ | R ) |     |     |      |
Car li n g ( 20 0 0 ) [ 39 ] Medi an ru le 𝑓 ==𝑄 −+2 . 3  ( (𝐼 𝑄 𝑅 ) )  ( 5 )
|     |     |     | f(cid:3013) | Q(cid:2870) | 2 . 3 I | Q R |     |     |     |
| --- | --- | --- | ----------- | ----------- | ------- | --- | --- | --- | --- |
C a r li n g  ( 2 0 0 0 ) [39]  M ed ia n rule  (cid:3420) U 2   ( 5 )
|     |     |     | (cid:26)𝑓                              | = 𝑄            | + 2 . 3  (  | 𝐼 𝑄𝑅 )  |               |     |      |
| --- | --- | --- | -------------------------------------- | -------------- | ----------- | ------- | ------------- | --- | ---- |
|     |     |     | f(cid:3022)                            | = Q(cid:2870)− | 1 . 5 [ 2   | × S IQR | ]             |     |      |
|     |     |     | 𝑓L=𝑄1−1.5 (cid:4670)2×𝑆𝐼𝑄𝑅L(cid:4671)  |                |             |         |               |     | (6)  |
|     |     |     | (cid:3420)f(cid:3013)                  | =Q(cid:2869)   | +1.5[2×SIQR |         | (cid:3013)]   |     |      |
|     |     |     |                                        | U              | 3           |         | U             |     | (6)  |
Kimber(1990)[40] SIQRrule 𝑓 =𝑄 +1.5 (cid:4670)2×𝑆𝐼𝑄𝑅 (cid:4671)
Kimber (1990) [40]  SIQR rule  (cid:26) S (cid:3022) I Q R (cid:2871) = ( Q − Q ) (cid:3022)
|                       |        |                | 𝑆               | 𝐼 𝑄 𝑅 L =             | ( 𝑄 2−                 | 𝑄 1)          |                              |     |              |
| --------------------- | ------ | -------------- | --------------- | --------------------- | ---------------------- | ------------- | ---------------------------- | --- | ------------ |
|                       |        |                | (cid:3420)      | (cid:3013)            | = ( (cid:2870) −       | (cid:2869) )  |                              |     | ( ( 7 7 ) )  |
|                       |        |                | 𝑆𝐼𝑄𝑅U=(𝑄3−𝑄2) S | I Q R                 | Q                      | Q             |                              |     |              |
|                       |        |                |                 | (cid:3022)            | (cid:2871)             | (cid:2870)    |                              |     |              |
|                       |        |                |                |                       | (cid:104)              |               | (cid:105)                    |     |              |
|                       |        |                |  f             | = Q                   | − 1 . 5 I              | Q R ×         | 1 − 1 B − c 𝐵                |     |              |
|                       |        |                | ⎧𝑓              | L = 𝑄                 | 1 − 1 . 5   (cid:3428) | 𝐼 𝑄 𝑅 ×       | 1 + B (cid:3030) (cid:3432)  |     |              |
|                       |        |                |                 | (cid:3013) (cid:2869) | (cid:104)              |               | c  (cid:105)                 |     | ( 8 )        |
|                       | M ix   | o f            |                 | =                     | +                      | ×             | 1 1 + + B 𝐵 (cid:3030)       |     |              |
| Walkeretal.(2018)[31] |        |                |  f             | U Q                   | 3 1 . 5                | I Q R         | 1 − B c                      |     | ( 8 )        |
|                       | SIQR a | nd M IiQxR of  |                 |                       |                        |               | 1 + c 𝐵                      |     |              |
|                       |        |                | ⎨               |                       |                        |               | (cid:3030)                   |     |              |
Walker et al. (2018) [31]  B⎩c 𝑓 =(cid:3022) = S I Q𝑄R (cid:2871) U + − S1 I Q.5 R  L (cid:3428)𝐼𝑄𝑅× (cid:3432) (9)
|     | SIQR and IQR   |     |                  | S I Q R   | + S I Q R           |                         | 1− 𝐵                 |                                        |          |
| --- | -------------- | --- | ---------------- | --------- | ------------------- | ----------------------- | -------------------- | -------------------------------------- | -------- |
|     |                |     |                  |           | U L                 |                         | (cid:3030)           |                                        |          |
|     |                |     |                  | 𝑆 𝐼 𝑄     | 𝑅 − (cid:26)𝑆 𝐼     | 𝑄 𝑅                     | −                    |                                        |          |
|     |                |     |                  |           | (cid:3022) f        | = (cid:3013) Q          | − 1 . 5 e 4          | M C I Q R                              |          |
|     |                |     | i𝐵f(cid:3030)M=C | >         | 0 →                 | L                       | 1                    |                                        | (1(90))  |
|     |                |     |                  | 𝑆 𝐼 𝑄     | 𝑅 + 𝑆f 𝐼            | 𝑄 𝑅= Q                  | + 1 . 5 e +          | 3 M C I Q R                            |          |
|     |                |     |                  |           | (cid:3022)          | U (cid:3013)            | 3                    |                                        |          |
|     |                |     |                  |           | 𝑓                   | = 𝑄                     | − 1 . 5 𝑒 (cid:2879) | (cid:2872) (cid:3014) (cid:3004) 𝐼 𝑄 𝑅 |          |
|     |                |     |                  |           | (cid:26)            | (cid:3013) = (cid:2869) | − − 3                | M C                                    |          |
|     |                |     | 𝑖𝑓               |   𝑀 𝐶 < > | 0  → → (cid:3420) f | L Q                     | 1 1 . 5 e            | I Q R                                  | ( 1 0 )  |
Hubert a n d V a n d ervieren i f M C 0 𝑓 =   𝑄 + 1 . 5 𝑒+ (cid:2878) 4 M (cid:2871) (cid:3014) C (cid:3004) 𝐼 𝑄 𝑅 ( 1 1 )
|     | MCboxplot |     |     |     | f (cid:3022)U | = Q | 3(cid:2871) + 1 . 5 e | I Q R |     |
| --- | --------- | --- | --- | --- | ------------- | --- | --------------------- | ----- | --- |
( 2 0 08 ) [ 4 1] 𝑓 = 𝑄 − 1 . 5 𝑒 (cid:2879) (cid:2871) (cid:3014) (cid:3004) 𝐼 𝑄 𝑅
|     |     |     | 𝑖𝑓 𝑀𝐶 |                      |                | (cid:3013) (cid:16)(cid:2869) |                                                       |     |       |
| --- | --- | --- | ------ | -------------------- | -------------- | ----------------------------- | ----------------------------------------------------- | --- | ----- |
|     |     |     |        | <0 m→ed(cid:3420)ian |                |                               | (cid:17)                                              |     | (11)  |
|     |     |     | MC=  |                      | 𝑓              | = h 𝑄                         | x+ ,x1 .5𝑒(cid:2878)(cid:2872)(cid:3014)(cid:3004)𝐼𝑄𝑅 |     |       |
|     |     |     |        | x                    | ≤Q ≤(cid:3022) | x                             | (cid:2871) i j                                        |     |       |
Hubert and Vandervieren (2008) [41]  MC boxplot  i 𝑚 2 𝑒 𝑑 𝑖 𝑎 j𝑛 (12)
|     |     |     |                | (cid:16)   | (cid:17) ( x − | Q ) − (          | Qℎ2 − (x𝑥i )          |            |       |
| --- | --- | --- | -------------- | ---------- | -------------- | ---------------- | --------------------- | ---------- | ----- |
|     |     |     |  ⎧ h         | 𝑀x 𝐶,x=    | = j            | 2                | ,𝑥                    | )          |       |
|     |     |     | ⎪              | i          | j 𝑥 ≤ 𝑄        | x≤ − 𝑥x          | (cid:3036) (cid:3037) |            |       |
|     |     |     |                |            | (cid:3036)     | (cid:2870) j     | (cid:3037)i           |            |       |
|     |     |     |                |            |                |                  |                       |            | (12)  |
|     |     |     |                |            | (cid:3435)𝑥    | −𝑄 (cid:3439)−(𝑄 | −𝑥                    | )          |       |
|     |     |     | ⎨              |            | (cid:3037)     | (cid:2870)       | (cid:2870)            | (cid:3036) |       |
|     |     |     | ⎪ℎ (cid:3435)𝑥 | ,𝑥         | (cid:3439)=    |                  |                       |            |       |
|     |     |     |                | (cid:3036) | (cid:3037)     | 𝑥                | −𝑥                    |            |       |
|     |     |     | ⎩              |            |                | (cid:3037)       | (cid:3036)            |            |       |

Geotechnics 2023, 3, FOR PEER REVIEW 6
Geotechnics 2023, 3, FOR PEER REVIEW 6
G eotechnics2023,3 380
Figure 4. The timeline of IQR-based methods [4,30,31,38–41].
Figure4.ThetimelineofIQR-basedmethods[4,30,31,38–41].
FigurTeu 4k. eTyh’es tbimoxelpinloeT t ou df k iIdQeyRn ’s o-b t bac osoexdn p s lmo id te etdhr iod tdh nse o[e4t f,c f3e o0c n,3t s1o i,d3f e8s r–a 4t m1h]e p. l e e ff s e i c z t e o o f n sa f m en p c l e e s s , i a z l e t h o o n u f g e h nc i e t s h , a a s lt a hough it has
a crucial effect, particularly in small sample sizes. Barbato et al. [4] added the sample size
crucialeffect,particularlyinsmallsamplesizes. Barbatoetal.[4]addedthesamplesize
Tukey’s bo(xnp) liont a d liodg anroitth cmonics irdeleart itohnes heffipe c(Et qouf astaiomnp (l2e) )s.i Izne tohnis f menocdeisfi, eadlt bhooxupglhot i, tt hhea sd ata should
(n)inalogarithmicrelationship(Equation(2)). Inthismodifiedboxplot,thedatashould
a crucial effect, fpoallrotwicu al anrolrym inal sdmisatlrli bsuatmiopnl.e sizes. Barbato et al. [4] added the sample size
followanormaldistribution.
Schwertman and de Silva [38] proposed a more advanced approach called sequential
(n) in a logarithmic relationship (Equation (2)). In this modified boxplot, the data should
SchwertmananddeSilva[38]proposedamoreadvancedapproachcalledsequential
fences, which divides the dataset into subgroups to consider the effect of sample size. Each
follow a normal distribution.
fences,whichdividesthedatasetintosubgroupstoconsidertheeffectofsamplesize. Each
subgroup has its own fences (Figure 5). The method creates a sequence of fences in the
subgrSocuhpwheartsmitasno wanndf ednec Seislv(Fai [g3u8r]e p5r)o.pTohseemd eat mhoodrec raedavteasnacesdeq aupepnrcoeaocfhf ceanlcleesd isnetqhueednatitaal,
data, where the first fence (m = 1) is checked for minimum and maximum values, and if
wfehnecrees,t whehfiicrhst dfievnicdees(m th=e d1a)tiassceht eincktoe dsufobrgrmoiunpims tuom coannsdidmera txhiem euffmecvt aolfu seasm,apnlde siifzlea.b Eealecdh
labeled as an outlier, then the second fence (m = 2) is focused on the second most extreme
asusbagnroouutpli ehra,st hietsn otwhens feecnocneds f(eFnigceur(em 5=). 2T)hise fmoceuthseodd ocnretahteess eac osenqdumenocset oexf tfreenmceesv ianl uthese.
values. This process can proceed up to six fences [38]. However, the sequential fences are
Tdhaitsa,p wrohceerses cthane pfirrosct efeedncuep (mto s=i x1)f eins ccehse[c3k8e].dH foorw mevineri,mthuems eaqnude nmtiaaxlifmenucmes vaareluveasl,i danodn liyf
valid only for a sample size between 20 and 100. In this method, the second quartile (Q2)
floabrealesadm aps laens oizu ies t lbu iee ttr iwl , i z teh eed enn i 2n t0 h c e rae ns ade t c in1o0g n0 d f.e In fne c n etc sh, ei sp ( r mmes e= et nh2 to) e di d s, itf nho ceE u qsseu eca doti no odn n s qt h (u3 ea) r s ateinlced o (( nQ 4 d )2 ()m toiso c sua ttl ie clu xizt la ree tde m in𝛼 e and 𝑘
(cid:3041)(cid:3040) (cid:3041)
cvraelauteins.g Tfhenisc pesr,o ipn ce rEesss qe u cna att neio dp n ri no (3 cE) e ;q e sud ea e ut iS poc nt h osw s(e3i r x)t mafena ndn c e(a4s n) [ d(3t 8od ] e .c aH Slico lvuw ala e [tv 3ee 8αr ]) , n . t m h Ev ea ens nde q tkh u no eiu nng tiEh a ql i tuf eac n atic noe ni s d a(e3r n)e;t ify outliers
sveaeliSdc honwleyr tfmora anv sae a rnm yd a pdc l cee u Ss r iia zlvt e ea l b y[e ,3 t t8w h])e e. e sEe nvq 2eu 0ne n atht n ioa d lu 1 fge 0hn 0 ci. te I scn am tnh eii tds h eo mnd et ir tfe hym ood aui , nttls hie e rre ss la evt cei o vrnyel d ya cq ocu bua src rau ttier l e ely i (,n Qt ht 2 he) e civil engi-
sise quutielinzteiadl ifne nccreensaetmeinriegnt ghfe olnidtcerereasm,t uparreien.s sernetleadti ivne lEyqoubastciounres (in3)t ahnedc i(v4i)l (etnog cianleceurliantge l𝛼it(cid:3041)e(cid:3040)ra taunred. 𝑘
(cid:3041)
in Equation (3); see Schwertman and de Silva [38]). Even though it can identify outliers
very accurately, the sequential fences method remains relatively obscure in the civil engi-
neering literature.
Figure 5. The schematic illustration of sequential fences method.
Figure5.Theschematicillustrationofsequentialfencesmethod.
Carling [39] mCodarifilinedg [T3u9]k meyo’dsifibeodx pTluoktebyy’s rbeopxlpalcoitn bgy trheeplmaceindgia tnhew miteh diqaun awrtiitlhe squtoartiles to im-
improveitsaccuprraocvye fiotsr askcceuwreadcyd faotra s(kseeweeEdq udaattiao (nse(e5 )E),qbuuattiiotnh (a5s))n, obtugt aiti nheads ansotm guacinhepdo aps- much pop-
Figure 5. The schematic illustration of sequential fences method.
ularityastheoruiglairniatyl baos xthpelo otr.igIninsakl ebwoxepdlodta. tIan, sakpepwlyedin dgaTtau,k aepyp’slybinogx pTluoktemy’asy bloaxbpellost ommaey label some
normal datapoints as outliers and violate the assumption of a symmetric or nearly sym-
normaldatapointsasoutliersandviolatetheassumptionofasymmetricornearlysymmet-
Carling [39] modified Tukey’s boxplot by replacing the median with quartiles to im-
metric distribution. Several studies have attempted to adjust the boxplot to be applicable
ricdistribution. Severalstudieshaveattemptedtoadjusttheboxplottobeapplicablefor
prove its accuracy for skewed data (see Equation (5)), but it has not gained as much pop-
for skewed datasets. The most significant methods are discussed below.
skeweddatasets. Themostsignificantmethodsarediscussedbelow.
ularity as the original boxplot. In skewed data, applying Tukey’s boxplot may label some
Kimber [40] introduced the idea of semi-interquartile (SIQR) ranges (lower = 𝑆𝐼𝑄𝑅
Kimber[40]introducedtheideaofsemi-interquartile(SIQR)ranges(lower=SIQR (cid:3013)
normal datapoints as outliers and violate the assumption of a symmetric or nearly symL-
and upper = 𝑆𝐼𝑄𝑅 ) to construct the fences for skewed data (see Equations (6) and (7)).
andupper=SIQR )toconstruct(cid:3022)thefencesforskeweddata(seeEquations(6)and(7)).
metric distribution.U Several studies have attempted to adjust the boxplot to be applicable
Figure6illustratestheSIQRsinleftandrightskeweddata. Ifthesamplesaredistributed
for skewed datasets. The most significant methods are discussed below.
symmetrically,thenbothSIQRswillbecomeequalandsimilartoTukey’sfences.
Kimber [40] introduced the idea of semi-interquartile (SIQR) ranges (lower = 𝑆𝐼𝑄𝑅
(cid:3013)
and upper = 𝑆𝐼𝑄𝑅 ) to construct the fences for skewed data (see Equations (6) and (7)).
(cid:3022)

Geotechnics 2023, 3, FOR PEER REVIEW 7
Figure 6 illustrates the SIQRs in left and right skewed data. If the samples are distributed
Geotechnics2023,3 381
symmetrically, then both SIQRs will become equal and similar to Tukey’s fences.
FFiigguurree 66.. TThhee SSIIQQRR rruullee ooff KKiimmbbeerr ffoorr rriigghhtt-- aanndd lleefftt--sskkeewweedd ddaattaa..
HHoowweevveerr,, ssoommee ssttuuddiieess sshhoowweedd tthhaatt KKiimmbbeerr’’ss SSIIQQRR rruullee mmaayy nnoott bbee wwiiddeellyy uusseedd dduuee
ttoo iittss sslliigghhtt eeffffeeccttiivveenneessss iinn ddeetteeccttiinngg oouuttlliieerrss iinn sskkeewweedd ddaattaa [[3399,,4422,,4433]].. RReecceennttllyy,, WWaallkkeerr
eett aall.. [[3311]] ccoommbbiinneedd KKiimmbbeerr’’ss SSIIQQRR wwiitthh TTuukkeeyy’’ss IIQQRR ssuucchh tthhaatt tthhee ffeenncceess aarree ccoonnssttrruucctteedd
bbyy mmeeaannss ooff aa ssaammppllee qquuaarrttiillee--bbaasseedd mmeeaassuurree ooff sskkeewwnneessss ((BBcc)),, wwhhiicchh uusseess qquuaarrttiilleess ttoo
aasssseessss tthhee ddeeggrreeee ooffa assyymmmmeetrtyryi nina ad adtaatsaeste(ts (eseeEe qEuqautiaotniosn(s8 )(8a)n adn(d9 )()9.)I)n. Itnh ethliete lriateturaretu,rneo,
ngeoo gmeoecmheacnhicaanlicsatul dstyudhays haapsp alpiepdlitehde tShIeQ SRIQruRl eruolreW ora lWkearlk’sebr’osx bpolxopt.lot.
HHuubbeerrtt aanndd VVaannddeerrvviieerreenn [[4411]] eennhhaanncceedd TTuukkeeyy’’ss mmeetthhoodd bbyy iinnccoorrppoorraattiinngg tthhee mmeedd--
ccoouuppllee ((MMCC)) ffuunnccttiioonn ttoo mmeeaassuurree tthhee sskkeewwnneessss,, rreessuullttiinngg iinn aa mmoorree rroobbuusstt ssttaattiissttiiccaall ttooooll..
TThhee ccoonnssttrruucctteedd ffeenncceess ddeeppeennddo onnt thheeM MCCv vaalluuee,,r raannggiinnggf frroomm − −11 ttoo ++11 ((rriigghhtt--sskkeewweedd ddaattaa
𝑀M𝐶C> > 00 a a n n d d l l e e f f t t - - s s k k e e w w e ed d d d a a t t a a M𝑀C𝐶 < < 00 ) ) . . T T h h e e r r e e l l a a t t i i o o n n s s h h i i p p s s f f o o r r M M C C b b o o x x p p l l o o t t a a r r e e s s u u m m m m a a r r i i z z e e d d
inEquations(10)–(12). TheMCboxplottechniqueappliestocivilengineeringresearch,
in Equations (10)–(12). The MC boxplot technique applies to civil engineering research,
particularlyforanalyzingdatafromreboundhammerandultrasonicpulsevelocityteststo
particularly for analyzing data from rebound hammer and ultrasonic pulse velocity tests
conductinsitustrengthassessmentsofconcrete[44]. Itisalsoavaluabletoolforreducing
to conduct in situ strength assessments of concrete [44]. It is also a valuable tool for reduc-
errorsandnoiseinsurfacedisplacementcontroldatainremotesensingapplications[45].
ing errors and noise in surface displacement control data in remote sensing applications
Moreover,itdetectsuncertaindataindigitalshorelineanalysissystems,contributingtothe
[45]. Moreover, it detects uncertain data in digital shoreline analysis systems, contributing
enhancedprecisionofresults[46].
to the enhanced precision of results [46].
3.1.2. Median-BasedMethods
3.1.2. Median-Based Methods
Median-basedmethodsarerobuststatistictechniquesforlocatingpotentialoutliers,
Median-based methods are robust statistic techniques for locating potential outliers,
andtheyutilizethefencelabelingapproach[47]. Onecommonlyusedtoolisthemedian
and they utilize the fence labeling approach [47]. One commonly used tool is the median
absolutedeviation(MAD),whichservesasareliableindicatorofdatadispersionthatisless
absolute deviation (MAD), which serves as a reliable indicator of data dispersion that is
influencedbyextremevaluesandnon-normality(Equation(13)). Twomethods,namely,
less influenced by extreme values and non-normality (Equation (13)). Two methods,
2MADeand3MADe,classifyvaluesoutsidethefencesasoutliers. Thelowerandupper
namely, 2MADe and 3MADe, classify values outside the fences as outliers. The lower and
fencesaredefinedinEquations(14)–(16)[29].
upper fences are defined in Equations (14)–(16) [29].
MAD = [median(|X −median|)] (13)
𝑀𝐴𝐷=(cid:4670)𝑚𝑒𝑑𝑖𝑎𝑛 (|𝑋i −𝑚𝑒𝑑𝑖𝑎𝑛|)(cid:4671) (13)
(cid:3036)
(cid:26)
f = median−2MADe
2MA 2 D 𝑀 e 𝐴 m 𝐷 e (cid:3032) t 𝑚 ho 𝑒 d 𝑡ℎ : 𝑜𝑑:f(cid:3420) U L 𝑓 𝑓 (cid:3013)= = = m 𝑚 𝑚 e 𝑒 𝑒 d 𝑑 𝑑 i 𝑖 𝑖 a 𝑎 𝑎 n 𝑛 𝑛 + − + 2 2 2 𝑀 𝑀 M 𝐴 𝐴 A 𝐷 𝐷 𝑒 D 𝑒 e ( ( 1 1 4 4 ) )
(cid:3022)
(cid:26)
f = median−3MADe
3MA 3 D 𝑀e𝐴 m 𝐷 e (cid:3032) t 𝑚 ho 𝑒 d 𝑡ℎ : 𝑜𝑑:f(cid:3420) U L 𝑓 𝑓 (cid:3013)= = = m 𝑚 𝑚 e 𝑒 𝑒 d 𝑑 𝑑 i 𝑖 𝑖 a 𝑎 𝑎 n 𝑛 𝑛 + − + 3 3 3 𝑀 𝑀 M 𝐴 𝐴 A 𝐷 𝐷 𝑒 D 𝑒 e ( ( 1 1 5 5 ) )
(cid:3022)
MA
𝑀
D
𝐴e𝐷
=
=
1.
1
4
.
8
4
3
83
×
×
M
𝑀
A
𝐴
D
𝐷
((1166))
(cid:3032)
MMeeddiiaann--bbaasseedd oouuttlliieerrd deetetecctitoionnm metehtohdosdsa raerue tuilitzileizdeidn ivna rviaoruisoufise lfideslodfs coivf iclievnilg iennegeir--
ninege,risnugc,h suaschc oarsr eccotrirnegcttiunngn teulnmneela msueraesmureenmtdenatt ad,aimta,p irmovpirnogvihnygd hroyldorgoilcoaglidcaalt adaatnaa alynsails-,
andcorrectingreferencepointsingeodeticandsurveyingapplications[48–50].
ysis, and correcting reference points in geodetic and surveying applications [48–50].
3.1.3. SD-BasedMethods
SD-based methods are basic, straightforward, and simple statistical approaches to
detectoutliers,andtheyareconsideredfencelabelingmethods. Theoutliersarescreened

Geotechnics2023,3 382
bycalculatingtheloweranduppercut-offvaluesdependingonthemeanandstandard
deviationasdefinedinEquations(17)and(18)[29,47].
|             | (cid:26)   | = −2S   |      |
| ----------- | ---------- | ------- | ---- |
|             | f l        | X m     |      |
| 2SD Method: |            |         | (17) |
|             | f          | = X +2S |      |
|             | U          | m       |      |
|             | (cid:26) f | = X −3S |      |
|             | l          | m       |      |
| 3SD Method: |            |         | (18) |
|             | f          | = X +3S |      |
|             | U          | m       |      |
AnotherSD-basedmethodistheZ-scoremethod,whichshowshowmanystandard
deviationsasuspiciousextremevalueisawayfromthemeanvalue. However,unlikeother
methods,alldatapointsshouldhavetheirZ-scorescalculatedfirst,andthosewithaZ-score
of±3arelabeledasoutliers(Equation(19)).
x −X
|     | = i   | m   |      |
| --- | ----- | --- | ---- |
| Z   | score |     | (19) |
S
Forittobeutilizedingreatlydisperseddatasets,theZ-scorewasmodifiedsuchthat
themeanandstandarddeviationwerereplacedbythemedianandtheMAD,whichcan
now be considered a median-based method [51]. In this method, the datapoints with
modifiedZ-scoresthatexceed±3.5areoutliers(Equation(20)).
|           | 0.6745(x | −median) |      |
| --------- | -------- | -------- | ---- |
| ModifiedZ | =        | i        | (20) |
|           | score    | MAD      |      |
WhiletheSD-basedmethodscanbesensitivetoextremities,theyhavebeenemployed
acrossvariousdisciplines,includingcivilandpetroleumengineering,toaccuratelyidentify
structuraldamageviatheestimationofsignalprobabilitydistributionandidentification
of anomalies [46,52]. These techniques have also been utilized in geotechnical projects
to precisely calculate soil parameter uncertainties and treat operational data of tunnel-
boringmachines[53–55]. Inpetroleumengineering,SD-basedmethodshavesuccessfully
identifiedanomaliesinexperimentalwaxdepositionvalues[56]. ThemodifiedZ-score
methodisextensivelyusedintheoilindustrytoeliminatenoisefromfieldtestdataand
reduceinputdataerrorsduringdirectionaldrillingoperationsinoffshoregasfields[57,58].
3.1.4. Distribution-BasedApproach
Gumbel [59] devised a technique to detect outliers in heavily skewed data where
extreme values are far from the majority of datapoints. In this method, the maximum
values are assumed to follow the Gumbel distribution [59,60]. To identify outliers, the
cumulative distribution function (CDF) of the Gumbel distribution is calculated, and
thresholdsarespecifiedfortheupperandlowerfencesofthedata. Anydatapointthat
falls outside these fences is considered an outlier and may be investigated further or
removed from the dataset (Figure 7). The thresholds are typically based on a desired
levelofsignificanceorconfidencelevel,suchasaprobabilityof0.05. Theapproachwas
later extended to other extreme value distributions, such as the Fréchet, Weibull, and
generalizedextremevaluedistributions,byfittingtheproperdistributiontothedataand
calculating the related CDF. The method can be used for geomechanical datasets that
followextremedistributions. Choosingtheappropriatedistributionrequiresanalyzing
thedataandconductinggoodness-of-fittestssuchastheAnderson–Darlingtestorthe
Kolmogorov–Smirnov test. Although implementing this method may be complex, it
indirectlyaddressestheinfluenceofdataskewness byconcentratingonthetailsofthe
extremevaluedistributions.

Geotechnics 2023, 3, FOR PEER REVIEW 9
Geotechnics2023,3 383
FFiigguruer7e. T7h.e Tflohwec hflaortwofcohuatliretr odeft eoctuiotnlibeyrd disetrtibeucttiioon-nb abseyd dapipsrtoraicbhu. tion-based approach.
3.2. StatisticalTests
3.2.T Shteasetimsteitchaold sTiedsetnst ify the outliers through statistical hypothesis tests, which are
involved with null hypothesis and alternative hypothesis. In general, null hypothesis
These methods identify the outliers through statistical hypothesis tests, which are
claims a statement about the data population, while the alternative hypothesis rejects
iitn[v4,5o,2lv9]e.dE xawmiitnhin gnwuhlel thheyr panootuhteliesrisis apnredse natlintetrhneadtaitvasee thisypposostibhleesbiysu. siInng general, null hypothesis
thisstrategy. Test-basedmethodsmostlyrelyonstandarddeviationandassumethatthe
claims a statement about the data population, while the alternative hypothesis rejects it
datafollowarelativelynormaldistribution. Inthispaper,mostapplicabletests,including
D[4o,e5rf,f2e9l,]P.e Eircxea,Cmhainuvinenget ,wDihxeonth,aenrd aGnru bobus,talrieerre visie wperde,swehnicth icna ntbheea pdpaliteadsoent is possible by using this
geomechanicaldata.
strategy. Test-based methods mostly rely on standard deviation and assume that the data
3f.o2.l1l.oDwoe raff erle’slaTetsitvely normal distribution. In this paper, most applicable tests, including Do-
erffDelo,e rPffeeil’rsctees, tCwhasaduevveelnopeetd, bDyiDxooenrf,f ealnind1 9G67rutobidbesn,t iafyreh igrhevexiterwemeedo,u twliehrsi.ch can be applied on geo-
Thistestmaybelessapplicableingeomechanicalstudiesbecauseitidentifieshighextreme
mechanical data.
outliersonly[61]. Themethodstartsbycalculatingthemeanandstandarddeviationofthe
datasetregardlessofthemaximumvalue(X ). Then,whetherX istheoutlierornotis
n n
checkedbydeterminingthethresholdvalue(X )(Figure8). IfX isidentifiedasanoutlier,
3.2.1. Doerffel’s Test A n
thenthetestisre-run,focusingonthesecondhighestvalue(X n−1 ),toidentifythenext
outlier,Dasoiellruffstrealt’esd tinesFtig wurea6s. dTheev“egl”oppaeradm ebteyr oDfDoeoerrffffeell’s itnes t1c9a6n7b etcoa lciudleatnedtify high extreme outliers.
basedonsamplesize,asshowninFigure9.
This test may be less applicable in geomechanical studies because it identifies high ex-
treme outliers only [61]. The method starts by calculating the mean and standard devia-
tion of the dataset regardless of the maximum value (X ). Then, whether X is the outlier
n n
or not is checked by determining the threshold value (X ) (Figure 8). If X is identified as
A n
an outlier, then the test is re-run, focusing on the second highest value (X ), to identify
n−1
the next outlier, as illustrated in Figure 6. The “𝑔” parameter of Doerffel’s test can be
calculated based on sample size, as shown in Figure 9.

Geotechnics 2023, 3, FOR PEER REVIEW 10
GGeoetoetcehcnhnicisc s2022032,3 3,,3 FOR PEER REVIEW 1308 4
FFiigguurree 88.. PPrroocceedduurree ooff oouuttlliieerr ddeetteeccttiioonn bbyy uussee ooff DDooeerrffffeell’’ss tteesstt..
Figure 8. Procedure of outlier detection by use of Doerffel’s test.
F F i F g iig u gu r u e rr ee 9 9 . 9 . D . DD ooe o ree ffrrfe ffflee ’ls l’’ ss d di d aii gaa rgg arr maamm fo ff roo rr th tthe h ee “ g““g” g ”” p pa par a arr maamm etee ett ree rr in iin n tw ttww oo o c occon onfi nfid fide d neenc n ecc ee le ll veeve v lee sll ss (5 (( %55%% a naand nd d 1 1% 1%% ) )a ) ad ado dop opt p ett deed d
frff orrom omm D DD ooe o ree ffrrfe ffflee l[ l 6 [[61 61] 1 .] ]..
DDooeerrffffeell’’ss tetesstti sisu suesfeufluiln inci vciilvailn danmd inmininginegn geinngeeinrienegriancgr oascsrnosusm neuromuesraopups liacpaptiloicnas-.
Doerffel’s test is useful in civil and mining engineering across numerous applica-
Atifornase.i Aetfraal.e[i 6e2t] aul.t i[l6iz2e] duttihliezteedc hthneiq tueechtonitqrueaet ttoh etrirearto cthkebiur rrsotcdkabtuabrsats deawtaitbhasceo nwfiidthe nccoenifin-
tions. Afraei et al. [62] utilized the technique to treat their rockburst database with confi-
tdweoncdei fifner tewntos dceiffnaerrieonst. sMceonreaorivoesr., Mtheorteeostvhera,s tphreo tveisdte hdaas rperlioavbildeemd eath roedliafobrled meteetrhmoidn ifnogr
dence in two different scenarios. Moreover, the test has provided a reliable method for
udnecteerrmtaiinnitnyga unndcceorrtareincttyin agnsdo icloprareractminegt esrosil[ 3p4a]r.aImnemteinrsi n[g34e]n. gInin meeinriinngg, ethnigsinmeeetrhinogd, hthaiss
determining uncertainty and correcting soil parameters [34]. In mining engineering, this
amlseothboeden hianss atrlsuom beenetna lininstcruonmdeuncttailn ign gceoonldougicctainlgd agteaoalongailcyasli sdatotai daennatlyifsyisa troe aidsethnatitfyh aavreeaas
method has also been instrumental in conducting geological data analysis to identify areas
hthigaht hliakveeli ha ohoigdho lfikcoelnihtaoiondin ogf vcaolnutaabinleinmg evtaalludaebpleo smites,taals deevpidoesintcs,e adsi nevaidsetundceydc ionn ad ustcuteddy
that have a high likelihood of containing valuable metal deposits, as evidenced in a study
inIran’sKiviregion[63].
conducted in Iran’s Kivi region [63].
conducted in Iran’s Kivi region [63].
3.2.2. Peirce’sTest
3.2.2. Peirce’s Test
3.2.2. Peirce’s Test
ThePeircecriterioniswidelyacknowledgedasthepioneeringoutlierdetectionmethod
The Peirce criterion is widely acknowledged as the pioneering outlier detection
The Peirce criterion is widely acknowledged as the pioneering outlier detection
inthehistoryofstatisticsforunivariatedata.Itreliesontheabsolutedifferencebetweenthe
method in the history of statistics for univariate data. It relies on the absolute difference
m
e
e
x
t
t
h
re
o
m
d
e
in
v a
t
l
h
u
e
e
h(i
x
st)o
a
ry
n d
of
t h
s
e
ta
m
tis
e
t
a
i
n
cs
. I
f
f
o
t
r
h
u
e
n
a
i
b
v
s
a
o
r
l
i
u
a
t
t
e
e
d
d
i
a
ff
t
e
a
r
.
e
I
n
t
c
r
e
el
i
i
s
e
g
s
r
o
e
n
at
t
e
h
r
e
t h
a
a
b
n
so
th
lu
e
t
(
e
R
d×iff
S
e
)
r
,
e
s
n
p
c
e
e
c -
t
b
hw
i e
t
b fi
e h
t e
h
w e
e
t
(
d
i
w
𝑅 c
e
( h 𝑅
e i e
×
n n e
w ×
n E
𝑆
t
a
h
)
q
𝑆
t
,s
e u h
) s , a
a e
p
e
s d
t x
e p
e i
o
o t
c
x
e p
r n
i
t
c
e
fit
ri
i
m
e
( e
e fi
2
d
m
d e
e 1
d i
) e
in
v ,
n i
a t v
n v
h
E
l a u
a
e
q E
l
r
n e u
u q i o
e x
a u
(
u
𝑥
i t a
(
is
(cid:3036)i 𝑥
o t
s )
i fi
(cid:3036)
n o
) a a
e n
n
(l
n a
2 d (
d o n
1 2 s
u
)
d
1
t
,o
t
)
h l
tf
t
,
i
h
e h e
s t e h
e
t
r m
un e
[ m
d
8
n
e
𝑥
a ]
y
e .
(cid:3036)
n
𝑥
a
[
T
(cid:3036)
. n
6i s
h I
4
.
i
f i
s ]a
I s
.
f t
n a
h t
T
t
n
e e
o
h
h
s
u
e
o
t
e
a
t u
i b a
rl
s
i t e
s b
e l
a o
l i
s
re e
p l o
v
u
r [
p l
8 a
t u
[
l e
]n
i
8
t
.
c e
t ]
d a
T . e
b i d
h T
ff
q
l i
i h
e
u
ff e
s i
r
a
u e
s t
e
te
r p
i
n
t
e
so e
c n
t
t
n s
o e c
i t s i
e 6 i
i s
s
s a
0 i
s
s
p
g
a
s
h p p
r a g
o
e m
l p
r
wi
a e
c l
p t
i
a
na
e
c
l t
b
r
a
e e
b l b
s r t
ee
h
l
o
l
t
e uo
a h n
wp
n
u
a ly
p
n
:
,
to 60 samples only, which was adopted in various fields of study [64]. The relevant equa-
to 60 samples only, which was adopted in various fields of study [64]. The relevant equa-
tio ti n o n is i s s h s o h w ow n n b e b l e o l w ow : : if : |x −X | > R×S → x isanoutlier (21)
i m i

Geotechnics 2023, 3, FOR PEER REVIEW 11
Geotechnics2023,3 385
𝑖𝑓: |𝑥 −𝑋 |>𝑅×𝑆 →𝑥 𝑖𝑠 𝑎𝑛 𝑜𝑢𝑡𝑙𝑖𝑒𝑟 (21)
(cid:3036) (cid:3040) (cid:3036)
where “R” is the ratio of the maximum allowable deviation of a datapoint from the mean
where“R”istheratioofthemaximumallowabledeviationofadatapointfromthemean
to the standard deviation (S), which can be obtained from Peirce’s table [65]. Peirce’s test
to the standard deviation (S), which can be obtained from Peirce’s table [65]. Peirce’s
is not commonly utilized in civil and mining engineering, and the literature on the subject
testisnotcommonlyutilizedincivilandminingengineering,andtheliteratureonthe
is scarce. However, Borosnyói [66] examined the variability of in situ rebound hardness
subject is scarce. However, Borosnyói [66] examined the variability of in situ rebound
testing of concrete by using Peirce’s test. Additionally, Retamales et al. [67] utilized
hardness testing of concrete by using Peirce’s test. Additionally, Retamales et al. [67]
Peirce’s test to improve fragility curves in a seismic study of a building with cold-formed
utilized Peirce’s test to improve fragility curves in a seismic study of a building with
steel-framed gypsum partition walls.
cold-formedsteel-framedgypsumpartitionwalls.
3.23..32.. 3C.hCahuavuevneent’est ’TseTset st
SiSmimilairla tro tPoeiPreceir’cse t’esstt,e tsht,ist hmisetmhoedth uosdesu mseesanm aenadn satnadndsatardn ddaervdiadtieovni.a Htioonw.evHeor,w thevise r,
tetsht iiss taepstpilsicaapbplel ifcoarb ulepf otor u10p0t0o s1a0m00plseasm [6p8l]e.s C[6h8a]u.vCehnaeut’vs etnesett ’aslltoeswtsa lolonwlys oonnel yruonn eperur n
daptearsedta atansde tinavnodlvinesv ocalvlceuslcaatilncugl athtien gstathnedastradnizdeadrd dizevediadtieovni afrtoiomn fthroem mtehaenm (𝜏e)a fnor( τa)nf oerx-an
treemxtere vmaeluvea aluneda cnodmcpoamripnagr iint gwiittwh itthhet hcreitcirciatli cvaallvuael u(Te)( To)f oCfhCahuavuevneent’es t’tsabtaleb,l ew,hwihchic his is
babsaesde donon ththee ssaammppllee ssiizzee ((sseeee GGuulle teta la.l[.6 9[6])9.]I)f. τIf is𝜏 girse agtreeratthear nthTa,nth Ten, tthheisnv tahluise visalfluaeg gise d
flaagsgaendo aust aliner o(uEtqliuear t(iEoqnu(a2t2i)o)n[ 7(02]2.)) [70].
|𝑥 −𝑋 |
if : 𝑖𝑓 τ : 𝜏 = =|x(cid:3036) i − 𝑆 X(cid:3040) m |> > 𝑇 T → → 𝑥 (cid:3036) 𝑖 x 𝑠 𝑎 i 𝑛 s 𝑜 a 𝑢 n 𝑡𝑙 o 𝑖 u 𝑒𝑟 tl ier (2 ( 2 2 ) 2)
i
S
Chauvenet’s test is widely used in geotechnical engineering to distinguish and elim-
Chauvenet’stestiswidelyusedingeotechnicalengineeringtodistinguishandelimi-
inate faulty or inconsistent data, such as anomalies of rock strength measurements ob-
natefaultyorinconsistentdata,suchasanomaliesofrockstrengthmeasurementsobtained
tained using the Schmidt hammer test [24–26] and reinforced concrete data in laboratory
usingtheSchmidthammertest[24–26]andreinforcedconcretedatainlaboratoryfatigue
fatigue studies [71–73]. The test is also employed in seismic studies to identify and remove
studies[71–73]. Thetestisalsoemployedinseismicstudiestoidentifyandremoveout-
outliers from a set of ground motion records (accelerograms) [74], thus making it critical
liersfromasetofgroundmotionrecords(accelerograms)[74],thusmakingitcriticalto
to achieving accurate and reliable results in these applications.
achievingaccurateandreliableresultsintheseapplications.
3.2.4. Dixon’s Test
3.2.4. Dixon’sTest
Dixon’s outlier tests have been rarely applied due to the sample size limitation (up
Dixon’soutliertestshavebeenrarelyappliedduetothesamplesizelimitation(up
to 30) [75]. Verma et al. [76] enhanced these tests by extending the applicability for larger
to30)[75]. Vermaetal.[76]enhancedthesetestsbyextendingtheapplicabilityforlarger
sample sizes up to 1000. The tests are classified in two groups: the ratio of ranges and the
samplesizesupto1000. Thetestsareclassifiedintwogroups: theratioofrangesandthe
truncated means [76]. Figure 10 shows the procedure of Dixon’s tests based on the number
truncatedmeans[76]. Figure10showstheprocedureofDixon’stestsbasedonthenumber
of suspicious values. As shown in Table 2, the test statistics (TS) in each test is determined
ofsuspiciousvalues. AsshowninTable2,theteststatistics(TS)ineachtestisdetermined
and compared with the associated critical values, as calculated by Appendix in Verma et
and compared with the associated critical values, as calculated by Appendix in Verma
al. [76]. Similar to other test-based methods, if the TS is greater than the critical value, then
etal.[76]. Similartoothertest-basedmethods,iftheTSisgreaterthanthecriticalvalue,
the suspicious value is an outlier.
thenthesuspiciousvalueisanoutlier.
Figure10.TheflowchartofoutlierdetectionbymeansofDixon’stest.

Geotechnics2023,3 386
Table 2. The proposed relationships for determining the upper- and lower-bound Dixon’s test
statistics:theratioofrangesmethod(T7,T9-T12)andthetruncatedmeansmethod(T4)[76].
Test
Upper-BoundTestStatistic(TS) Lower-BoundTestStatistic(TS) TestedValues
Code
T7 TS7= Xn
X
−
n −
X(
X
n−
1
1) NotApplicable Xn
T9 TS9u = Xn X − n − X( X n− 2 1) TS9 l = X( X n− 2 − 1) − X1 X1 Xn,X 1
T10 TS10u = Xn X − n − X( X n− 3 1) TS10 l = X X n− 2 − 2 − X X 1 1 Xn,X 1
T11 TS11up = Xn X − n − X( X n− 1 2) TS11 lp = X X n 3 − − X X 1 1 X 1 ,X 2 , Xn,X n−1
T12 TS12up = Xn X − n − X( X n− 2 2) TS12 lp = X( X n− 3 − 1) − X1 X1 X 1 ,X 2 , Xn,X n−1
T13 TS13up = Xn X − n − X( X n− 3 2) TS12 lp = X( X n− 3 − 2) − X1 X1 X 1 ,X 2 , Xn,X n−1
TS4 = S 1 2 , S2 =∑n−1(cid:0) X −X (cid:1)2 ,S2 =
1l S2 i=1 i 1
∑n (cid:0) X −X (cid:1)2 , (cid:104) X= ∑ i n =1 Xi,X = ∑ i n =2 Xi (cid:105) X 1
i=2 i 1 n 1 n−1
Lower TS4 2l = S ( 2 S 1, 2 2), S ( 2 1,2) =∑ i n =3 (cid:16) X i −X(1,2) (cid:17)2 , (cid:104) X(1,2) = ∑ n i n = − 3 2 Xi (cid:105) X 1 ,X 2
bound
TS4 3l = S ( 2 1 S , 2 2,3), S ( 2 1,2,3) =∑ i n =4 (cid:16) X i −X(1,2,3) (cid:17)2 , (cid:104) X(1,2,3) = ∑ n i n = − 4 3 Xi (cid:105) X 1 ,X 2 ,X 3
S2
TS4 = (1,2,3,4),
4l S2 X ,X ,X , X
S
(
2
1,2,3,4)
=∑
i
n
=5
(cid:16) X
i
−X(1,2,3,4) (cid:17)2 , (cid:104) X(1,2,3,4) = ∑
n
i n =
−
5
4
Xi (cid:105) 1 2 3 4
T4 TS4 = S n 2 , S2 =∑n−1(cid:0) X −X (cid:1)2 ,S2
1u =∑ S2 n−1(cid:0) X − i X =1 (cid:1)2 , i (cid:20) X= ∑ i n =1 n Xi,X = ∑ i n = − 1 1Xi (cid:21) Xn
i=1 i n n n n−1
TS4 2u = S ( 2 n S ,n 2 −1), S ( 2 n,n−1) =∑ i n = − 1 2 (cid:16) X i −X(n,n−1) (cid:17)2 , (cid:20) X(n,n−1) = ∑ n i n = − − 1 2 2 Xi (cid:21) Xn,X n−1
Upper S2
bound TS4 3u = =∑ (n i n , = n − S − 1 2 3 1, (cid:16) n− X 2) i , − , S X ( 2 n ( , n n ,n − − 1 1 , ,n n − − 2 2 ) ) (cid:17)2 , (cid:20) X(n,n−1,n−2) = ∑ n i n = − − 1 3 3 Xi (cid:21) Xn,X n−1 ,X n−2
S2
TS4 = (n,n−1,n−2,n−3),, S2
4u =∑ i n = − 1 4 (cid:16) S2 X i −X(n,n ( − n, 1, n n − − 1 2 , ,n n − − 3 2 ) ,n (cid:17) − 2 3 , ) (cid:20) X(n,n−1,n−2,n−3) = ∑ n i n = − − 1 4 4 Xi (cid:21) Xn,X n−1 ,X n−2 , X n−3
Thepresentedsubscriptsu,l,up,andlpareupper,lower,upperpair,andlowerpairvalues,respectively.
Dixon’stestisnotcommonlyusedincivilandminingengineering,butitcaneffec-
tivelyidentifyandremoveoutliersinwaterengineeringdata,particularlyinpiezometric
measurements[77]. Kimetal.[78]evaluatedsoildataaccuracybyusingthistest, thus
facilitatingstatisticaladjustmentsthathelpimproveengineeringdecisions.
3.2.5. Grubbs’Test
Grubbs[79]introducedadeviation-basedapproachthatassumesanormalityforthe
data,whichiswhyitmaybelessappropriatefornon-normaldatasets. Theoutliersare
detected by calculating the test statistics (G ) for the lower and upper bounds by
statistics
usingmeanandstandarddeviation. AsshowninEquations(23)and(24),x andx are
1 n
minimumandmaximumvaluesinthedataset,respectively,whicharecalledoutliersiftheir
G aregreaterthantheassociatedcriticalvalues. Grubbs’testdoesnothaveasample
statistics
sizelimitationforcalculatingthecriticalvalues(G ),andtheycanbedeterminedfor
critical
variousconfidencelevels(α)sothatthedatasetscanbeanalyzedbyconsideringdifferent

Geotechnics2023,3 387
probabilities (see Equation (25)) [79]. In Equation (25), “t” and n are the value of the
Student’st-distributionandthesamplesize,respectively.
X −x
Forlowerbound → G = m 1 (23)
statistic
S
x −X
Forupperbound → G = n m (24)
statistic
S
(cid:118)
G =
(n
√
−1)
(cid:117)
(cid:117)
(cid:116)
t2
(α/n,n−2)
(25)
Critical n n−2+t2
(α/n,n−2)
SeveralgeomechanicalstudiesappliedGrubbs’test[80]. Intheundergroundmining
field,thistestwasconductedtotreatthehang-upandsecondarybreakingvulnerability
datacollectedfordrawpointsinaminingoperation,ensuringmoreaccurateresults[81]. In
addition,thismethodwassuccessfullyutilizedtocorrectinsituconegeotechnicaltests
andevaluatetheshearstrengthparametersintriaxialtesting[82,83].
4. EvaluationofApplicabilityofOutlierMethodsinGeomechanics
Ingeomechanicaldata,theselectionofbestoutlierdetectionmethodshouldbeac-
companiedbyanengineeringjudgmentconsideringthecharacteristicsofthedataandthe
desiredoutcomeoftheanalysis. AsillustratedinFigure11,whenthesuitabilityofusing
outlierdetectionmethodsforanalyzinggeomechanicaldataisassessed,severalkeyfactors
shouldbetakenintoconsideration.
• Animportantfactortoconsiderinthesuitabilityofoutlierdetectionmethodsisthe
shapeofdatadistribution. Geomechanicaldataaregenerallyassumedtobenormally
distributed. Inreality,however,laboratorytestresultssuchasUCSvaluesnaturally
show large variations, which leads them to be greatly skewed. Thus, the visual
shapeofthedatafrequenciesshouldbeprimarilyanalyzed. Certainoutlierdetection
methods, suchasDoerffel, Chauvenet, andGrubbs, aresuitableforsymmetrically
distributeddataonly[38,68,79]. Manyofthemostapplicablemethodscanbeusedfor
eithersymmetricorasymmetricdistributions. Althoughmostfencelabelingmethods
donotexplicitlyconsiderthedatadistribution,theyrelyonseveralstatisticsthatare
relatedtothedistribution. Therefore,methodswithnodistributionlimitationsmaybe
bettersuitedforgeomechanicaldata.
• Whenoutlierdetectionmethodsareevaluated,theirsensitivitytoextremevaluesis
animportantdetailtoconsider. Deviation-basedoutliermethods,whichincorporate
standarddeviationintheirformulas,aremoresensitivetothepresenceofextreme
valuesinthedataset[4,37]. Thus,theymaynotbesuitableforanalyzinggeomechani-
caldata. However,someapproachessuchasIQR-basedmethodsexhibitrobustness
againstoutliers. Inaddition,methodsthatusethemedianvalueinsteadofthemean
valuearegenerallylesssusceptibletoviolationsofthedataset[35].
• Thenumberofsamplesinageomechanicaldatasetalsoaffectstheapplicabilityof
outlierdetectionmethods.Whilegeomechanicaldatasetsmaynothavealargenumber
ofsamples,certainstatisticaltestssuchasPeirce’stestcannotbeappliedtosample
sizesgreaterthan60[29]. Forlargerdatasets,IQR-andmedian-basedmethodsare
moresuitablebecausetheycanbeappliedtoanysamplesizewithoutbeinginfluenced
byextremedatapoints[36].
• Geomechanicaldatatendtobeskewedbecauseoftheirsignificantinherentvariability,
whichiswhyaproperoutliermethodshouldaddresstheeffectofskewness. However,
thereareafewmethodssuchasMCboxplot,SIQRrule,andthemixoftheSIQRand
IQRmethodswhichconsidertheskewnessbymodifyingthefences[31,41]. Further-
more,thedistribution-basedapproachindirectlytakesthedataskewnessintoaccount
becauseitfocusesonthedistributiontailsandcanidentifyextremeoutliersthatare

Geotechnics 2023, 3, FOR PEER REVIEW 14
• Geomechanical data tend to be skewed because of their significant inherent variabil-
ity, which is why a proper outlier method should address the effect of skewness.
However, there are a few methods such as MC boxplot, SIQR rule, and the mix of the
Geotechnics2023,3 SIQR and IQR methods which consider the skewness by modifying the fences [31,4318]8.
Furthermore, the distribution-based approach indirectly takes the data skewness into
account because it focuses on the distribution tails and can identify extreme outliers
that are far away from the rest of the data. However, many outlier methods are still
farawayfromtherestofthedata. However,manyoutliermethodsarestillusedfor
used for heavily skewed data.
heavilyskeweddata.
FFiigguurree 1111.. FFlloowwcchhaarrtt ooff aapppplliiccaabbiilliittyy ooff oouuttlliieerr ddeetteeccttiioonn mmeetthhooddss ffoorr ggeeoommeecchhaanniiccaall ddaattaa..
ComparisonofVariousOutlierDetectionMethods
Comparison of Various Outlier Detection Methods
Tocomparetheperformanceofthemethods,weappliedthereviewedoutlierdetec-
To compare the performance of the methods, we applied the reviewed outlier detec-
tionmethodsonactualdataoftheuniaxialcompressivestrength(UCS)ofrocksamples
tion methods on actual data of the uniaxial compressive strength (UCS) of rock samples
extractedfromWestwoodMineinQuebec,Canada. Figure12representstheprocessof
extracted from Westwood Mine in Quebec, Canada. Figure 12 represents the process of
theUCStestonarocksample. Thedatasetcomprised157sampleswithawiderangeof
the UCS test on a rock sample. The dataset comprised 157 samples with a wide range of
values,spanningfrom32.10MPato371.10MPa. Intheselectionofanappropriateoutlier
values, spanning from 32.10 MPa to 371.10 MPa. In the selection of an appropriate outlier
detectionmethodforUCSdata,animportantdetailtoconsideristheexpectedmechanical
detection method for UCS data, an important detail to consider is the expected mechanical
behavioroftherocktypeinthedataset,whichinthiscaseconsistsofmetamorphicrocks.
Tbaebhlaev3ioprr oefs ethnets rtohcekr teyspuelt sino tfhael ldoautatlsieert, dwehteiccthi oinn tmheist hcoadses caopnpsliisetds oonf mtheetaUmCoSrpdhatica .rAocfktesr.
Tapabplley i3n pgraelsleonutst ltihere mreesuthltosd osfo anll tohuetlUieCr Sdedtaetcat,iowne mheatvheoudtsi laizpepdlitehde ocno nthfied UenCcSe dinattear. vAaflteorf
aeapcphlyminegth aolld otuotldierar wmeathcoomdsp oanri stohne UamCoSn dgattah,e wvea rhioavues umteiltihzoedd st.hTe hceoncofindfiendceen cinetienrtvearlv oafl
einadchic amteesthaorde ltioa bdlrearwan ag ceoomfpUaCriSsovna laumeso,nwgi tthhea nvayrvioaulus emsefathlloindgs.o Tuhtsei dcoentfihdisernacneg ientbeerivnagl
icnodnisciadteerse ad raeslioaubtleli errasn.gMe eotfh UodCsSs vuaclhueass, Pweiitrhce aannyd vsaeluqeuse nfatlilailnfge nocuetssiwdee rtehiusn rsaunigtaeb bleeifnogr
cthoensUidCeSredda taas boeuctaliuesrse. oMfeththeoldarsg seuscahm aps lPeesirizcee. aHndo wseeqvueer,nitniatlh feensceelesc wtioerne oufnaspupitraobpleri afoter
tmhee tUhoCdSs dfoartat hbeecUaCuSsed oaft ath,teh lealrogwe esramanpdleu spizpee.r Hthorwesehvoelrd, ivna ltuhees ssehleocutilodnb oefa alipgpnreodpwriaitthe
mroectkhmodesc hfoarn itchsep UriCnSci pdlaetsa,b tehcea uloswenere gaantdiv uepUpCerS tvharleusehsoaldre vmaleuaensi nshgoleuslsd. Abes aillliugsntreadt ewditihn
rFoigcku rmee1c3h,acneirctsa ipnrimnceitphloeds sb,escuacuhsea sneTguakteivye’s UbCoSx pvlaoltu(euss ainreg m3eIaQnRinagnledss2.. 2AIsQ ilRlu),st3rMateAdD ien,
Fanigdur3eS D13,,m cearytanino tmbeetahboldest, osudcehte acst oTuutkleieyr’ss ibnotxhpelolto w(uesrintgh r3e sIhQoRld anddu e2.t2o ItQheRi)r, n3eMgAatDivee,
vanaldu e3.SDTh, mereafyo nreo,tr boec kabmlee cthoa dneictescpt roiuntcliipelress inar tehoef logwreeart tihmrpesohrotaldnc deuine tdoe ttehremir inneinggattihvee
vmaoluree. sTuhitearbelfeorme,e rtohcokd smfeocrhtahneicgs eporminecciphalensi caarle doaf tag.reIant iamdpdoitritoann,ceth ien sduegtgeremstiendinlgo wtheer
mthorerseh osulditaobflteh emUeCthSovdasl ufeor( 0t.h78e) gesetoimmaetcehdanbiycathl edmatoad. iIfine dadbdoixtpiolont, (tmheix soufgSgIQesRteadn dloIwQeRr
tmhreethshoodl)dm oafy thneo tUrCepSr evsaelunte a(0r.e7a8s)o ensatbimleaUteCdS bvya ltuhee fmoroadirfioecdk sbaomxpplloet. (Hmoiwx eovf eSrI,QthRe aMnCd
IbQoxRp mloet,th2oMdA) mDea,ya nnodt 2rSeDprmeseetnhto ad rseparsoovniadbelde UreCasSo vnaalbulee ftohrr eas hroocldk ss,anmampleel.y H,3o2w.2e9v<erU, tChSe
<M2C7 1b.o0x4p,4lo9t.,8 25M<AUDCeS, a<n2d4 29S.7D5 ,manetdho4d0.s8 p6r<ovUidCeSd< re2a7s0o.3n0a,brlee stphercetsihvoelldy.s,W neamalesloy,a 3p2p.2li9e d<
UthCeSd <is 2tr7i1b.u04ti,o 4n9-.b85a s<e UdCmSe <th 2o4d9.7o5n, athned U40C.8S6d <a UtaC.SIn < t2h7i0s.3m0e, rthesopde,cwtiveefilyrs. tWceo naldsuo catpedpltiehde
Athned deirsstorinb–uDtiaornli-nbgasgeodo mdneethsos-do fo-fin ttthees tUtoCSd edtaetram. iInne tthhise mmeotshtofidtt, ewded fiisrtsrti bcuotnidonusctfeodr tthhee
dataset. Thetestshowedthatthedatafollownormalandlogisticdistributions. Then,we
determinedtheassociatedCDFgraphs,asillustratedinFigure14. Thethresholdvalues
ofUCS(fences)shouldbecomputedbasedontheconfidencelevel(0.05)toidentifythe
outliers,anddatapointsbeyondthisrangewereassumedasoutliers,aspresentedinTa-
ble3. Thecalculatedconfidenceintervalofthedistribution-basedmethodseemslogical. In
statisticaltests,wemayonlyusethenumberofdetectedoutliersofeachmethodtoselect
themostappropriateoutliertechnique. However, weobservedthatDoerffel’stestwas

|     | Geotechnics 2023, 3, FOR PEER REVIEW   |     |     |     |     |     |     |     |     | 15  |
| --- | -------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Anderson–Darling goodness-of-fit test to determine the most fitted distributions for the
dataset. The test showed that the data follow normal and logistic distributions. Then, we
determined the associated CDF graphs, as illustrated in Figure 14. The threshold values
of UCS (fences) should be computed based on the confidence level (0.05) to identify the
outliers, and datapoints beyond this range were assumed as outliers, as presented in Table
3. The calculated confidence interval of the distribution-based method seems logical. In
Geotechnics2023,3 statistical tests, we may only use the number of detected outliers of each metho3d89 to select
the most appropriate outlier technique. However, we observed that Doerffel’s test was not
able to detect outliers in the lower threshold, which is a vital limitation for an outlier
mnoettahbolde ttoo dtreeteactt tohuet lgieerosminetchhealnoiwcaelr dtharteas.h Soelvde,rwahl imchetishaodvsit,a slulicmhi taast iDonixfoonr a(nraotiuot loiefr ranges),
Cmheathuovdetnoettr,e Zat-stchoergee, oamnedc hmaondiciafiledda tZa.-sSceovreera, lwmeerteh otodos ,csounchsearsvDatiixvoen i(nra ltaiobeolfinragn tghees) ,outliers,
as they rarely considered the extreme UCS values as outliers.  Chauvenet,Z-score,andmodifiedZ-score,weretooconservativeinlabelingtheoutliers,
astheyrarelyconsideredtheextremeUCSvaluesasoutliers.
Geotechnics 2023, 3, FOR PEER REVIEW   16

|                              | 2MADe method      |     |     |     | 49.85 < UCS < 249.75              |     |     | 3   | 12  |     |
| ---------------------------- | ----------------- | --- | --- | --- | --------------------------------- | --- | --- | --- | --- | --- |
|                              | 3MADe method      |     |     |     | −0.13 < UCS < 349.71              |     |     | 0   | 1   |     |
|                              | 2SD method        |     |     |     | 40.86 < UCS < 270.30              |     |     | 1   | 8   |     |
|                              | 3SD method        |     |     |     | −16.50 < UCS < 327.67             |     |     | 0   | 2   |     |
|                              | Z-score           |     |     |     | −3.00 < Z-score < +3.00           |     |     | 0   | 2   |     |
|                              | Modified Z-score  |     |     |     | −3.50 < modified Z-score < +3.50  |     |     | 0   | 2   |     |
| Distribution-based approach  |                   |     |     |     | 43.15 < UCS < 268.00              |     |     | 1   | 9   |     |
|                              | Doerffel’s test   |     |     |     |                                   |     |     | NA  | 1   |     |
|                              | Peirce’s test     |     |     |     |                                   |     |     | NA  | NA  |     |
Chauvenet’s test  Statistical tests identify outliers based on  0  1
Dixon’s test (ratio of ranges)  statistical hypotheses  0  0
| Dixon’s test (truncated means)  |     |     |     |     |     |     |     | 4   |   0  |     |
| ------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- |
Grubbs’ test  FFiigguurree 1122..T Thheer orockcks asmamplpeleex terxatcrtaedctferdom frothme Wthees tWweosotdwMoiondNe :MA(ai) nree:c (eaiv) erdecseaimvNepdlAe ;s (abm)spalme;p (lbe)a sfatemrple after
* Not applicable. tthhee pprreeppaarraatitoion;n(;c (,dc,)db)e bfoerfeoaren danafdte arfttheer UthCeS UteCstS. test.
Table 3. The results of outlier detection methods applied on the actual UCS dataset (note: LB and
UB are the lower and upper bounds of the dataset, respectively).
Number of Outliers
|     |     | Outlier Detection Method   |                    |     |     | Confidence Interval (MPa)  |       |     |     |     |
| --- | --- | -------------------------- | ------------------ | --- | --- | -------------------------- | ----- | --- | --- | --- |
|     |     |                            |                    |     |     |                            |       |     | LB  | UB  |
|     |     | Tukey’s boxplot (1.5 IQR)  |                    |     |     | 26.10 < UCS < 266.10       |       |     | 0   | 10  |
|     |     | Tukey’s boxplot (3.0 IQR)  |                    |     |     | −63.90 < UCS < 356.10      |       |     | 0   | 1   |
|     |     | Tukey’s boxplot (2.2 IQR)  |                    |     |     | −15.90 < UCS < 308.10      |       |     | 0   | 2   |
|     |     |                            | Log boxplot        |     |     | 15.34 < UCS < 276.86       |       |     | 0   | 5   |
|     |     |                            | Sequential fences  |     |     |                            | NA *  |     | NA  | NA  |
|     |     |                            | Median rule        |     |     | 11.80 < UCS < 287.80       |       |     | 0   | 4   |
|     |     |                            | MC boxplot         |     |     | 32.29 < UCS < 271.04       |       |     | 0   | 8   |
|     |     |                            | SIQR rule          |     |     | 15.00 < UCS < 255.00       |       |     | 0   | 11  |
|     |     | Mix of SIQR and IQR        |                    |     |     | 0.78 < UCS < 246.34        |       |     | 0   | 13  |

Figure 13. The estimated confidence ranges for the UCS data calculated by various outlier detection
Figure13. TheestimatedconfidencerangesfortheUCSdatacalculatedbyvariousoutlierdetec-
methods.
|     |     |     |     | tionmethods. |     |     |     |     |     |     |
| --- | --- | --- | --- | ------------ | --- | --- | --- | --- | --- | --- |
1
0.9
0.8
0.7
ytilibaborP
0.6
0.5
Normal
0.4
Logistic
0.3
0.2
0.1
0
|     |     |     |     | 0   | 100 | 200 | 300 | 400 |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
UCS (MPa)

Figure 14. The CDF diagram of most fitted distributions on the UCS data.

| Geotechnics 2023, 3, FOR PEER REVIEW   |     |     |     |     |     |     |     | 16  |
| -------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
  Geotechnics2023,3 390
|     | 2MADe method  |     | 49.85 < UCS < 249.75  |     |     |     | 3   | 12  |
| --- | ------------- | --- | --------------------- | --- | --- | --- | --- | --- |
Table3.TheresultsofoutlierdetectionmethodsappliedontheactualUCSdataset(note:LBandUB
|     | 3MADe method  |     | −0.13 < UCS < 349.71  |     |     |     | 0   | 1   |
| --- | ------------- | --- | --------------------- | --- | --- | --- | --- | --- |
arethelowerandupperboundsofthedataset,respectively).
|     | 2SD method  |     | 40.86 < UCS < 270.30   |     |     |                    | 1   | 8   |
| --- | ----------- | --- | ---------------------- | --- | --- | ------------------ | --- | --- |
|     | 3SD method  |     | −16.50 < UCS < 327.67  |     |     | Numb0e rofOutliers |     | 2   |
ConfidenceInterval(MPa)
OutlierDetectionMethod Z-score  −3.00 < Z-score < +3.00  0  U2B
LB
|                              | Modified Z-score  |     | −3.50 < modified Z-score < +3.50  |     |     |     | 0   | 2   |
| ---------------------------- | ----------------- | --- | --------------------------------- | --- | --- | --- | --- | --- |
| Tukey’sboxplot(1.5IQR)       |                   |     | 26.10<UCS<266.10                  |     |     | 0   |     | 10  |
| Distribution-based approach  |                   |     | 43.15 < UCS < 268.00              |     |     |     | 1   | 9   |
| Tukey’sboxplot(3.0IQR)       |                   |     | −63.90<UCS<356.10                 |     |     | 0   |     | 1   |
|                              | Doerffel’s test   |     |                                   |     |     |     | NA  | 1   |
| Tukey’sboxplot(2.2IQR)       |                   |     | −15.90<UCS<308.10                 |     |     | 0   |     | 2   |
|                              | Peirce’s test     |     |                                   |     |     |     | NA  | NA  |
|                              | Logboxplot        |     | 15.34<UCS<276.86                  |     |     | 0   |     | 5   |
Chauvenet’s test  Statistical tests identify outliers based on  0  1
Dixon’Sse tqeusetn (triaatlifoe nocfe rsanges)  stNatAis*tical hypotheses  NA 0  NA0
Dixon’s teMste (dtriaunnrcualteed means)  11.80<UCS<287.80 0 4  40
|     | GMrCubbbosx’p tleostt  |     | 32.29<UCS<271.04 |     |     | 0   | NA  | N8A  |
| --- | ---------------------- | --- | ---------------- | --- | --- | --- | --- | ---- |
* Not applicable.
|                            | SIQRrule        |                                       | 15.00<UCS<255.00            |     |     | 0   |     | 11  |
| -------------------------- | --------------- | ------------------------------------- | --------------------------- | --- | --- | --- | --- | --- |
|                            | MixofSIQRandIQR |                                       | 0.78<UCS<246.34             |     |     | 0   |     | 13  |
|                            | 2MADemethod     |                                       | 49.85<UCS<249.75            |     |     | 3   |     | 12  |
|                            | 3MADemethod     |                                       | −0.13<UCS<349.71            |     |     | 0   |     | 1   |
|                            | 2SDmethod       |                                       | 40.86<UCS<270.30            |     |     | 1   |     | 8   |
|                            | 3SDmethod       |                                       | −16.50<UCS<327.67           |     |     | 0   |     | 2   |
|                            | Z-score         |                                       | −3.00<Z-score<+3.00         |     |     | 0   |     | 2   |
|                            | ModifiedZ-score |                                       | −3.50<modifiedZ-score<+3.50 |     |     | 0   |     | 2   |
| Distribution-basedapproach |                 |                                       | 43.15<UCS<268.00            |     |     | 1   |     | 9   |
|                            | Doerffel’stest  |                                       |                             |     |     | NA  |     | 1   |
|                            | Peirce’stest    |                                       |                             |     |     | NA  |     | NA  |
|                            | Chauvenet’stest | Statisticaltestsidentifyoutliersbased |                             |     |     | 0   |     | 1   |
onstatisticalhypotheses
| Dixon’stest(ratioofranges)  |     |     |     |     |     | 0   |     | 0   |
| --------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dixon’stest(truncatedmeans) |     |     |     |     |     | 4   |     | 0   |

|     | Grubbs’test |     |     |     |     | NA  |     | NA  |
| --- | ----------- | --- | --- | --- | --- | --- | --- | --- |
Figure 13. The estimated confidence ranges for the UCS data calculated by various outlier detection
me*thNoodtsa.p plicable.
1
0.9
0.8
0.7
ytilibaborP
0.6
0.5
Normal
0.4
Logistic
0.3
0.2
0.1
0
|     |     | 0   | 100 | 200 | 300 |     | 400 |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
UCS (MPa)
Figure14.TheCDFdiagramofmostfitteddistributionsontheUCSdata.
Figure 14. The CDF diagram of most fitted distributions on the UCS data.

Geotechnics2023,3 391
Notably,theselectionofappropriatesoftwareforidentifyingoutliersingeomechanical
datasetsdependsonthepractitioner’sspecificrequirementsandpreferences,aswellas
thecomplexityofthedataandtheoutlierdetectionmethodemployed. Variouscomputer
programs offer built-in functions for outlier detection, such as boxplots, Z-scores, and
modifiedZ-scores,whichcanfacilitatethedatatreatmentprocessandaidgeomechanical
practitioners in identifying outliers in their laboratory or field data. Popular software
optionsingeomechanicsincludeMicrosoftExcelandits@Riskadd-intool,Minitab,SPSS,
andMATLAB[84–87].
5. Discussion
Datatreatmentprocessesandoutlierdetectionmethodscansometimesbeunderval-
uedingeomechanicalprojectswheretheremaynotbeasignificantamountoflabdatato
analyze. However,inaccurateorunreliabledatacanleadtofaultydesigndecisionsthat
increasetheriskofsafetyhazards,projectdelays,andcatastrophicfailure. Conductingtests
onrocksamplesiscostly,butmakingdesigndecisionsoninaccuratedatacanincureven
highercosts. Therefore,anessentialstepforengineersandpractitionersistoprioritizethe
datatreatmentprocess,includingtheselectionofappropriateoutlierdetectionmethods
ingeomechanicalprojects. Byusingappropriateoutlierdetectionmethods,engineerscan
obtainamoreaccuraterepresentationofthetruerangeofvariationintheirdataandmake
moreinformeddesigndecisions. Thisapproachcanleadtomoreefficientdesignsandcost
savingswithoutcompromisingsafetyorreliability.
Theselectionofanappropriateoutlierdetectionmethodingeomechanicalprojects
dependsonvariousfactorssuchasdatadistribution,samplesize,andotherconsiderations.
Each method has its own advantages and disadvantages. Statistical methods rely on a
statisticalmodelofthedataandhypothesistestingtodeterminewhetheradatapointisan
outlierornot. Oneofthemainadvantagesofstatisticalmethodsistheirabilitytoprovidea
clearstatisticalbasisforidentifyingoutliers,whichisparticularlyusefulwhendealingwith
largedatasets. However,certainstatisticaltestssuchasPeirceandGrubbsarenotsuitable
forlargesamplesizes,whileDoerffel’stestcannotdetectoutliersinthelowerbound,which
can be a significant drawback. In addition, statistical techniques have limitations with
non-symmetricalorskeweddatadistribution,thusposingchallengestotheselectionofan
appropriatestatisticalmodel,whichmayresultinmisidentifyingoutliers.
Conversely,fencelabelingmethodsareoftenpopularamonggeomechanicalpractition-
ersbecausetheymostlyprovidegraphicalrepresentations,suchasboxplotsorscatterplots,
rather than relying solely on statistical methods. These methods can also be robust to
largedatavariations,especiallytheonesthatusethemedianandMADastoolstodefine
thefences.
Geomechanical datasets can often exhibit significant uncertainties because of the
complexnatureofrockformation,makingIQR-andmedian-basedmethodsparticularly
suitableforidentifyingoutliers. Accurateanalysisandcharacterizationofrockproperties
dependontheidentificationandtreatmentofoutliers,makingoutlierdetectionmethods
anessentialpartofgeomechanicaldataanalysis. Whendealingwithnormallydistributed
data, SD-based methods are simple and user-friendly options for detecting outliers in
geomechanical data. However, if the data do not follow a normal distribution, then
distribution-basedmethodsmaybemoreeffectivebecausetheyidentifyoutliersonthe
basisofthebehaviorofextremevaluesandarethusausefultoolfordatasetswithskewed
orheavy-taileddistributions.
The IQR-based methods are well known in geomechanics, with Tukey’s boxplot
beingapopulartoolbecauseofitsabilitytoprovideavisualrepresentationofthedata
distribution,whichmakesidentifyingoutliersandunderstandingtheoverallpatternofthe
dataeasier. However,Tukey’sboxplothaslimitationsbecauseitreliesonasinglefenceto
identifyoutliers,whichmaynotbesuitableforcertaingeomechanicaldatasets. Modified
boxplotssuchasthesequentialfencesmethodhavebeendevelopedtoaddressthisissue.

Geotechnics2023,3 392
Thesequentialfencesmethodfacilitatesthecreationofmultiplefencesforthedata,
potentiallyprovidingmorereliableidentificationofoutliers. Byutilizingasequenceof
fences,thesequentialfencesmethodcanbettercapturethedistributionofthedataand
identifyoutliersthatmaybemissedbyothermethods. However,thesequentialfences
methodislimitedtodatasetswithasamplesizeoflessthan100.
Furthermore,thetraditionalboxplothasalimitationinheavilyskeweddatabecauseit
doesnotconsidertheskewness. Modifiedboxplotsaredesignedtoaddressthelimitations
of traditional boxplots by incorporating robust tools such as the SIQR or MC function,
whichallowtheskewnessanddefinitionoffencelimitstobecomputed. Thisapproachis
particularlybeneficialinthecaseofheavilyskeweddatabecauseitcanprovidepractitioners
withmoreaccurateresults.Modifiedboxplotsaremoresensitivetooutliersthantraditional
boxplotsbecausetheycanidentifyoutlierslocatedfarfromthemedianorinthetailsofthe
distribution. However,constructingandinterpretingmodifiedboxplotsmayrequiremore
advancedstatisticaltechniques.
6. Conclusions
Inthisreview,wethoroughlyanalyzedvariousoutlierdetectionmethodsavailablein
theliteratureandproposedamethodologyforcategorizingandassessingtheirsuitability
forgeomechanicaldata. Weclassifiedtheoutlierdetectionmethodsintotwomaincate-
gories: fencelabelingmethodsandstatisticaltests. Fencelabelingmethodsidentifyoutliers
bydefiningupperandlowerthresholdsandbyconsideringanydatapointoutsidethis
rangeasanoutlier. Statisticaltestsutilizehypothesistestingbycomparingtheteststatistics
withthecorrespondingcriticalvaluetoidentifyoutliers.
Animportantdetailtonoteisthattheeffectivenessofthesemethodslargelydepends
onthenatureofgeomechanicaldataandrequiresengineeringjudgmenttodeterminethe
mostappropriatemethod. Therefore,arecommendedapproachwhenchoosinganappro-
priateoutlierdetectionmethodistoconsiderthespecificcharacteristicsofthedata. Wealso
developedaflowcharttoguidegeomechanicalpractitionersinselectingtheappropriate
outlierdetectionmethodbasedontheirspecificneedsandthecomplexityoftheirdata.
Thisflowcharttakesintoaccountimportantconsiderationsforgeomechanicaldataand
canbeusedasahelpfultoolforpractitionersinidentifyingoutliersintheirlaboratoryor
fielddata.
Theapplicabilityofthesemethodsingeomechanicaldatahasbeenevaluated,and
we found that statistical tests are not as effective in detecting outliers, because of their
inabilitytohandleskeweddataandlimitedsamplesizes. However,modifiedIQR-based
methods,suchastheMCboxplotandSIQRrule,appeartobethemostaccurateoutlier
detectionmethodsingeomechanicaldatabecausetheytakeintoaccountthesignificant
impactofskewnessinoutlierdetection. Thisreviewpaperprovidesvaluableinsightsinto
theselectionandapplicationofoutlierdetectionmethodsforgeomechanicaldata,thus
possiblyfacilitatingaccuratedataanalysisandinterpretation. Futureresearchcanfurther
investigateandimproveuponthesefindingstodevelopmorerobustandeffectiveoutlier
detectionmethodsforgeomechanicaldata.
AuthorContributions:Conceptualization,B.D.andA.S.;methodology,B.D.andA.S.;software,B.D.;
validation,B.D.,A.S.andS.H.;investigation,B.D.;writing—originaldraftpreparation,B.D.;review
andediting,B.D.,S.H.andA.S.;supervision,A.S.andS.H.Allauthorshavereadandagreedtothe
publishedversionofthemanuscript.
Funding:TheauthorswouldliketothanktheNaturalSciencesandEngineeringResearchCouncilof
Canada(NSERC),IAMGOLDCorporation,andWestwoodmineforsupportingandfundingthis
research(NSERCgrantnumber:RDCPJ520428–17),andtheauthorsarealsothankfulforNSERC
discoveryfunding:RGPIN-2019-06693.
DataAvailabilityStatement:Notapplicable.
ConflictsofInterest:Theauthorsdeclarenoconflictofinterest.

Geotechnics2023,3 393
Nomenclature
Xm Mean
S Standarddeviation
n Samplesize
IQR Interquartilerange
SIQR Semi-interquartilerangeforlowerthreshold
L
SIQR Semi-interquartilerangeforupperthreshold
U
f Lowerfence
L
f Upperfence
U
Q Firstquartile
1
Q Secondquartileormedian
2
Q Thirdquartile
3
t Student’st-distribution
d Degreeoffreedom
f
αnm Probability
MC Medcouple
MAD Medianabsolutedeviation
UCS Uniaxialcompressivestrength
CDF Cumulativedistributionfunction
References
1. Mazraehli,M.;Zare,S.Anapplicationofuncertaintyanalysistorockmasspropertiescharacterizationatporphyrycoppermines.
Bull.Eng.Geol.Environ.2020,79,3721–3739.[CrossRef]
2. Han,L.;Wang,L.;Zhang,W.QuantificationofstatisticaluncertaintiesofrockstrengthparametersusingBayesian-basedMarkov
ChainMonteCarlomethod. InProceedingsoftheIOPConferenceSeries: EarthandEnvironmentalScience,Beijing,China,
19–21November2020;IOPPublishing:Bristol,UK,2020;Volume570,p.032051.
3. ConnorLangford,J.;Diederichs,M.S.QuantifyinguncertaintyinHoek–Brownintactstrengthenvelopes.Int.J.RockMech.Min.
Sci.2015,74,91–102.[CrossRef]
4. Barbato,G.;Barini,E.;Genta,G.;Levi,R.Featuresandperformanceofsomeoutlierdetectionmethods.J.Appl.Stat.2011,38,
2133–2149.[CrossRef]
5. Saleem,S.;Aslam,M.;Shaukat,M.R.Areviewandempiricalcomparisonofunivariateoutlierdetectionmethods.Pak.J.Stat.
2021,37,447–462.
6. Kannan,K.S.;Manoj,K.;Arumugam,S.Labelingmethodsforidentifyingoutliers.Int.J.Stat.Syst.2015,10,231–238.
7. Hadi,A.S.;Imon,A.R.;Werner,M.Detectionofoutliers.WileyInterdiscip.Rev.Comput.Stat.2009,1,57–70.[CrossRef]
8. Peirce,B.Criterionfortherejectionofdoubtfulobservations.Astron.J.1852,2,161–163.[CrossRef]
9. Tiryaki,B.Predictingintactrockstrengthformechanicalexcavationusingmultivariatestatistics,artificialneuralnetworks,and
regressiontrees.Eng.Geol.2008,99,51–60.[CrossRef]
10. Heidarzadeh,S.;Saeidi,A.;Lavoie,C.;Rouleau,A.Geomechanicalcharacterizationofaheterogenousrockmassusinggeological
andlaboratorytestresults:AcasestudyoftheNiobecMine,Quebec(Canada).SNAppl.Sci.2021,3,640.[CrossRef]
11. ShiraniFaradonbeh,R.;Taheri,A.;Karakus,M.Thepropensityoftheover-stressedrockmassestodifferentfailuremechanisms
basedonahybridprobabilisticapproach.Tunn.Undergr.SpaceTechnol.2022,119,104214.[CrossRef]
12. Bozorgzadeh,N.;Dolowy-Busch,M.;Harrison,J.P.ObtainingRobustEstimatesofRockStrengthforRockEngineeringDesign.In
Proceedingsofthe13thISRMInternationalCongressofRockMechanics,Montreal,QC,Canada,10–13May2015.
13. Xue,Y.;Bai,C.;Qiu,D.;Kong,F.;Li,Z.Predictingrockburstwithdatabaseusingparticleswarmoptimizationandextreme
learningmachine.Tunn.Undergr.SpaceTechnol.2020,98,103287.[CrossRef]
14. Roy,J.;Eberhardt,E.;Bewick,R.;Campbell,R.ApplicationofDataAnalysisTechniquestoIdentifyRockburstMechanisms,
Triggers,andContributingFactorsinCaveMining.RockMech.RockEng.2023,56,2967–3002.[CrossRef]
15. Zhang,Q.;Liu,C.;Guo,S.;Wang,W.;Luo,H.EvaluationofrockburstintensityofcloudmodelbasedonCRITICmethodand
orderrelationanalysismethod.Res.Sq.2022.[CrossRef]
16. Lin,S.;Zheng,H.;Han,C.;Han,B.;Li,W.Evaluationandpredictionofslopestabilityusingmachinelearningapproaches.Front.
Struct.Civ.Eng.2021,15,821–833.[CrossRef]
17. Manouchehrian,A.;Gholamnejad,J.;Sharifzadeh,M.Developmentofamodelforanalysisofslopestabilityforcircularmode
failureusinggeneticalgorithm.Environ.EarthSci.2014,71,1267–1277.[CrossRef]
18. Zhou,J.;Li,E.;Yang,S.;Wang,M.;Shi,X.;Yao,S.;Mitri,H.S.Slopestabilitypredictionforcircularmodefailureusinggradient
boostingmachineapproachbasedonanupdateddatabaseofcasehistories.Saf.Sci.2019,118,505–518.[CrossRef]
19. Tomaszewski,D.;Rapin´ski,J.;Stolecki,L.;S´mieja,M.SwitchingEdgeDetectorasatoolforseismiceventsdetectionbasedon
GNSStimeseries.Arch.Min.Sci.2022,67,317–332.

Geotechnics2023,3 394
20. Hunt,R.E.GeotechnicalEngineeringInvestigationHandbook;CRCPress:BocaRaton,FL,USA,2005.
21. Pan,J.;Bai,Z.;Cao,Y.;Zhou,W.;Wang,J.Influenceofsoilphysicalpropertiesandvegetationcoverageatdifferentslopeaspects
inareclaimeddump.Environ.Sci.Pollut.Res.2017,24,23953–23965.[CrossRef]
22. Shao,Z.;Armaghani,D.J.;Bejarbaneh,B.Y.;Mu’azu,M.;Mohamad,E.T.Estimatingthefrictionangleofblackshalecorespecimens
withhybrid-ANNapproaches.Measurement2019,145,744–755.[CrossRef]
23. Li,S.;Wang,Y.;Xie,X.PredictionofUniaxialCompressionStrengthofLimestoneBasedonthePointLoadStrengthandSVM
Model.Minerals2021,11,1387.[CrossRef]
24. Bolla,A.;Paronuzzi,P.UCSfieldestimationofintactrockusingtheSchmidthammer:Anewempiricalapproach.InProceedings
oftheIOPConferenceSeries:EarthandEnvironmentalScience,Turin,Italy,20–25September2021;p.012014.
25. Goktan,R.; Gunes,N.AcomparativestudyofSchmidthammertestingprocedureswithreferencetorockcuttingmachine
performanceprediction.Int.J.RockMech.Min.Sci.2005,42,466–472.[CrossRef]
26. Goktan,R.;Ayday,C.AsuggestedimprovementtotheSchmidtreboundhardnessISRMsuggestedmethodwithparticular
referencetorockmachineability.Int.J.RockMech.Min.Sci.1993,30,321–322.[CrossRef]
27. Dindarloo,S.R.;Siami-Irdemoosa,E.Maximumsurfacesettlementbasedclassificationofshallowtunnelsinsoftground.Tunn.
Undergr.SpaceTechnol.2015,49,320–327.[CrossRef]
28. Carmona,S.;Molins,C.;Aguado,A.;Mora,F.DistributionoffibersinSFRCsegmentsfortunnellinings.Tunn.Undergr.Space
Technol.2016,51,238–249.[CrossRef]
29. Seo,S.AReviewandComparisonofMethodsforDetectingOutliersinUnivariateDataSets. Master’sThesis,Universityof
Pittsburgh,Pittsburgh,PA,USA,2006.
30. Tukey, J.W. Exploratory Data Analysis; Addison-wesley series in behavioral science-quantitative methods; Addison-Wesley:
Reading,MA,USA,1977.
31. Walker,M.L.;Dovoedo,Y.H.;Chakraborti,S.;Hilton,C.W.AnImprovedBoxplotforUnivariateData.Am.Stat.2018,72,348–353.
[CrossRef]
32. Petrone,P.;Allocca,V.;Fusco,F.;Incontri,P.;DeVita,P.Engineeringgeological3Dmodelingandgeotechnicalcharacterizationin
theframeworkoftechnicalrulesforgeotechnicaldesign:ThecasestudyoftheNola’slogisticplant(southernItaly).Bull.Eng.
Geol.Environ.2023,82,12.[CrossRef]
33. Almeida,A.P.;Liu,J.StatisticalevaluationofdesignmethodsformicropilesinOntariosoils.DFIJ.J.DeepFound.Inst.2018,12,
133–146.[CrossRef]
34. Sanou,A.-G.;Saeidi,A.;Heidarzadeh,S.;Chavali,R.V.P.;Samti,H.E.;Rouleau,A.GeotechnicalParametersofLandslide-Prone
LaflammeSeaDeposits,Canada:UncertaintiesandCorrelations.Geosciences2022,12,297.[CrossRef]
35. Hoaglin, D.C.; Iglewicz, B.Fine-TuningSomeResistantRulesforOutlierLabeling. J.Am. Stat. Assoc. 1987, 82, 1147–1149.
[CrossRef]
36. Dawson,R.Howsignificantisaboxplotoutlier?J.Stat.Educ.2011.[CrossRef]
37. Gignac,G.How2statsbook(OnlineEdition1),Chapter2;Perth,Australia.2019.Availableonline:https://www.how2statsbook.
com(accessedon29March2023).
38. Schwertman,N.C.;deSilva,R.Identifyingoutlierswithsequentialfences.Comput.Stat.DataAnal.2007,51,3800–3810.[CrossRef]
39. Carling,K.Resistantoutlierrulesandthenon-Gaussiancase.Comput.Stat.DataAnal.2000,33,249–258.[CrossRef]
40. Kimber,A.Exploratorydataanalysisforpossiblycensoreddatafromskeweddistributions.J.R.Stat.Soc.Ser.CAppl.Stat.1990,
39,21–30.[CrossRef]
41. Hubert, M.; Vandervieren, E.Anadjustedboxplotforskeweddistributions. Comput. Stat. DataAnal. 2008, 52, 5186–5201.
[CrossRef]
42. Barnett,O.;Cohen,A.Thehistogramandboxplotforthedisplayoflifetimedata.J.Comput.Graph.Stat.2000,9,759–778.
43. Dovoedo,Y.;Chakraborti,S.Boxplot-basedoutlierdetectionforthelocation-scalefamily.Commun.Stat.Simul.Comput.2015,44,
1492–1513.[CrossRef]
44. Romão,X.; Vasanelli,E.IdentificationandProcessingofOutliers. InNon-DestructiveInSituStrengthAssessmentofConcrete:
PracticalApplicationoftheRILEMTC249-ISCRecommendations;Springer:Berlin/Heidelberg,Germany,2021;pp.161–180.
45. Yang,M.;Wang,R.;Li,M.;Liao,M.APSItargetscharacterizationapproachtointerpretingsurfacedisplacementsignals:Acase
studyoftheShanghaimetrotunnels.RemoteSens.Environ.2022,280,113150.[CrossRef]
46. Azad,S.T.;Moghaddassi,N.;Sayehbani,M.DigitalShorelineAnalysisSystemimprovementforuncertaindatadetectionin
measurements.Environ.Monit.Assess.2022,194,646.[CrossRef]
47. Olewuezi,N.Noteonthecomparisonofsomeoutlierlabelingtechniques.J.Math.Stat.2011,7,353–355.
48. Duchnowski,R.Median-basedestimatesandtheirapplicationincontrollingreferencemarkstability. J.Surv. Eng. 2010,136,
47–52.[CrossRef]
49. Hussain,I.;Uddin,M.FunctionalandmultivariatehydrologicaldatavisualizationandoutlierdetectionofSukkurBarrage.Int.J.
Comput.Appl.2019,178,20–29.[CrossRef]
50. Choi,S.-I.;Shim,S.;Kong,S.-M.;Kim,Y.B.;Lee,S.-W.EfficiencyAnalysisofFilter-BasedCalibrationTechniquetoImproveTunnel
MeasurementReliability.KSCEJ.Civ.Eng.2022,26,2926–2938.[CrossRef]
51. Iglewicz,B.;Hoaglin,D.C.HowtoDetectandHandleOutliers;AsqPress:Milwaukee,WI,USA,1993;Volume16.

Geotechnics2023,3 395
52. Wah,W.S.L.;Owen,J.S.;Chen,Y.-T.;Elamin,A.;Roberts,G.W.Removalofmaskingeffectfordamagedetectionofstructures.Eng.
Struct.2019,183,646–661.
53. Kottegoda,N.T.;Rosso,R.AppliedStatisticsforCivilandEnvironmentalEngineers;BlackwellPublishing:Hoboken,NJ,USA,2008.
54. Kor,K.;Ertekin,S.;Yamanlar,S.;Altun,G.Penetrationratepredictioninheterogeneousformations:Ageomechanicalapproach
throughmachinelearning.J.Pet.Sci.Eng.2021,207,109138.[CrossRef]
55. Yang,H.;Song,K.;Zhou,J.Automatedrecognitionmodelofgeomechanicalinformationbasedonoperationaldataoftunneling
boringmachines.RockMech.RockEng.2022,55,1499–1516.[CrossRef]
56. Kamari,A.;Khaksar-Manshad,A.;Gharagheizi,F.;Mohammadi,A.H.;Ashoori,S.Robustmodelforthedeterminationofwax
depositioninoilsystems.Ind.Eng.Chem.Res.2013,52,15664–15672.[CrossRef]
57. Monteiro,D.D.;Duque,M.M.;Chaves,G.S.;FerreiraFilho,V.M.;Baioco,J.S.Usingdataanalyticstoquantifytheimpactof
productiontestuncertaintyonoilflowrateforecast.OilGasSci.Technol.Rev.D’ifpEnerg.Nouv.2020,75,7.[CrossRef]
58. Shaygan,K.;Jamshidi,S.Predictionofrateofpenetrationindirectionaldrillingusingdataminingtechniques.GeoenergySci.Eng.
2023,221,111293.[CrossRef]
59. Gumbel,E.StatisticsofExtremes;ColumbiaUniversityPress:NewYork,NY,USA,1958.
60. Barnett,V.;Lewis,T.OutliersinStatisticalData;Wiley:NewYork,NY,USA,1994;Volume3.
61. Doerffel,K.DieStatistischeAuswertungvonAnalysenergebnissen;Springer:Berlin,Germany,1967;Volume2.
62. Afraei,S.;Shahriar,K.;Madani,S.H.Statisticalanalysisofrock-bursteventsinundergroundminesandexcavationstopresent
reasonabledata-drivenpredictors.J.Stat.Comput.Simul.2017,87,3336–3376.[CrossRef]
63. Adel,S.;Mansour,Z.;Ardeshir,H.Geochemicalbehaviorinvestigationbasedonk-meansandartificialneuralnetworkprediction
fortitaniumandzinc,Kiviregion,Iran.Bull.TomskPolytech.Univ.GeoAssetsEng.2021,332,113–125.
64. Rochim,A.F.R.F.Chauvenet’sCriterion,Peirce’sCriterion,andThompson’sCriterion(LiteraturesReview). Availableonline:
https://www.researchgate.net/publication/299829851(accessedon21March2016).
65. Ross,S.M.Peirce’scriterionfortheeliminationofsuspectexperimentaldata.J.Eng.Technol.2003,20,38–41.
66. Borosnyói,A.Variabilitycasestudybasedonin-situreboundhardnesstestingofconcrete:Part1.Statisticalanalysisofinherent
variabilityparameters.Építöanyag(Online)2014,66,85.[CrossRef]
67. Retamales,R.; Davies,R.; Mosqueda,G.; Filiatrault,A.Experimentalseismicfragilityofcold-formedsteelframedgypsum
partitionwalls.J.Struct.Eng.2013,139,1285–1293.[CrossRef]
68. Chauvenet,W.AManualofSphericalandPracticalAstronomy,(SphericalAstronomy),5thed.;DoverPublication:NewYork,NY,
USA,1960;Volume1.
69. Gul,M.;Kotak,Y.;Muneer,T.;Ivanova,S.Enhancementofalbedoforsolarenergygainwithparticularemphasisonovercast
skies.Energies2018,11,2881.[CrossRef]
70. Limb,B.J.;Work,D.G.;Hodson,J.;Smith,B.L.TheInefficacyofChauvenet’sCriterionforEliminationofDataPoints.J.Fluids
Eng.2017,139,054501.[CrossRef]
71. García,A.;Castro-Fresno,D.;Polanco,J.;Thomas,C.Abrasivewearevolutioninconcretepavements.RoadMater.PavementDes.
2012,13,534–548.[CrossRef]
72. Mohammadi,Y.;Kaushik,S.Flexuralfatigue-lifedistributionsofplainandfibrousconcreteatvariousstresslevels.J.Mater.Civ.
Eng.2005,17,650–658.[CrossRef]
73. Bawa,S.;Singh,S.P.Analysisoffatiguelifeofhybridfibrereinforcedself-compactingconcrete.Proc.Inst.Civ.Eng.2020,173,
251–260.[CrossRef]
74. Muscolino,G.;Genovese,F.;Sofi,A.Reliabilityboundsforstructuralsystemssubjectedtoasetofrecordedaccelerogramsleading
toimpreciseseismicpowerspectrum.ASCE-ASMEJ.RiskUncertain.Eng.Syst.PartACiv.Eng.2022,8,04022009.[CrossRef]
75. Dixon,W.J.Analysisofextremevalues.Ann.Math.Stat.1950,21,488–506.[CrossRef]
76. Verma,S.P.;Quiroz-Ruiz,A.;Díaz-González,L.Criticalvaluesfor33discordancytestvariantsforoutliersinnormalsamplesup
tosizes1000,andapplicationsinqualitycontrolinEarthSciences.Rev.Mex.DeCienc.Geológicas2008,25,82–96.
77. Lach,S.Theapplicationofselectedstatisticaltestsinthedetectionandremovalofoutliersinwaterengineeringdatabasedon
theexampleofpiezometricmeasurementsattheDobczycedamovertheperiod2012–2016.InProceedingsoftheE3SWebof
Conferences,Krakow,Poland,7–8June2018.
78. Kim,H.-S.;Kim,H.-K.;Shin,S.-Y.;Chung,C.-K.Applicationofstatisticalgeo-spatialinformationtechnologytosoilstratification
intheSeoulmetropolitanarea.GeoriskAssess.Manag.RiskEng.Syst.Geohazards2012,6,221–228.[CrossRef]
79. Grubbs,F.E.SampleCriteriaforTestingOutlyingObservations.Ann.Math.Stat.1950,21,27–58.[CrossRef]
80. Bao,Y.;Song,C.;Wang,W.;Ye,T.;Wang,L.;Yu,L.DamageDetectionofBridgeStructureBasedonSVM.Math.Probl.Eng.2013,
2013,490372.[CrossRef]
81. Garces,D.;Rebolledo,H.;Miranda,P.Incorporatingvulnerabilityofhang-upsandsecondarybreakingtodrawpointsavailability
forshort-termcaveplans, ElTenientemine. InProceedingsoftheMassMin2020: ProceedingsoftheEighthInternational
Conference&ExhibitiononMassMining,Santiago,Chile,9–12December2020;pp.988–1001.
82. Wei,F.Grosserroreliminationandindexdeterminationofshearingstrengthparametersintriaxialtest.InProceedingsofthe
AppliedMechanicsandMaterials,Wuhan,China,24–25August2013;TransTechPublications:Stafa-Zurich,Switzerland,2013;
Volume353,pp.152–158.

Geotechnics2023,3 396
83. Lu,H.;Li,H.;Meng,X.SpatialVariabilityoftheMechanicalParametersofHigh-Water-ContentSoilBasedonaDual-BridgeCPT
Test.Water2022,14,343.[CrossRef]
84. @Risk;PalisadeCorporation,2022.Availableonline:https://www.palisade.com/risk/(accessedon29March2023).
85. Minitab;Minitab,LLC,2021.Availableonline:https://www.minitab.com/(accessedon29March2023).
86. IBMSPSSStatisticsforWindows;IBMCorp:NewYork,NY,USA,2022.
87. MATLABR2022a;MathWorks:Natick,MA,USA,2022.
Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s)andcontributor(s)andnotofMDPIand/ortheeditor(s).MDPIand/ortheeditor(s)disclaimresponsibilityforanyinjuryto
peopleorpropertyresultingfromanyideas,methods,instructionsorproductsreferredtointhecontent.