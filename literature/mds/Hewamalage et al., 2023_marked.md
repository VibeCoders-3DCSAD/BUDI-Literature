---
conversion_metadata:
  converted_at: "2026-11-18T13:48:05Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Hewamalage et al., 2023.pdf"
  source_pdf_sha256: "8d138cafe41a7d0ee656e62bf4d80372eabd90af4cce3889f9a55ccae4f7b92a"
  page_count: 45
  markdown_char_count: 233123
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

Data Mining and Knowledge Discovery (2023) 37:788–832
https://doi.org/10.1007/s10618-022-00894-5

Forecast evaluation for data scientists: common pitfalls and
best practices

Hansika Hewamalage1 · Klaus Ackermann2 · Christoph Bergmeir3

Received: 4 April 2022 / Accepted: 7 November 2022 / Published online: 2 December 2022
© The Author(s) 2022

Abstract
Recent trends in the Machine Learning (ML) and in particular Deep Learning (DL)
domains have demonstrated that with the availability of massive amounts of time
series, ML and DL techniques are competitive in time series forecasting. Neverthe-
less, the different forms of non-stationarities associated with time series challenge
the capabilities of data-driven ML models. Furthermore, due to the domain of fore-
casting being fostered mainly by statisticians and econometricians over the years,
the concepts related to forecast evaluation are not the mainstream knowledge among
ML researchers. We demonstrate in our work that as a consequence, ML researchers
oftentimes adopt ﬂawed evaluation practices which results in spurious conclusions
suggesting methods that are not competitive in reality to be seemingly competitive.
Therefore, in this work we provide a tutorial-like compilation of the details associated
with forecast evaluation. This way, we intend to impart the information associated
with forecast evaluation to ﬁt the context of ML, as means of bridging the knowledge
gap between traditional methods of forecasting and adopting current state-of-the-art
ML techniques.We elaborate the details of the different problematic characteristics of
time series such as non-normality and non-stationarities and how they are associated
with common pitfalls in forecast evaluation. Best practices in forecast evaluation are
outlined with respect to the different steps such as data partitioning, error calculation,

Responsible editor: Eamonn Keogh

B Christoph Bergmeir

Christoph.Bergmeir@monash.edu

Hansika Hewamalage
h.hewamalage@unsw.edu.au

Klaus Ackermann
Klaus.Ackermann@monash.edu

1

2

School of Computer Science & Engineering, University of New South Wales, Sydney, Australia

SoDa Labs and Department of Econometrics & Business Statistics, Monash Business School,
Monash University, Melbourne, Australia

3 Department of Data Science and AI, Faculty of IT, Monash University, Melbourne, Australia

123

---

<!-- PAGE 2 -->

Forecast evaluation for...

789

statistical testing, and others. Further guidelines are also provided along selecting valid
and suitable error measures depending on the speciﬁc characteristics of the dataset at
hand.

Keywords Time series forecasting · Forecast evaluation

1 Introduction

In the present era of Big Data, Machine Learning (ML) and Deep Learning (DL)
based techniques are driving the automatic decision making in many domains such
as Natural Language Processing (NLP) or Time Series Classiﬁcation (TSC, Bagnall
et al. 2016; Fawaz et al. 2019). Although ﬁelds such as NLP and Computer Vision
have heavily been dominated by ML and DL based techniques for decades by now, this
has hardly been the case for the ﬁeld of forecasting, until very recently. Forecasting
was traditionally the ﬁeld of statisticians and econometricians. However, with massive
scales of data being collected nowadays, ML and DL has now emerged as the state
of the art for many forecasting tasks. Furthermore, with many companies hiring data
scientists, often these data scientists are tasked with forecasting. Therefore, now in
many situations practitioners tasked with forecasting have a good background in ML
and data science, but are less aware of the decades of research in the forecasting space.
This involves many aspects of the process of forecasting, from the point of data pre-
processing, building models to ﬁnal forecast evaluation. Due to the self-supervised
and sequential nature of forecasting tasks, it is often associated with many pitfalls that
usual ML practitioners are not aware of. The usage of bad evaluation practices worsens
this problem since they are not clearly distinguishing the truly competitive methods
from the inferior ones by avoiding spurious results. Evaluating the performance of
models is key to the development of concepts and practices in any domain. Hence, in
this particular work, we focus on the evaluation of point forecasts as a key step in the
overall process of forecasting.

The general process of forecast evaluation involves employing a number of models
having different characteristics, training them on a training dataset and then applying
them on a validation set afterwards. Then, model selection may be performed by eval-
uating on the validation set to select the best models. Otherwise, ensemble models
may be developed instead, by combining the forecasts from all the different models,
and usually a ﬁnal evaluation is then performed on a test set (Godahewa et al. 2021).
In research areas such as classiﬁcation and regression, there are well-established stan-
dard practices for evaluation. Data partitioning is performed by using a standard k-fold
Cross-Validation (CV) to tune the model hyperparameters based on the error on a vali-
dation set, the model with the best hyperparameter combination is tested on the testing
set, standard error measures such as squared errors, absolute errors or precision, recall,
or area under the curve are computed and ﬁnally the best models are selected. These
best methods may continue to deliver reasonable predictions for a certain problem
task, i.e., they generalize well, under the assumption that there are no changes of the
distribution of the underlying data, which otherwise would need to be addressed as

123

---

<!-- PAGE 3 -->

790

H. Hewamalage et al.

concept drift (Webb et al. 2016; Ghomeshi et al. 2019; Ikonomovska et al. 2010) or
non-stationarity.

In contrast, evaluating forecasting models can be a surprisingly complicated task,
already for point forecasting. Data partitioning has many different options in the con-
text of forecasting, including ﬁxed origin, rolling origin evaluation and other CV
setups as well as controversial arguments associated with them. Due to the inherent
dependency, non-stationarity and non-normality of time series, these choices are com-
plex. Also, most error measures are susceptible to break down under certain of these
conditions. Other considerations are whether to summarize errors across all available
time series or consider different steps of the forecast horizon separately etc. As a
consequence, we regularly come across papers in top Artiﬁcial Intelligence (AI)/ML
conferences and journals (even winning best paper awards) that use inadequate and
misleading benchmark methods for comparison (e.g., non-seasonal models for long-
term forecasting on seasonal series), others that use mean absolute percentage error
(MAPE) for evaluation with series, e.g., with values in the [−1, 1] interval because
the authors think the MAPE is a somewhat generic “time series error measure”, even
though MAPE is clearly inadequate in such settings. Other works make statements
along the lines of Auto-Regressive Integrated Moving Average (ARIMA) being able
to tackle non-stationarity whereas ML models can’t, neglecting that the only thing
ARIMA does is a differencing of the series as a pre-processing step to address non-
stationarity. A step that can easily be done as preprocessing for any ML method as
well. In other works, we see methods compared using Mean Absolute Error (MAE)
as the error measure, and only the proposed method by those authors is trained with
L1 loss, all other competitors with L2 loss, which leads to unfair comparisons as the
L1 loss optimizes towards MAE, whereas the L2 loss optimizes towards Root Mean
Squared Error (RMSE). Many other works evaluate on a handful of somewhat ran-
domly picked time series and then show plots of forecasts versus actuals as “proof” of
how well their method works, without considering simple benchmarks or meaningful
error measures, and other similar problems. Also, frequently forecasting competitions
and research works introduce new evaluation measures and methodologies, some-
times neglecting the prior research, e.g., by seemingly not understanding that dividing
a series by its mean will not solve scaling issues for many types of non-stationarities
(e.g., strong trends). Thus, there is no generally accepted standard for forecast eval-
uation in every possible scenario. This gap has harmed the evaluation practices used
along with ML methods for forecasting signiﬁcantly in the past. It is damaging the
area currently, with spurious results in many papers, with researchers new to the ﬁeld
not being able to distinguish between methods that work and methods that don’t, and
the associated waste of resources.

Overall, this article makes an effort in the direction of raising awareness among ML
practitioners regarding the best practices and pitfalls associated with the different steps
of the point forecast evaluation process. Similar exhaustive efforts have been taken
in the literature to review, formally deﬁne and categorize other important concepts
in the ML domain such as concept drift (Webb et al. 2016), concept drift adapta-
tion (Gama et al. 2014) and mining statistically sound patterns from data (Hämäläinen
and Webb 2019). In the time series space, less comprehensive and/or systematic works
in the direction of certain aspects of our work exist. Cerqueira et al. (2020) have per-

123

---

<!-- PAGE 4 -->

Forecast evaluation for...

791

formed empirical studies using different data partitioning and performance estimation
methods on some real-world and synthetic datasets and presented guidelines around
which methods work under different characteristics of time series. In the work by
Petropoulos (2022) as well, those authors have a section dedicated to explaining fore-
cast evaluation measures, best practices for both point and probabilistic forecasting as
well as benchmarking. Ditzler et al. (2015) have conducted a survey on existing meth-
ods for learning in non-stationary environments and the associated difﬁculties and
challenges. In the work by Shcherbakov et al. (2013), those authors have presented a
review on several error measures for forecast evaluation along with their drawbacks
and also proposed another new measure to speciﬁcally become robust to outliers on
time series. Recommendations have also been given around selecting error measures
under a speciﬁc context. Gujarati (2021) has provided a comprehensive overview on
recent developments in econometric techniques in general using many examples.

The rest of this paper is structured as follows. Section 2 ﬁrst introduces ter-
minology associated with forecast evaluation, including different forms of non-
stationarities/non-normality seen in time series data. Next, Sect. 3 details the
motivation for this article, along with common pitfalls seen in the literature related
to using sufﬁcient datasets, selecting appropriate measures for evaluation, using com-
petitive benchmarks, visualisation of results using forecast plots and data leakage
in forecast evaluation. Then, in Sect. 4, we provide best practices and guidelines
around different aspects of forecast evaluation including how to best partition the
data for a given forecasting problem with non-stationarities involved with the series,
how to select evaluation measures depending on the characteristics of the time series
under consideration and details of popular techniques used for statistical testing for
signiﬁcance of differences between models. Finally, Sect. 5 concludes the paper by
summarising the overall ﬁndings of the paper and highlighting the best practices for
forecast evaluation. The code used for this work is publicly available for reproducibil-
ity of the results.1

2 Terminology of forecast evaluation

This article focuses on point forecast evaluation, where the interest is to evaluate one
particular statistic (mean/median) of the overall forecast distribution. However, we
note that there are many works in the literature around predicting distributions and
evaluating accordingly. Figure 1 indicates a common forecasting scenario with the
training region of the data, the forecast origin which is the last known data point from
which the forecasting begins and the forecast horizon. In this section we provide a
general overview of the terminology used in the context of forecast evaluation.

In forecast evaluation, similar to other ML tasks, validation and test sets are used
for hyperparameter tuning of the models and for testing. Evaluations on validation and
test sets are often called out-of-sample (OOS) evaluations in forecasting. The two main
setups for OOS evaluation in forecasting are ﬁxed origin evaluation and rolling origin
evaluation (Tashman 2000). Figure 2 shows the difference between the two setups.

1 Available at https://github.com/HansikaPH/Forecast_Evaluation_Pitfalls.

123

---

<!-- PAGE 5 -->

792

H. Hewamalage et al.

Fig. 1 A forecasting scenario with training region of the data, forecast origin and the forecast horizon

In the ﬁxed origin setup, the forecast origin is ﬁxed as well as the training region,
and the forecasts are computed as one-step ahead or multi-step ahead depending on
the requirements. In the rolling origin setup, the size of the forecast horizon is ﬁxed,
but the forecast origin changes over the time series (rolling origin), thus effectively
creating multiple test periods for evaluation. With every new forecast origin, new data
becomes available for the model which can be used for re-ﬁtting of the model. The
rolling origin setup is also called time series cross-validation (tsCV) and prequential
evaluation in the literature (Hyndman and Athanasopoulos 2018; Gama et al. 2013).
Time series can have different forms of non-stationarities and non-normality and
they make time series forecasting and evaluation a more difﬁcult problem in com-
parison to other ML tasks. Listed below are some of such possibly problematic
characteristics of time series.

1. Non-stationarities.
• Seasonality
• Trends (Deterministic, e.g., Linear/Exponential)
• Stochastic Trends / Unit Roots
• Heteroscedasticity
• Structural Breaks (sudden changes, often with level shifts)

2. Non-normality

• Non-symmetric distributions
• Fat tails

123

---

<!-- PAGE 6 -->

Forecast evaluation for...

793

Fig. 2 Comparison of ﬁxed origin versus rolling origin setups. The blue and orange data points represent
the training and testing sets respectively at each evaluation. The ﬁgure on the left side shows the ﬁxed origin
setup where the forecast origin remains constant. The ﬁgure on the right shows the rolling origin setup
where the forecast origin rolls forward and the forecast horizon is constant. The red dotted lined triangle
encloses all the time steps used for testing across all the evaluations. Compared to the ﬁxed origin setup, it
is seen that in the rolling origin setup, testing data instances in each evaluation pass on to the training set in
the next evaluation step

• Intermittency
• Outliers

3. Series with very short history

Non-stationarity in general means that the distribution of the data in the time series is
not constant, but it changes depending on the time (see, e.g., Salles et al. 2019). What
we refer to as non-stationarity in this work is the violation of strong stationarity deﬁned
as in Eq. (1) (Cox and Miller 1965). Strong stationarity is deﬁned as the distribution
of a ﬁnite window (sub-sequence) of a time series (discrete-time stochastic process)
remaining the same as we shift the window across time. In Eq. (1), yt refers to the time
series value at time step t; τ ∈ Z is the size of the shift of the window and n ∈ N is the
size of the window. FY (yt+τ , yt+1+τ , ..., yt+n+τ ) refers to the cumulative distribution
function of the joint distribution of (yt+τ , yt+1+τ , ..., yt+n+τ ). Hence, according to
Eq. (1), FY is not a function of time, it does not depend on the shift of the window.
In the rest of this paper, we refer to the violation of strong stationarity simply as
non-stationarity.

FY (yt+τ , yt+1+τ , ..., yt+n+τ ) = FY (yt , yt+1, ..., yt+n), for all τ ∈ Z and n ∈ N

(1)

Figure 3 gives an example of possible problems when building ML models on such
data, where the models fail to produce reasonable forecasts as the range of values is
different in the training and test sets. Different types of non-stationarities are illustrated
in Fig. 4. Seasonality usually means that the mean of the series changes periodically
over time, with a ﬁxed length periodicity. Trends can be twofold; 1) deterministic trends
- change the mean of the series 2) stochastic trends (resulting from unit roots) - change
both the mean and variance of the series (Salles et al. 2019). Note that neither trend

123

---

<!-- PAGE 7 -->

794

H. Hewamalage et al.

Fig. 3 Forecasts from different models on a series with unit root based non-stationarity, with stochastic
trends. In this example, we have a continuously increasing series (increasing mean) due to the unit root.
The ML models are built as autoregressive models without any pre- or post-processing, and as such have
very limited capacity to predict values beyond the domain of the training set, seen in the second part of the
test set where predictions are considerably worse than in the ﬁrst part

nor seasonality are concepts that have precise formal deﬁnitions. They are usually
merely deﬁned as smoothed versions of the time series, where for the seasonality
the smoothing occurs over particular seasons (e.g., in a daily series, the series of all
Mondays needs to be smooth, etc.). Heteroscedasticity changes the variance of the
series and structural breaks can change the mean or other properties of the series.
Structural break is a term used in Econometrics and Statistics in a time series context
to describe a sudden change at a certain point in the series. It therewith has considerable
overlap with the notion of sudden concept drift in an ML environment, where a sudden
change of the data distribution is observed (Webb et al. 2016).

On the other hand, data can be far from normality, for example having fat tails,
or when conditions such as outliers or intermittency are observed in the series. Non-
stationarities and non-normality are both seen quite commonly in many real-world
time series and the decisions taken during forecast evaluation depend on which of
these characteristics the series have. There is no single universal rule that applies to
every scenario.

3 Motivation and common pitfalls

As brieﬂy explained in Sect. 1, there exist many ML based papers for forecasting in
the recent literature that are ﬂawed or at least weak with regards to forecast evaluation.
This section is devoted to provide the motivation of our work by discussing the most
common problems and pitfalls associated with forecast evaluation in many recent
literature.

3.1 Benchmarks for forecast evaluation

Benchmarks are an important part of forecast evaluation. Comparison against the
right benchmarks and especially the simpler ones is essential. However, often in the

123

---

<!-- PAGE 8 -->

Forecast evaluation for...

795

Fig. 4 Different non-stationarities of series

forecasting literature, newly proposed algorithms are not rigorously compared against
the relevant benchmarks.

3.1.1 Naïve benchmark on ﬁnance series

Arguably the simplest benchmark that is commonly employed in forecasting is the
naïve forecast, also called persistence model or no-change model, that simply uses the
last known observation as the forecast. It has demonstrated competitive performance
in many scenarios (Armstrong Jan 2001), especially on series that demonstrate random
walk properties. Equation (2) shows the deﬁnition of a random walk, where (cid:3)t is white
noise; i.e. sampled from a normal distribution. Accordingly, the naïve forecast at any
time step in the horizon can be deﬁned as in Eq. (3). As the naïve forecast is the
last known observation, the forecast is a shifted version of the time series where the
forecast simply follows the actuals (see Fig. 5b).

yt+1 = yt + (cid:3)t
ˆyt+h = yt

(2)

(3)

Figure 5 illustrates the behaviour of different models that have been trained with
differencing as appropriate preprocessing on a series that has a unit root based non-
stationarity. If the series has no further predictable properties above the unit root (as
in this example), i.e., it is a random walk where the innovation added to the last
observation follows a normal distribution with a mean of zero, the naïve forecast is the
theoretically best forecast, as also suggested by the RMSE values reported in Table 1.
Other, more complex forecasting methods in this scenario will have no true predictive
power beyond the naïve method, and any potential superiority, e.g., in error evaluations

123

---

<!-- PAGE 9 -->

796

H. Hewamalage et al.

Table 1 RMSE values of several
ML methods and the naïve
forecast on a random walk
simulated time series using
rolling origin data partitioning

Model

Random forest (RF)

Support vector machine

Neural network

Naïve

RMSE

1.01

1.00

0.98

0.96

The naïve forecast is the theoretically best forecasting method here

Fig. 5 Forecasts from different models on a series with unit root based non-stationarity, with stochastic
trends. The ML models are built as autoregressive integrated models, i.e., differencing has been done as
pre-processing. The methods show very similar behaviour to the naïve forecast, and do not add any value
over it by deﬁnition of the Data Generating Process (DGP) used

is by pure chance, and should be able to be identiﬁed as a spurious result on sufﬁciently
large datasets.

In many practical applications, we ﬁnd series that show strongly integrated
behaviour and therewith are close to random walks, as their innovations have high
degrees of noise (such as stock market data, exchange rate data, and to a lesser extent
wind power, wind speed). Here, a naïve forecast is a trivial yet competitive bench-
mark and without comparing against it, quality of more complex models cannot be

123

---

<!-- PAGE 10 -->

Forecast evaluation for...

797

meaningfully assessed. More complex methods will in such series usually show a
behaviour where they mostly follow the series in the same way as the naïve fore-
cast, and improvements are often small percentages over the performance of the naïve
benchmark.

Financial time series such as exchange rates and stock prices are particularly prob-
lematic to forecast. For example, exchange rates are a function of current economic
conditions and expectations about future valuations. Simultaneously, currencies are
traded on the futures market (e.g., a market participant says they will buy X amount
of US dollars in 1 year price for Y amount of Australian dollars), providing a mar-
ket expectation of future price movements. The survey by Rossi (2013) has analysed
the literature on exchange rate forecasting based on additional economic information
and concluded that the most challenging benchmark is the random walk without drift
model. Yet, ML based researchers have continued to introduce sophisticated Neural
Network (NN) models for exchange rate forecasting without proper benchmarking. In
the work by Wu et al. (2021), those authors have introduced a transformer based model
with an embedded decomposition block and an autocorrelation mechanism to address
long-term time series properties, called Autoformer. Their evaluation setup includes
an exchange rate dataset used in many recent papers of this type (Lai et al. 2018), to be
forecasted 720 days into the future. Predicting daily exchange rates based on only past
exchange rates nearly 2 years into the future may sound like an outrageous claim to
Economists already, and those authors themselves state in that paper, that the dataset
contains no obvious periodicities and thus is hard to be predicted compared to other
datasets. It is thus unclear how the decomposition mechanism used in their proposed
model should in any way make a valid contribution to predicting these series. As those
authors have not compared their model against the naïve benchmark, we experiment
using a naïve forecast on this exchange rate dataset, under the same evaluation setup
as those authors. The results are as reported in Table 3. Table 3 reports the results
for Autoformer both from our experiments as well as the experiments reported in the
paper. As seen here, the error values that we get for Autoformer are slightly different
from the error values reported in the paper, due to the randomness of the seed values
used in the experiments. Regardless, the naïve forecast beats both the results from
Autoformer across all the horizon sizes tested by a considerable margin, indicating
that the proposed method (and all comparison methods used in the original paper)
is essentially useless on this particular dataset. Also keep in mind that in this exam-
ple Autoformer takes hours to run on CPU or alternatively needs a GPU with 24GB
of memory, to ﬁnally arrive at results that are worse than trivial results that require
essentially no computation at all.

More recently, in the work by Zhou et al. (2022a), those authors have proposed
a Frequency improved Legendre Memory (FiLM) model which helps with removing
noisiness in signals and also preserves historical information for long-term forecasting.
In that paper too, those authors have experimented on the same exchange rate dataset.
According to the results reported in that paper, that model outperforms the naïve
forecast on the longest horizon size of 720 on the multivariate forecasting study of the
exchange rate dataset (the FiLM model has reported an MSE and MAE of 0.727 and
0.669, respectively, whereas the naïve forecast has an MSE of 0.817 and an MAE of
0.694 as reported in Table 3). We have attempted to reproduce the same results of the

123

---

<!-- PAGE 11 -->

798

H. Hewamalage et al.

Table 2 Results from several
reruns of the FiLM model in the
work by Zhou et al. (2022a)

Trial No.

1

2

3

4

5

MSE

1.100

1.302

1.491

1.218

1.261

MAE

0.798

0.869

0.940

0.841

0.855

Table 3 Results from the naïve forecast and the Autoformer model on the exchange rate dataset

Horizon

96

192

336

720

Naïve

MAE

0.192

0.282

0.388

0.694

Autoformer (Rerun)

Autoformer (Original Paper)

MSE

MAE

MSE

MAE

MSE

0.078

0.158

0.287

0.817

0.279

0.399

0.504

0.963

0.149

0.299

0.460

1.552

0.323

0.369

0.524

0.941

0.197

0.300

0.509

1.447

Best models shown in boldface font

FiLM model, to investigate the statistical signiﬁcance of the difference compared to
the naïve forecast. However, using ﬁve trials we have been unable to reproduce the
exact same results on the horizon size of 720, and all the results we have been able to
obtain using the code published with the original paper show a performance inferior
to the naïve forecast. These results from the ﬁve trials are reported in Table 2. Also
note that within each trial, the experiment is repeated 5 times using random seeds
and the mean of the metrics is reported to comply with what the authors have done
in their work. As reported in Table 2, the inability of the FiLM model to consistently
outperform the naïve forecast indicates that the results reported in the paper are most
likely spurious and obtained randomly by chance.

There have been many other recent works both published in ML outlets or pub-
lished on preprint servers alone which have followed similar approaches to introduce
NN based algorithms for long-term forecasting and then tested them using the same
exchange rate dataset but without comparisons against the naïve benchmark and there-
with leading to the same problematic conclusions of superiority of the respective
methods, namely Zhou et al. (2022b); Challu et al. (2022); Du et al. (2022); Sun and
Boning (2022); Woo et al. (2022); Zhou et al. (2022c); Li et al. (2022a); Shabani
et al. (2022). While it is good practice to follow a common setup for further research
which allows for comparison against the previous state-of-the-art methods, if the orig-
inal setup is ﬂawed this means that all successors are ﬂawed as well. As such, the
benchmarks and the error measure used play an important role in such a setting. For
instance, by using a relative error measure (detailed further in Sect. 4.2) that lets us
directly compare against a simple benchmark such as the naïve, we can be certain of
the competitiveness of the model against simple methods.

Apart from the failure to use the correct benchmarks as explained above, there are
further issues associated with these exchange rate time series, that makes producing

123

---

<!-- PAGE 12 -->

Forecast evaluation for...

799

forecasts for them a fundamentally ﬂawed task. One issue is that exchange rate data
(and in particular this dataset) is based on trading days, meaning that the time series
that all the aforementioned works have dealt with do not contain weekends and are not
equally spaced, so that any comments on seasonality and cycle length in these papers
are likely wrong. However, the most important point is that data is more than input into
an algorithm. The large body of literature in economics and ﬁnance over 50 years states
that it is not sensible to forecast exchange rate time series, as it violates the efﬁcient
market hypothesis (Fama 1970). The nature of a market is that the price reﬂects all the
information publicly available, and even if it does not do it for a short period (such as
minutes or days; or milliseconds in high-frequency trading), and some investors enjoy
extra information, they will act on it, and the market price will adapt. There is a known
persistence in the return volatility of foreign exchange rate markets (Berger et al.
2009). Still, there is no evidence that it is reasonable to assume to forecast exchange
rates 720 days into the future. The ﬁnal open question of forecasting these exchange
rates completely left out by the aforementioned literature is, why we are forecasting
exchange rate in the ﬁrst place. Is the intention to trade on that information, or is it
for risk management? How does an error measure that translates to being more than
50% of the time wrong lead to anything else than the bankruptcy of the user? Would
the authors themselves be satisﬁed that their pension fund is using their own model
for investing their money? We guess it is fair to answer this with no.

Similar considerations hold for stock price forecasting. Some examples from the
recent ML literature in this area that benchmark on stock market related data without
comparisons against the naïve benchmark are Shen et al. (2020); Du et al. (2021); Lin
et al. (2021). Stock market data is another classical example where data is abundant,
but stock returns are deemed to be “almost unpredictable” (Engle 2003), especially
using only past stock prices as inputs alone, in the classic Economics literature, as
stock prices are again assumed to not be a function of their own past but of current
market conditions and expectations about future valuations, and in an efﬁcient mar-
ket, forecasting using only past stock price data will not yield results more accurate
than a naïve forecast. It is important to note in this context that this holds for stock
prices and returns, but not volatility, which is predictable, e.g., using autoregressive
conditional heteroskedasticity (ARCH), a ﬁnding which led to the award of the 2003
Nobel Memorial Prize in Economic Sciences to Robert F. Engle (Engle 2003).

As such, papers that claim that they can predict stock prices or returns, or exchange
rates based on historic readings of these same signals alone need to be aware that
their claims contradict some central notions in Economics and that they need to be
evaluated very rigorously, as their results are likely to be spurious.

3.1.2 Other simple forecasting benchmarks

On series that have clear seasonal patterns, models should accordingly be bench-
marked against the seasonal naïve model as the most simplistic benchmark, and also
other simple benchmarks are commonly used in forecasting. In the work by Zhou et al.
(2021) those authors have proposed a novel memory and time efﬁcient transformer
based architecture, namely Informer for long sequence forecasting. That paper has
also won the outstanding paper award at the Association for the Advancement of Arti-

123

---

<!-- PAGE 13 -->

800

H. Hewamalage et al.

Table 4 Results of the
DHR-ARIMA model along with
Informer and the other
benchmarks on the univariate
forecasting task in the work by
Zhou et al. (2021)

Model

Informer
Informer†
LongTrans

Reformer

LSTMa

DeepAR

ARIMA

Prophet

DHR-ARIMA

ETTh1
MSE

(720)

MAE

0.269

0.257

0.273

2.112

0.683

0.658

0.659

2.735

0.140

0.435

0.421

0.463

1.436

0.768

0.707

0.766

3.253

0.297

ECL
MSE

0.582

0.594

0.624

7.019

1.545

0.657

1.370

6.901

0.433

(960)
MAE

0.608

0.638

0.645

5.105

1.006

0.683

0.982

4.264

0.499

† which uses a canonical self-attention mechanism
Best models shown in boldface font

ﬁcial Intelligence (AAAI) conference 2021. In that work several experiments have
been conducted using Electricity Transformer Temperature data (ETT), Electricity
Consumption Load (ECL)2 data and Weather data. The ETT and ECL hourly datasets
clearly show strong multiple seasonal patterns (being hourly series, daily, weekly,
and yearly patterns are to be expected). However, the Informer model has only been
benchmarked against non-seasonal ARIMA which is not capable of handling multiple
seasonalities, and is a grotesquely misspeciﬁed model that would not be used in prac-
tice. To claim its superior performance in the long horizon forecasting problems, the
proposed Informer model in this case needs to be compared against statistical standard
benchmarks that inherently handle multiple seasonalities well, such as the Dynamic
Harmonic Regression ARIMA (DHR-ARIMA) model and the TBATS model (Hynd-
man and Athanasopoulos 2018). To demonstrate this, we conduct an experiment with
a DHR-ARIMA model on the ETTh1 and the ECL datasets on their respective longest
horizon sizes (720 for the ETTh1 dataset and 960 for the ECL dataset) for the uni-
variate forecasting task. For the ETTh1 dataset, daily and yearly seasonal patterns are
incorporated where as for the ECL dataset, all daily, weekly and yearly seasonalities
are included using Fourier terms in the DHR-ARIMA model. The results are reported
in Table 4, along with the results for the benchmark models shown in the original
paper. The horizon size is shown within parentheses next to the dataset name in Table
4. As seen from these results, when the Fourier terms are incorporated to capture the
multiple seasonalities, the standard DHR-ARIMA can outperform ARIMA as well as
the two variants of the proposed algorithm, Informer and Informer†.

Apart from that, the recent work by Zeng et al. (2022) has challenged the long-term
time series forecasting capability of transformer based models in general by comparing
against a relatively simple linear layer based NN, i.e., a set of linear models trained
for the forecasting horizon in question directly. As those authors have stated in their
work, most of the performance gains of the aforementioned transformer based models
for long-term forecasting are due to comparing their direct multi-step ahead forecasts
against iterative forecasts that are produced from more traditional methods, which

2 https://archive.ics.uci.edu/ml/datasets/ElectricityLoadDiagrams20112014

123

---

<!-- PAGE 14 -->

Forecast evaluation for...

801

inherently have error accumulation issues due to the recursive nature of forecasting.
This claim once again emphasises the need to perform comparisons with the right
and the most competitive established forecasting benchmarks for the relevant study,
as directly trained linear models have been shown to outperform all the considered
transformer architectures in that work.

3.2 Datasets for empirical evaluations

Another common problem in the ML based forecasting literature is that many works
do not use sufﬁcient amounts of datasets/time series for the experiments for reason-
ably claiming the superior performance of the proposed algorithms. While it may be
somewhat subjective what amount of series is sufﬁcient, oftentimes papers use only
a handful of series when the authors clearly don’t seem to care about their particu-
lar application and/or when hundreds of series could be readily available for the same
application case, e.g., in notorious stock return prediction tasks. Some examples along
these lines (there are many more in the literature) are the works of Liu et al. (2021,
2020); Godfrey and Gashler (2018); Shen et al. (2020), and Zhang et al. (2021). In
particular, Zhang et al. (2021) use 3 time series in total, a simulated AR(1) process, a
bitcoin price series and an inﬂuenza-like illness series, to evaluate their non-parametric
neural network method. While the inﬂuenza-like illness series may be a good fore-
casting case study, basically the same considerations as for exchange rates and stock
prices hold for bitcoin prices, though bitcoin was presumably a less efﬁcient market,
especially in its infancy. The best model to forecast an AR(1) process is trivially an
AR(1) model (which is not used as a benchmark in that paper), so ﬁtting complex neu-
ral networks to this series makes very limited sense.3 The authors are here effectively
ﬁtting a neural network to model a 2-dimensional linear relationship plus noise.

3.3 Evaluation measures for forecasting

A variety of evaluation measures have been proposed for forecast evaluation over the
years, and thus ML based forecasting researchers seem to be in a situation unable
to clearly pick the evaluation measures that best suit their requirements and the data
at hand. For example, in the work by Lai et al. (2018), those authors have used two
measures Root Relative Squared Error (RSE) and Empirical Correlation Coefﬁcient
(CORR) for the evaluation which both use scaling based on the mean of the time
series. While this may work as a scaling technique for time series that have minimal
or no trends, for series that contain trend based non-stationarities this does not scale
the series meaningfully. Yet, this information is only implicit and not conveyed to the
reader in their work. Consequently, there have been many other works which followed
the same evaluation setup and the measures without any attention to whether the used

3 One could argue that not always the true data generating process (DGP) is the best forecasting model,
but this usually happens for complex DGPs where not enough data is available to estimate their parameters
correctly and so simpler models perform better for forecasting. However, an AR(1) is already very simple
so that compared to a considerably more complex neural network this consideration seems not relevant
here.

123

---

<!-- PAGE 15 -->

802

H. Hewamalage et al.

series contain trends or not (examples are Guo et al. 2022; Shih et al. 2019; Wu et al.
2020; Ye et al. 2022). Although this allows for direct comparisons against previous
work, it also has caused all successive works to overlook the same issues with trended
time series with the used error measures.

Some works also use scale-dependent measures such as Mean Squared Error (MSE),
RMSE and MAE on multivariate datasets having many time series (examples are Cui
et al. 2021; Du et al. 2021; Ye et al. 2022). While this is reasonable if all the series in
the dataset have similar scales, if the scales are different, this means that the overall
error value would be driven by particular series. Some have used the coefﬁcient of
determination (R2) between the forecasts and the actual values as a forecast evaluation
measure as well (for example Shen et al. 2020; Zhou et al. 2022). This can be a quite
misleading evaluation measure especially in the case of random walk time series,
which may give almost perfect R2 values (close to 1) due to the following nature
of the series indicating a competitive performance of the model, whereas in reality
the series does not have any predictable patterns at all. MAPE is another evaluation
measure commonly applied incorrectly on series having very small values in the range
[−1, 1] (examples are Moon et al. 2022; Wu et al. 2020). Due to the denominator of
the MAPE which is the actual value of the time series, on series having values close
to 0, MAPE gives excessively large values irrespective of the actual prediction.

3.4 Forecast plots

Plots with time series forecasting results can be quite misleading and should be used
with caution. Analysing plots of forecasts from different models along with the actuals
and concluding that they seem to ﬁt well can lead to wrong conclusions. It is important
to use benchmarks and evaluation metrics that are right for the context. In a scenario
like a random walk series as in Fig. 5 as stated before, visually our models may look
like achieving similar or better accuracy than the naïve method, but it will be a spurious
result. The visual appeal of a generated forecast or the possibility of such a forecast
to happen in general are not good criteria to judge forecasts. However, many recent
forecasting literature seem to use forecast plots that do not convey much information
regarding the performance of the methods (for example Liu et al. 2021, 2020; Du et al.
2021).

Figure 6a shows a monthly time series with yearly seasonal patterns along with
forecasts from the ETS model. The ﬁgure furthermore shows the forecasts under
ﬁxed origin and rolling origin data partitioning schemes for the naïve forecast. When
periodic re-ﬁtting is done with new data coming in as in a rolling origin setup, the
naïve forecast gets continuously updated with the last observed value. For the ﬁxed
origin context on the other hand, the naïve forecast remains constant as a straight line
corresponding to the last seen observation in the training series. We see that with a
rolling-origin naïve forecast, the predictions tend to look visually very appealing, as
the forecasts follow the actuals and our eyes are deceived by the smaller horizontal
distances instead of the vertical distances that are relevant for evaluation. Figure 6b
illustrates this behaviour. It is clear how the horizontal distance between the actuals
and the naïve forecast at both points A and B are much less compared to the vertical

123

---

<!-- PAGE 16 -->

Forecast evaluation for...

803

Fig. 6 Properties of the naïve forecast

Table 5 RMSE values of rolling
origin versus ﬁxed origin naïve
forecasts and ETS forecasts on
the time series in Fig. 6a

Model

Naïve (Rolling Origin)

Naïve (Fixed Origin)

ETS

RMSE

31.23

37.10

29.93

distances which are the relevant ones for evaluation. In these situations we need to
rely on the error measures, as the plots do not give us much information. As reported
in Table 5, for this scenario the ETS forecasts have a smaller RMSE error compared
to both rolling origin and ﬁxed origin naïve forecasts.

Figure 7 shows another series having unit root based non-stationarity and ﬁxed
origin forecasts from several models and the naïve forecast for a forecast horizon of
60 time steps ahead. This shows another issue with using plots to determine forecast
accuracy. As explained previously, on a random walk time series, a naïve forecast is
the theoretically best forecast that can be obtained. This is also clariﬁed by the RMSE
values for these forecasts from the different models as reported in Table 6. However,

123

---

<!-- PAGE 17 -->

804

H. Hewamalage et al.

Table 6 RMSE values of several
methods and the naïve forecast
on a unit root based time series
using ﬁxed origin data
partitioning

Model

RF

Support Vector Machine

Neural Network

ARIMA

Naïve

RMSE

3.18

17.88

35.22

6.44

3.04

Fig. 7 Fixed origin forecasts from several models and the naïve forecast on a random walk time series

the naïve forecast for ﬁxed origin is a constant. Although this does not look realistic,
and in most application domains we can be certain that the actuals will not be constant,
practitioners may mistakenly identify such behaviour as a potential problem with the
models, where this forecast is indeed the best possible forecast in the sense that it
minimizes the error based on the information available at present.

In summary, plots of the forecasts can be deceiving and should be used mostly for
sanity checking. Decisions should mostly be made based on evaluations with error
measures and not based on plots.

3.5 Data leakage in forecast evaluation

Data leakage refers to the inadvertent use of data from the test set, or more generally
data not available during inference, while training a model. It is always a potential
problem in any ML task. For example, Kaufman et al. (2012) present an extensive
review on the concept of data leakage for data mining and potential ways to avoid it.
Arnott et al. (2019) discuss this in relation to the domain of ﬁnance. Hannun et al.
(2021) propose a technique based on Fisher information that can be used to detect data
leakage of a model with respect to various subsets of the dataset. Brownlee (2020)
also provide a tutorial overview on data preparation for common ML applications
while avoiding data leakage in the process. However, in forecasting data leakage can
happen easier and can be harder to avoid than in other ML tasks such as classiﬁca-
tion/regression.

123

---

<!-- PAGE 18 -->

Forecast evaluation for...

805

Forecasting is usually performed in a self-supervised manner with rolling origin
evaluations where periodic re-training of models is performed, and within this re-
training, it is normal that data travels from the test to the training set as seen on Fig.
2. As such, it is often difﬁcult and not practical to separate training and evaluation
code bases. As such, we often have to trust the software provider that everything is
implemented correctly, and an external evaluation is difﬁcult.

Also, more indirect forms of data leakage can happen in forecasting. In analogy
to classiﬁcation/regression, where data leakage sometimes happens by normalising
data before partitioning for cross-validation, in forecasting, data leakage can happen
by performing smoothing, decomposition (mode decomposition), normalisation etc.
over the whole series before partitioning for training and testing. This can sometimes
be seen in ML based forecasting literature. In the work by Ran et al. (2023) those
authors perform Empirical Mode Decomposition (EMD) presumably over the whole
series. Zhou et al. (2022) perform normalisation of the time series presumably before
the train, test set split. Kuranga and Pillay (2022) also perform 0-1 normalisation of
the time series presumably before modelling. They have used two forecast horizons
on the same series (in a rolling origin fashion), yet there is no mention to performing
the normalisation twice to reﬂect the training data in each case. Hence that could lead
to data leakage too. To demonstrate the effect of leakage, we perform an experiment
on a random walk time series using a rolling origin setup. EMD is performed on
the series and the intrinsic mode functions are each modelled using Random Forest
(RF) models and the residue modelled using an ARIMA model. In the data leakage
scenario, EMD is performed on the whole series whereas in the no leakage scenario,
EMD is performed iteratively for each new training set in the rolling origin setup.
As EMD has some low-frequent components, applying it over the full series, these
low-frequent components contain considerable information about the series’ future.
The forecast horizon is set to 20 steps with 50 rolling origins constituting an overall
test set of 1000 steps. The results are reported in Table 7. As seen by the results, with
data leakage the model becomes the best model even outperforming the naïve forecast
which is the theoretically best forecast on a random walk series. The p-value indicates
the p-value from the Wilcoxon signed-rank test applied to measure the statistical
signiﬁcance of the differences of the two techniques (leakage vs. no leakage) against
the naïve forecast. A p-value < 0.05 indicates that the method is signiﬁcantly different
from the naïve forecast. Therefore, from these results it is clear that although when
no leakage is present in the method, the forecast is signiﬁcantly worse than the naïve
forecast, when leakage is incorporated, the method has a nearly signiﬁcant p-value
rendering it better than the naïve forecast. These forecasts are further visualized in
the plots in Fig. 8. Data leakage can happen even when extracting features such as
tsfeatures (Hyndman et al. 2019), catch22 (Lubba et al. 2019) that are not
constant over time, to feed as inputs to the model. Thus, features can be extracted only
from the training set data, and may need to be re-calculated either periodically or over
the speciﬁc input windows. However, this can be computationally expensive.

Another type of leakage especially when training global models that learn across
series, which is common practice nowadays for ML models, is when one series in
the dataset contains information about the future of another series. For example with
an external shock like COVID-19 or a global economy collapse, all the series in the

123

---

<!-- PAGE 19 -->

806

H. Hewamalage et al.

Table 7 RMSE values for the
leakage and no leakage
experiments on a unit root based
time series

Model

Naïve

Leakage Model

No Leakage Model

RMSE

3.46

3.12

5.65

p-value

–

0.067

1.85 x 10

−6

The p-values from the statistical tests of differences against the naïve
forecast are also reported

Fig. 8 Forecasts from a model with leakage and no leakage on a time series having unit root based non-
stationarity

dataset can be equally affected. Therefore, if the series in the dataset are not aligned
and one series contains the future values with respect to another, when splitting the
training region, future information can be already included within the training set.
However, in real world application series are usually aligned so that this is not a big
problem. On the other hand, in a competition setup such as the M3 and M4 forecasting
competitions (Makridakis and Hibon 2000; Makridakis et al. 2020), where the series
are not aligned, this can easily happen (Talagala 2020).

Data leakage can also happen simply due to using the wrong forecast horizon. This
can happen by using data that in practice will become available later. For example,
we could build a one-day-ahead model, but use summary statistics over the whole
day. This means that we cannot run the model until midnight, when we have all data
from that day available. If the relevant people who use the forecasts work only from
9am-5pm, it becomes effectively a same-day model. The other option is to set the day
to start and end at 5pm everyday, but that may lead to other problems.

In conclusion, data leakage dangers are common in self-supervised forecasting
tasks. It is important to avoid leakage problems 1) in rolling origin schemes by being
able to verify and trust the implementation, as external evaluation can be difﬁcult 2)
during preprocessing of the data (normalising, smoothing etc.) and extracting features
such as tsfeatures by splitting the data into training and test sets beforehand 3)
by making sure that within a set of series, one series does not contain in its training
period potential information about the future of another series.

123

---

<!-- PAGE 20 -->

Forecast evaluation for...

807

4 Guidelines and best practices for forecast evaluation

Forecast model building and evaluation typically encompasses the following steps.

• Data partitioning
• Forecasting
• Error Calculation
• Error Measure Calculation
• Statistical Tests for Signiﬁcance (optional)

The process of evaluation in a usual regression problem is quite straightforward.
The best model out of a pool of ﬁtted models is selected based on the value of a ﬁnal
error measure on the validation set. The relevant error measures used etc. are standard
and established as best practices in these domains. However, when it comes to forecast
evaluation, many different options are available for each of the aforementioned steps
and no standards have been established thus far, and hence all the pitfalls in the
literature as explained in Sect. 3. Therefore, in this section we are presenting a set of best
practices and guidelines for each of the aforementioned steps in forecast evaluation.

4.1 Data partitioning

In the following we present the guidelines around data partitioning for forecast eval-
uation.

4.1.1 Fixed origin setup

Fixed origin setup is a faster and easier to implement evaluation setup. However, with a
single series, the ﬁxed origin setup only provides one forecast per each forecast step in
the horizon. According to Tashman (2000), a preferred characteristic of OOS forecast
evaluation is to have sufﬁcient forecasts at each forecast step. Also, having multiple
forecasts for the same forecast step allows to produce a forecast distribution per each
step for further analysis. Another requirement of OOS forecast evaluation is to make
the forecast error measures insensitive to speciﬁc phases of business (Tashman 2000).
However, with a ﬁxed origin setup, the errors may be the result of particular patterns
only observable in that particular region of the horizon (Tashman 2000). Therefore,
the following multi period evaluation setups are introduced as opposed to the ﬁxed
origin setup.

4.1.2 Rolling origin, time series cross-validation and prequential evaluation setups

Armstrong and Grohman (1972) are among the ﬁrst researchers to give a descriptive
explanation of the rolling origin evaluation setup. Although the terms rolling origin
setup and tsCV are used interchangeably in the literature, in addition to the forecast
origin rolling forward, tsCV also allows to skip origins, effectively rolling forward by
more than one step at a time (analogously to the difference between a leave-one-out
CV and a k-fold CV).

123

---

<!-- PAGE 21 -->

808

H. Hewamalage et al.

Fig. 9 Comparison of Expanding Window versus Rolling Window setups. The blue and orange points
represent the training and test sets, respectively. The ﬁgure on the left side shows the Expanding Window
setup where the training set keeps expanding. The ﬁgure on the right shows the Rolling Window setup
where the size of the training set keeps constant and the ﬁrst point of the training set keeps rolling forward

With such multi period evaluations, each time the forecast origin updates, the model
encounters new actual data. With new data becoming available, we have the options
to – in the terminology of Tashman (2000) – either update the model (feed in new
data as inputs) or recalibrate it (reﬁt with new data). Although for some of the tradi-
tional models such as ETS and ARIMA, the usual practice (and the implementation
in the forecast package) in a rolling origin setup is to recalibrate the models, for
general ML models it is more common to mostly just accept new data as inputs and
only periodically retrain the model (updating). As ML methods tend to work better
with higher granularities, re-ﬁtting is not an option (for example, a monthly series
predicted with ETS vs. a 5-minutely series predicted with Light Gradient Boosting
Models). Therefore, retraining as the most recent data becomes available happens in
ML methods mostly only when some sort of concept drift (change of the underlying
data generating process) is encountered (Webb et al. 2016).

Rolling origin evaluation can be conducted in two ways; 1) Expanding window
setup 2) Rolling window setup. Figure 9 illustrates the difference between the two
approaches. The expanding window method is a good setup for small datasets/short
series (Bell and Smyl 2018). On the other hand, the rolling window setup removes
the oldest data from training as new data becomes available (Cerqueira et al. 2020).
This will not make a difference with forecasting techniques that only minimally attend
to the distant past, such as ETS, but may be beneﬁcial with pure autoregressive ML
models, that have no notion of time beyond the windows. A potential problem of the
rolling origin setup is that the ﬁrst folds may not have much data available. However,
the size of the ﬁrst folds is not an issue when dealing with long series, thus making
rolling origin setup a good choice with sufﬁcient amounts of data. On the other hand,
with short series it is also possible to perform a combination of the aforementioned
two rolling origin setups where we start with an expanding window setup and then
move to a rolling window setup.

123

---

<!-- PAGE 22 -->

Forecast evaluation for...

Fig. 10 Comparison of
randomized CV versus OOS
evaluation. The blue and orange
dots represent the training and
test sets, respectively. In the
usual k-fold-CV setup the testing
instances are chosen randomly
over the series. In OOS, the test
set is always reserved from the
end of the series

809

4.1.3 (Randomized) Cross-validation

The aforementioned two techniques of data partitioning preserve the temporal order of
the time series when splitting and using the data. A common misconception is that this
is always a necessity when dealing with time series. Another form of data partitioning
is to use a common randomized CV scheme as ﬁrst proposed by Stone (1974). This
scheme is visualized in Fig. 10. Compared to the aforementioned validation schemes
which preserve the temporal order of the data, this form of randomized CV strategy
can make efﬁcient use of the data, since all the data is used for both model training
as well as evaluation in iterations (Hastie et al. 2009). This helps to make a more
informed estimation about the generalisation error of the model.

However, this form of random splitting of a time series does not preserve the
temporal order of the data, and is therefore oftentimes not used and seen as problematic.
The common points of criticism for this strategy are that, 1) it can make it difﬁcult for
a model to capture serial correlation between data points (autocorrelation) properly, 2)
potential non-stationarities in time series can cause problems (for example, depending
on the way that the data is partitioned, if all data from Sundays happen to be in the
test set but not the training set in a series with weekly seasonality, then the model
will not be able to produce accurate forecasts for Sundays since it has never seen data
of Sundays before), 3) the training data contains future observations and the test set
contains past data due to the random splitting and 4) since evaluation data is reserved
randomly across the series, the forecasting problem shifts to a missing value imputation
problem which certain time series models are not capable of handling (Petropoulos
2022).

Despite these problems, randomized CV can be applied to pure AR models without
serial correlation issues. Bergmeir et al. (2018) theoretically and empirically show that
CV performs well in a pure AR setup, as long as the models nest or approximate the
true model, as then the errors are uncorrelated, leaving no dependency between the
individual windows. To check this, it is important to estimate the serial correlation of
residuals. For this, the Ljung-Box test (Ljung and Box 1978) can be used on the OOS
residuals of the models. While for overﬁtting models there will be no autocorrelation
left in the residuals, if the models are underﬁtted, some autocorrelation will be left
in the OOS residuals. If there is autocorrelation left, then the model still does not
use all the information available in the data, which means there will be dependencies
between the separate windows. In such a scenario, CV of the time series dataset will
not hold valid, and underestimate the true generalisation error. The existence of signif-
icant autocorrelations anyway means that the model should be improved to do better

123

---

<!-- PAGE 23 -->

810

H. Hewamalage et al.

on the respective series (increase the AR order to capture autocorrelation etc.), since
the model has not captured all the available information. Once the models are sufﬁ-
ciently competent in capturing the patterns of the series, for pure AR setups (without
exogenous variables), standard k-fold CV is a valid strategy. Therefore, in situations
with short series and small amounts of training data, where it is not practically feasible
to apply the aforementioned tsCV techniques due to the initial folds involving very
small lengths of the series, the standard CV method with some control of underﬁtting
of the models is a better choice with efﬁcient use of data.

The aforementioned problem that the testing windows can contain future obser-
vations, is also addressed by Bergmeir et al. (2018). With the CV strategy, the past
observations not in the training data but existing in the test set can be considered
missing observations, and the task is seen more as a missing value imputation prob-
lem rather than a forecasting problem. Many forecasting models such as ETS (in its
implementation in the forecast package (Hyndman and Athanasopoulos 2018)),
which iterate throughout the whole series, cannot properly deal with missing data. For
Recurrent Neural Networks (RNN) as well, due to their internal states that are prop-
agated forward along the series, standard k-fold CV which partitions data randomly
across the series is usually not applicable. Therefore, for such models, the only feasible
validation strategy is tsCV. Models such as ETS can anyway train competitively with
minimal amounts of data (as is the case with the initial folds of the tsCV technique)
and thus, are not quite problematic with tsCV. However, for reasonably trained pure
AR models, where the forecasts for one window do not in any way depend on the
information from other windows (due to not underﬁtting and having no internal state),
it does not make a difference between ﬁlling the missing values in the middle of the
series and predicting future values, where both are performed OOS. Nevertheless, the
ﬁndings by Bergmeir et al. (2018) are restricted to only stationary series.

4.1.4 Data partitioning for non-stationary data

Cerqueira et al. (2020) experimented using non-stationary series, where they have
concluded that OOS validation procedures preserving the temporal order (such as
tsCV), are the right choice when non-stationarities exist in the series. However, a pos-
sible criticism of that work is the choice of models. We have seen in Sect. 3 that ML
models are oftentimes not able to address certain types of non-stationarities out of the
box. More generally speaking, ML models are non-parametric, data-driven models.
As such, the models are typically very ﬂexible and the function ﬁtted depends heavily
on the characteristics of the observed data. Though recently challenged (Balestriero
et al. 2021), a common notion is that ML models are typically good at interpolation
and lack extrapolation capabilities. The models used by Cerqueira et al. (2020) include
several ML models such as a Rule-based Regression (RBR) model, a RF model and
a Generalized Linear Model (GLM), without in any way explicitly tackling the non-
stationarity in the data (similar to our example in Sect. 3). Thus, if a model is poor
and not producing good forecasts, performing a validation to select hyperparameters,
using any of the aforementioned CV strategies, will be of limited value. Furthermore,
and more importantly, non-stationarity is a broad concept and both for the modelling
and the evaluation it will depend on the type of non-stationarity which procedures will

123

---

<!-- PAGE 24 -->

Forecast evaluation for...

811

perform well. For example, with abrupt structural breaks and level shifts occurring in
the unknown future, but not in the training and test set, it will be impossible for the
models to address this change and none of the aforementioned evaluation strategies
would do so either. In this situation, even tsCV would grossly underestimate the gen-
eralisation error. For a more gradual underlying change of the DGP, a validation set
at the end of the series would be more appropriate since in that case, the data points
closer to the end of the series may be already undergoing the change of the distribu-
tion. On the other hand, if the series has deterministic trend or seasonality, which are
straightforward to forecast, they can be simply extracted from the series and predicted
separately whereas the stationary remainder can be handled using the model. In such
a setup, the k-fold CV scheme will work well for the model, since the remainder
complies with the stationarity condition. For other non-deterministic trends, there are
several data pre-processing steps mentioned in the literature such as lag-1 differencing,
logarithmic transformation (for exponential trends), Seasonal and Trend Decompo-
sition using Loess (STL Decomposition), local window normalisation (Hewamalage
et al. 2021), moving average smoothing, percentage change transform, wavelet trans-
form etc. (Salles et al. 2019). The ﬁndings of Salles et al. (2019) have concluded
that there is no single universally best transformation technique across all datasets;
rather it depends on the characteristics of the individual datasets. If appropriate data
pre-processing steps are applied to enable models to handle non-stationarities, with a
pure AR setup, the CV strategy still holds valid after the data transformation, if the
transformation achieves stationarity. As such, to conclude, for non-stationarities, tsCV
seems the most adequate as it preserves the temporal order in the data. However, there
are situations where also tsCV will be misleading, and the forecasting practitioner will
already for the modelling need to attempt to understand the type of non-stationarity
they are dealing with. This information can subsequently be used for evaluation, which
may render CV methods for stationary data applicable after transformations of the data
to make them stationary.

4.1.5 Summary and guidelines for data partitioning

It is important to identify which out of the above data partitioning strategies most
closely estimates (without under/overestimation) the ﬁnal error of a model for the
test set under the given scenario (subject to different non-stationarities/serial corre-
lations/amount of data of the given time series). The gist of the guidelines for data
partitioning is visualized by the ﬂow chart in Fig. 11. If the series are not short, tsCV is
usually preferrable over k-fold CV, if there are no practical considerations such as that
an implementation of an algorithm is used that is not primarily intended for time series
forecasting, and that internally performs a certain type of cross-validation. If series
are short, then k-fold CV should be used, accounting adequately for non-stationarities
and autocorrelation in the residuals.

123

---

<!-- PAGE 25 -->

812

H. Hewamalage et al.

Fig. 11 Flowchart for guidelines on data partitioning

4.2 Error measures for forecast evaluation

Once the predictions are obtained from models, the next requirement is to compute
errors of the predictions to assess the model performance. Bias in predictions is a
common issue and because of this, a model can be very accurate (forecasts being very
close to actuals), but consistently produce more overestimations than underestima-
tions, which may be concerning from a business perspective. Therefore, forecast bias
is calculated with a sign, as opposed to absolute errors, so that it indicates the direc-
tion of the forecast errors, either positive or negative. For example, scale-dependent
forecast bias can be assessed with the Mean Error (ME) as deﬁned in Equation 4.
Here, yt indicates the true value of the series, ˆyt the forecast and n, the number of
all available errors. Other scale-free versions of bias can be deﬁned by scaling with
respect to appropriate scaling factors, such as actual values of the series.

ME = 1
n

n(cid:2)

(cid:3)

(cid:4)

yt − ˆyt

t=1

(4)

Two other popular and simple error measures used in a usual regression context
are MSE and MAE, which are both scale-dependent measures. Depending on the
business context, it can be a valid objective to forecast more accurately the series
that have higher scales, since they may be really the objects of interest. However, the
problem with scale-dependent measures is that, as soon as the scale of the series is
changed (for example converting from one currency to another), the value of the error
measures change (Tashman 2000). On the other hand, for certain businesses, it is a
requirement to compare errors across series. For example, if we say that MAE is 10
for a particular series, we have no idea whether it is a good or a bad accuracy. For
a series with an average value of 1000, this amount of accuracy is presumably quite
good, whereas for another series with an average value of 1, it is a very bad accuracy.
For this reason, the measures need to be scaled to achieve scale-independent measures,
and it has turned out to be next to impossible to develop a scaling procedure that works
for any type of possible non-stationarity and non-normality in a time series. Hence,
a wide variety of error measures have been proposed by researchers for this purpose
over the years. Nevertheless, eventually we encounter a particular condition of the time
series in the real world, that makes the proposed error measure fail (Svetunkov 2021).

123

---

<!-- PAGE 26 -->

Forecast evaluation for...

813

There are many options available for scaling such as per-step, per-series or per-dataset
scaling. Scaling can also be done by dividing either by in-sample or OOS values of
the time series. Apart from dividing by certain quantities, scaling can also be achieved
through log transformation of errors and ranking based on errors as well. The key to
selecting a particular error measure for forecast evaluation is that it is mathematically
and practically robust under the given data.

Different point forecast evaluation measures are targeted towards optimizing for a
speciﬁc statistic of the distribution. For example, measures with squared base errors
such as MSE and RMSE optimize for the mean whereas others with absolute value
base errors such as MAE and Mean Absolute Scaled Error (MASE) optimize for the
median. Although the mean and median are the same for a symmetric distribution, that
does not hold for skewed distributions as with intermittent series. There exist numerous
controversies in the literature regarding this. Petropoulos (2022) suggest that it is not
appropriate to evaluate the same forecasts using many different error measures, since
each one optimizes for a different statistic of the distribution. Also according to Kolassa
(2020), if different point forecast evaluation measures are considered, multiple point
forecasts for each series and time point also need to be created. Kolassa (2020) further
argues that, if the ultimate evaluation measure is, e.g., MAE which focuses on the
median of the distribution, it does not make sense to optimize the models using an
error measure like MSE (which accounts for the mean). It is more meaningful to
consider MAE also during model training as well. However, these arguments hold
only if it is not an application requirement for the same forecasts to perform generally
well under all these measures. Koutsandreas et al. (2021) have empirically shown
that, when the sample size is large, a wide variety of error measures agree on the most
consistently dominating methods as the best methods for that scenario. They have
also demonstrated that using two different error measures for optimizing and ﬁnal
evaluation has an insigniﬁcant impact on the ﬁnal accuracy of the models. Bermúdez
et al. (2006) have developed a fuzzy ETS model optimized via a multi-objective
function combining three error measures MAPE, RMSE and MAE. Empirical results
have demonstrated that using such a mix of error measures instead of just one for the
loss function leads to overall better, robust and generalisable results even when the
ﬁnal evaluation is performed with just one of those measures. Fry and Lichtendahl
(2020) also assess their same forecasts across numerous error measures in a business
context. Evaluating the same forecasts with respect to many evaluation measures is a
form of sanity checking to ensure that even under other measures (though not directly
optimizing for them), the forecasts still perform well.

There are many different point forecast error measures available in the forecasting
literature categorized based on 1) whether squared or absolute errors are used 2)
techniques used to make them scale-free and 3) the operator such as mean, median
used to summarize the errors (Koutsandreas et al. 2021). Also, there are different forms
of base errors involved with each of the error measures. In the following base error
deﬁnitions, yt indicates the true value of the series, ˆyt the forecast and T , the number
of time steps in the training region of the time series.

123

---

<!-- PAGE 27 -->

814

H. Hewamalage et al.

• Scale-dependent base error

• Percentage error

et = yt − ˆyt

pt = 100et
yt

(5)

(6)

• Percentage error (In-sample scaling) - Named as scaled Error (sE) in the work of

Petropoulos and Kourentzes (2015).

p†
t

=

et
(cid:5)
T
t=1 yt

1
T

(7)

• Percentage absolute error (In-sample scaling) - Named as scaled Absolute Error

(sAE) in the work of Petropoulos and Kourentzes (2015).

p‡
t

=

|et |
(cid:5)
T
t=1 yt

1
T

(8)

• Relative error - eb

method.

t in Eq. (9) is the scale-dependent base error of the benchmark

rt = et
eb
t

• Scaled error (using MAE for the benchmark)

qt =

(cid:5)

et
|yt − yt−1|

T
t=2

1
T −1

• Scaled error (using MSE for the benchmark)

q†
t

=

(cid:5)

e2
t
(yt − yt−1)2

T
t=2

1
T −1

• Logarithmic error - ln in Eq. (12) deﬁnes the natural logarithm.

lt = ln(yt + 1) − ln( ˆyt + 1)

This is mathematically equivalent to the following.

lt = ln

(cid:6)

(cid:7)

yt + 1
ˆyt + 1

123

(9)

(10)

(11)

(12)

(13)

---

<!-- PAGE 28 -->

Forecast evaluation for...

• Rate-based error (Kourentzes 2014)

ct = ˆyt − 1
t

t(cid:2)

i=1

yi

815

(14)

Table 8 contains the deﬁnitions of error measures proposed in the literature using
the aforementioned base errors. In the deﬁnitions of Table 8, n indicates the number of
all available base errors, m denotes the number of time series, h indicates the number
of time steps in the forecast horizon and hi , the horizon size for the i th series.

Depending on each of the characteristics of time series as also stated in Sect. 2,
different error measures deﬁned in Table 8 are preferable or should be avoided in each
case. Table 9 summarises this information and can be used to choose error measures
under given characteristics of the data. In Table 9, the scaling column indicates the type
of scaling associated with each error measure mentioned in the previous column. This
includes no scaling, scaling based on actual values, scaling based on benchmark errors
as well as the categorisation such as per-step, per-series and all-series (per-dataset)
scaling. The † sign in Table 9 indicates that the respective error measures need to be
used with caution under the given circumstances.

In almost any scenario, when applying error measures that scale based on errors
from a benchmark method, the relative competence of the benchmark method in the
intended forecast horizon needs to be taken into account, since otherwise benchmark
errors can unnecessarily drive the overall error measure values higher or lower. With
series having seasonality, percentage based measures may underestimate the errors
at peaks heavily, due to dividing by large actual values (Wong 2019; Kunst 2016) or
overstate the errors at troughs. This can be overcome by scaling based on aggregated
values (per series, all-series). On series having trends or structural breaks with level
shifts, scale-free measures which compute their scale by aggregating the values (actual
values or benchmark errors) at several time steps, tend to face problems. This is as
explained by Chen et al. (2017), that the error values at each time step need to comply
with the scale of the series at each point. A scale computed by aggregating over
several time steps which include such level shifts may not always be a good estimator
to represent the scaling factors for all the time steps of such a series. Also on series
with exponential trends, log transformation based error measures greatly reduce the
impact of errors from models. Unit roots are very similar to trends except that measures
which compute a per-step scaling may not capture peak points on such series similar
to seasonal series.

Similarly, on series having heteroscedasticity too, due to potential peaks and troughs
in the series which may have very high and low variances, measures such as MAPE
and RMSPE may have problems with capturing those points correctly. Apart from
that, log transformation based errors can reduce the impact from heteroscedasticity as
well. Especially on series having structural breaks, with measures which scale based
on benchmark errors, when those errors are computed in-sample, they may not be
representative of the errors that happen OOS when the structural breaks are either
in the forecast horizon or the forecast origin. On intermittent series, measures that
optimize for the median are problematic since they consider constant zeros as the

123

---

<!-- PAGE 29 -->

816

H. Hewamalage et al.

e
r
e
h
w

,

)
(cid:3)
+
5
.
0
,
(cid:3)
+

|

t
ˆy
|

+

|

|

t
e
|
0
0
2

t
y
|
(
x
a
m
n(cid:2) t

1
=

1 n

=
E
P
A
M
s
m

t
l
u
a
f
e
d
y
b
1
.
0
=
(cid:3)

)

|

t
e
|
0
0
2

|

t
ˆy
|

+

|

t
y
|

(

n(cid:2) t

1
=

1 n

=
E
P
A
M

s

)

|

t
e
|
0
0
2

|

t
ˆy
|

+

|

t
y
|

(
n
a
i
d
e
m
=
E
P
A
d
M

s

t
s
r
ﬁ
E
P
A
M

s
(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
n
a
e

M

c
i
r
t
e
m
m
y
S

)
)
3
9
9
1
(

s
i
k
a
d
i
r
k
a
M
y
b
d
e
s
o
p
o
r
p

)
E
P
A
d
M

s
(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
n
a
i
d
e
M

c
i
r
t
e
m
m
y
S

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
e
t
u
l
o
s
b
A
n
a
e

M

c
i
r
t
e
m
m
y
S
d
e
ﬁ
i
d
o
M

)
7
1
0
2

n
i
l
i
u
S

,

E
P
A
M
s
m

(

r
o
r
r
E

)
2t
p
(
n
a
i
d
e
m

=
E
P
S
d
M
R

)
E
P
S
d
M
R

(

r
o
r
r
E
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
e
r
a
u
q
S
n
a
i
d
e
M

t
o
o
R

)
2t
e
(

1
=

n(cid:2) t
(cid:11)

1 n

(cid:8)(cid:9)(cid:9)(cid:10)
=
E
S
M
R

)
2t
e
(
n
a
i
d
e
m

=
E
S
d
M
R

)
|

t
e
|
(
n
a
i
d
e
m
=
E
A
d
M

2t
e

n(cid:12) t

1
=

n(cid:8)(cid:9)(cid:9)(cid:10)

2

|

t
e
|

n(cid:12) t

1
=

n(cid:8)(cid:9)(cid:9)(cid:10)
=
E
A
M
G

)
|

t

p
|
(

n(cid:2) t

1
=

1 n

=
E
P
A
M

)
2t
p
(

1
=

n(cid:2) t
(cid:11)

1 n

)
|

t

p
|
(
n
a
i
d
e
m
=
E
P
A
d
M

(cid:8)(cid:9)(cid:9)(cid:10)
=
E
P
S
M
R

=
E
S
M
R
G

s
o
t
e
t
n
y
S

,

E
S
M
R
G

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
c
i
r
t
e
m
o
e
G

d
n
a

r
e
j
o
B

,

E
P
S
M
R

(

r
o
r
r
E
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
e
r
a
u
q
S
n
a
e

M

t
o
o
R

)
0
2
0
2
d
r
a
a
g
d
l
e

M

)
E
P
A
d
M

(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
n
a
i
d
e
M

)
E
A
M
G

(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
e

M

c
i
r
t
e
m
o
e
G

)
5
0
0
2
n
a
l
y
o
B
d
n
a

)
E
P
A
M

(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
n
a
e

M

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
n
o

d
e
s
a
b

s
e
r
u
s
a
e

M

s
r
o
r
r
E

)
E
S
d
M
R

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
i
d
e
M

t
o
o
R

)
E
A
d
M

(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
i
d
e
M

)
E
S
M
R

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R

t
n
e
d
n
e
p
e
D
-
e
l
a
c
S

s
e
r
u
s
a
e

M

n
o
i
t
i
n
ﬁ
e
D

e
r
u
s
a
e
m

r
o
r
r
E

y
r
o
g
e
t
a
C

e
r
u
t
a
r
e
t
i
l

g
n
i
t
s
a
c
e
r
o
f

e
h
t

n
i

s
n
o
i
t
i
n
ﬁ
e
d

e
r
u
s
a
e
m

r
o
r
r
E

8
e
l
b
a
T

123

---

<!-- PAGE 30 -->

Forecast evaluation for...

817

)
|

t
e

t
y

|
(
n
a
t
c
r
a

n(cid:2) t

1
=

|

t
e
|

|

t
y
|

|

t
e
|

1
+
T
=

t

h
+
T

1
+
T
=

t

(cid:5)

h
+
T

h
+
T

|

t
ˆy
|

+

|

t
y
|

2t
e

|

t
y
|

1
+
T
=

t

h
+
T

1
+
T
=

t

h
+
T

1
+
T
=

t

h
+
T

|

t
e
|

1
+
(cid:5)
T
=

t

h
+
T

1h

(cid:5)

1h

1h

h
+
T

(cid:5)

t

1
+
T
=
(cid:5)
=
E
P
A
W

1 n

=
E
P
A
A
M

n
o
i
t
i
n
ﬁ
e
D

(cid:5)

(cid:5)

t

1h

1
+
T
=
(cid:8)(cid:9)(cid:9)(cid:10)
=
E
P
S
M
R
W

a
o
t

s
r
e
f
e
r

C
e
r
e
h
w

,

)
|

t
y
|

,

C
(
x
a
m

d
l
o
h
s
e
r
h
t

n
o
i
t
a
s
i
r
a
l
u
g
e
r

=
E
A
T
R

)
E
A
T
R

(

r
o
r
r
E
e
t
u
l
o
s
b
A

l
a
t
o
T
e
v
i
t
a
l
e
R

(cid:5)
=
E
P
A
W

s

)
E
P
A
W

s
(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
d
e
t
h
g
i
e

W

c
i
r
t
e
m
m
y
S

)
E
P
S
M
R
W

(

r
o
r
r
E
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
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
d
e
t
h
g
i
e

W

)
E
P
A
W

(

r
o
r
r
E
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
e
t
u
l
o
s
b
A
d
e
t
h
g
i
e

W

,

E
P
A
A
M

(

r
o
r
r
E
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
e
t
u
l
o
s
b
A

t
n
e
g
n
a
t
c
r
A
n
a
e

M

e
r
u
s
a
e
m

r
o
r
r
E

y
r
o
g
e
t
a
C

d
e
u
n
i
t
n
o
c

8
e
l
b
a
T

i

)
6
1
0
2
m
K
d
n
a
m
K

i

)
†t
p
(

n(cid:2) t

1
=

1 n

=
E
M

s

s
e
z
t
n
e
r
u
o
K
d
n
a

s
o
l
u
o
p
o
r
t
e
P

,

E
M

s
(

r
o
r
r
E
n
a
e

M
d
e
l
a
c
S

)
5
1
0
2

)

2

†t
p
(

n(cid:2) t

1
=

)
‡t
p
(

n(cid:2) t

1
=

1 n

1 n

=
E
S
M

s

=
E
A
M

s

|

|

t
e
|

t
y
|

1
=
nt

(cid:5)

1
=
nt
(cid:5)
=
D
N

d
n
a

s
o
l
u
o
p
o
r
t
e
P

,

E
S
M

s
(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M
d
e
l
a
c
S

)
5
1
0
2

s
e
z
t
n
e
r
u
o
K

d
n
a

s
o
l
u
o
p
o
r
t
e
P

,

E
A
M

s
(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
e

M
d
e
l
a
c
S

)
5
1
0
2

s
e
z
t
n
e
r
u
o
K

e
l
a
c
s

e
h
T
-

)
0
2
0
2

.
l
a

t
e

s
a
n
i
l
a
S

,

D
N

(

n
o
i
t
a
i
v
e
D
d
e
z
i
l
a
m
r
o
N

y
n
a
m
g
n
i
s
u
y
l
l
a
b
o
l
g
d
e
t
u
p
m
o
c

s
i

r
o
t
a
n
i
m
o
n
e
d

e
h
t
n
i

.
s
e
i
r
e
s

123

---

<!-- PAGE 31 -->

818

H. Hewamalage et al.

)
2t
e
(

1
=
nt

)
|

t
y
|
(

1
=
nt

(cid:5)

(cid:5)

1n

(cid:11)

1n

n
o
i
t
i
n
ﬁ
e
D

=
E
S
M
R
N

)
|

t
r

|
(

n(cid:2) t

1
=

1 n

=
E
A
R
M

)
|

t
r

|
(
n
a
i
d
e
m
=
E
A
R
d
M

(cid:8)(cid:9)(cid:9)(cid:10)
=
E
S
R
M
R

n(cid:8)(cid:9)(cid:9)(cid:10)
=
E
A
R
M
G

)
2t
r

(

n(cid:2) t

1
=

1 n

|

t
r

|

2t
r

n(cid:12) t

1
=

n(cid:12) t

1
=

n(cid:8)(cid:9)(cid:9)(cid:10)

2

E
A
M

b
E
A
M

E
S
M

b
E
S
M

d
o
h
t
e
m
k
r
a
m
h
c
n
e
b

d
o
h
t
e
m
k
r
a
m
h
c
n
e
b

e
h
t

f
o
E
S
M
e
h
t

s
i

b
E
S
M
e
r
e
h
w

,

=
E
S
M
l
e
R

)
E
S
M

l
e
R

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

e
v
i
t
a
l
e
R

e
h
t

f
o
E
A
M
e
h
t

s
i

b
E
A
M
e
r
e
h
w

,

=
E
A
M
l
e
R

)
E
A
M

l
e
R

(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
e

M

e
v
i
t
a
l
e
R

s
e
r
u
s
a
e

M

e
v
i
t
a
l
e
R

=
E
S
M
R
G
R

)
E
S
M
R
G
R

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
c
i
r
t
e
m
o
e
G
e
v
i
t
a
l
e
R

d
e
t
u
p
m
o
c

s
i

r
o
t
a
n
i
m
o
n
e
d
e
h
t
n
i

e
l
a
c
s

e
h
T
-

)
0
2
0
2

.
l
a

t
e

s
a
n
i
l
a
S

,

E
S
M
R
N

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
d
e
z
i
l
a
m
r
o
N

.
s
e
i
r
e
s
y
n
a
m
g
n
i
s
u
y
l
l
a
b
o
l
g

)
E
A
R
M

(

r
o
r
r
E
e
t
u
l
o
s
b
A
e
v
i
t
a
l
e
R
n
a
e

M

)
E
A
R
M
G

(

r
o
r
r
E
e
t
a
u
l
o
s
b
A
e
v
i
t
a
l
e
R
n
a
e

M

c
i
r
t
e
m
o
e
G

)
E
S
R
M
R

(

s
r
o
r
r
E
d
e
r
a
u
q
S
e
v
i
t
a
l
e
R
n
a
e

M

t
o
o
R

)
E
A
R
d
M

(

r
o
r
r
E
e
t
u
l
o
s
b
A
e
v
i
t
a
l
e
R
n
a
i
d
e
M

d
e
s
a
b

s
e
r
u
s
a
e

M

e
v
i
t
a
l
e
R
n
o

s
r
o
r
r
E

e
r
u
s
a
e
m

r
o
r
r
E

y
r
o
g
e
t
a
C

d
e
u
n
i
t
n
o
c

8
e
l
b
a
T

123

---

<!-- PAGE 32 -->

Forecast evaluation for...

819

2
)
¯y
−

t
y
(

1
=
nt

2t
e

1
=
nt

(cid:5)
(cid:11)

(cid:5)
(cid:11)

d
o
h
t
e
m
k
r
a
m
h
c
n
e
b

=
E
S
R

)
8
1
0
2
.
l
a

t
e

i
a
L

,

E
S
R

(

r
o
r
r
E
d
e
r
a
u
q
S
e
v
i
t
a
l
e
R

t
o
o
R

e
h
t

f
o
E
S
M
e
h
t

s
i

b
E
S
M
e
r
e
h
w

,

E
S
M

b
E
S
M

(cid:13)

n
o
i
t
i
n
ﬁ
e
D

=
E
S
M
R
l
e
R

)
E
S
M
R
l
e
R

(

r
o
r
r
E
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
e
v
i
t
a
l
e
R

e
r
u
s
a
e
m

r
o
r
r
E

y
r
o
g
e
t
a
C

d
e
u
n
i
t
n
o
c

8
e
l
b
a
T

ib
E
A
M
e
r
e
h
w

,

i

h

1

1
=
mi

(cid:5)

⎞ ⎠

i

h

(cid:17)

i

E
A
M

ib
E
A
M

(cid:16)

m(cid:12) i

1
=

⎛ ⎝
=
E
A
M
l
e
R
g
v
A

s
e
i
r
e
s

h
t

i

e
h
t

r
o
f
d
o
h
t
e
m
k
r
a
m
h
c
n
e
b

e
h
t

f
o
E
A
M
e
h
t

s
i

t

q

n(cid:2) t

1
=

1 n

=
E
S
A
M

†t
q

n(cid:2) t

1
=

1 n

)

t

q
(
n
a
i
d
e
m
=
E
S
A
d
M

(cid:8)(cid:9)(cid:9)(cid:10)
=
E
S
S
M
R

,

E
A
M

l
e
R
g
v
A

(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
e

M

e
v
i
t
a
l
e
R
e
g
a
r
e
v
A

)
3
1
0
2

s
e
d
l
i
F
d
n
a
o
k
n
e
d
y
v
a
D

)
E
S
A
M

(

r
o
r
r
E
d
e
l
a
c
S
e
t
u
l
o
s
b
A
n
a
e

M

s
i
k
a
d
i
r
k
a
M

,

E
S
S
M
R

(

r
o
r
r
E
d
e
l
a
c
S
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R

)
2
2
0
2

.
l
a

t
e

)
E
S
A
d
M

(

r
o
r
r
E
d
e
l
a
c
S
e
t
u
l
o
s
b
A
n
a
i
d
e
M

-
d
n
y
H

(

s
r
o
r
r
E

d
e
l
a
c
S
n
o

d
e
s
a
b

s
e
r
u
s
a
e

M

)
6
0
0
2

r
e
l
h
e
o
K

d
n
a
n
a
m

123

---

<!-- PAGE 33 -->

820

H. Hewamalage et al.

s
i

b
E
A
M
e
r
e
h
w

,

)
}

b
E
A
M
<
E
A
M

{

I

(
n
a
e
m
0
0
1
=

)
E
A
M
(
B
P

.
d
o
h
t
e
m
k
r
a
m
h
c
n
e
b

e
h
t

f
o
E
A
M
e
h
t

e
h
t

s
i

X

d
n
a

r
o
r
r
e

e
h
t

s
i

E

e
r
e
h
w

,

)
}
X
>
E
{

I

(
n
a
e
m
0
0
1

t
l

n(cid:2) t

1
=

1 n

(cid:8)(cid:9)(cid:9)(cid:10)
=
E
L
S
M
R

n
i
g
r
a
m

t
h
g
i
e
w
a

s
i

t

w
e
r
e
h
w

,

t

p
e
t
s

e
m

i
t

t
a

r
o
r
r
e

t

w

1
=
nt

2t
l
t

w

1
=
nt
(cid:5)

(cid:5)
(cid:13)

(cid:5)

|

t
e
|

t

w

1
=
(cid:5)
nt

t

w

1
=
nt

t

p
e
t
s

e
m

i
t

e
h
t
o
t

d
e
n
g
i
s
s
a

2t
c

1
=

n(cid:2) t
=
R
S
M

=
E
L
S
M
R
W
N

|

t
c
|

(cid:5)
n(cid:2) t
1
=
=
R
A
M

n
o
i
t
i
n
ﬁ
e
D

e
r
u
s
a
e
m

r
o
r
r
E

y
r
o
g
e
t
a
C

d
e
u
n
i
t
n
o
c

8
e
l
b
a
T

123

a

)
s
p
e
t
s

e
m

i
t
d
n
a

s
e
i
r
e
s

s
s
o
r
c
a
(

s
e
m

i
t
y
n
a
m
w
o
h
s
t
n
u
o
C

-

t
i

s
t
r
o
p
e
r
d
n
a
k
r
a
m
h
c
n
e
b
e
h
t

n
a
h
t

r
e
t
t
e
b

s
i

d
o
h
t
e
m
n
e
v
i
g

)
6
0
0
2

r
e
l
h
e
o
K
d
n
a
n
a
m
d
n
y
H

,
e
r
o
c
S
B
P
(

r
e
t
t
e
B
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

.
e
g
a
t
n
e
c
r
e
p
a

s
a

)
9
1
0
2
(
g
n
o
W

-

X
n
i
g
r
a

M

r
o
f

t
n
e
v
E

l
a
c
i
t
i
r

C

f
o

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

s
t
s
a
c
e
r
o
f

f
o

e
g
a
t
n
e
c
r
e
p

e
h
t

e
r
u
s
a
e
m
o
t

s
i
h
t
d
e
s
o
p
o
r
p

.
n
i
g
r
a
m
a
n
a
h
t

r
e
h
g
i
h

s
i

r
o
r
r
e

f
o

e
u
l
a
v
e
h
t

e
r
e
h
w

d
n
a

r
e
j
o
B

,

E
L
S
M
R

(

r
o
r
r
E
c
i
m
h
t
i
r
a
g
o
L
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R

)
0
2
0
2
d
r
a
a
g
d
l
e

M

c
i
m
h
t
i
r
a
g
o
L
d
e
r
a
u
q
S
n
a
e

M

t
o
o
R
d
e
t
h
g
i
e

W
d
e
z
i
l
a
m
r
o
N

)
0
2
0
2
d
r
a
a
g
d
l
e

M
d
n
a

r
e
j
o
B

,

E
L
S
M
R
W
N

(

r
o
r
r
E

g
n
i
t
n
u
o
C
/
s
k
n
a
R

d
e
s
a
b

s
e
r
u
s
a
e

M

n
o

n
o
i
t
a
m
r
o
f
s
n
a
r
T

n
o

d
e
s
a
b

s
e
r
u
s
a
e

M

)

R
S
M

(

e
t
a
R
d
e
r
a
u
q
S
n
a
e

M

s
e
z
t
n
e
r
u
o
K

(
s
e
r
u
s

-
a
e

M
d
e
s
a
b
-
e
t
a
R

)
4
1
0
2

)

R
A
M

(

e
t
a
R
e
t
u
l
o
s
b
A
n
a
e

M

,

)

2
)

i

¯ˆy
−

t
i
ˆy
(
2
)

i

¯y
−

t
i
y
(

1
+
T
=

t

h
+
T

)

i

¯ˆy
−

t
i
ˆy
(
)

i

¯y
−

t
i
y
(

1
+
T
=

t

h
+
T

(

(cid:5)
(cid:11)
m(cid:2) i
1 m

1
=

e
h
t

f
o

n
a
e
m
e
h
t

s
i

i

¯ˆy

d
n
a

i

s
e
i
r
e
s

f
o

n
a
e
m
e
h
t

s
i

i

¯y

e
r
e
h
w

i

s
e
i
r
e
s

r
o
f

s
n
o
i
t
c
i
d
e
r
p

o
t

d
e
n
g
i
s
s
a

t
h
g
i
e
w
a

s
i

t

w
e
r
e
h
w

,

t
a

r
o
r
r
e

e
h
t

)
0
2
0
2
d
r
a
a
g
d
l
e

M

=
E
A
M
W

d
n
a

r
e
j
o
B

,

E
A
M
W

(

r
o
r
r
E
e
t
u
l
o
s
b
A
n
a
e

M
d
e
t
h
g
i
e

W

s
e
r
u
s
a
e

M

r
o
r
r
E
r
e
h
t
O

=
R
R
O
C

)
8
1
0
2
.
l
a

t
e

i
a
L

,

R
R
O
C

(

t
n
e
i
c
ﬁ
f
e
o
C
n
o
i
t
a
l
e
r
r
o
C

l
a
c
i
r
i
p
m
E

---

<!-- PAGE 34 -->

Forecast evaluation for...

821

best prediction. Measures with per-step scaling based on actual values can also be
problematic on intermittent series due to dividing by zero. This can be addressed by
using per-series scaling, but can again have issues if all time steps have zero values.
With measures that scale based on benchmark errors on intermittent series, it can be
problematic when benchmark errors have prefect predictions (zero errors), for example
with the naïve method giving exact zeros on zero actual values. With respect to outliers,
some applications may be interested in capturing them whereas others may want to
be robust against them. To be robust against outliers, geometric mean or median can
be used as the summary operator instead of the mean. Absolute base errors need to
be used instead of squared base errors to be robust against outliers. Measures which
scale based on per-step or per-series quantities may be heavily affected by outliers.
Similarly, with measures that scale based on benchmark errors, if the forecast of the
benchmark in the horizon is heavily affected by the outliers in the training region of
the series, it can be problematic.

The ﬂow chart in Fig. 12 provides further support for forecast evaluation measure
selection based on user requirements and other characteristics in the data. In Fig. 12,
the error measures selected to be used with outlier time series are in the context of
being robust against outliers, not capturing them.

4.3 Statistical tests for significance

While forecast evaluation measures are critical to see the relative performance of the
methods and select the best ones from their rankings, they do not give information
regarding the statistical signiﬁcance of the differences between these methods; i.e.
whether better performance of the best method is just by chance on this sample of
the series or whether it is likely to dominate all the methods signiﬁcantly in other
samples of the data. The selected best method could be the only one to use, or there
could be other methods that are not signiﬁcantly different from the best that can
be used interchangeably due to their other preferable properties such as simplicity,
computational efﬁciency etc.

There are many ways of performing statistical signiﬁcance tests reported in the
literature. The Diebold-Mariano test (Diebold and Mariano 2002) and the Wilcoxon
rank-sum test (Mann and Whitney 1947) are both designed for comparing only between
two competing forecasts, not necessarily methods or models. However, the Diebold-
Mariano test is designed speciﬁcally for time series and parametric, meaning that it
has the assumption of normality of the data whereas the Wilcoxon test is a generic
non-parametric test based on the ranks of the methods. Due to considering ranks of
methods for each series separately, the error measures used do not necessarily have to
be scale-free. The Giacomini-White test (Giacomini and White 2006) again is based on
the comparison of two forecasts, with the potential to assess the conditional predictive
ability (CPA), a concept that refers to conditioning the choice of a potential future
state of the economy, an important concept for macro economic forecasting of a small
number of series. A continuation in this line of research is work by Li et al. (2022b) that
focuses on conditional superior predictive ability, in regards to a benchmark method
and time series with general serial dependence. It should be noted that many of the

123

---

<!-- PAGE 35 -->

822

H. Hewamalage et al.

s
e
u
l
a
V

p
e
t
S

l
a
u
t
c
A

r
e
P
S
O
O

e
n
o
N

s
e
i
r
e
S

r
e
P
S
O
O

s
e
i
r
e
S
r
e
P

e
l
p
m
a
S
-
n
I

s
e
i
r
e
S

l
l

A
S
O
O

s
e
r
u
s
a
e

M

E
S
M
R

E
A
M

E
P
A
M

E
P
S
M
R

E
P
A
M

s

E
P
A
M
s
m

E
P
A
W

E
P
S
M
R
W

E
A
M

s

E
S
M

s

D
N

E
S
M
R
N

✗

✓

✗

✗

✓

✓

✗

✗

✗

✗

✓

✗

✓

✗

✗

✗

✗

✓

✗

†
✓

✗

†
✓

✗

✓

t
s
a
c
e
r
o
F

n
i
g
i
r

O

g
n
i
n
i
a
r
T

n
o
i
g
e
R

t
s
a
c
e
r
o
F

n
o
z
i
r
o
H

/
r
a
e
n
i
L
(

)
.
p
x
E

✓

✓

✓

✓

✓

✓

✓

✓

✗

✗

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

✗

✗

✓

✓

✓

✓

✓

✓

✓

✓

✗

✗

✗

✗

✓

✓

✓

✓

†
✓

†
✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

†
✓

†
✓

✓

✓

✗

✗

✗

✗

✓

✓

✓

✓

✓

✓

✓

✓

✗

✗

✗

✗

✓

✓

✓

✓

✗

✗

✓

✓

✓

✓

✓

✓

✓

✓

g
n
i
l
a
c
S

r
o
r
r
E

s
r
e
i
l
t
u
O

e
c
n
e
t
t
i

m
r
e
t
n
I

)
s
e
c
n
e
r
e
f
f
i

D

e
l
a
c
S
h
t
i

W

(

s
k
a
e
r
B

l
a
r
u
t
c
u
r
t
S

y
t
i
c
i
t
s
a
d
e
c
s
o
r
e
t
e
H

s
t
o
o
R

t
i
n
U

d
n
e
r
T

y
t
i
l
a
n
o
s
a
e
S

y
r
a
n
o
i
t
a
t
S

0
>
>
(
a
t
a
D

)

t
n
u
o
C

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

s
c
i
t
s
i
r
e
t
c
a
r
a
h
c

s
e
i
r
e
s

e
m

i
t

t
n
e
r
e
f
f
i
d
n
o

d
e
s
a
b
n
o
i
t
a
u
l
a
v
e

t
s
a
c
e
r
o
f

l
a
n
ﬁ
r
o
f

s
e
r
u
s
a
e
m

r
o
r
r
e

g
n
i
t
c
e
l
e
s

r
o
f

t
s
i
l
k
c
e
h
C

9
e
l
b
a
T

123

---

<!-- PAGE 36 -->

Forecast evaluation for...

823

k
r
a
m
h
c
n
e
B

r
e
P
S
O
O

s
r
o
r
r
E

p
e
t
S

s
e
i
r
e
S

r
e
P
S
O
O

e
l
p
m
a
S
-
n
I

s
e
i
r
e
S
r
e
P

e
l
p
m
a
S
-
n
I

s
e
i
r
e
S
l
l

A

s
e
r
u
s
a
e

M

E
A
R
M

E
A
R
d
M

E
A
R
M
G

E
S
R
M
R

s
e
r
u
s
a
e

M

e
v
i
t
a
l
e
R

E
S
A
M

E
S
S
M
R

e
n
o
N
s
n
o
i
t
a
m
r
o
f
s
n
a
r
T
h
t
i

w
s
e
r
u
s
a
e

M

†
✓

†
✓

†
✓

✗

†
✓

✓

✗

✓

✓

✗

✗

✗

†
✓

†
✓

✗

†
✓

✓

✓

t
s
a
c
e
r
o
F

n
i
g
i
r

O

g
n
i
n
i
a
r
T

n
o
i
g
e
R

t
s
a
c
e
r
o
F

n
o
z
i
r
o
H

✓

✓

✓

✓

✓

✗

✗

✓

✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

✓

✓

✓

✓

✓

✓

✓

✗

✗

✓

✓

✓

✓

✓

✓

✓

✓

✓

✓

†
✓

✗

✗

✗

✗

✗

✓

✓

✓

✓

/
r
a
e
n
i
L
(

)
.
p
x
E

✗

✗

✗

✗

✗

✓

✓

✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

✓

g
n
i
l
a
c
S

r
o
r
r
E
s
r
e
i
l
t
u
O
e
c
n
e
t
t
i

m
r
e
t
n
I
)
s
e
c
n
e
r
e
f
f
i

D
e
l
a
c
S
h
t
i

W

(

s
k
a
e
r
B

l
a
r
u
t
c
u
r
t
S
y
t
i
c
i
t
s
a
d
e
c
s
o
r
e
t
e
H

s
t
o
o
R

t
i
n
U

d
n
e
r
T
y
t
i
l
a
n
o
s
a
e
S

d
e
u
n
i
t
n
o
c

9
e
l
b
a
T

y
r
a
n
o
i
t
a
t
S

0
>
>
(
a
t
a
D

)

t
n
u
o
C

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

†
✓

✓

123

---

<!-- PAGE 37 -->

824

H. Hewamalage et al.

Fig. 12 Flow chart for forecast error measure selection

mentioned comparison tests are per-se designed for comparing two forecasts, and a
multiple testing of more than two requires a correction for multiple hypothesis testing,
such as, e.g., a Bonferroni correction.

There are other techniques developed to perform comparison within a group of
methods (more than 2) as well. Means of error distributions from different methods
can be used to compare the mean performance of the methods. The F-test and the
t-test are statistical tests in this respect. They both have parametric assumptions for

123

---

<!-- PAGE 38 -->

Forecast evaluation for...

825

Fig. 13 An example of a CD diagram to visualize the signiﬁcance of the differences between a number of
competing methods. The best three methods A, B and C are not signiﬁcantly different from each other. On
the other hand, methods D, E and F are signiﬁcantly worse than those three methods. The amount of data
has not been enough to check whether method E is signiﬁcantly better than method D or worse than method
F

the means of the error distributions, that they need to follow a normal distribution.
Although, according to the Central Limit Theorem, this could hold for measures such
as MSE, MAE etc., for a sufﬁciently large random sample (of size n ≥ 30), it does
not hold for e.g., RMSE, since the root of a normally distributed variable is following
a chi-square distribution, which is close to normality but not equivalent. On the other
hand, the Friedman test (Friedman 1937, 1939, 1940) is a non-parametric statistical
test that can be used to detect signiﬁcance between multiple competing methods, using
the ranks of the methods according to mean errors.

The Friedman test is usually followed by a post-hoc test, when the null hypoth-
esis which states that “there are no signiﬁcant differences between the methods”,
is rejected. There are different types of post-hoc tests, for example, the Hochberg
procedure (Hochberg 1988), the Holm process (Holm 1979), the Bonferroni-Dunn
procedure (Dunn 1961), the Nemenyi method (Nemenyi 1963), the Multiple Compar-
isons with the Best (MCB) method (practically equivalent to the Nemenyi method)
or the Multiple Comparisons with the Mean (ANOM) method (Halperin et al. 1955),
and others. In general, the ANOM test holds less value in practice since it is more
useful to ﬁnd which methods are not signiﬁcantly different from the best, than from
some averagely performing method overall. The Nemenyi method works by deﬁn-
ing conﬁdence bounds, in terms of a Critical Distance (CD) around the mean ranks
of the methods to identify which methods have overlapping conﬁdence bounds and
which do not. As Demšar (2006) suggests, if all the comparisons are to be performed
against one control method as opposed to each method against each other, procedures
such as Bonferroni-Dunn and Hochberg’s are better over the Nemenyi test. Once, the
quantitative results for the signiﬁcance of the differences are obtained using any of the
aforementioned methods, they can be visualized using CD diagrams (Demšar 2006).
In general, in these diagrams, a horizontal axis reports the average ranks of all the
methods. Groups of methods that are not signiﬁcantly different from each other are
connected using black bars. This is illustrated in Fig. 13, an example CD diagram.

123

---

<!-- PAGE 39 -->

826

H. Hewamalage et al.

Fig. 14 Flow chart for statistical tests selection to measure signiﬁcance of model differences

When performing signiﬁcance testing, the amount of data included heavily impacts
the results of the signiﬁcance tests. For example, with a very high number of series,
the CD is usually very low, producing signiﬁcant results for even small differences
between models. This means that the results are more reliable, that even the slightest
differences between models encountered for such a large amount of data are statis-
tically highly signiﬁcant. On the other hand, it also depends on the number and the
relative performance of the set of models included in the comparison. For example,
having more and more poorly performing methods in the group may tend towards
making the CD larger, thus making other intermediate methods have no signiﬁcant
difference from the best. The ﬂow chart in Fig. 14 summarises the decision making
process in selecting a statistical test to measure signiﬁcance of differences between
models.

5 Conclusions

Model evaluation, just as in any other domain, is a crucial step in forecasting. In
other major ﬁelds such as regression, classiﬁcation, there exist established techniques
that are the standard best practices. On the contrary, in the domain of forecasting,

123

---

<!-- PAGE 40 -->

Forecast evaluation for...

827

evaluation remains a much more complex task. The general trend in the literature has
been to propose new methodologies to address pitfalls associated with the previously
introduced. Nevertheless, for example with the forecast evaluation measures, to the
best of our knowledge, all the introduced measures thus far can break under given
certain characteristics/non-stationarities of the time series. General ML practitioners
and Data Scientists new to the ﬁeld of forecasting are often not aware of these issues.
Consequently, as we demonstrate through our work, forecast evaluation practices used
by many works even published at top-tier venues in the ML domain can be ﬂawed.
All of this is a consequence of the lack of established best practices and guidelines
for the different steps of the forecast evaluation process. Therefore, to support the
ML community in this aspect, we provide a compilation of common pitfalls and best
practice guidelines related to forecast evaluation. The key set of guidelines that we
develop are as follows.
• To claim the competitiveness of the proposed methods, they need to be bench-

marked on sufﬁciently large amounts of datasets.

• It is always important to compare models against the right and the simplest bench-

marks such as the naïve and the seasonal naïve.

• Using forecast plots can be misleading; making decisions purely based on the

visual appeal on forecast plots is not advisable.

• Data leakage needs to be avoided explicitly in rolling origin evaluation and other
data pre-processing tasks such as smoothing, decomposition and normalisation of
the series.

• If enough data are available, tsCV is the procedure of choice. Also, for models with
a continuous state such as RNNs and ETS where the temporal order of the data
is important, tsCV may be the only applicable validation strategy. k-fold CV is a
valid and a data efﬁcient strategy of data partitioning for forecast model validation
with pure AR based setups, when the models do not underﬁt the data (which can be
detected with a test for serial correlation in the residuals, such as the Ljung-Box
test). As such, we advise this procedure especially for short series where tsCV
leads to test sets that are too small. However, if the models underﬁt, it is advisable
to improve the models ﬁrst before using any CV technique.

• There is no single globally accepted evaluation measure for all scenarios. It depends

on the characteristics of the data as summarized in Table 9.

• When using statistical testing for signiﬁcance of the differences between models,
balancing the diversity of the compared models against the number of data points
is important to avoid spurious statistical similarity/difference between models.

While the literature on evaluation measures is quite extensive, the exact errors
(squared/ absolute), summarisation operators (mean/median/geometric mean), type of
scaling to use (global/per-series/per-step/, in-sample/OOS, relative/percentage) differ
based on the user expectations, business utility and the characteristics of the underlying
time series. Due to the lack of proper knowledge in forecast evaluation, ML research
in the literature thus far has often either struggled to demonstrate the competitiveness
of its models or arrived at spurious conclusions. It is our objective that this effort
encourages better and correct forecast evaluation practices within the ML community.
As a potential avenue for further work especially with respect to evaluation measures,

123

---

<!-- PAGE 41 -->

828

H. Hewamalage et al.

it would be useful to design combination based evaluation measures for forecasting,
similar to the Huber loss for model training, which is a combination of the MAE
and the RMSE. These types of measures can be quite robust, combining the strengths
of both measures while minimising the potential disadvantages associated with the
individual measures.

Acknowledgements This work was done as part of the PhD degree of Hansika Hewamalage at the Faculty
of IT, Monash University. This research was supported by the Australian Research Council under grant
DE190100045, a Facebook Statistics for Improving Insights and Decisions research award and Monash
University Graduate Research funding. We would like to thank two anonymous reviewers and the Associate
Editor whose comments have lead to considerable improvements of the paper.

Open Access This article is licensed under a Creative Commons Attribution 4.0 International License, which
permits use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give
appropriate credit to the original author(s) and the source, provide a link to the Creative Commons licence,
and indicate if changes were made. The images or other third party material in this article are included
in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If
material is not included in the article’s Creative Commons licence and your intended use is not permitted
by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the
copyright holder. To view a copy of this licence, visit http://creativecommons.org/licenses/by/4.0/.

References

Armstrong J (2001) Evaluating forecasting methods. In: Armstrong JS (ed) Principles of forecasting: a

handbook for researchers and practitioners. Kluwer Academic Publishers, Norwell, MA

Armstrong JS, Grohman MC (1972) A comparative study of methods for long-range market forecasting.

Manag Sci 19(2):211–221

Arnott R, Harvey C R, Markowitz H (2019) A backtesting protocol in the era of machine learning. J Financ

Data Sci

Bagnall A, Lines J, Bostrom A, Large J, Keogh E (2016) The great time series classiﬁcation bake off: a review

and experimental evaluation of recent algorithmic advances. Data Min Knowl Disc 31(3):606–660

Balestriero R, Pesenti J, LeCun Y (2021) Learning in high dimension always amounts to extrapolation.

arXiv preprint arXiv:2110.09485

Bell F, Smyl S, (2018) Forecasting at uber: an introduction. https://eng.uber.com/forecasting-introduction/
Berger D, Chaboud A, Hjalmarsson E (2009) What drives volatility persistence in the foreign exchange

market? J Financ Econ 94(2):192–213

Bergmeir C, Hyndman RJ, Koo B (2018) A note on the validity of cross-validation for evaluating autore-

gressive time series prediction. Comput Stat Data Anal 120:70–83

Bermúdez JD, Segura JV, Vercher E (2006) A decision support system methodology for forecasting of time

series based on soft computing. Comput Stat Data Anal 51(1):177–191

Bojer C S, Meldgaard J P (2020) Kaggle forecasting competitions: an overlooked learning opportunity. Int

J Forecast

Brownlee J (2020) Data preparation for machine learning: data cleaning, feature selection, and data trans-

forms in Python. Mach Learn Mastery

Cerqueira V, Torgo L, Mozetiˇc I (2020) Evaluating time series forecasting models: an empirical study on

performance estimation methods. Mach Learn 109(11):1997–2028

Challu C, Olivares K. G, Oreshkin B N, Garza, F, Mergenthaler-Canseco M, Dubrawski A (2022) N-hits:

neural hierarchical interpolation for time series forecasting. arXiv:2201.12886

Chen C, Twycross J, Garibaldi JM (2017) A new accuracy measure based on bounded relative error for

time series forecasting. PLoS ONE 12(3):e0174202
Cox D, Miller H (1965) The Theory of Stochastic Processes
Cui Y, Xie J, Zheng K (2021) Historical inertia: a neglected but powerful baseline for long sequence
time-series forecasting. In: Proceedings of the 30th ACM International Conference on Information &

123

---

<!-- PAGE 42 -->

Forecast evaluation for...

829

Knowledge Management. CIKM ’21. Association for Computing Machinery, New York, NY, USA,
pp 2965-2969

Davydenko A, Fildes R (2013) Measuring forecasting accuracy: The case of judgmental adjustments to

SKU-level demand forecasts. Int J Forecast 29(3):510–522

Demšar J (2006) Statistical comparisons of classiﬁers over multiple data sets. J Mach Learn Res 7(1):1–30
Diebold FX, Mariano RS (2002) Comparing predictive accuracy. J Bus Econ Stat 20(1):134–144
Ditzler G, Roveri M, Alippi C, Polikar R (2015) Learning in nonstationary environments: a survey. IEEE

Comput Intell Mag 10(4):12–25

Dunn OJ (1961) Multiple comparisons among means. J Am Stat Assoc 56(293):52–64
Du D, Su B, Wei Z (2022) Preformer: predictive transformer with multi-scale segment-wise correlations

for long-term time series forecasting. arXiv:2202.11356

Du Y, Wang J, Feng W, Pan S, Qin T, Xu R, Wang C (2021) Adarnn: adaptive learning and forecasting of
time series. In: Proceedings of the 30th ACM International Conference on Information & Knowledge
Management. CIKM ’21. Association for Computing Machinery, New York, NY, USA, pp 402-411
Engle R F (2003) Risk and volatility: econometric models and ﬁnancial practice. Nobel Lect. https://www.

nobelprize.org/uploads/2018/06/engle-lecture.pdf

Fama EF (1970) Efﬁcient capital markets: a review of theory and empirical work. J Financ 25(2):383–417
Fawaz HI, Forestier G, Weber J, Idoumghar L, Muller P-A (2019) Deep learning for time series classiﬁcation:

a review. Data Min Knowl Discov 33(4):917–963

Friedman M (1937) The use of ranks to avoid the assumption of normality implicit in the analysis of

variance. J Am Stat Assoc 32(200):675–701

Friedman M (1939) A correction: the use of ranks to avoid the assumption of normality implicit in the

analysis of variance. J Am Stat Assoc 34(205):109–109

Friedman M (1940) A comparison of alternative tests of signiﬁcance for the problem of m rankings. Ann

Math Stat 11(1):86–92

Fry C, Lichtendahl C (2020) Google practitioner session. In: 40th International Symposium on Forecasting.

https://www.youtube.com/watch?v=FoUX-muLlB4&t=3007s

Gama J, Sebastiao R, Rodrigues PP (2013) On evaluating stream learning algorithms. Mach Learn

90(3):317–346

Gama J. a, Žliobaitundeﬁned I, Bifet A, Pechenizkiy M, Bouchachia A (2014) A survey on concept drift

adaptation. ACM Comput Surv 46 (4)

Ghomeshi H, Gaber MM, Kovalchuk Y (2019) EACD: evolutionary adaptation to concept drifts in data

streams. Data Min Knowl Disc 33(3):663–694

Giacomini R, White H (2006) Tests of conditional predictive ability. Econometrica 74(6):1545–1578
Godahewa R, Bandara K, Webb GI, Smyl S, Bergmeir C (2021) Ensembles of localised models for time

series forecasting. Knowl Based Syst 233:107518

Godfrey LB, Gashler MS (2018) Neural decomposition of time-series data for effective generalization.

IEEE Trans Neural Netw Learn Syst 29(7):2973–2985

Gujarati DN (2021) Essentials of econometrics. Sage Publications, Christchurch, New Zealand
Guo Y, Zhang S, Yang J, Yu G, Wang Y (2022) Dual memory scale network for multi-step time series
forecasting in thermal environment of aquaculture facility: a case study of recirculating aquaculture
water temperature. Expert Syst Appl 208:118218

Halperin M, Greenhouse SW, Cornﬁeld J, Zalokar J (1955) Tables of percentage points for the studentized

maximum absolute deviate in normal samples. J Am Stat Assoc 50(269):185–195

Hämäläinen W, Webb G I, (2019) A tutorial on statistically sound pattern discovery. Data Min Knowl

Discov 33 (2): 325–377

Hannun A, Guo C, van der Maaten L (2021) Measuring data leakage in machine-learning models with ﬁsher
information. In: de Campos, C, Maathuis, M H (eds) Proceedings of the Thirty-Seventh Conference
on Uncertainty in Artiﬁcial Intelligence. vol 161, pp 760–770

Hastie T, Tibshirani R, Friedman J (2009) The elements of statistical learning: data mining, inference, and

prediction. Springer, New York, NY

Hewamalage H, Bergmeir C, Bandara K (2021) Recurrent neural networks for time series forecasting:

current status and future directions. Int J Forecast 37(1):388–427

Hochberg Y (1988) A sharper bonferroni procedure for multiple tests of signiﬁcance. Biometrika 75(4):800–

802

Holm S (1979) A simple sequentially rejective multiple test procedure. Scand J Stat 6(2):65–70

123

---

<!-- PAGE 43 -->

830

H. Hewamalage et al.

Hyndman R J, Athanasopoulos G (2018) Forecasting: principles and Practice, 2nd edn. OTexts. https://

otexts.com/fpp2/

Hyndman RJ, Koehler AB (2006) Another look at measures of forecast accuracy. Int J Forecast 22(4):679–

688

Hyndman R, Kang Y, Talagala T, Wang E, Yang Y (2019) tsfeatures: time series feature extraction. R

package version 1.0.0. https://pkg.robjhyndman.com/tsfeatures/

Ikonomovska E, Gama J, Džeroski S (2010) Learning model trees from evolving data streams. Data Min

Knowl Discov 23(1):128–168

Kaufman S, Rosset S, Perlich C, Stitelman O (2012) Leakage in data mining: Formulation, detection, and

avoidance. ACM Trans Knowl Discov Data 6(4):1–21

Kim S, Kim H (2016) A new metric of absolute percentage error for intermittent demand forecasts. Int J

Forecast 32(3):669–679

Kolassa S (2020) Why the best point forecast depends on the error or accuracy measure. Int J Forecast

36(1):208–211

Kourentzes N (2014) On intermittent demand model optimisation and selection. Int J Prod Econ 156:180–

190

Koutsandreas D, Spiliotis E, Petropoulos F, Assimakopoulos V (2021) Aasures. J Oper Res Soc, 1–18
Kunst R (2016) Visualization of distance measures implied by forecast evaluation criteria. In: Interna-
tional Symposium on Forecasting 2016. https://forecasters.org/wp-content/uploads/gravity_forms/7-
621289a708af3e7af65a7cd487aee6eb/2016/07/Kunst_Robert_ISF2016.pdf

Kuranga C, Pillay N (2022) A comparative study of nonlinear regression and autoregressive techniques in

hybrid with particle swarm optimization for time-series forecasting. Expert Syst Appl 190:116163

Lai G, Chang W.-C, Yang Y, Liu H (2018) Modeling long- and short-term temporal patterns with deep
neural networks. In: The 41st International ACM SIGIR Conference on Research & Development in
Information Retrieval. SIGIR ’18. Association for Computing Machinery, New York, NY, USA, pp
95-104

Li J, Liao Z, Quaedvlieg R (2022) Conditional superior predictive ability. Rev Econ Stud 89(2):843–875
Li B, Du S, Li T, Hu J, Jia Z (2022a) Draformer: differentially reconstructed attention transformer for

time-series forecasting. arXiv:2206.05495

Lin G, Lin A, Cao J (2021) Multidimensional knn algorithm based on eemd and complexity measures in

ﬁnancial time series forecasting. Expert Syst Appl 168:114443

Liu S, Ji H, Wang MC (2020) Nonpooling convolutional neural network forecasting for seasonal time series

with trends. IEEE Trans Neural Netw Learn Syst 31(8):2879–2888

Liu Q, Long L, Peng H, Wang J, Yang Q, Song X, Riscos-Núñez A, Pérez-Jiménez M J (2021) Gated
spiking neural p systems for time series forecasting. IEEE Trans Neural Netw Learn Syst, 1–10
Ljung GM, Box GEP (1978) On a measure of lack of ﬁt in time series models. Biometrika 65(2):297–303
Lubba CH, Sethi SS, Knaute P, Schultz SR, Fulcher BD, Jones NS (2019) catch22: CAnonical time-series

CHaracteristics. Data Min Knowl Disc 33(6):1821–1852

Makridakis S (1993) Accuracy measures: theoretical and practical concerns. Int J Forecast 9(4):527–529
Makridakis S, Hibon M (2000) The m3-competition: results, conclusions and implications. Int J Forecast

16(4):451–476

Makridakis S, Spiliotis E, Assimakopoulos V (2020) The M4 Competition: 100,000 time series and 61

forecasting methods. Int J Forecast 36(1):54–74

Makridakis S, Spiliotis E, Assimakopoulos V (2022) M5 accuracy competition: results, ﬁndings, and con-

clusions. Int J Forecast 38(4):1346–1364

Mann HB, Whitney DR (1947) On a test of whether one of two random variables is stochastically larger

than the other. Ann Math Stat 18(1):50–60

Moon H, Lee H, Song B (2022) Mixed pooling of seasonality for time series forecasting: an application to

pallet transport data. Expert Syst Appl 201:117195

Nemenyi P (1963) Distribution-free multiple comparisons. In: Ph.D. thesis, Princeton University
Petropoulos F et al (2022) Forecasting: theory and practice. Int J Forecast 38(3):705–871
Petropoulos F, Kourentzes N (2015) Forecast combinations for intermittent demand. J Oper Res Soc

66(6):914–924

Ran P, Dong K, Liu X, Wang J (2023) Short-term load forecasting based on ceemdan and transformer.

Electric Power Sys Res 214:108885

Rossi B (2013) Exchange rate predictability. J Econ Lit 51(4):1063–1119

123

---

<!-- PAGE 44 -->

Forecast evaluation for...

831

Salinas D, Flunkert V, Gasthaus J, Januschowski T (2020) Deepar: probabilistic forecasting with autore-

gressive recurrent networks. Int J Forecast 36(3):1181–1191

Salles R, Belloze K, Porto F, Gonzalez PH, Ogasawara E (2019) Nonstationary time series transformation

methods: an experimental review. Knowl Based Syst 164:274–291

Shabani A, Abdi A, Meng L, Sylvain T (2022) Scaleformer: iterative multi-scale reﬁning transformers for

time series forecasting. arXiv:2206.04038

Shcherbakov M, Brebels A, Shcherbakova N, Tyukov A, Janovsky T, Kamaev V (2013) A survey of forecast

error measures. World Appl Sci J 24(24):171–176

Shen Z, Zhang Y, Lu J, Xu J, Xiao G (2020) A novel time series forecasting model with deep learning.

Neurocomputing 396:302–313

Shih S-Y, Sun F-K, Lee H-Y (2019) Temporal pattern attention for multivariate time series forecasting.

Mach Learn 108(8):1421–1441

Stone M (1974) Cross-validatory choice and assessment of statistical predictions. J R Stat Soc Ser B

Methodol 36(2):111–147

Suilin A (2017) kaggle-web-trafﬁc. Accessed: 2018-11-19. https://github.com/Arturus/kaggle-web-trafﬁc/
Sun F-K, Boning D S (2022) Fredo: frequency domain-based long-term time series forecasting.

arXiv:2205.12301

Svetunkov I (2021) Forecasting and analytics with adam. OpenForecast, (version: [current date]). https://

openforecast.org/adam/

Syntetos AA, Boylan JE (2005) The accuracy of intermittent demand estimates. Int J Forecast 21(2):303–314
Talagala T S (2020) A tool to detect potential data leaks in forecasting competitions. In: International

Symposium on Forecasting 2020. https://thiyanga.netlify.app/talk/isf20-talk/

Tashman LJ (2000) Out-of-sample tests of forecasting accuracy: an analysis and review. Int J Forecast

16(4):437–450

Webb GI, Hyde R, Cao H, Nguyen HL, Petitjean F (2016) Characterizing concept drift. Data Min Knowl

Discov 30(4):964–994

Wong L (2019) Error metrics
2019.
Forecasting

in

time

series

International Symposium
In:
https://isf.forecasters.org/wp-content/uploads/gravity_forms/2-

forecasting.

on
dd30f7ae09136fa695c552259bdb3f99/2019/07/ISF_2019_slides.pdf

Woo G, Liu C, Sahoo D, Kumar A, Hoi S (2022) Etsformer: exponential smoothing transformers for

time-series forecasting. arXiv:2202.01381

Wu Z, Pan S, Long G, Jiang J, Chang X, Zhang C (2020) Connecting the dots: Multivariate time series
forecasting with graph neural networks. In: Proceedings of the 26th ACM SIGKDD International Con-
ference on Knowledge Discovery & Data Mining. KDD ’20. Association for Computing Machinery,
New York, NY, USA, pp 753-763

Wu H, Xu J, Wang J, Long M (2021) Autoformer: Decomposition transformers with Auto-Correlation for

long-term series forecasting. In: Advances in Neural Information Processing Systems

Ye J, Liu Z, Du B, Sun L, Li W, Fu Y, Xiong H (2022) Learning the evolutionary and multi-scale graph
structure for multivariate time series forecasting. In: Proceedings of the 28th ACM SIGKDD Confer-
ence on Knowledge Discovery and Data Mining. KDD ’22. Association for Computing Machinery,
New York, NY, USA, pp 2296-2306

Zeng A, Chen M, Zhang L, Xu Q (2022) Are transformers effective for time series forecasting?
Zhang X, He K, Bao Y (2021) Error-feedback stochastic modeling strategy for time series forecasting with

convolutional neural networks. Neurocomputing 459:234–248

Zhou Y, Zhang M, Lin K-P (2022) Time series forecasting by the novel gaussian process wavelet self-join

adjacent-feedback loop reservoir model. Expert Syst Appl 198:116772

Zhou T, Ma Z, wang X, Wen Q, Sun L, Yao T, Yin W, Jin R (2022a) Film: frequency improved legendre
memory model for long-term time series forecasting. In: Advances in Neural Information Processing
Systems. arXiv:2205.08897

Zhou T, Ma Z, Wen Q, Wang X, Sun L, Jin R (2022b) FEDformer: Frequency enhanced decomposed
transformer for long-term series forecasting. In: Chaudhuri K, Jegelka S, Song L, Szepesvari C, Niu
G, Sabato S (eds), Proceedings of the 39th International Conference on Machine Learning. Vol. 162
of Proceedings of Machine Learning Research. PMLR, pp 27268–27286

Zhou H, Zhang S, Peng J, Zhang S, Li J, Xiong H, Zhang W (2021) Informer: Beyond efﬁcient transformer for
long sequence time-series forecasting. In: The Thirty-Fifth AAAI Conference on Artiﬁcial Intelligence,
AAAI 2021, Virtual Conference. vol 35. AAAI Press, pp 11106–11115

123

---

<!-- PAGE 45 -->

832

H. Hewamalage et al.

Zhou T, Zhu J, Wang X, Ma Z, Wen Q, Sun L, Jin R (2022c) Treedrnet:a robust deep model for long term

time series forecasting. arXiv:2206.12106

Publisher’s Note Springer Nature remains neutral with regard to jurisdictional claims in published maps
and institutional afﬁliations.

123

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

DataMiningandKnowledgeDiscovery(2023)37:788–832
https://doi.org/10.1007/s10618-022-00894-5
Forecastevaluationfordatascientists:commonpitfallsand
bestpractices
Hansika Hewamalage1·Klaus Ackermann2·Christoph Bergmeir3
Received:4April2022/Accepted:7November2022/Publishedonline:2December2022
©TheAuthor(s)2022
Abstract
RecenttrendsintheMachineLearning(ML)andinparticularDeepLearning(DL)
domains have demonstrated that with the availability of massive amounts of time
series, ML and DL techniques are competitive in time series forecasting. Neverthe-
less, the different forms of non-stationarities associated with time series challenge
the capabilities of data-driven ML models. Furthermore, due to the domain of fore-
casting being fostered mainly by statisticians and econometricians over the years,
theconceptsrelatedtoforecastevaluationarenotthemainstreamknowledgeamong
MLresearchers.Wedemonstrateinourworkthatasaconsequence,MLresearchers
oftentimes adopt flawed evaluation practices which results in spurious conclusions
suggesting methods that are not competitive in reality to be seemingly competitive.
Therefore,inthisworkweprovideatutorial-likecompilationofthedetailsassociated
with forecast evaluation. This way, we intend to impart the information associated
withforecastevaluationtofitthecontextofML,asmeansofbridgingtheknowledge
gapbetweentraditionalmethodsofforecastingandadoptingcurrentstate-of-the-art
MLtechniques.Weelaboratethedetailsofthedifferentproblematiccharacteristicsof
timeseriessuchasnon-normalityandnon-stationaritiesandhowtheyareassociated
withcommonpitfallsinforecastevaluation.Bestpracticesinforecastevaluationare
outlinedwithrespecttothedifferentstepssuchasdatapartitioning,errorcalculation,
Responsibleeditor:EamonnKeogh
B
ChristophBergmeir
Christoph.Bergmeir@monash.edu
HansikaHewamalage
h.hewamalage@unsw.edu.au
KlausAckermann
Klaus.Ackermann@monash.edu
1 SchoolofComputerScience&Engineering,UniversityofNewSouthWales,Sydney,Australia
2 SoDaLabsandDepartmentofEconometrics&BusinessStatistics,MonashBusinessSchool,
MonashUniversity,Melbourne,Australia
3 DepartmentofDataScienceandAI,FacultyofIT,MonashUniversity,Melbourne,Australia
123

Forecastevaluationfor... 789
statisticaltesting,andothers.Furtherguidelinesarealsoprovidedalongselectingvalid
andsuitableerrormeasuresdependingonthespecificcharacteristicsofthedatasetat
hand.
Keywords Timeseriesforecasting·Forecastevaluation
1 Introduction
In the present era of Big Data, Machine Learning (ML) and Deep Learning (DL)
based techniques are driving the automatic decision making in many domains such
asNaturalLanguageProcessing(NLP)orTimeSeriesClassification(TSC,Bagnall
et al. 2016; Fawaz et al. 2019). Although fields such as NLP and Computer Vision
haveheavilybeendominatedbyMLandDLbasedtechniquesfordecadesbynow,this
hashardlybeenthecaseforthefieldofforecasting,untilveryrecently.Forecasting
wastraditionallythefieldofstatisticiansandeconometricians.However,withmassive
scales of data being collected nowadays, ML and DL has now emerged as the state
oftheartformanyforecastingtasks.Furthermore,withmanycompanieshiringdata
scientists, often these data scientists are tasked with forecasting. Therefore, now in
manysituationspractitionerstaskedwithforecastinghaveagoodbackgroundinML
anddatascience,butarelessawareofthedecadesofresearchintheforecastingspace.
Thisinvolvesmanyaspectsoftheprocessofforecasting,fromthepointofdatapre-
processing, building models to final forecast evaluation. Due to the self-supervised
andsequentialnatureofforecastingtasks,itisoftenassociatedwithmanypitfallsthat
usualMLpractitionersarenotawareof.Theusageofbadevaluationpracticesworsens
thisproblemsincetheyarenotclearlydistinguishingthetrulycompetitivemethods
from the inferior ones by avoiding spurious results. Evaluating the performance of
modelsiskeytothedevelopmentofconceptsandpracticesinanydomain.Hence,in
thisparticularwork,wefocusontheevaluationofpointforecastsasakeystepinthe
overallprocessofforecasting.
Thegeneralprocessofforecastevaluationinvolvesemployinganumberofmodels
havingdifferentcharacteristics,trainingthemonatrainingdatasetandthenapplying
themonavalidationsetafterwards.Then,modelselectionmaybeperformedbyeval-
uating on the validation set to select the best models. Otherwise, ensemble models
maybedevelopedinstead,bycombiningtheforecastsfromallthedifferentmodels,
andusuallyafinalevaluationisthenperformedonatestset(Godahewaetal.2021).
Inresearchareassuchasclassificationandregression,therearewell-establishedstan-
dardpracticesforevaluation.Datapartitioningisperformedbyusingastandardk-fold
Cross-Validation(CV)totunethemodelhyperparametersbasedontheerroronavali-
dationset,themodelwiththebesthyperparametercombinationistestedonthetesting
set,standarderrormeasuressuchassquarederrors,absoluteerrorsorprecision,recall,
orareaunderthecurvearecomputedandfinallythebestmodelsareselected.These
best methods may continue to deliver reasonable predictions for a certain problem
task,i.e.,theygeneralizewell,undertheassumptionthattherearenochangesofthe
distribution of the underlying data, which otherwise would need to be addressed as
123

790 H.Hewamalageetal.
conceptdrift(Webbetal.2016;Ghomeshietal.2019;Ikonomovskaetal.2010)or
non-stationarity.
Incontrast,evaluatingforecastingmodelscanbeasurprisinglycomplicatedtask,
alreadyforpointforecasting.Datapartitioninghasmanydifferentoptionsinthecon-
text of forecasting, including fixed origin, rolling origin evaluation and other CV
setupsaswellascontroversialargumentsassociatedwiththem.Duetotheinherent
dependency,non-stationarityandnon-normalityoftimeseries,thesechoicesarecom-
plex.Also,mosterrormeasuresaresusceptibletobreakdownundercertainofthese
conditions.Otherconsiderationsarewhethertosummarizeerrorsacrossallavailable
time series or consider different steps of the forecast horizon separately etc. As a
consequence,weregularlycomeacrosspapersintopArtificialIntelligence(AI)/ML
conferences and journals (even winning best paper awards) that use inadequate and
misleadingbenchmarkmethodsforcomparison(e.g.,non-seasonalmodelsforlong-
termforecastingonseasonalseries),othersthatusemeanabsolutepercentage error
(MAPE)forevaluationwithseries,e.g.,withvaluesinthe[−1, 1]intervalbecause
theauthorsthinktheMAPEisasomewhatgeneric“timeserieserrormeasure”,even
though MAPE is clearly inadequate in such settings. Other works make statements
alongthelinesofAuto-RegressiveIntegratedMovingAverage(ARIMA)beingable
to tackle non-stationarity whereas ML models can’t, neglecting that the only thing
ARIMAdoesisadifferencingoftheseriesasapre-processingsteptoaddressnon-
stationarity. A step that can easily be done as preprocessing for any ML method as
well.Inotherworks,weseemethodscomparedusingMeanAbsoluteError(MAE)
astheerrormeasure,andonlytheproposedmethodbythoseauthorsistrainedwith
L1loss,allothercompetitorswithL2loss,whichleadstounfaircomparisonsasthe
L1lossoptimizestowardsMAE,whereastheL2lossoptimizestowardsRootMean
Squared Error (RMSE). Many other works evaluate on a handful of somewhat ran-
domlypickedtimeseriesandthenshowplotsofforecastsversusactualsas“proof”of
howwelltheirmethodworks,withoutconsideringsimplebenchmarksormeaningful
errormeasures,andothersimilarproblems.Also,frequentlyforecastingcompetitions
and research works introduce new evaluation measures and methodologies, some-
timesneglectingthepriorresearch,e.g.,byseeminglynotunderstandingthatdividing
aseriesbyitsmeanwillnotsolvescalingissuesformanytypesofnon-stationarities
(e.g.,strongtrends).Thus,thereisnogenerallyacceptedstandardforforecasteval-
uationineverypossiblescenario.Thisgaphasharmedtheevaluationpracticesused
along with ML methods for forecasting significantly in the past. It is damaging the
areacurrently,withspuriousresultsinmanypapers,withresearchersnewtothefield
notbeingabletodistinguishbetweenmethodsthatworkandmethodsthatdon’t,and
theassociatedwasteofresources.
Overall,thisarticlemakesaneffortinthedirectionofraisingawarenessamongML
practitionersregardingthebestpracticesandpitfallsassociatedwiththedifferentsteps
of the point forecast evaluation process. Similar exhaustive efforts have been taken
in the literature to review, formally define and categorize other important concepts
in the ML domain such as concept drift (Webb et al. 2016), concept drift adapta-
tion(Gamaetal.2014)andminingstatisticallysoundpatternsfromdata(Hämäläinen
andWebb2019).Inthetimeseriesspace,lesscomprehensiveand/orsystematicworks
inthedirectionofcertainaspectsofourworkexist.Cerqueiraetal.(2020)haveper-
123

Forecastevaluationfor... 791
formedempiricalstudiesusingdifferentdatapartitioningandperformanceestimation
methodsonsomereal-worldandsyntheticdatasetsandpresentedguidelinesaround
which methods work under different characteristics of time series. In the work by
Petropoulos(2022)aswell,thoseauthorshaveasectiondedicatedtoexplainingfore-
castevaluationmeasures,bestpracticesforbothpointandprobabilisticforecastingas
wellasbenchmarking.Ditzleretal.(2015)haveconductedasurveyonexistingmeth-
ods for learning in non-stationary environments and the associated difficulties and
challenges.IntheworkbyShcherbakovetal.(2013),thoseauthorshavepresenteda
reviewonseveralerrormeasuresforforecastevaluationalongwiththeirdrawbacks
andalsoproposedanothernewmeasuretospecificallybecomerobusttooutlierson
timeseries.Recommendationshavealsobeengivenaroundselectingerrormeasures
underaspecificcontext.Gujarati(2021)hasprovidedacomprehensiveoverviewon
recentdevelopmentsineconometrictechniquesingeneralusingmanyexamples.
The rest of this paper is structured as follows. Section 2 first introduces ter-
minology associated with forecast evaluation, including different forms of non-
stationarities/non-normality seen in time series data. Next, Sect. 3 details the
motivation for this article, along with common pitfalls seen in the literature related
tousingsufficientdatasets,selectingappropriatemeasuresforevaluation,usingcom-
petitive benchmarks, visualisation of results using forecast plots and data leakage
in forecast evaluation. Then, in Sect. 4, we provide best practices and guidelines
around different aspects of forecast evaluation including how to best partition the
dataforagivenforecastingproblemwithnon-stationaritiesinvolvedwiththeseries,
howtoselectevaluationmeasuresdependingonthecharacteristicsofthetimeseries
under consideration and details of popular techniques used for statistical testing for
significance of differences between models. Finally, Sect. 5 concludes the paper by
summarisingtheoverallfindingsofthepaperandhighlightingthebestpracticesfor
forecastevaluation.Thecodeusedforthisworkispubliclyavailableforreproducibil-
ityoftheresults.1
2 Terminologyofforecastevaluation
Thisarticlefocusesonpointforecastevaluation,wheretheinterestistoevaluateone
particular statistic (mean/median) of the overall forecast distribution. However, we
note that there are many works in the literature around predicting distributions and
evaluating accordingly. Figure 1 indicates a common forecasting scenario with the
trainingregionofthedata,theforecastoriginwhichisthelastknowndatapointfrom
which the forecasting begins and the forecast horizon. In this section we provide a
generaloverviewoftheterminologyusedinthecontextofforecastevaluation.
Inforecastevaluation,similartootherMLtasks,validationandtestsetsareused
forhyperparametertuningofthemodelsandfortesting.Evaluationsonvalidationand
testsetsareoftencalledout-of-sample(OOS)evaluationsinforecasting.Thetwomain
setupsforOOSevaluationinforecastingarefixedoriginevaluationandrollingorigin
evaluation (Tashman 2000). Figure 2 shows the difference between the two setups.
1 Availableathttps://github.com/HansikaPH/Forecast_Evaluation_Pitfalls.
123

792 H.Hewamalageetal.
Fig.1 Aforecastingscenariowithtrainingregionofthedata,forecastoriginandtheforecasthorizon
In the fixed origin setup, the forecast origin is fixed as well as the training region,
andtheforecastsarecomputedasone-stepaheadormulti-stepaheaddependingon
therequirements.Intherollingoriginsetup,thesizeoftheforecasthorizonisfixed,
but the forecast origin changes over the time series (rolling origin), thus effectively
creatingmultipletestperiodsforevaluation.Witheverynewforecastorigin,newdata
becomes available for the model which can be used for re-fitting of the model. The
rollingoriginsetupisalsocalledtimeseriescross-validation(tsCV)andprequential
evaluationintheliterature(HyndmanandAthanasopoulos2018;Gamaetal.2013).
Timeseriescanhavedifferentformsofnon-stationaritiesandnon-normalityand
they make time series forecasting and evaluation a more difficult problem in com-
parison to other ML tasks. Listed below are some of such possibly problematic
characteristicsoftimeseries.
1. Non-stationarities.
• Seasonality
• Trends(Deterministic,e.g.,Linear/Exponential)
• StochasticTrends/UnitRoots
• Heteroscedasticity
• StructuralBreaks(suddenchanges,oftenwithlevelshifts)
2. Non-normality
• Non-symmetricdistributions
• Fattails
123

Forecastevaluationfor... 793
Fig.2 Comparisonoffixedoriginversusrollingoriginsetups.Theblueandorangedatapointsrepresent
thetrainingandtestingsetsrespectivelyateachevaluation.Thefigureontheleftsideshowsthefixedorigin
setupwheretheforecastoriginremainsconstant.Thefigureontherightshowstherollingoriginsetup
wheretheforecastoriginrollsforwardandtheforecasthorizonisconstant.Thereddottedlinedtriangle
enclosesallthetimestepsusedfortestingacrossalltheevaluations.Comparedtothefixedoriginsetup,it
isseenthatintherollingoriginsetup,testingdatainstancesineachevaluationpassontothetrainingsetin
thenextevaluationstep
• Intermittency
• Outliers
3. Serieswithveryshorthistory
Non-stationarityingeneralmeansthatthedistributionofthedatainthetimeseriesis
notconstant,butitchangesdependingonthetime(see,e.g.,Sallesetal.2019).What
werefertoasnon-stationarityinthisworkistheviolationofstrongstationaritydefined
asinEq.(1)(CoxandMiller1965).Strongstationarityisdefinedasthedistribution
ofafinitewindow(sub-sequence)ofatimeseries(discrete-timestochasticprocess)
remainingthesameasweshiftthewindowacrosstime.InEq.(1),y referstothetime
t
seriesvalueattimestept;τ ∈Zisthesizeoftheshiftofthewindowandn ∈Nisthe
sizeofthewindow.F Y (y t+τ ,y t+1+τ ,...,y t+n+τ )referstothecumulativedistribution
function of the joint distribution of (y t+τ ,y t+1+τ ,...,y t+n+τ ). Hence, according to
Eq.(1), F isnotafunctionoftime,itdoesnotdependontheshiftofthewindow.
Y
In the rest of this paper, we refer to the violation of strong stationarity simply as
non-stationarity.
F Y (y t+τ ,y t+1+τ ,...,y t+n+τ )= F Y (y t ,y t+1 ,...,y t+n ), forall τ ∈Z and n ∈N
(1)
Figure3givesanexampleofpossibleproblemswhenbuildingMLmodelsonsuch
data,wherethemodelsfailtoproducereasonableforecastsastherangeofvaluesis
differentinthetrainingandtestsets.Differenttypesofnon-stationaritiesareillustrated
inFig.4.Seasonalityusuallymeansthatthemeanoftheserieschangesperiodically
overtime,withafixedlengthperiodicity.Trendscanbetwofold;1)deterministictrends
-changethemeanoftheseries2)stochastictrends(resultingfromunitroots)-change
boththemeanandvarianceoftheseries(Sallesetal.2019).Notethatneithertrend
123

794 H.Hewamalageetal.
Fig.3 Forecastsfromdifferentmodelsonaserieswithunitrootbasednon-stationarity,withstochastic
trends.Inthisexample,wehaveacontinuouslyincreasingseries(increasingmean)duetotheunitroot.
TheMLmodelsarebuiltasautoregressivemodelswithoutanypre-orpost-processing,andassuchhave
verylimitedcapacitytopredictvaluesbeyondthedomainofthetrainingset,seeninthesecondpartofthe
testsetwherepredictionsareconsiderablyworsethaninthefirstpart
nor seasonality are concepts that have precise formal definitions. They are usually
merely defined as smoothed versions of the time series, where for the seasonality
thesmoothingoccursoverparticularseasons(e.g.,inadailyseries,theseriesofall
Mondays needs to be smooth, etc.). Heteroscedasticity changes the variance of the
series and structural breaks can change the mean or other properties of the series.
StructuralbreakisatermusedinEconometricsandStatisticsinatimeseriescontext
todescribeasuddenchangeatacertainpointintheseries.Ittherewithhasconsiderable
overlapwiththenotionofsuddenconceptdriftinanMLenvironment,whereasudden
changeofthedatadistributionisobserved(Webbetal.2016).
On the other hand, data can be far from normality, for example having fat tails,
orwhenconditionssuchasoutliersorintermittencyareobservedintheseries.Non-
stationarities and non-normality are both seen quite commonly in many real-world
time series and the decisions taken during forecast evaluation depend on which of
thesecharacteristicstheserieshave.Thereisnosingleuniversalrulethatappliesto
everyscenario.
3 Motivationandcommonpitfalls
AsbrieflyexplainedinSect.1,thereexistmanyMLbasedpapersforforecastingin
therecentliteraturethatareflawedoratleastweakwithregardstoforecastevaluation.
Thissectionisdevotedtoprovidethemotivationofourworkbydiscussingthemost
common problems and pitfalls associated with forecast evaluation in many recent
literature.
3.1 Benchmarksforforecastevaluation
Benchmarks are an important part of forecast evaluation. Comparison against the
rightbenchmarksandespeciallythesimpleronesisessential.However,ofteninthe
123

Forecastevaluationfor... 795
Fig.4 Differentnon-stationaritiesofseries
forecastingliterature,newlyproposedalgorithmsarenotrigorouslycomparedagainst
therelevantbenchmarks.
3.1.1 Naïvebenchmarkonfinanceseries
Arguably the simplest benchmark that is commonly employed in forecasting is the
naïveforecast,alsocalledpersistencemodelorno-changemodel,thatsimplyusesthe
lastknownobservationastheforecast.Ithasdemonstratedcompetitiveperformance
inmanyscenarios(ArmstrongJan2001),especiallyonseriesthatdemonstraterandom
walkproperties.Equation(2)showsthedefinitionofarandomwalk,where(cid:3) iswhite
t
noise;i.e.sampledfromanormaldistribution.Accordingly,thenaïveforecastatany
time step in the horizon can be defined as in Eq. (3). As the naïve forecast is the
lastknownobservation,theforecastisashiftedversionofthetimeserieswherethe
forecastsimplyfollowstheactuals(seeFig.5b).
y t+1 = y t +(cid:3) t (2)
yˆ t+h = y t (3)
Figure5illustratesthebehaviour ofdifferentmodelsthathavebeentrainedwith
differencingasappropriatepreprocessingonaseriesthathasaunitrootbasednon-
stationarity.Iftheserieshasnofurtherpredictablepropertiesabovetheunitroot(as
in this example), i.e., it is a random walk where the innovation added to the last
observationfollowsanormaldistributionwithameanofzero,thenaïveforecastisthe
theoreticallybestforecast,asalsosuggestedbytheRMSEvaluesreportedinTable1.
Other,morecomplexforecastingmethodsinthisscenariowillhavenotruepredictive
powerbeyondthenaïvemethod,andanypotentialsuperiority,e.g.,inerrorevaluations
123

796 H.Hewamalageetal.
Table1 RMSEvaluesofseveral
|     | Model | RMSE |
| --- | ----- | ---- |
MLmethodsandthenaïve
| forecastonarandomwalk | Randomforest(RF) | 1.01 |
| --------------------- | ---------------- | ---- |
simulatedtimeseriesusing
|     | Supportvectormachine | 1.00 |
| --- | -------------------- | ---- |
rollingorigindatapartitioning
|     | Neuralnetwork | 0.98 |
| --- | ------------- | ---- |
|     | Naïve         | 0.96 |
Thenaïveforecastisthetheoreticallybestforecastingmethodhere
Fig.5 Forecastsfromdifferentmodelsonaserieswithunitrootbasednon-stationarity,withstochastic
trends.TheMLmodelsarebuiltasautoregressiveintegratedmodels,i.e.,differencinghasbeendoneas
pre-processing.Themethodsshowverysimilarbehaviourtothenaïveforecast,anddonotaddanyvalue
overitbydefinitionoftheDataGeneratingProcess(DGP)used
isbypurechance,andshouldbeabletobeidentifiedasaspuriousresultonsufficiently
largedatasets.
In many practical applications, we find series that show strongly integrated
behaviour and therewith are close to random walks, as their innovations have high
degreesofnoise(suchasstockmarketdata,exchangeratedata,andtoalesserextent
wind power, wind speed). Here, a naïve forecast is a trivial yet competitive bench-
mark and without comparing against it, quality of more complex models cannot be
123

Forecastevaluationfor... 797
meaningfully assessed. More complex methods will in such series usually show a
behaviour where they mostly follow the series in the same way as the naïve fore-
cast,andimprovementsareoftensmallpercentagesovertheperformanceofthenaïve
benchmark.
Financialtimeseriessuchasexchangeratesandstockpricesareparticularlyprob-
lematictoforecast.Forexample,exchangeratesareafunctionofcurrenteconomic
conditions and expectations about future valuations. Simultaneously, currencies are
tradedonthefuturesmarket(e.g.,amarketparticipantsaystheywillbuyXamount
of US dollars in 1 year price for Y amount of Australian dollars), providing a mar-
ketexpectationoffuturepricemovements.ThesurveybyRossi(2013)hasanalysed
theliteratureonexchangerateforecastingbasedonadditionaleconomicinformation
andconcludedthatthemostchallengingbenchmarkistherandomwalkwithoutdrift
model.Yet,MLbasedresearchershavecontinuedtointroducesophisticatedNeural
Network(NN)modelsforexchangerateforecastingwithoutproperbenchmarking.In
theworkbyWuetal.(2021),thoseauthorshaveintroducedatransformerbasedmodel
withanembeddeddecompositionblockandanautocorrelationmechanismtoaddress
long-termtimeseriesproperties,calledAutoformer.Theirevaluationsetupincludes
anexchangeratedatasetusedinmanyrecentpapersofthistype(Laietal.2018),tobe
forecasted720daysintothefuture.Predictingdailyexchangeratesbasedononlypast
exchangeratesnearly2yearsintothefuturemaysoundlikeanoutrageousclaimto
Economistsalready,andthoseauthorsthemselvesstateinthatpaper,thatthedataset
containsnoobviousperiodicitiesandthusishardtobepredictedcomparedtoother
datasets.Itisthusunclearhowthedecompositionmechanismusedintheirproposed
modelshouldinanywaymakeavalidcontributiontopredictingtheseseries.Asthose
authorshavenotcomparedtheirmodelagainstthenaïvebenchmark,weexperiment
usinganaïveforecastonthisexchangeratedataset,underthesameevaluationsetup
as those authors. The results are as reported in Table 3. Table 3 reports the results
forAutoformerbothfromourexperimentsaswellastheexperimentsreportedinthe
paper.Asseenhere,theerrorvaluesthatwegetforAutoformerareslightlydifferent
fromtheerrorvaluesreportedinthepaper,duetotherandomnessoftheseedvalues
used in the experiments. Regardless, the naïve forecast beats both the results from
Autoformer across all the horizon sizes tested by a considerable margin, indicating
that the proposed method (and all comparison methods used in the original paper)
isessentiallyuselessonthisparticulardataset.Alsokeepinmindthatinthisexam-
pleAutoformertakeshourstorunonCPUoralternativelyneedsaGPUwith24GB
of memory, to finally arrive at results that are worse than trivial results that require
essentiallynocomputationatall.
More recently, in the work by Zhou et al. (2022a), those authors have proposed
aFrequencyimprovedLegendreMemory(FiLM)modelwhichhelpswithremoving
noisinessinsignalsandalsopreserveshistoricalinformationforlong-termforecasting.
Inthatpapertoo,thoseauthorshaveexperimentedonthesameexchangeratedataset.
According to the results reported in that paper, that model outperforms the naïve
forecastonthelongesthorizonsizeof720onthemultivariateforecastingstudyofthe
exchangeratedataset(theFiLMmodelhasreportedanMSEandMAEof0.727and
0.669,respectively,whereasthenaïveforecasthasanMSEof0.817andanMAEof
0.694asreportedinTable3).Wehaveattemptedtoreproducethesameresultsofthe
123

798 H.Hewamalageetal.
Table2 Resultsfromseveral
|     |     | TrialNo. | MSE | MAE |
| --- | --- | -------- | --- | --- |
rerunsoftheFiLMmodelinthe
| workbyZhouetal.(2022a) |     | 1   | 1.100 | 0.798 |
| ---------------------- | --- | --- | ----- | ----- |
|                        |     | 2   | 1.302 | 0.869 |
|                        |     | 3   | 1.491 | 0.940 |
|                        |     | 4   | 1.218 | 0.841 |
|                        |     | 5   | 1.261 | 0.855 |
Table3 ResultsfromthenaïveforecastandtheAutoformermodelontheexchangeratedataset
| Horizon | Naïve       | Autoformer(Rerun) | Autoformer(OriginalPaper) |     |
| ------- | ----------- | ----------------- | ------------------------- | --- |
|         | MAE MSE     | MAE MSE           | MAE MSE                   |     |
| 96      | 0.192 0.078 | 0.279 0.149       | 0.323 0.197               |     |
| 192     | 0.282 0.158 | 0.399 0.299       | 0.369 0.300               |     |
| 336     | 0.388 0.287 | 0.504 0.460       | 0.524 0.509               |     |
| 720     | 0.694 0.817 | 0.963 1.552       | 0.941 1.447               |     |
Bestmodelsshowninboldfacefont
FiLMmodel,toinvestigatethestatisticalsignificanceofthedifferencecomparedto
the naïve forecast. However, using five trials we have been unable to reproduce the
exactsameresultsonthehorizonsizeof720,andalltheresultswehavebeenableto
obtainusingthecodepublishedwiththeoriginalpapershowaperformanceinferior
tothenaïveforecast.TheseresultsfromthefivetrialsarereportedinTable2.Also
note that within each trial, the experiment is repeated 5 times using random seeds
and the mean of the metrics is reported to comply with what the authors have done
intheirwork.AsreportedinTable2,theinabilityoftheFiLMmodeltoconsistently
outperformthenaïveforecastindicatesthattheresultsreportedinthepaperaremost
likelyspuriousandobtainedrandomlybychance.
There have been many other recent works both published in ML outlets or pub-
lishedonpreprintserversalonewhichhavefollowedsimilarapproachestointroduce
NNbasedalgorithmsforlong-termforecastingandthentestedthemusingthesame
exchangeratedatasetbutwithoutcomparisonsagainstthenaïvebenchmarkandthere-
with leading to the same problematic conclusions of superiority of the respective
methods,namelyZhouetal.(2022b);Challuetal.(2022);Duetal.(2022);Sunand
Boning (2022); Woo et al. (2022); Zhou et al. (2022c); Li et al. (2022a); Shabani
etal.(2022).Whileitisgoodpracticetofollowacommonsetupforfurtherresearch
whichallowsforcomparisonagainstthepreviousstate-of-the-artmethods,iftheorig-
inal setup is flawed this means that all successors are flawed as well. As such, the
benchmarksandtheerrormeasureusedplayanimportantroleinsuchasetting.For
instance,byusingarelativeerrormeasure(detailedfurtherinSect.4.2)thatletsus
directlycompareagainstasimplebenchmarksuchasthenaïve,wecanbecertainof
thecompetitivenessofthemodelagainstsimplemethods.
Apartfromthefailuretousethecorrectbenchmarksasexplainedabove,thereare
furtherissuesassociatedwiththeseexchangeratetimeseries,thatmakesproducing
123

Forecastevaluationfor... 799
forecastsforthemafundamentallyflawedtask.Oneissueisthatexchangeratedata
(andinparticularthisdataset)isbasedontradingdays,meaningthatthetimeseries
thatalltheaforementionedworkshavedealtwithdonotcontainweekendsandarenot
equallyspaced,sothatanycommentsonseasonalityandcyclelengthinthesepapers
arelikelywrong.However,themostimportantpointisthatdataismorethaninputinto
analgorithm.Thelargebodyofliteratureineconomicsandfinanceover50yearsstates
thatitisnotsensibletoforecastexchangeratetimeseries,asitviolatestheefficient
markethypothesis(Fama1970).Thenatureofamarketisthatthepricereflectsallthe
informationpubliclyavailable,andevenifitdoesnotdoitforashortperiod(suchas
minutesordays;ormillisecondsinhigh-frequencytrading),andsomeinvestorsenjoy
extrainformation,theywillactonit,andthemarketpricewilladapt.Thereisaknown
persistence in the return volatility of foreign exchange rate markets (Berger et al.
2009).Still,thereisnoevidencethatitisreasonabletoassumetoforecastexchange
rates720daysintothefuture.Thefinalopenquestionofforecastingtheseexchange
ratescompletelyleftoutbytheaforementionedliteratureis,whyweareforecasting
exchange rate in the first place. Is the intention to trade on that information, or is it
forriskmanagement?Howdoesanerrormeasurethattranslatestobeingmorethan
50%ofthetimewrongleadtoanythingelsethanthebankruptcyoftheuser?Would
theauthors themselves besatisfiedthattheirpension fundisusingtheirown model
forinvestingtheirmoney?Weguessitisfairtoanswerthiswithno.
Similar considerations hold for stock price forecasting. Some examples from the
recentMLliteratureinthisareathatbenchmarkonstockmarketrelateddatawithout
comparisonsagainstthenaïvebenchmarkareShenetal.(2020);Duetal.(2021);Lin
etal.(2021).Stockmarketdataisanotherclassicalexamplewheredataisabundant,
but stock returns are deemed to be “almost unpredictable” (Engle 2003), especially
using only past stock prices as inputs alone, in the classic Economics literature, as
stock prices are again assumed to not be a function of their own past but of current
marketconditionsandexpectationsaboutfuturevaluations,andinanefficientmar-
ket,forecastingusingonlypaststockpricedatawillnotyieldresultsmoreaccurate
than a naïve forecast. It is important to note in this context that this holds for stock
pricesand returns,butnotvolatility,whichispredictable, e.g.,usingautoregressive
conditionalheteroskedasticity(ARCH),afindingwhichledtotheawardofthe2003
NobelMemorialPrizeinEconomicSciencestoRobertF.Engle(Engle2003).
Assuch,papersthatclaimthattheycanpredictstockpricesorreturns,orexchange
rates based on historic readings of these same signals alone need to be aware that
their claims contradict some central notions in Economics and that they need to be
evaluatedveryrigorously,astheirresultsarelikelytobespurious.
3.1.2 Othersimpleforecastingbenchmarks
On series that have clear seasonal patterns, models should accordingly be bench-
markedagainsttheseasonalnaïvemodelasthemostsimplisticbenchmark,andalso
othersimplebenchmarksarecommonlyusedinforecasting.IntheworkbyZhouetal.
(2021) those authors have proposed a novel memory and time efficient transformer
based architecture, namely Informer for long sequence forecasting. That paper has
alsowontheoutstandingpaperawardattheAssociationfortheAdvancementofArti-
123

| 800 |     |     | H.Hewamalageetal. |
| --- | --- | --- | ----------------- |
Table4 Resultsofthe
|     | Model | ETTh1 (720) | ECL (960) |
| --- | ----- | ----------- | --------- |
DHR-ARIMAmodelalongwith
|     |     | MSE MAE | MSE MAE |
| --- | --- | ------- | ------- |
Informerandtheother
| benchmarksontheunivariate | Informer | 0.269 0.435 | 0.582 0.608 |
| ------------------------- | -------- | ----------- | ----------- |
forecastingtaskintheworkby
| Zhouetal.(2021) | Informer† | 0.257 0.421 | 0.594 0.638 |
| --------------- | --------- | ----------- | ----------- |
|                 | LongTrans | 0.273 0.463 | 0.624 0.645 |
|                 | Reformer  | 2.112 1.436 | 7.019 5.105 |
|                 | LSTMa     | 0.683 0.768 | 1.545 1.006 |
|                 | DeepAR    | 0.658 0.707 | 0.657 0.683 |
|                 | ARIMA     | 0.659 0.766 | 1.370 0.982 |
|                 | Prophet   | 2.735 3.253 | 6.901 4.264 |
|                 | DHR-ARIMA | 0.140 0.297 | 0.433 0.499 |
†whichusesacanonicalself-attentionmechanism
Bestmodelsshowninboldfacefont
ficial Intelligence (AAAI) conference 2021. In that work several experiments have
been conducted using Electricity Transformer Temperature data (ETT), Electricity
ConsumptionLoad(ECL)2dataandWeatherdata.TheETTandECLhourlydatasets
clearly show strong multiple seasonal patterns (being hourly series, daily, weekly,
andyearlypatternsaretobeexpected).However,theInformermodelhasonlybeen
benchmarkedagainstnon-seasonalARIMAwhichisnotcapableofhandlingmultiple
seasonalities,andisagrotesquelymisspecifiedmodelthatwouldnotbeusedinprac-
tice.Toclaimitssuperiorperformanceinthelonghorizonforecastingproblems,the
proposedInformermodelinthiscaseneedstobecomparedagainststatisticalstandard
benchmarksthatinherentlyhandlemultipleseasonalitieswell,suchastheDynamic
HarmonicRegressionARIMA(DHR-ARIMA)modelandtheTBATSmodel(Hynd-
manandAthanasopoulos2018).Todemonstratethis,weconductanexperimentwith
aDHR-ARIMAmodelontheETTh andtheECLdatasetsontheirrespectivelongest
1
horizon sizes (720 for the ETTh dataset and 960 for the ECL dataset) for the uni-
1
variateforecastingtask.FortheETTh 1 dataset,dailyandyearlyseasonalpatternsare
incorporatedwhereasfortheECLdataset,alldaily,weeklyandyearlyseasonalities
areincludedusingFouriertermsintheDHR-ARIMAmodel.Theresultsarereported
in Table 4, along with the results for the benchmark models shown in the original
paper.ThehorizonsizeisshownwithinparenthesesnexttothedatasetnameinTable
4.Asseenfromtheseresults,whentheFouriertermsareincorporatedtocapturethe
multipleseasonalities,thestandardDHR-ARIMAcanoutperformARIMAaswellas
thetwovariantsoftheproposedalgorithm,InformerandInformer†.
Apartfromthat,therecentworkbyZengetal.(2022)haschallengedthelong-term
timeseriesforecastingcapabilityoftransformerbasedmodelsingeneralbycomparing
againstarelativelysimplelinearlayerbasedNN,i.e.,asetoflinearmodelstrained
fortheforecastinghorizoninquestiondirectly.Asthoseauthorshavestatedintheir
work,mostoftheperformancegainsoftheaforementionedtransformerbasedmodels
forlong-termforecastingareduetocomparingtheirdirectmulti-stepaheadforecasts
against iterative forecasts that are produced from more traditional methods, which
2
https://archive.ics.uci.edu/ml/datasets/ElectricityLoadDiagrams20112014
123

Forecastevaluationfor... 801
inherentlyhaveerroraccumulationissuesduetotherecursivenatureofforecasting.
This claim once again emphasises the need to perform comparisons with the right
andthemostcompetitiveestablishedforecastingbenchmarksfortherelevantstudy,
as directly trained linear models have been shown to outperform all the considered
transformerarchitecturesinthatwork.
3.2 Datasetsforempiricalevaluations
AnothercommonproblemintheMLbasedforecastingliteratureisthatmanyworks
donotusesufficientamountsofdatasets/timeseriesfortheexperimentsforreason-
ablyclaimingthesuperiorperformanceoftheproposedalgorithms.Whileitmaybe
somewhatsubjectivewhatamountofseriesissufficient,oftentimespapersuseonly
a handful of series when the authors clearly don’t seem to care about their particu-
larapplicationand/orwhenhundredsofseriescouldbereadilyavailableforthesame
applicationcase,e.g.,innotoriousstockreturnpredictiontasks.Someexamplesalong
theselines(therearemanymoreintheliterature)aretheworksofLiuetal.(2021,
2020); Godfrey and Gashler (2018); Shen et al. (2020), and Zhang et al. (2021). In
particular,Zhangetal.(2021)use3timeseriesintotal,asimulatedAR(1)process,a
bitcoinpriceseriesandaninfluenza-likeillnessseries,toevaluatetheirnon-parametric
neural network method. While the influenza-like illness series may be a good fore-
castingcasestudy,basicallythesameconsiderationsasforexchangeratesandstock
pricesholdforbitcoinprices,thoughbitcoinwaspresumablyalessefficientmarket,
especiallyinitsinfancy.ThebestmodeltoforecastanAR(1)processistriviallyan
AR(1)model(whichisnotusedasabenchmarkinthatpaper),sofittingcomplexneu-
ralnetworkstothisseriesmakesverylimitedsense.3Theauthorsarehereeffectively
fittinganeuralnetworktomodela2-dimensionallinearrelationshipplusnoise.
3.3 Evaluationmeasuresforforecasting
Avarietyofevaluationmeasureshavebeenproposedforforecastevaluationoverthe
years, and thus ML based forecasting researchers seem to be in a situation unable
toclearlypicktheevaluationmeasuresthatbestsuittheirrequirementsandthedata
athand.Forexample,intheworkbyLaietal.(2018),thoseauthorshaveusedtwo
measuresRootRelativeSquaredError(RSE)andEmpiricalCorrelationCoefficient
(CORR) for the evaluation which both use scaling based on the mean of the time
series.Whilethismayworkasascalingtechniquefortimeseriesthathaveminimal
ornotrends,forseriesthatcontaintrendbasednon-stationaritiesthisdoesnotscale
theseriesmeaningfully.Yet,thisinformationisonlyimplicitandnotconveyedtothe
readerintheirwork.Consequently,therehavebeenmanyotherworkswhichfollowed
thesameevaluationsetupandthemeasureswithoutanyattentiontowhethertheused
3 Onecouldarguethatnotalwaysthetruedatageneratingprocess(DGP)isthebestforecastingmodel,
butthisusuallyhappensforcomplexDGPswherenotenoughdataisavailabletoestimatetheirparameters
correctlyandsosimplermodelsperformbetterforforecasting.However,anAR(1)isalreadyverysimple
sothatcomparedtoaconsiderablymorecomplexneuralnetworkthisconsiderationseemsnotrelevant
here.
123

802 H.Hewamalageetal.
seriescontaintrendsornot(examplesareGuoetal.2022;Shihetal.2019;Wuetal.
2020; Ye et al. 2022). Although this allows for direct comparisons against previous
work,italsohascausedallsuccessiveworkstooverlookthesameissueswithtrended
timeserieswiththeusederrormeasures.
Someworksalsousescale-dependentmeasuressuchasMeanSquaredError(MSE),
RMSEandMAEonmultivariatedatasetshavingmanytimeseries(examplesareCui
etal.2021;Duetal.2021;Yeetal.2022).Whilethisisreasonableifalltheseriesin
thedatasethavesimilarscales,ifthescalesaredifferent,thismeansthattheoverall
error value would be driven by particular series. Some have used the coefficient of
determination(R2)betweentheforecastsandtheactualvaluesasaforecastevaluation
measureaswell(forexampleShenetal.2020;Zhouetal.2022).Thiscanbeaquite
misleading evaluation measure especially in the case of random walk time series,
which may give almost perfect R2 values (close to 1) due to the following nature
of the series indicating a competitive performance of the model, whereas in reality
theseriesdoesnothaveanypredictablepatternsatall.MAPEisanotherevaluation
measurecommonlyappliedincorrectlyonserieshavingverysmallvaluesintherange
[−1,1](examplesareMoonetal.2022;Wuetal.2020).Duetothedenominatorof
theMAPEwhichistheactualvalueofthetimeseries,onserieshavingvaluesclose
to0,MAPEgivesexcessivelylargevaluesirrespectiveoftheactualprediction.
3.4 Forecastplots
Plotswithtimeseriesforecastingresultscanbequitemisleadingandshouldbeused
withcaution.Analysingplotsofforecastsfromdifferentmodelsalongwiththeactuals
andconcludingthattheyseemtofitwellcanleadtowrongconclusions.Itisimportant
tousebenchmarksandevaluationmetricsthatarerightforthecontext.Inascenario
likearandomwalkseriesasinFig.5asstatedbefore,visuallyourmodelsmaylook
likeachievingsimilarorbetteraccuracythanthenaïvemethod,butitwillbeaspurious
result.Thevisualappealofageneratedforecastorthepossibilityofsuchaforecast
tohappeningeneralarenotgoodcriteriatojudgeforecasts.However,manyrecent
forecastingliteratureseemtouseforecastplotsthatdonotconveymuchinformation
regardingtheperformanceofthemethods(forexampleLiuetal.2021, 2020;Duetal.
2021).
Figure 6a shows a monthly time series with yearly seasonal patterns along with
forecasts from the ETS model. The figure furthermore shows the forecasts under
fixedoriginandrollingorigindatapartitioningschemesforthenaïveforecast.When
periodic re-fitting is done with new data coming in as in a rolling origin setup, the
naïve forecast gets continuously updated with the last observed value. For the fixed
origincontextontheotherhand,thenaïveforecastremainsconstantasastraightline
corresponding to the last seen observation in the training series. We see that with a
rolling-originnaïveforecast,thepredictionstendtolookvisuallyveryappealing,as
the forecasts follow the actuals and our eyes are deceived by the smaller horizontal
distances instead of the vertical distances that are relevant for evaluation. Figure 6b
illustratesthisbehaviour.Itisclearhowthehorizontaldistancebetweentheactuals
andthenaïveforecastatbothpointsAandBaremuchlesscomparedtothevertical
123

Forecastevaluationfor... 803
Fig.6 Propertiesofthenaïveforecast
Table5 RMSEvaluesofrolling
Model RMSE
originversusfixedoriginnaïve
forecastsandETSforecastson
Naïve(RollingOrigin) 31.23
thetimeseriesinFig.6a
Naïve(FixedOrigin) 37.10
ETS 29.93
distances which are the relevant ones for evaluation. In these situations we need to
relyontheerrormeasures,astheplotsdonotgiveusmuchinformation.Asreported
inTable5,forthisscenariotheETSforecastshaveasmallerRMSEerrorcompared
tobothrollingoriginandfixedoriginnaïveforecasts.
Figure 7 shows another series having unit root based non-stationarity and fixed
originforecastsfromseveralmodelsandthenaïveforecastforaforecasthorizonof
60timestepsahead.Thisshowsanotherissuewithusingplotstodetermineforecast
accuracy.Asexplainedpreviously,onarandomwalktimeseries,anaïveforecastis
thetheoreticallybestforecastthatcanbeobtained.ThisisalsoclarifiedbytheRMSE
valuesfortheseforecastsfromthedifferentmodelsasreportedinTable6.However,
123

804 H.Hewamalageetal.
Table6 RMSEvaluesofseveral
Model RMSE
methodsandthenaïveforecast
onaunitrootbasedtimeseries
RF 3.18
usingfixedorigindata
SupportVectorMachine 17.88
partitioning
NeuralNetwork 35.22
ARIMA 6.44
Naïve 3.04
Fig.7 Fixedoriginforecastsfromseveralmodelsandthenaïveforecastonarandomwalktimeseries
thenaïveforecastforfixedoriginisaconstant.Althoughthisdoesnotlookrealistic,
andinmostapplicationdomainswecanbecertainthattheactualswillnotbeconstant,
practitionersmaymistakenlyidentifysuchbehaviourasapotentialproblemwiththe
models, where this forecast is indeed the best possible forecast in the sense that it
minimizestheerrorbasedontheinformationavailableatpresent.
Insummary,plotsoftheforecastscanbedeceivingandshouldbeusedmostlyfor
sanity checking. Decisions should mostly be made based on evaluations with error
measuresandnotbasedonplots.
3.5 Dataleakageinforecastevaluation
Dataleakagereferstotheinadvertentuseofdatafromthetestset,ormoregenerally
data not available during inference, while training a model. It is always a potential
problem in any ML task. For example, Kaufman et al. (2012) present an extensive
reviewontheconceptofdataleakagefordataminingandpotentialwaystoavoidit.
Arnott et al. (2019) discuss this in relation to the domain of finance. Hannun et al.
(2021)proposeatechniquebasedonFisherinformationthatcanbeusedtodetectdata
leakage of a model with respect to various subsets of the dataset. Brownlee (2020)
also provide a tutorial overview on data preparation for common ML applications
whileavoidingdataleakageintheprocess.However,inforecastingdataleakagecan
happen easier and can be harder to avoid than in other ML tasks such as classifica-
tion/regression.
123

Forecastevaluationfor... 805
Forecasting is usually performed in a self-supervised manner with rolling origin
evaluations where periodic re-training of models is performed, and within this re-
training,itisnormalthatdatatravelsfromthetesttothetrainingsetasseenonFig.
2. As such, it is often difficult and not practical to separate training and evaluation
code bases. As such, we often have to trust the software provider that everything is
implementedcorrectly,andanexternalevaluationisdifficult.
Also, more indirect forms of data leakage can happen in forecasting. In analogy
to classification/regression, where data leakage sometimes happens by normalising
databeforepartitioningforcross-validation,inforecasting,dataleakagecanhappen
byperformingsmoothing,decomposition(modedecomposition),normalisationetc.
overthewholeseriesbeforepartitioningfortrainingandtesting.Thiscansometimes
be seen in ML based forecasting literature. In the work by Ran et al. (2023) those
authorsperformEmpiricalModeDecomposition(EMD)presumablyoverthewhole
series.Zhouetal.(2022)performnormalisationofthetimeseriespresumablybefore
thetrain,testsetsplit.KurangaandPillay(2022)alsoperform0-1normalisationof
thetimeseriespresumablybeforemodelling.Theyhaveusedtwoforecasthorizons
onthesameseries(inarollingoriginfashion),yetthereisnomentiontoperforming
thenormalisationtwicetoreflectthetrainingdataineachcase.Hencethatcouldlead
todataleakagetoo.Todemonstratetheeffectofleakage,weperformanexperiment
on a random walk time series using a rolling origin setup. EMD is performed on
the series and the intrinsic mode functions are each modelled using Random Forest
(RF)modelsandtheresiduemodelledusinganARIMAmodel.Inthedataleakage
scenario,EMDisperformedonthewholeserieswhereasinthenoleakagescenario,
EMD is performed iteratively for each new training set in the rolling origin setup.
As EMD has some low-frequent components, applying it over the full series, these
low-frequent components contain considerable information about the series’ future.
Theforecasthorizonissetto20stepswith50rollingoriginsconstitutinganoverall
testsetof1000steps.TheresultsarereportedinTable7.Asseenbytheresults,with
dataleakagethemodelbecomesthebestmodelevenoutperformingthenaïveforecast
whichisthetheoreticallybestforecastonarandomwalkseries.The p-valueindicates
the p-value from the Wilcoxon signed-rank test applied to measure the statistical
significanceofthedifferencesofthetwotechniques(leakagevs.noleakage)against
thenaïveforecast.Ap-value<0.05indicatesthatthemethodissignificantlydifferent
from the naïve forecast. Therefore, from these results it is clear that although when
noleakageispresentinthemethod,theforecastissignificantlyworsethanthenaïve
forecast, when leakage is incorporated, the method has a nearly significant p-value
rendering it better than the naïve forecast. These forecasts are further visualized in
the plots in Fig. 8. Data leakage can happen even when extracting features such as
tsfeatures (Hyndman et al. 2019), catch22 (Lubba et al. 2019) that are not
constantovertime,tofeedasinputstothemodel.Thus,featurescanbeextractedonly
fromthetrainingsetdata,andmayneedtobere-calculatedeitherperiodicallyorover
thespecificinputwindows.However,thiscanbecomputationallyexpensive.
Anothertypeofleakageespeciallywhentrainingglobalmodelsthatlearnacross
series, which is common practice nowadays for ML models, is when one series in
thedatasetcontainsinformationaboutthefutureofanotherseries.Forexamplewith
anexternalshocklikeCOVID-19oraglobaleconomycollapse,alltheseriesinthe
123

806 H.Hewamalageetal.
Table7 RMSEvaluesforthe
Model RMSE p-value
leakageandnoleakage
experimentsonaunitrootbased
Naïve 3.46 –
timeseries
LeakageModel 3.12 0.067
NoLeakageModel 5.65 1.85x10
−6
Thep-valuesfromthestatisticaltestsofdifferencesagainstthenaïve
forecastarealsoreported
Fig.8 Forecastsfromamodelwithleakageandnoleakageonatimeserieshavingunitrootbasednon-
stationarity
datasetcanbeequallyaffected.Therefore,iftheseriesinthedatasetarenotaligned
and one series contains the future values with respect to another, when splitting the
training region, future information can be already included within the training set.
However,inrealworldapplicationseriesareusuallyalignedsothatthisisnotabig
problem.Ontheotherhand,inacompetitionsetupsuchastheM3andM4forecasting
competitions(MakridakisandHibon2000;Makridakisetal.2020),wheretheseries
arenotaligned,thiscaneasilyhappen(Talagala2020).
Dataleakagecanalsohappensimplyduetousingthewrongforecasthorizon.This
can happen by using data that in practice will become available later. For example,
we could build a one-day-ahead model, but use summary statistics over the whole
day.Thismeansthatwecannotrunthemodeluntilmidnight,whenwehavealldata
fromthatdayavailable.Iftherelevantpeoplewhousetheforecastsworkonlyfrom
9am-5pm,itbecomeseffectivelyasame-daymodel.Theotheroptionistosettheday
tostartandendat5pmeveryday,butthatmayleadtootherproblems.
In conclusion, data leakage dangers are common in self-supervised forecasting
tasks.Itisimportanttoavoidleakageproblems1)inrollingoriginschemesbybeing
abletoverifyandtrusttheimplementation,asexternalevaluationcanbedifficult2)
duringpreprocessingofthedata(normalising,smoothingetc.)andextractingfeatures
suchastsfeaturesbysplittingthedataintotrainingandtestsetsbeforehand3)
bymakingsurethatwithinasetofseries,oneseriesdoesnotcontaininitstraining
periodpotentialinformationaboutthefutureofanotherseries.
123

Forecastevaluationfor... 807
4 Guidelinesandbestpracticesforforecastevaluation
Forecastmodelbuildingandevaluationtypicallyencompassesthefollowingsteps.
• Datapartitioning
• Forecasting
• ErrorCalculation
• ErrorMeasureCalculation
• StatisticalTestsforSignificance(optional)
The process of evaluation in a usual regression problem is quite straightforward.
Thebestmodeloutofapooloffittedmodelsisselectedbasedonthevalueofafinal
errormeasureonthevalidationset.Therelevanterrormeasuresusedetc.arestandard
andestablishedasbestpracticesinthesedomains.However,whenitcomestoforecast
evaluation,manydifferentoptionsareavailableforeachoftheaforementionedsteps
and no standards have been established thus far, and hence all the pitfalls in the
literatureasexplainedinSect.3.Therefore,inthissectionwearepresentingasetofbest
practicesandguidelinesforeachoftheaforementionedstepsinforecastevaluation.
4.1 Datapartitioning
Inthefollowingwepresenttheguidelinesarounddatapartitioningforforecasteval-
uation.
4.1.1 Fixedoriginsetup
Fixedoriginsetupisafasterandeasiertoimplementevaluationsetup.However,witha
singleseries,thefixedoriginsetuponlyprovidesoneforecastpereachforecaststepin
thehorizon.AccordingtoTashman(2000),apreferredcharacteristicofOOSforecast
evaluationistohavesufficientforecastsateachforecaststep.Also,havingmultiple
forecastsforthesameforecaststepallowstoproduceaforecastdistributionpereach
stepforfurtheranalysis.AnotherrequirementofOOSforecastevaluationistomake
theforecasterrormeasuresinsensitivetospecificphasesofbusiness(Tashman2000).
However,withafixedoriginsetup,theerrorsmaybetheresultofparticularpatterns
only observable in that particular region of the horizon (Tashman 2000). Therefore,
the following multi period evaluation setups are introduced as opposed to the fixed
originsetup.
4.1.2 Rollingorigin,timeseriescross-validationandprequentialevaluationsetups
ArmstrongandGrohman(1972)areamongthefirstresearcherstogiveadescriptive
explanation of the rolling origin evaluation setup. Although the terms rolling origin
setupandtsCVareusedinterchangeablyintheliterature,inadditiontotheforecast
originrollingforward,tsCValsoallowstoskiporigins,effectivelyrollingforwardby
morethanonestepatatime(analogouslytothedifferencebetweenaleave-one-out
CVandak-foldCV).
123

808 H.Hewamalageetal.
Fig.9 ComparisonofExpandingWindowversusRollingWindowsetups.Theblueandorangepoints
representthetrainingandtestsets,respectively.ThefigureontheleftsideshowstheExpandingWindow
setupwherethetrainingsetkeepsexpanding.ThefigureontherightshowstheRollingWindowsetup
wherethesizeofthetrainingsetkeepsconstantandthefirstpointofthetrainingsetkeepsrollingforward
Withsuchmultiperiodevaluations,eachtimetheforecastoriginupdates,themodel
encountersnewactualdata.Withnewdatabecomingavailable,wehavetheoptions
to – in the terminology of Tashman (2000) – either update the model (feed in new
dataasinputs)orrecalibrateit(refitwithnewdata).Althoughforsomeofthetradi-
tionalmodelssuchasETSandARIMA,theusualpractice(andtheimplementation
intheforecastpackage)inarollingoriginsetupistorecalibratethemodels,for
generalMLmodelsitismorecommontomostlyjustacceptnewdataasinputsand
only periodically retrain the model (updating). As ML methods tend to work better
with higher granularities, re-fitting is not an option (for example, a monthly series
predicted with ETS vs. a 5-minutely series predicted with Light Gradient Boosting
Models).Therefore,retrainingasthemostrecentdatabecomesavailablehappensin
MLmethodsmostlyonlywhensomesortofconceptdrift(changeoftheunderlying
datageneratingprocess)isencountered(Webbetal.2016).
Rolling origin evaluation can be conducted in two ways; 1) Expanding window
setup 2) Rolling window setup. Figure 9 illustrates the difference between the two
approaches.Theexpandingwindowmethodisagoodsetupforsmalldatasets/short
series (Bell and Smyl 2018). On the other hand, the rolling window setup removes
theoldestdatafromtrainingasnewdatabecomesavailable(Cerqueiraetal.2020).
Thiswillnotmakeadifferencewithforecastingtechniquesthatonlyminimallyattend
tothedistantpast,suchasETS,butmaybebeneficialwithpureautoregressiveML
models,thathavenonotionoftimebeyondthewindows.Apotentialproblemofthe
rollingoriginsetupisthatthefirstfoldsmaynothavemuchdataavailable.However,
thesizeofthefirstfoldsisnotanissuewhendealingwithlongseries,thusmaking
rollingoriginsetupagoodchoicewithsufficientamountsofdata.Ontheotherhand,
with shortseries itis also possible to perform a combination of the aforementioned
two rolling origin setups where we start with an expanding window setup and then
movetoarollingwindowsetup.
123

Forecastevaluationfor... 809
Fig.10 Comparisonof
randomizedCVversusOOS
evaluation.Theblueandorange
dotsrepresentthetrainingand
testsets,respectively.Inthe
usualk-fold-CVsetupthetesting
instancesarechosenrandomly
overtheseries.InOOS,thetest
setisalwaysreservedfromthe
endoftheseries
4.1.3 (Randomized)Cross-validation
Theaforementionedtwotechniquesofdatapartitioningpreservethetemporalorderof
thetimeserieswhensplittingandusingthedata.Acommonmisconceptionisthatthis
isalwaysanecessitywhendealingwithtimeseries.Anotherformofdatapartitioning
istouseacommonrandomizedCVschemeasfirstproposedbyStone(1974).This
schemeisvisualizedinFig.10.Comparedtotheaforementionedvalidationschemes
whichpreservethetemporalorderofthedata,thisformofrandomizedCVstrategy
canmakeefficientuseofthedata,sinceallthedataisusedforbothmodeltraining
as well as evaluation in iterations (Hastie et al. 2009). This helps to make a more
informedestimationaboutthegeneralisationerrorofthemodel.
However, this form of random splitting of a time series does not preserve the
temporalorderofthedata,andisthereforeoftentimesnotusedandseenasproblematic.
Thecommonpointsofcriticismforthisstrategyarethat,1)itcanmakeitdifficultfor
amodeltocaptureserialcorrelationbetweendatapoints(autocorrelation)properly,2)
potentialnon-stationaritiesintimeseriescancauseproblems(forexample,depending
on the way that the data is partitioned, if alldata from Sundays happen to be inthe
test set but not the training set in a series with weekly seasonality, then the model
willnotbeabletoproduceaccurateforecastsforSundayssinceithasneverseendata
ofSundaysbefore),3)thetrainingdatacontainsfutureobservationsandthetestset
containspastdataduetotherandomsplittingand4)sinceevaluationdataisreserved
randomlyacrosstheseries,theforecastingproblemshiftstoamissingvalueimputation
problem which certain time series models are not capable of handling (Petropoulos
2022).
Despitetheseproblems,randomizedCVcanbeappliedtopureARmodelswithout
serialcorrelationissues.Bergmeiretal.(2018)theoreticallyandempiricallyshowthat
CVperformswellinapureARsetup,aslongasthemodelsnestorapproximatethe
true model, as then the errors are uncorrelated, leaving no dependency between the
individualwindows.Tocheckthis,itisimportanttoestimatetheserialcorrelationof
residuals.Forthis,theLjung-Boxtest(LjungandBox1978)canbeusedontheOOS
residualsofthemodels.Whileforoverfittingmodelstherewillbenoautocorrelation
left in the residuals, if the models are underfitted, some autocorrelation will be left
in the OOS residuals. If there is autocorrelation left, then the model still does not
usealltheinformationavailableinthedata,whichmeanstherewillbedependencies
betweentheseparatewindows.Insuchascenario,CVofthetimeseriesdatasetwill
notholdvalid,andunderestimatethetruegeneralisationerror.Theexistenceofsignif-
icantautocorrelationsanywaymeansthatthemodelshouldbeimprovedtodobetter
123

810 H.Hewamalageetal.
ontherespectiveseries(increasetheARordertocaptureautocorrelationetc.),since
themodelhasnotcapturedalltheavailableinformation.Oncethemodelsaresuffi-
cientlycompetentincapturingthepatternsoftheseries,forpureARsetups(without
exogenousvariables),standardk-foldCVisavalidstrategy.Therefore,insituations
withshortseriesandsmallamountsoftrainingdata,whereitisnotpracticallyfeasible
to apply the aforementioned tsCV techniques due to the initial folds involving very
smalllengthsoftheseries,thestandardCVmethodwithsomecontrolofunderfitting
ofthemodelsisabetterchoicewithefficientuseofdata.
The aforementioned problem that the testing windows can contain future obser-
vations, is also addressed by Bergmeir et al. (2018). With the CV strategy, the past
observations not in the training data but existing in the test set can be considered
missingobservations,andthetaskisseenmoreasamissingvalueimputationprob-
lemratherthanaforecastingproblem.ManyforecastingmodelssuchasETS(inits
implementation in the forecast package (Hyndman and Athanasopoulos 2018)),
whichiteratethroughoutthewholeseries,cannotproperlydealwithmissingdata.For
RecurrentNeuralNetworks(RNN)aswell,duetotheirinternalstatesthatareprop-
agatedforwardalongtheseries,standardk-foldCVwhichpartitionsdatarandomly
acrosstheseriesisusuallynotapplicable.Therefore,forsuchmodels,theonlyfeasible
validationstrategyistsCV.ModelssuchasETScananywaytraincompetitivelywith
minimalamountsofdata(asisthecasewiththeinitialfoldsofthetsCVtechnique)
andthus,arenotquiteproblematicwithtsCV.However,forreasonablytrainedpure
AR models, where the forecasts for one window do not in any way depend on the
informationfromotherwindows(duetonotunderfittingandhavingnointernalstate),
itdoesnotmakeadifferencebetweenfillingthemissingvaluesinthemiddleofthe
seriesandpredictingfuturevalues,wherebothareperformedOOS.Nevertheless,the
findingsbyBergmeiretal.(2018)arerestrictedtoonlystationaryseries.
4.1.4 Datapartitioningfornon-stationarydata
Cerqueira et al. (2020) experimented using non-stationary series, where they have
concluded that OOS validation procedures preserving the temporal order (such as
tsCV),aretherightchoicewhennon-stationaritiesexistintheseries.However,apos-
siblecriticismofthatworkisthechoiceofmodels.WehaveseeninSect.3thatML
modelsareoftentimesnotabletoaddresscertaintypesofnon-stationaritiesoutofthe
box. More generally speaking, ML models are non-parametric, data-driven models.
Assuch,themodelsaretypicallyveryflexibleandthefunctionfitteddependsheavily
onthecharacteristicsoftheobserveddata.Thoughrecentlychallenged(Balestriero
etal.2021),acommonnotionisthatMLmodelsaretypicallygoodatinterpolation
andlackextrapolationcapabilities.ThemodelsusedbyCerqueiraetal.(2020)include
severalMLmodelssuchasaRule-basedRegression(RBR)model,aRFmodeland
aGeneralizedLinearModel(GLM),withoutinanywayexplicitlytacklingthenon-
stationarity in the data (similar to our example in Sect. 3). Thus, if a model is poor
andnotproducinggoodforecasts,performingavalidationtoselecthyperparameters,
usinganyoftheaforementionedCVstrategies,willbeoflimitedvalue.Furthermore,
andmoreimportantly,non-stationarityisabroadconceptandbothforthemodelling
andtheevaluationitwilldependonthetypeofnon-stationaritywhichprocedureswill
123

Forecastevaluationfor... 811
performwell.Forexample,withabruptstructuralbreaksandlevelshiftsoccurringin
theunknownfuture,butnotinthetrainingandtestset,itwillbeimpossibleforthe
models to address this change and none of the aforementioned evaluation strategies
woulddosoeither.Inthissituation,eventsCVwouldgrosslyunderestimatethegen-
eralisationerror.ForamoregradualunderlyingchangeoftheDGP,avalidationset
attheendoftheserieswouldbemoreappropriatesinceinthatcase,thedatapoints
closertotheendoftheseriesmaybealreadyundergoingthechangeofthedistribu-
tion.Ontheotherhand,iftheserieshasdeterministictrendorseasonality,whichare
straightforwardtoforecast,theycanbesimplyextractedfromtheseriesandpredicted
separatelywhereasthestationaryremaindercanbehandledusingthemodel.Insuch
a setup, the k-fold CV scheme will work well for the model, since the remainder
complieswiththestationaritycondition.Forothernon-deterministictrends,thereare
severaldatapre-processingstepsmentionedintheliteraturesuchaslag-1differencing,
logarithmic transformation (for exponential trends), Seasonal and Trend Decompo-
sitionusingLoess(STLDecomposition),localwindownormalisation(Hewamalage
etal.2021),movingaveragesmoothing,percentagechangetransform,wavelettrans-
form etc. (Salles et al. 2019). The findings of Salles et al. (2019) have concluded
that there is no single universally best transformation technique across all datasets;
ratheritdependsonthecharacteristicsoftheindividualdatasets.Ifappropriatedata
pre-processingstepsareappliedtoenablemodelstohandlenon-stationarities,witha
pure AR setup, the CV strategy stillholds valid after the data transformation, if the
transformationachievesstationarity.Assuch,toconclude,fornon-stationarities,tsCV
seemsthemostadequateasitpreservesthetemporalorderinthedata.However,there
aresituationswherealsotsCVwillbemisleading,andtheforecastingpractitionerwill
alreadyforthemodellingneedtoattempttounderstandthetypeofnon-stationarity
theyaredealingwith.Thisinformationcansubsequentlybeusedforevaluation,which
mayrenderCVmethodsforstationarydataapplicableaftertransformationsofthedata
tomakethemstationary.
4.1.5 Summaryandguidelinesfordatapartitioning
It is important to identify which out of the above data partitioning strategies most
closely estimates (without under/overestimation) the final error of a model for the
test set under the given scenario (subject to different non-stationarities/serial corre-
lations/amount of data of the given time series). The gist of the guidelines for data
partitioningisvisualizedbytheflowchartinFig.11.Iftheseriesarenotshort,tsCVis
usuallypreferrableoverk-foldCV,iftherearenopracticalconsiderationssuchasthat
animplementationofanalgorithmisusedthatisnotprimarilyintendedfortimeseries
forecasting, and that internally performs a certain type of cross-validation. If series
areshort,thenk-foldCVshouldbeused,accountingadequatelyfornon-stationarities
andautocorrelationintheresiduals.
123

812 H.Hewamalageetal.
Fig.11 Flowchartforguidelinesondatapartitioning
4.2 Errormeasuresforforecastevaluation
Once the predictions are obtained from models, the next requirement is to compute
errors of the predictions to assess the model performance. Bias in predictions is a
commonissueandbecauseofthis,amodelcanbeveryaccurate(forecastsbeingvery
close to actuals), but consistently produce more overestimations than underestima-
tions,whichmaybeconcerningfromabusinessperspective.Therefore,forecastbias
iscalculatedwithasign,asopposedtoabsoluteerrors,sothatitindicatesthedirec-
tionoftheforecasterrors,eitherpositiveornegative.Forexample,scale-dependent
forecast bias can be assessed with the Mean Error (ME) as defined in Equation 4.
Here, y indicates the true value of the series, yˆ the forecast and n, the number of
t t
allavailable errors.Other scale-freeversions ofbiascan bedefined byscalingwith
respecttoappropriatescalingfactors,suchasactualvaluesoftheseries.
(cid:2)n (cid:3) (cid:4)
1
ME= y −yˆ (4)
t t
n
t=1
Two other popular and simple error measures used in a usual regression context
are MSE and MAE, which are both scale-dependent measures. Depending on the
business context, it can be a valid objective to forecast more accurately the series
thathavehigherscales,sincetheymaybereallytheobjectsofinterest.However,the
problem with scale-dependent measures is that, as soon as the scale of the series is
changed(forexampleconvertingfromonecurrencytoanother),thevalueoftheerror
measures change (Tashman 2000). On the other hand, for certain businesses, it is a
requirementtocompareerrorsacrossseries.Forexample,ifwesaythatMAEis10
for a particular series, we have no idea whether it is a good or a bad accuracy. For
aserieswithanaveragevalueof1000,thisamountofaccuracyispresumablyquite
good,whereasforanotherserieswithanaveragevalueof1,itisaverybadaccuracy.
Forthisreason,themeasuresneedtobescaledtoachievescale-independentmeasures,
andithasturnedouttobenexttoimpossibletodevelopascalingprocedurethatworks
forany typeofpossiblenon-stationarity andnon-normality inatimeseries.Hence,
awidevarietyoferrormeasureshavebeenproposedbyresearchersforthispurpose
overtheyears.Nevertheless,eventuallyweencounteraparticularconditionofthetime
seriesintherealworld,thatmakestheproposederrormeasurefail(Svetunkov2021).
123

Forecastevaluationfor... 813
Therearemanyoptionsavailableforscalingsuchasper-step,per-seriesorper-dataset
scaling.Scalingcanalsobedonebydividingeitherbyin-sampleorOOSvaluesof
thetimeseries.Apartfromdividingbycertainquantities,scalingcanalsobeachieved
throughlogtransformationoferrorsandrankingbasedonerrorsaswell.Thekeyto
selectingaparticularerrormeasureforforecastevaluationisthatitismathematically
andpracticallyrobustunderthegivendata.
Differentpointforecastevaluationmeasuresaretargetedtowardsoptimizingfora
specificstatisticofthedistribution.Forexample,measureswithsquaredbaseerrors
such as MSE and RMSE optimize for the mean whereas others with absolute value
baseerrorssuchasMAEandMeanAbsoluteScaledError(MASE)optimizeforthe
median.Althoughthemeanandmedianarethesameforasymmetricdistribution,that
doesnotholdforskeweddistributionsaswithintermittentseries.Thereexistnumerous
controversiesintheliteratureregardingthis.Petropoulos(2022)suggestthatitisnot
appropriatetoevaluatethesameforecastsusingmanydifferenterrormeasures,since
eachoneoptimizesforadifferentstatisticofthedistribution.AlsoaccordingtoKolassa
(2020),ifdifferentpointforecastevaluationmeasuresareconsidered,multiplepoint
forecastsforeachseriesandtimepointalsoneedtobecreated.Kolassa(2020)further
argues that, if the ultimate evaluation measure is, e.g., MAE which focuses on the
median of the distribution, it does not make sense to optimize the models using an
error measure like MSE (which accounts for the mean). It is more meaningful to
consider MAE also during model training as well. However, these arguments hold
onlyifitisnotanapplicationrequirementforthesameforecaststoperformgenerally
well under all these measures. Koutsandreas et al. (2021) have empirically shown
that,whenthesamplesizeislarge,awidevarietyoferrormeasuresagreeonthemost
consistently dominating methods as the best methods for that scenario. They have
also demonstrated that using two different error measures for optimizing and final
evaluationhasaninsignificantimpactonthefinalaccuracyofthemodels.Bermúdez
et al. (2006) have developed a fuzzy ETS model optimized via a multi-objective
functioncombiningthreeerrormeasuresMAPE,RMSEandMAE.Empiricalresults
havedemonstratedthatusingsuchamixoferrormeasuresinsteadofjustoneforthe
loss function leads to overall better, robust and generalisable results even when the
final evaluation is performed with just one of those measures. Fry and Lichtendahl
(2020)alsoassesstheirsameforecastsacrossnumerouserrormeasuresinabusiness
context.Evaluatingthesameforecastswithrespecttomanyevaluationmeasuresisa
formofsanitycheckingtoensurethatevenunderothermeasures(thoughnotdirectly
optimizingforthem),theforecastsstillperformwell.
Therearemanydifferentpointforecasterrormeasuresavailableintheforecasting
literature categorized based on 1) whether squared or absolute errors are used 2)
techniques used to make them scale-free and 3) the operator such as mean, median
usedtosummarizetheerrors(Koutsandreasetal.2021).Also,therearedifferentforms
of base errors involved with each of the error measures. In the following base error
definitions, y indicatesthetruevalueoftheseries, yˆ theforecastandT,thenumber
t t
oftimestepsinthetrainingregionofthetimeseries.
123

814 H.Hewamalageetal.
•
Scale-dependentbaseerror
= −yˆ
| e t y t | t   | (5) |
| ------- | --- | --- |
• Percentageerror
100e
| p = | t   | (6) |
| --- | --- | --- |
t
y t
• Percentageerror(In-samplescaling)-NamedasscaledError(sE)intheworkof
PetropoulosandKourentzes(2015).
(cid:5)t e
| p† =  |     | (7) |
| ----- | --- | --- |
| t 1 T |     |     |
t=1 y
T t
•
Percentageabsoluteerror(In-samplescaling)-NamedasscaledAbsoluteError
(sAE)intheworkofPetropoulosandKourentzes(2015).
|e |
| p‡ = (cid:5)t |     |     |
| ------------- | --- | --- |
(8)
| t 1 T |     |     |
| ----- | --- | --- |
t=1 y t
T
• Relativeerror-eb
inEq.(9)isthescale-dependentbaseerrorofthebenchmark
t
method.
e t
r = (9)
t eb
t
• Scalederror(usingMAEforthebenchmark)
e
| = t         |       |      |
| ----------- | ----- | ---- |
| q t (cid:5) |       | (10) |
| 1 T |y      | −y |  |      |
| T− t =2     | t t−1 |      |
1
• Scalederror(usingMSEforthebenchmark)
e2
| q† = t |     |     |
| ------ | --- | --- |
(cid:5) (11)
| t 1 T (y  | −y )2 |     |
| --------- | ----- | --- |
| T− t =2 t | t−1   |     |
1
• Logarithmicerror-lninEq.(12)definesthenaturallogarithm.
| l =ln(y +1)−ln(yˆ | +1) | (12) |
| ----------------- | --- | ---- |
| t t               | t   |      |
Thisismathematicallyequivalenttothefollowing.
(cid:6) (cid:7)
+1
y
| l =ln t |     | (13) |
| ------- | --- | ---- |
| t yˆ +1 |     |      |
t
123

Forecastevaluationfor... 815
• Rate-basederror(Kourentzes2014)
(cid:2)t
1
c = yˆ − y (14)
t t i
t
i=1
Table8containsthedefinitionsoferrormeasuresproposedintheliteratureusing
theaforementionedbaseerrors.InthedefinitionsofTable8,nindicatesthenumberof
allavailablebaseerrors,mdenotesthenumberoftimeseries,hindicatesthenumber
oftimestepsintheforecasthorizonandh ,thehorizonsizefortheith series.
i
Depending on each of the characteristics of time series as also stated in Sect. 2,
differenterrormeasuresdefinedinTable8arepreferableorshouldbeavoidedineach
case.Table9summarisesthisinformationandcanbeusedtochooseerrormeasures
undergivencharacteristicsofthedata.InTable9,thescalingcolumnindicatesthetype
ofscalingassociatedwitheacherrormeasurementionedinthepreviouscolumn.This
includesnoscaling,scalingbasedonactualvalues,scalingbasedonbenchmarkerrors
as well as the categorisation such as per-step, per-series and all-series (per-dataset)
scaling.The†signinTable9indicatesthattherespectiveerrormeasuresneedtobe
usedwithcautionunderthegivencircumstances.
In almost any scenario, when applying error measures that scale based on errors
fromabenchmarkmethod,therelativecompetenceofthebenchmarkmethodinthe
intendedforecasthorizonneedstobetakenintoaccount,sinceotherwisebenchmark
errorscanunnecessarilydrivetheoverallerrormeasurevalueshigherorlower.With
series having seasonality, percentage based measures may underestimate the errors
atpeaksheavily,duetodividingbylargeactualvalues(Wong2019;Kunst2016)or
overstatetheerrorsattroughs.Thiscanbeovercomebyscalingbasedonaggregated
values(perseries,all-series).Onserieshavingtrendsorstructuralbreakswithlevel
shifts,scale-freemeasureswhichcomputetheirscalebyaggregatingthevalues(actual
values or benchmark errors) at several time steps, tend to face problems. This is as
explainedbyChenetal.(2017),thattheerrorvaluesateachtimestepneedtocomply
with the scale of the series at each point. A scale computed by aggregating over
severaltimestepswhichincludesuchlevelshiftsmaynotalwaysbeagoodestimator
torepresentthescalingfactorsforallthetimestepsofsuchaseries.Alsoonseries
withexponentialtrends,logtransformationbasederrormeasuresgreatlyreducethe
impactoferrorsfrommodels.Unitrootsareverysimilartotrendsexceptthatmeasures
whichcomputeaper-stepscalingmaynotcapturepeakpointsonsuchseriessimilar
toseasonalseries.
Similarly,onserieshavingheteroscedasticitytoo,duetopotentialpeaksandtroughs
intheserieswhichmayhaveveryhighandlowvariances,measuressuchasMAPE
and RMSPE may have problems with capturing those points correctly. Apart from
that,logtransformationbasederrorscanreducetheimpactfromheteroscedasticityas
well.Especiallyonserieshavingstructuralbreaks,withmeasureswhichscalebased
on benchmark errors, when those errors are computed in-sample, they may not be
representative of the errors that happen OOS when the structural breaks are either
in the forecast horizon or the forecast origin. On intermittent series, measures that
optimize for the median are problematic since they consider constant zeros as the
123

| 816 |     |     |     |     |     |     | H.Hewamalageetal. |     |     |
| --- | --- | --- | --- | --- | --- | --- | ----------------- | --- | --- |
erehw,
)(cid:3)+5.0,(cid:3)+|
|
te|002
tyˆ|+|
)
|     |     |     |     |     |     |            | )          | | tyˆ|+| |         |
| --- | --- | --- | --- | --- | --- | ---------- | ---------- | -------- | ------- |
|     |     |     |     |     |     |            | | te|002 | |          |         |
|     |     |     |     |     |     | )2p(naidem | | tyˆ|+|   |          | ty|(xam |
te|002
|     | )2e(naidem   |             |           |              | )| )2p(     | t   |              | ty|            |                      |
| --- | ------------ | ----------- | --------- | ------------ | ----------- | --- | ------------ | -------------- | -------------------- |
|     | )2e( t       | )|          |           |              | tp|(naide t |     |              |                |                      |
|     | t            | te|(na 2e t | |         | )|           |             |     | ty|          | (naidem=EPAdMs | tluafedyb1.0=(cid:3) |
|     |              | 1=t         | te|       | tp|(         | (cid:2)n    | 1=t |              | (cid:2)n       | 1=t                  |
|     | (cid:2)n 1=t | (cid:12)n   |           |              |             |     | (            |                |                      |
|     |              |             | (cid:12)n | 1=t (cid:2)n | 1=t         |     | (cid:2)n 1=t |                |                      |
idem=EAdM (cid:8) (cid:9) (cid:9) (cid:10)n2 1(cid:10)=EPSMR n (cid:11) 1 n
1(cid:10)=ESMR n (cid:11) (cid:8) (cid:9) (cid:9) (cid:10)n m=EPAdM (cid:8) (cid:9) (cid:9) 1 n
| (cid:8)    | (cid:9) (cid:9) |        |       | 1 n |     | =EPSdMR |        |     | =EPAMsm |
| ---------- | --------------- | ------ | ----- | --- | --- | ------- | ------ | --- | ------- |
| noitinfieD | =ESdMR          | =ESMRG | =EAMG |     |     |         | =EPAMs |     |         |
=EPAM
|     |     |                                              |     |     |                                              |     | tsrfiEPAMs(rorrEegatnecrePetulosbAnaeMcirtemmyS | )EPAdMs(rorrEegatnecrePetulosbAnaideMcirtemmyS |     |
| --- | --- | -------------------------------------------- | --- | --- | -------------------------------------------- | --- | ----------------------------------------------- | ---------------------------------------------- | --- |
|     |     | sotetnyS,ESMRG(rorrEderauqSnaeMtooRcirtemoeG |     |     | dnarejoB,EPSMR(rorrEegatnecrePerauqSnaeMtooR |     |                                                 |                                                |     |
)EPSdMR(rorrEegatnecrePerauqSnaideMtooR
egatnecrePetulosbAnaeMcirtemmySdefiidoM
)EPAdM(rorrEegatnecrePetulosbAnaideM
)EAMG(rorrEetulosbAnaeMcirtemoeG )EPAM(rorrEegatnecrePetulosbAnaeM
)ESdMR(rorrEderauqSnaideMtooR
|     | )ESMR(rorrEderauqSnaeMtooR |                           |     |     |     |     | ))3991(sikadirkaMybdesoporp |     |                          |
| --- | -------------------------- | ------------------------- | --- | --- | --- | --- | --------------------------- | --- | ------------------------ |
|     |                            | )EAdM(rorrEetulosbAnaideM |     |     |     |     |                             |     | )7102niliuS,EPAMsm(rorrE |
erutaretilgnitsacerofehtnisnoitinfiederusaemrorrE
|     |     | )5002nalyoBdna |     |     |     | )0202draagdleM |     |     |     |
| --- | --- | -------------- | --- | --- | --- | -------------- | --- | --- | --- |
erusaemrorrE
tnednepeD-elacS
|     |     |     |     | desabserusaeM egatnecrePno |     |     |     |     |     |
| --- | --- | --- | --- | -------------------------- | --- | --- | --- | --- | --- |
serusaeM
yrogetaC
| 8elbaT |     |     |     |     | srorrE |     |     |     |     |
| ------ | --- | --- | --- | --- | ------ | --- | --- | --- | --- |
123

Forecastevaluationfor... 817
aotsreferCerehw,
)|
ty|
|          |           |             | |                          | |               |                                |              |              |
| -------- | --------- | ----------- | -------------------------- | --------------- | ------------------------------ | ------------ | ------------ |
| )|te     |           |             | tyˆ|+| 2                   | e t ty|         | | 1+                           |              |              |
|          | ty        |             |                            | 1+              | te|                            |              |              |
|          |           | | te|       |                            | 1+              | h T                            |              |              |
| |(natcra |           |             | h                          | T h             | 1+ + = dlohserhtnoitasiraluger |              |              |
|          | |         | | 1+        | ty| +                      | = + = T         | h T t                          |              |              |
|          | te|       | ty|         | T                          | t(cid:5) T +    | (cid:5)T                       |              |              |
|          |           | + h T       | 1+ (cid:5)                 | t               | T =                            | )            |              |
|          |           | 1+ 1+ =     |                            | (cid:5)         | t 1 h                          | 2†p(         | )‡p(         |
| (cid:2)n | 1=t h     | (cid:5) T t | h T 1                      | h 1 h           | ,C(xam                         | )†p( t       | t | |        |
|          | +         | T + h T     | + =(cid:8) (cid:9) (cid:9) | (cid:10)=EPSMRW | 1 h                            | t            | te| ty|      |
|          | T         | = T =       | T t                        |                 |                                | (cid:2)n 1=t | (cid:2)n 1=t |
| 1        | n (cid:5) | t(cid:5) t  | (cid:5)                    |                 |                                | (cid:2)n 1=t | 1= 1=        |
1 n n
| noitinfieD =EPAAM |     |       | =EPAWs |     |       | 1 n 1 n | (cid:5) t(cid:5) n t |
| ----------------- | --- | ----- | ------ | --- | ----- | ------- | -------------------- |
|                   |     | =EPAW |        |     | =EATR | =ESMs   | =EAMs                |
=EMs
=DN
|     |     |     |     | )EPSMRW(rorrEegatnecrePderauqSnaeMtooRdethgieW |     |     | elacsehT-)0202.latesanilaS,DN(noitaiveDdezilamroN |
| --- | --- | --- | --- | ---------------------------------------------- | --- | --- | ------------------------------------------------- |
)EPAWs(rorrEegatnecrePetulosbAdethgieWcirtemmyS
,EPAAM(rorrEegatnecrePetulosbAtnegnatcrAnaeM ynamgnisuyllabolgdetupmocsirotanimonedehtni
|     |     |     |     |     |     | seztneruoKdnasoluoporteP,EMs(rorrEnaeMdelacS | dnasoluoporteP,EAMs(rorrEetulosbAnaeMdelacS |
| --- | --- | --- | --- | --- | --- | -------------------------------------------- | ------------------------------------------- |
dnasoluoporteP,ESMs(rorrEderauqSnaeMdelacS
)EPAW(rorrEegatnecrePetulosbAdethgieW
)EATR(rorrEetulosbAlatoTevitaleR
)6102miKdnamiK
|     |     |     |     |     |     | )5102seztneruoK | )5102seztneruoK |
| --- | --- | --- | --- | --- | --- | --------------- | --------------- |
erusaemrorrE
)5102 .seires
deunitnoc
yrogetaC
8elbaT
123

818 H.Hewamalageetal.
deunitnoc
8elbaT
noitinfieD
erusaemrorrE
yrogetaC
(cid:11) (cid:5)
)2
t e( 1= n t (cid:5) 1 n =ESMRN
sanilaS,ESMRN(rorrEderauqSnaeMtooRdezilamroN
)|
ty|( 1= n t 1 n
detupmocsirotanimonedehtnielacsehT-)0202.late
.seiresynamgnisuyllabolg
(cid:2)n 1 )| tr|( =EARM
)EARM(rorrEetulosbAevitaleRnaeM
desabserusaeM
n 1=t
evitaleRno
srorrE
)| tr|(naide (cid:8) m=EARdM
)EARdM(rorrEetulosbAevitaleRnaideM
(cid:9) (cid:2)n (cid:9) )2r( 1(cid:10)=ESRMR
)ESRMR(srorrEderauqSevitaleRnaeMtooR
t n 1=t (cid:8) (cid:9) (cid:12)n (cid:9) | tr| (cid:10)n =EARMG
)EARMG(rorrEetaulosbAevitaleRnaeMcirtemoeG
1= (cid:8)t (cid:9) (cid:12)n (cid:9) 2r (cid:10)n2 =ESMRGR
)ESMRGR(rorrEderauqSnaeMtooRcirtemoeGevitaleR
t 1=t EAM
ehtfoEAMehtsibEAMerehw,
=EAMleR
)EAMleR(rorrEetulosbAnaeMevitaleR
serusaeMevitaleR
bEAM dohtemkramhcneb ESM
ehtfoESMehtsibESMerehw,
=ESMleR
)ESMleR(rorrEderauqSnaeMevitaleR
bESM dohtemkramhcneb
123

Forecastevaluationfor... 819
deunitnoc
8elbaT
noitinfieD
erusaemrorrE
yrogetaC
(cid:13)
ESM
ehtfoESMehtsibESMerehw,
=ESMRleR
)ESMRleR(rorrEderauqSnaeMtooRevitaleR
bESM dohtemkramhcneb
(cid:11)
(cid:5)
2 t e
1=
n t
(cid:5)
(cid:11)
=ESR
)8102.lateiaL,ESR(rorrEderauqSevitaleRtooR
2)y¯−
ty(
1=
n t
1 (cid:5)
⎞
(cid:17)
(cid:16)
⎛
iEAMerehw,
ih1=
m i
⎠
ih
iEAM
(cid:12)m
⎝=EAMleRgvA
,EAMleRgvA(rorrEetulosbAnaeMevitaleRegarevA
b
b iEAM
1=i
)3102sedliFdnaoknedyvaD
seireshtiehtrofdohtemkramhcnebehtfoEAMehtsi
(cid:2)n
1
tq
=ESAM
)ESAM(rorrEdelacSetulosbAnaeM
desabserusaeM
n
1=t
delacSno
-dnyH(srorrE
dnanam
)6002relheoK
) tq(naide
(cid:8) m=ESAdM
)ESAdM(rorrEdelacSetulosbAnaideM
(cid:9)
(cid:2)n
(cid:9)
†q
1(cid:10)=ESSMR
sikadirkaM,ESSMR(rorrEdelacSderauqSnaeMtooR
t
n
1=t
)2202.late
123

| 820 |     |     |     |     | H.Hewamalageetal. |     |
| --- | --- | --- | --- | --- | ----------------- | --- |
sibEAMerehw,)}
|     |     |     |     | otdengissathgiewasi |     | ehtfonaemehtsi |
| --- | --- | --- | --- | ------------------- | --- | -------------- |
ehtsiXdnarorreehtsiEerehw,)}X>E{I(naem001
,)
2)
thgiewasi
) ¯ˆy− i
¯ˆy− i
tiyˆ(2)
tiyˆ()
bEAM<EAM{I(naem001=)EAM(BP
|                             |                         | t               |                               |                |                       | ¯ˆydnaiseiresfonaemehtsi i |
| --------------------------- | ----------------------- | --------------- | ----------------------------- | -------------- | --------------------- | -------------------------- |
| .dohtemkramhcnebehtfoEAMeht |                         | werehw,         |                               |                | ¯y− i                 | ¯y− i                      |
|                             |                         |                 | tpetsemittarorreehtotdengissa | t              |                       |                            |
|                             |                         |                 |                               | werehw,        | tiy(                  | tiy(                       |
|                             |                         | 2               |                               |                | 1+                    | 1+                         |
|                             |                         | l t w t         |                               |                | h                     | h                          |
|                             |                         | w t             |                               |                | + = T                 | + T                        |
|                             |                         | 1=t             |                               | |              | tpetsemittarorreeht T | T = iseiresrofsnoitciderp  |
|                             |                         | 1= n            |                               | te             | (cid:5) t             | (cid:5) t                  |
|                             | tl                      | n (cid:5)t      |                               | | w            | t                     |                            |
|                             | (cid:2)n 1=t            | (cid:5)(cid:13) |                               | w t            | 1=t (cid:11)(         |                            |
|                             |                         |                 |                               | | =(cid:5) 1 n | (cid:2)m              | 1=i                        |
|                             | 1(cid:10)=ELSMR n       | =ELSMRWN        | 2                             | tc| n t        |                       |                            |
|                             | (cid:8) (cid:9) (cid:9) |                 | c t                           | (cid:5)1=t     |                       |                            |
|                             |                         |                 | (cid:2)n 1=t                  | (cid:2)n       | 1                     | m                          |
| noitinfieD                  |                         |                 |                               | =EAMW          |                       | ¯yerehw i                  |
|                             | nigram                  |                 |                               | =RAM           | =RROC                 |                            |
=RSM
dnarejoB,ELSMR(rorrEcimhtiragoLderauqSnaeMtooR
)6002relheoKdnanamdnyH,erocSBP(retteBegatnecreP a)spetsemitdnaseiresssorca(semitynamwohstnuoC- tistroperdnakramhcnebehtnahtrettebsidohtemnevig )8102.lateiaL,RROC(tneicfifeoCnoitalerroClaciripmE
)9102(gnoW-XnigraMroftnevElacitirCfoegatnecreP
cimhtiragoLderauqSnaeMtooRdethgieWdezilamroN
stsaceroffoegatnecrepehterusaemotsihtdesoporp
dnarejoB,EAMW(rorrEetulosbAnaeMdethgieW
|     | .nigramanahtrehgihsirorrefoeulavehterehw | )0202draagdleMdnarejoB,ELSMRWN(rorrE |     |     |     |     |
| --- | ---------------------------------------- | ------------------------------------ | --- | --- | --- | --- |
)RAM(etaRetulosbAnaeM
)RSM(etaRderauqSnaeM
|     | )0202draagdleM |     |     |     | )0202draagdleM |     |
| --- | -------------- | --- | --- | --- | -------------- | --- |
.egatnecrepasa
erusaemrorrE
seztneruoK(serus
deunitnoc gnitnuoC/sknaR
noitamrofsnarT -aeMdesab-etaR
| desabserusaeM | desabserusaeM |     |     |     |     |     |
| ------------- | ------------- | --- | --- | --- | --- | --- |
rorrErehtO serusaeM
yrogetaC
| 8elbaT |     |     |     | )4102 |     |     |
| ------ | --- | --- | --- | ----- | --- | --- |
| no     | no  |     |     |       |     |     |
123

Forecastevaluationfor... 821
best prediction. Measures with per-step scaling based on actual values can also be
problematiconintermittentseriesduetodividingbyzero.Thiscanbeaddressedby
usingper-seriesscaling,butcanagainhaveissuesifalltimestepshavezerovalues.
Withmeasuresthatscalebasedonbenchmarkerrorsonintermittentseries,itcanbe
problematicwhenbenchmarkerrorshaveprefectpredictions(zeroerrors),forexample
withthenaïvemethodgivingexactzerosonzeroactualvalues.Withrespecttooutliers,
some applications may be interested in capturing them whereas others may want to
berobustagainstthem.Toberobustagainstoutliers,geometricmeanormediancan
be used as the summary operator instead of the mean. Absolute base errors need to
beusedinsteadofsquaredbaseerrorstoberobustagainstoutliers.Measureswhich
scale based on per-step or per-series quantities may be heavily affected by outliers.
Similarly,withmeasuresthatscalebasedonbenchmarkerrors,iftheforecastofthe
benchmarkinthehorizonisheavilyaffectedbytheoutliersinthetrainingregionof
theseries,itcanbeproblematic.
TheflowchartinFig.12providesfurthersupportforforecastevaluationmeasure
selectionbasedonuserrequirementsandothercharacteristicsinthedata.InFig.12,
the error measures selected to be used with outlier time series are in the context of
beingrobustagainstoutliers,notcapturingthem.
4.3 Statisticaltestsforsignificance
Whileforecastevaluationmeasuresarecriticaltoseetherelativeperformanceofthe
methods and select the best ones from their rankings, they do not give information
regarding the statistical significance of the differences between these methods; i.e.
whether better performance of the best method is just by chance on this sample of
the series or whether it is likely to dominate all the methods significantly in other
samplesofthedata.Theselectedbestmethodcouldbetheonlyonetouse,orthere
could be other methods that are not significantly different from the best that can
be used interchangeably due to their other preferable properties such as simplicity,
computationalefficiencyetc.
There are many ways of performing statistical significance tests reported in the
literature.TheDiebold-Marianotest(DieboldandMariano2002)andtheWilcoxon
rank-sumtest(MannandWhitney1947)arebothdesignedforcomparingonlybetween
twocompetingforecasts,notnecessarilymethodsormodels.However,theDiebold-
Mariano testis designed specifically for time series and parametric, meaning that it
has the assumption of normality of the data whereas the Wilcoxon test is a generic
non-parametric testbasedontheranks ofthemethods.Duetoconsidering ranksof
methodsforeachseriesseparately,theerrormeasuresuseddonotnecessarilyhaveto
bescale-free.TheGiacomini-Whitetest(GiacominiandWhite2006)againisbasedon
thecomparisonoftwoforecasts,withthepotentialtoassesstheconditionalpredictive
ability (CPA), a concept that refers to conditioning the choice of a potential future
stateoftheeconomy,animportantconceptformacroeconomicforecastingofasmall
numberofseries.AcontinuationinthislineofresearchisworkbyLietal.(2022b)that
focusesonconditionalsuperiorpredictiveability,inregardstoabenchmarkmethod
and time series with general serial dependence. It should be noted that many of the
123

822 H.Hewamalageetal.
scitsiretcarahcseiresemittnereffidnodesabnoitaulavetsaceroflanfirofserusaemrorregnitcelesroftsilkcehC
9elbaT
gnilacS
rorrE
sreiltuO
ecnettimretnI
)secnereffiD
elacShtiW(skaerB
larutcurtS
yticitsadecsoreteH
stooRtinU
dnerT
ytilanosaeS
yranoitatS
serusaeM
/raeniL(
)tnuoC
tsaceroF
gniniarT
tsaceroF
).pxE
0>>(ataD
nigirO
noigeR
noziroH
enoN
ESMR
✗
✓
✓
✓
✓
✓
✓
✓
✓
✓
EAM
✓
✗
✓
✓
✓
✓
✓
✓
✓
✓
lautcA
rePSOO
EPAM
✗
✗
✓
✓
✓
†✓
†✓
✓
✗
✓
seulaV
petS
EPSMR
✗
✗
✓
✓
✓
†✓
†✓
✓
✗
✓
EPAMs
✓
✗
✓
✓
✓
✓
✓
✓
✓
✓
EPAMsm
✓
✓
✓
✓
✓
✓
✓
✓
✓
✓
rePSOO
EPAW
✗
✗
✓
✓
✗
✓
✗
✗
✓
✓
seireS
EPSMRW
✗
†✓
✓
✓
✗
✓
✗
✗
✓
✓
elpmaS-nI
EAMs
✗
✗
✗
✗
✗
✓
✗
✗
✓
✓
seireSreP
ESMs
✗
†✓
✗
✗
✗
✓
✗
✗
✓
✓
llASOO
DN
✓
✗
✓
✓
✓
✓
✓
✓
✓
✓
seireS
ESMRN
✗
✓
✓
✓
✓
✓
✓
✓
✓
✓
123

Forecastevaluationfor... 823
kramhcneB
srorrE
|         |        | elpmaS-nI | elpmaS-nI           |
| ------- | ------ | --------- | ------------------- |
|         | rePSOO | rePSOO    | seireSreP seireSllA |
| gnilacS | petS   | seireS    |                     |
enoNsnoitamrofsnarThtiwserusaeM
serusaeMevitaleR
| serusaeM | EARdM EARMG | ESRMR | ESSMR |
| -------- | ----------- | ----- | ----- |
|          | EARM        | ESAM  |       |
rorrEsreiltuOecnettimretnI)secnereffiDelacShtiW(skaerBlarutcurtSyticitsadecsoreteH
|     | †✓ †✓ †✓ | †✓      |        |
| --- | -------- | ------- | ------ |
|     |          | ✗ ✓     | ✗ ✓ ✓  |
|     | ✗ ✗ ✗    | †✓ †✓ ✗ | †✓ ✓ ✓ |
tsaceroF
nigirO
|     | ✓ ✓ ✓ | ✓ ✓ ✗ | ✗ ✓ ✓ |
| --- | ----- | ----- | ----- |
gniniarT noigeR
|     | †✓ †✓ †✓ | †✓ †✓ †✓ | †✓ ✓ ✓ |
| --- | -------- | -------- | ------ |
tsaceroF noziroH
|     | ✓ ✓ ✓ | ✓ ✓ | ✓ ✓ |
| --- | ----- | --- | --- |
|     |       | ✗   | ✗   |
†✓
|     | ✓ ✓ ✓ | ✓ ✓ ✓ | ✓ ✓ |
| --- | ----- | ----- | --- |
stooRtinU
|     | ✗ ✗ ✗ | ✗ ✗ ✓ | ✓ ✓ ✓ |
| --- | ----- | ----- | ----- |
/raeniL(
dnerTytilanosaeS ).pxE
|     | ✗ ✗ ✗    | ✗ ✗ ✓    | ✓ ✓ †✓ |
| --- | -------- | -------- | ------ |
|     | †✓ †✓ †✓ | †✓ †✓ †✓ | †✓ †✓  |
✓
deunitnoc
yranoitatS 0>>(ataD
9elbaT )tnuoC
|     | †✓ †✓ †✓ | †✓ †✓ †✓ | †✓ †✓ |
| --- | -------- | -------- | ----- |
✓
123

824 H.Hewamalageetal.
Fig.12 Flowchartforforecasterrormeasureselection
mentioned comparison tests are per-se designed for comparing two forecasts, and a
multipletestingofmorethantworequiresacorrectionformultiplehypothesistesting,
suchas,e.g.,aBonferronicorrection.
There are other techniques developed to perform comparison within a group of
methods(morethan2)aswell.Meansoferrordistributionsfromdifferentmethods
can be used to compare the mean performance of the methods. The F-test and the
t-test are statistical tests in this respect. They both have parametric assumptions for
123

Forecastevaluationfor... 825
Fig.13 AnexampleofaCDdiagramtovisualizethesignificanceofthedifferencesbetweenanumberof
competingmethods.ThebestthreemethodsA,BandCarenotsignificantlydifferentfromeachother.On
theotherhand,methodsD,EandFaresignificantlyworsethanthosethreemethods.Theamountofdata
hasnotbeenenoughtocheckwhethermethodEissignificantlybetterthanmethodDorworsethanmethod
F
the means of the error distributions, that they need to follow a normal distribution.
Although,accordingtotheCentralLimitTheorem,thiscouldholdformeasuressuch
asMSE,MAEetc.,forasufficientlylargerandomsample(ofsizen ≥ 30),itdoes
notholdfore.g.,RMSE,sincetherootofanormallydistributedvariableisfollowing
achi-squaredistribution,whichisclosetonormalitybutnotequivalent.Ontheother
hand,theFriedmantest(Friedman1937, 1939, 1940)isanon-parametricstatistical
testthatcanbeusedtodetectsignificancebetweenmultiplecompetingmethods,using
theranksofthemethodsaccordingtomeanerrors.
The Friedman test is usually followed by a post-hoc test, when the null hypoth-
esis which states that “there are no significant differences between the methods”,
is rejected. There are different types of post-hoc tests, for example, the Hochberg
procedure (Hochberg 1988), the Holm process (Holm 1979), the Bonferroni-Dunn
procedure(Dunn1961),theNemenyimethod(Nemenyi1963),theMultipleCompar-
isons with the Best (MCB) method (practically equivalent to the Nemenyi method)
ortheMultipleComparisonswiththeMean(ANOM)method(Halperinetal.1955),
and others. In general, the ANOM test holds less value in practice since it is more
usefultofindwhichmethodsarenotsignificantlydifferentfromthebest,thanfrom
some averagely performing method overall. The Nemenyi method works by defin-
ing confidence bounds, in terms of a Critical Distance (CD) around the mean ranks
of the methods to identify which methods have overlapping confidence bounds and
whichdonot.AsDemšar(2006)suggests,ifallthecomparisonsaretobeperformed
againstonecontrolmethodasopposedtoeachmethodagainsteachother,procedures
suchasBonferroni-DunnandHochberg’sarebetterovertheNemenyitest.Once,the
quantitativeresultsforthesignificanceofthedifferencesareobtainedusinganyofthe
aforementionedmethods,theycanbevisualizedusingCDdiagrams(Demšar2006).
In general, in these diagrams, a horizontal axis reports the average ranks of all the
methods. Groups of methods that are not significantly different from each other are
connectedusingblackbars.ThisisillustratedinFig.13,anexampleCDdiagram.
123

826 H.Hewamalageetal.
Fig.14 Flowchartforstatisticaltestsselectiontomeasuresignificanceofmodeldifferences
Whenperformingsignificancetesting,theamountofdataincludedheavilyimpacts
theresultsofthesignificancetests.Forexample,withaveryhighnumberofseries,
the CD is usually very low, producing significant results for even small differences
betweenmodels.Thismeansthattheresultsaremorereliable,thateventheslightest
differences between models encountered for such a large amount of data are statis-
tically highly significant. On the other hand, it also depends on the number and the
relative performance of thesetofmodels included inthecomparison. For example,
having more and more poorly performing methods in the group may tend towards
making the CD larger, thus making other intermediate methods have no significant
differencefromthebest.TheflowchartinFig.14summarisesthedecisionmaking
process in selecting a statistical test to measure significance of differences between
models.
5 Conclusions
Model evaluation, just as in any other domain, is a crucial step in forecasting. In
othermajorfieldssuchasregression,classification,thereexistestablishedtechniques
that are the standard best practices. On the contrary, in the domain of forecasting,
123

Forecastevaluationfor... 827
evaluationremainsamuchmorecomplextask.Thegeneraltrendintheliteraturehas
beentoproposenewmethodologiestoaddresspitfallsassociatedwiththepreviously
introduced. Nevertheless, for example with the forecast evaluation measures, to the
best of our knowledge, all the introduced measures thus far can break under given
certaincharacteristics/non-stationaritiesofthetimeseries.GeneralMLpractitioners
andDataScientistsnewtothefieldofforecastingareoftennotawareoftheseissues.
Consequently,aswedemonstratethroughourwork,forecastevaluationpracticesused
by many works even published at top-tier venues in the ML domain can be flawed.
All of this is a consequence of the lack of established best practices and guidelines
for the different steps of the forecast evaluation process. Therefore, to support the
MLcommunityinthisaspect,weprovideacompilationofcommonpitfallsandbest
practice guidelines related to forecast evaluation. The key set of guidelines that we
developareasfollows.
• To claim the competitiveness of the proposed methods, they need to be bench-
markedonsufficientlylargeamountsofdatasets.
• Itisalwaysimportanttocomparemodelsagainsttherightandthesimplestbench-
markssuchasthenaïveandtheseasonalnaïve.
• Using forecast plots can be misleading; making decisions purely based on the
visualappealonforecastplotsisnotadvisable.
• Dataleakageneedstobeavoidedexplicitlyinrollingoriginevaluationandother
datapre-processingtaskssuchassmoothing,decompositionandnormalisationof
theseries.
• Ifenoughdataareavailable,tsCVistheprocedureofchoice.Also,formodelswith
a continuous state such as RNNs and ETS where the temporal order of the data
isimportant,tsCVmaybetheonlyapplicablevalidationstrategy.k-foldCVisa
validandadataefficientstrategyofdatapartitioningforforecastmodelvalidation
withpureARbasedsetups,whenthemodelsdonotunderfitthedata(whichcanbe
detectedwithatestforserialcorrelationintheresiduals,suchastheLjung-Box
test). As such, we advise this procedure especially for short series where tsCV
leadstotestsetsthataretoosmall.However,ifthemodelsunderfit,itisadvisable
toimprovethemodelsfirstbeforeusinganyCVtechnique.
• Thereisnosinglegloballyacceptedevaluationmeasureforallscenarios.Itdepends
onthecharacteristicsofthedataassummarizedinTable9.
• Whenusingstatisticaltestingforsignificanceofthedifferencesbetweenmodels,
balancingthediversityofthecomparedmodelsagainstthenumberofdatapoints
isimportanttoavoidspuriousstatisticalsimilarity/differencebetweenmodels.
While the literature on evaluation measures is quite extensive, the exact errors
(squared/absolute),summarisationoperators(mean/median/geometricmean),typeof
scalingtouse(global/per-series/per-step/,in-sample/OOS,relative/percentage)differ
basedontheuserexpectations,businessutilityandthecharacteristicsoftheunderlying
timeseries.Duetothelackofproperknowledgeinforecastevaluation,MLresearch
intheliteraturethusfarhasofteneitherstruggledtodemonstratethecompetitiveness
of its models or arrived at spurious conclusions. It is our objective that this effort
encouragesbetterandcorrectforecastevaluationpracticeswithintheMLcommunity.
Asapotentialavenueforfurtherworkespeciallywithrespecttoevaluationmeasures,
123

828 H.Hewamalageetal.
itwouldbeusefultodesigncombinationbasedevaluationmeasuresforforecasting,
similar to the Huber loss for model training, which is a combination of the MAE
andtheRMSE.Thesetypesofmeasurescanbequiterobust,combiningthestrengths
of both measures while minimising the potential disadvantages associated with the
individualmeasures.
Acknowledgements ThisworkwasdoneaspartofthePhDdegreeofHansikaHewamalageattheFaculty
ofIT,MonashUniversity.ThisresearchwassupportedbytheAustralianResearchCouncilundergrant
DE190100045,aFacebookStatisticsforImprovingInsightsandDecisionsresearchawardandMonash
UniversityGraduateResearchfunding.WewouldliketothanktwoanonymousreviewersandtheAssociate
Editorwhosecommentshaveleadtoconsiderableimprovementsofthepaper.
OpenAccess ThisarticleislicensedunderaCreativeCommonsAttribution4.0InternationalLicense,which
permitsuse,sharing,adaptation,distributionandreproductioninanymediumorformat,aslongasyougive
appropriatecredittotheoriginalauthor(s)andthesource,providealinktotheCreativeCommonslicence,
andindicateifchangesweremade.Theimagesorotherthirdpartymaterialinthisarticleareincluded
inthearticle’sCreativeCommonslicence,unlessindicatedotherwiseinacreditlinetothematerial.If
materialisnotincludedinthearticle’sCreativeCommonslicenceandyourintendeduseisnotpermitted
bystatutoryregulationorexceedsthepermitteduse,youwillneedtoobtainpermissiondirectlyfromthe
copyrightholder.Toviewacopyofthislicence,visithttp://creativecommons.org/licenses/by/4.0/.
References
ArmstrongJ(2001)Evaluatingforecastingmethods.In:ArmstrongJS(ed)Principlesofforecasting:a
handbookforresearchersandpractitioners.KluwerAcademicPublishers,Norwell,MA
ArmstrongJS,GrohmanMC(1972)Acomparativestudyofmethodsforlong-rangemarketforecasting.
ManagSci19(2):211–221
ArnottR,HarveyCR,MarkowitzH(2019)Abacktestingprotocolintheeraofmachinelearning.JFinanc
DataSci
BagnallA,LinesJ,BostromA,LargeJ,KeoghE(2016)Thegreattimeseriesclassificationbakeoff:areview
andexperimentalevaluationofrecentalgorithmicadvances.DataMinKnowlDisc31(3):606–660
BalestrieroR,PesentiJ,LeCunY(2021)Learninginhighdimensionalwaysamountstoextrapolation.
arXivpreprintarXiv:2110.09485
BellF,SmylS,(2018)Forecastingatuber:anintroduction.https://eng.uber.com/forecasting-introduction/
BergerD,ChaboudA,HjalmarssonE(2009)Whatdrivesvolatilitypersistenceintheforeignexchange
market?JFinancEcon94(2):192–213
BergmeirC,HyndmanRJ,KooB(2018)Anoteonthevalidityofcross-validationforevaluatingautore-
gressivetimeseriesprediction.ComputStatDataAnal120:70–83
BermúdezJD,SeguraJV,VercherE(2006)Adecisionsupportsystemmethodologyforforecastingoftime
seriesbasedonsoftcomputing.ComputStatDataAnal51(1):177–191
BojerCS,MeldgaardJP(2020)Kaggleforecastingcompetitions:anoverlookedlearningopportunity.Int
JForecast
BrownleeJ(2020)Datapreparationformachinelearning:datacleaning,featureselection,anddatatrans-
formsinPython.MachLearnMastery
CerqueiraV,TorgoL,MozeticˇI(2020)Evaluatingtimeseriesforecastingmodels:anempiricalstudyon
performanceestimationmethods.MachLearn109(11):1997–2028
ChalluC,OlivaresK.G,OreshkinBN,Garza,F,Mergenthaler-CansecoM,DubrawskiA(2022)N-hits:
neuralhierarchicalinterpolationfortimeseriesforecasting.arXiv:2201.12886
ChenC,TwycrossJ,GaribaldiJM(2017)Anewaccuracymeasurebasedonboundedrelativeerrorfor
timeseriesforecasting.PLoSONE12(3):e0174202
CoxD,MillerH(1965)TheTheoryofStochasticProcesses
Cui Y, Xie J, Zheng K (2021) Historical inertia: a neglected but powerful baseline for long sequence
time-seriesforecasting.In:Proceedingsofthe30thACMInternationalConferenceonInformation&
123

Forecastevaluationfor... 829
KnowledgeManagement.CIKM’21.AssociationforComputingMachinery,NewYork,NY,USA,
pp2965-2969
DavydenkoA,FildesR(2013)Measuringforecastingaccuracy:Thecaseofjudgmentaladjustmentsto
SKU-leveldemandforecasts.IntJForecast29(3):510–522
DemšarJ(2006)Statisticalcomparisonsofclassifiersovermultipledatasets.JMachLearnRes7(1):1–30
DieboldFX,MarianoRS(2002)Comparingpredictiveaccuracy.JBusEconStat20(1):134–144
DitzlerG,RoveriM,AlippiC,PolikarR(2015)Learninginnonstationaryenvironments:asurvey.IEEE
ComputIntellMag10(4):12–25
DunnOJ(1961)Multiplecomparisonsamongmeans.JAmStatAssoc56(293):52–64
DuD,SuB,WeiZ(2022)Preformer:predictivetransformerwithmulti-scalesegment-wisecorrelations
forlong-termtimeseriesforecasting.arXiv:2202.11356
DuY,WangJ,FengW,PanS,QinT,XuR,WangC(2021)Adarnn:adaptivelearningandforecastingof
timeseries.In:Proceedingsofthe30thACMInternationalConferenceonInformation&Knowledge
Management.CIKM’21.AssociationforComputingMachinery,NewYork,NY,USA,pp402-411
EngleRF(2003)Riskandvolatility:econometricmodelsandfinancialpractice.NobelLect.https://www.
nobelprize.org/uploads/2018/06/engle-lecture.pdf
FamaEF(1970)Efficientcapitalmarkets:areviewoftheoryandempiricalwork.JFinanc25(2):383–417
FawazHI,ForestierG,WeberJ,IdoumgharL,MullerP-A(2019)Deeplearningfortimeseriesclassification:
areview.DataMinKnowlDiscov33(4):917–963
Friedman M (1937) The use of ranks to avoid the assumption of normality implicit in the analysis of
variance.JAmStatAssoc32(200):675–701
FriedmanM(1939)Acorrection:theuseofrankstoavoidtheassumptionofnormalityimplicitinthe
analysisofvariance.JAmStatAssoc34(205):109–109
FriedmanM(1940)Acomparisonofalternativetestsofsignificancefortheproblemofmrankings.Ann
MathStat11(1):86–92
FryC,LichtendahlC(2020)Googlepractitionersession.In:40thInternationalSymposiumonForecasting.
https://www.youtube.com/watch?v=FoUX-muLlB4&t=3007s
Gama J, Sebastiao R, Rodrigues PP (2013) On evaluating stream learning algorithms. Mach Learn
90(3):317–346
GamaJ.a,ŽliobaitundefinedI,BifetA,PechenizkiyM,BouchachiaA(2014)Asurveyonconceptdrift
adaptation.ACMComputSurv46(4)
GhomeshiH,GaberMM,KovalchukY(2019)EACD:evolutionaryadaptationtoconceptdriftsindata
streams.DataMinKnowlDisc33(3):663–694
GiacominiR,WhiteH(2006)Testsofconditionalpredictiveability.Econometrica74(6):1545–1578
GodahewaR,BandaraK,WebbGI,SmylS,BergmeirC(2021)Ensemblesoflocalisedmodelsfortime
seriesforecasting.KnowlBasedSyst233:107518
GodfreyLB,GashlerMS(2018)Neuraldecompositionoftime-seriesdataforeffectivegeneralization.
IEEETransNeuralNetwLearnSyst29(7):2973–2985
GujaratiDN(2021)Essentialsofeconometrics.SagePublications,Christchurch,NewZealand
GuoY,ZhangS,YangJ,YuG,WangY(2022)Dualmemoryscalenetworkformulti-steptimeseries
forecastinginthermalenvironmentofaquaculturefacility:acasestudyofrecirculatingaquaculture
watertemperature.ExpertSystAppl208:118218
HalperinM,GreenhouseSW,CornfieldJ,ZalokarJ(1955)Tablesofpercentagepointsforthestudentized
maximumabsolutedeviateinnormalsamples.JAmStatAssoc50(269):185–195
HämäläinenW,WebbGI,(2019)Atutorialonstatisticallysoundpatterndiscovery.DataMinKnowl
Discov33(2):325–377
HannunA,GuoC,vanderMaatenL(2021)Measuringdataleakageinmachine-learningmodelswithfisher
information.In:deCampos,C,Maathuis,MH(eds)ProceedingsoftheThirty-SeventhConference
onUncertaintyinArtificialIntelligence.vol161,pp760–770
HastieT,TibshiraniR,FriedmanJ(2009)Theelementsofstatisticallearning:datamining,inference,and
prediction.Springer,NewYork,NY
HewamalageH,BergmeirC,BandaraK(2021)Recurrentneuralnetworksfortimeseriesforecasting:
currentstatusandfuturedirections.IntJForecast37(1):388–427
HochbergY(1988)Asharperbonferroniprocedureformultipletestsofsignificance.Biometrika75(4):800–
802
HolmS(1979)Asimplesequentiallyrejectivemultipletestprocedure.ScandJStat6(2):65–70
123

830 H.Hewamalageetal.
HyndmanRJ,AthanasopoulosG(2018)Forecasting:principlesandPractice,2ndedn.OTexts.https://
otexts.com/fpp2/
HyndmanRJ,KoehlerAB(2006)Anotherlookatmeasuresofforecastaccuracy.IntJForecast22(4):679–
688
HyndmanR,KangY,TalagalaT,WangE,YangY(2019)tsfeatures:timeseriesfeatureextraction.R
packageversion1.0.0.https://pkg.robjhyndman.com/tsfeatures/
IkonomovskaE,GamaJ,DžeroskiS(2010)Learningmodeltreesfromevolvingdatastreams.DataMin
KnowlDiscov23(1):128–168
KaufmanS,RossetS,PerlichC,StitelmanO(2012)Leakageindatamining:Formulation,detection,and
avoidance.ACMTransKnowlDiscovData6(4):1–21
KimS,KimH(2016)Anewmetricofabsolutepercentageerrorforintermittentdemandforecasts.IntJ
Forecast32(3):669–679
KolassaS(2020)Whythebestpointforecastdependsontheerrororaccuracymeasure.IntJForecast
36(1):208–211
KourentzesN(2014)Onintermittentdemandmodeloptimisationandselection.IntJProdEcon156:180–
190
KoutsandreasD,SpiliotisE,PetropoulosF,AssimakopoulosV(2021)Aasures.JOperResSoc,1–18
KunstR(2016)Visualizationofdistancemeasuresimpliedbyforecastevaluationcriteria.In:Interna-
tionalSymposiumonForecasting2016.https://forecasters.org/wp-content/uploads/gravity_forms/7-
621289a708af3e7af65a7cd487aee6eb/2016/07/Kunst_Robert_ISF2016.pdf
KurangaC,PillayN(2022)Acomparativestudyofnonlinearregressionandautoregressivetechniquesin
hybridwithparticleswarmoptimizationfortime-seriesforecasting.ExpertSystAppl190:116163
LaiG,ChangW.-C,YangY,LiuH(2018)Modelinglong-andshort-termtemporalpatternswithdeep
neuralnetworks.In:The41stInternationalACMSIGIRConferenceonResearch&Developmentin
InformationRetrieval.SIGIR’18.AssociationforComputingMachinery,NewYork,NY,USA,pp
95-104
LiJ,LiaoZ,QuaedvliegR(2022)Conditionalsuperiorpredictiveability.RevEconStud89(2):843–875
LiB,DuS,LiT,HuJ,JiaZ(2022a)Draformer:differentiallyreconstructedattentiontransformerfor
time-seriesforecasting.arXiv:2206.05495
LinG,LinA,CaoJ(2021)Multidimensionalknnalgorithmbasedoneemdandcomplexitymeasuresin
financialtimeseriesforecasting.ExpertSystAppl168:114443
LiuS,JiH,WangMC(2020)Nonpoolingconvolutionalneuralnetworkforecastingforseasonaltimeseries
withtrends.IEEETransNeuralNetwLearnSyst31(8):2879–2888
LiuQ,LongL,PengH,WangJ,YangQ,SongX,Riscos-NúñezA,Pérez-JiménezMJ(2021)Gated
spikingneuralpsystemsfortimeseriesforecasting.IEEETransNeuralNetwLearnSyst,1–10
LjungGM,BoxGEP(1978)Onameasureoflackoffitintimeseriesmodels.Biometrika65(2):297–303
LubbaCH,SethiSS,KnauteP,SchultzSR,FulcherBD,JonesNS(2019)catch22:CAnonicaltime-series
CHaracteristics.DataMinKnowlDisc33(6):1821–1852
MakridakisS(1993)Accuracymeasures:theoreticalandpracticalconcerns.IntJForecast9(4):527–529
MakridakisS,HibonM(2000)Them3-competition:results,conclusionsandimplications.IntJForecast
16(4):451–476
MakridakisS,SpiliotisE,AssimakopoulosV(2020)TheM4Competition:100,000timeseriesand61
forecastingmethods.IntJForecast36(1):54–74
MakridakisS,SpiliotisE,AssimakopoulosV(2022)M5accuracycompetition:results,findings,andcon-
clusions.IntJForecast38(4):1346–1364
MannHB,WhitneyDR(1947)Onatestofwhetheroneoftworandomvariablesisstochasticallylarger
thantheother.AnnMathStat18(1):50–60
MoonH,LeeH,SongB(2022)Mixedpoolingofseasonalityfortimeseriesforecasting:anapplicationto
pallettransportdata.ExpertSystAppl201:117195
NemenyiP(1963)Distribution-freemultiplecomparisons.In:Ph.D.thesis,PrincetonUniversity
PetropoulosFetal(2022)Forecasting:theoryandpractice.IntJForecast38(3):705–871
Petropoulos F, Kourentzes N (2015) Forecast combinations for intermittent demand. J Oper Res Soc
66(6):914–924
RanP,DongK,LiuX,WangJ(2023)Short-termloadforecastingbasedonceemdanandtransformer.
ElectricPowerSysRes214:108885
RossiB(2013)Exchangeratepredictability.JEconLit51(4):1063–1119
123

Forecastevaluationfor... 831
SalinasD,FlunkertV,GasthausJ,JanuschowskiT(2020)Deepar:probabilisticforecastingwithautore-
gressiverecurrentnetworks.IntJForecast36(3):1181–1191
SallesR,BellozeK,PortoF,GonzalezPH,OgasawaraE(2019)Nonstationarytimeseriestransformation
methods:anexperimentalreview.KnowlBasedSyst164:274–291
ShabaniA,AbdiA,MengL,SylvainT(2022)Scaleformer:iterativemulti-scalerefiningtransformersfor
timeseriesforecasting.arXiv:2206.04038
ShcherbakovM,BrebelsA,ShcherbakovaN,TyukovA,JanovskyT,KamaevV(2013)Asurveyofforecast
errormeasures.WorldApplSciJ24(24):171–176
ShenZ,ZhangY,LuJ,XuJ,XiaoG(2020)Anoveltimeseriesforecastingmodelwithdeeplearning.
Neurocomputing396:302–313
ShihS-Y,SunF-K,LeeH-Y(2019)Temporalpatternattentionformultivariatetimeseriesforecasting.
MachLearn108(8):1421–1441
Stone M (1974) Cross-validatory choice and assessment of statistical predictions. J R Stat Soc Ser B
Methodol36(2):111–147
SuilinA(2017)kaggle-web-traffic.Accessed:2018-11-19.https://github.com/Arturus/kaggle-web-traffic/
Sun F-K, Boning D S (2022) Fredo: frequency domain-based long-term time series forecasting.
arXiv:2205.12301
SvetunkovI(2021)Forecastingandanalyticswithadam.OpenForecast,(version:[currentdate]).https://
openforecast.org/adam/
SyntetosAA,BoylanJE(2005)Theaccuracyofintermittentdemandestimates.IntJForecast21(2):303–314
Talagala TS(2020)Atooltodetect potentialdataleaksinforecastingcompetitions.In:International
SymposiumonForecasting2020.https://thiyanga.netlify.app/talk/isf20-talk/
TashmanLJ(2000)Out-of-sampletestsofforecastingaccuracy:ananalysisandreview.IntJForecast
16(4):437–450
WebbGI,HydeR,CaoH,NguyenHL,PetitjeanF(2016)Characterizingconceptdrift.DataMinKnowl
Discov30(4):964–994
Wong L (2019) Error metrics in time series forecasting. In: International Symposium
on Forecasting 2019. https://isf.forecasters.org/wp-content/uploads/gravity_forms/2-
dd30f7ae09136fa695c552259bdb3f99/2019/07/ISF_2019_slides.pdf
Woo G, Liu C, Sahoo D, Kumar A, Hoi S (2022) Etsformer: exponential smoothing transformers for
time-seriesforecasting.arXiv:2202.01381
WuZ,PanS,LongG,JiangJ,ChangX,ZhangC(2020)Connectingthedots:Multivariatetimeseries
forecastingwithgraphneuralnetworks.In:Proceedingsofthe26thACMSIGKDDInternationalCon-
ferenceonKnowledgeDiscovery&DataMining.KDD’20.AssociationforComputingMachinery,
NewYork,NY,USA,pp753-763
WuH,XuJ,WangJ,LongM(2021)Autoformer:DecompositiontransformerswithAuto-Correlationfor
long-termseriesforecasting.In:AdvancesinNeuralInformationProcessingSystems
YeJ,LiuZ,DuB,SunL,LiW,FuY,XiongH(2022)Learningtheevolutionaryandmulti-scalegraph
structureformultivariatetimeseriesforecasting.In:Proceedingsofthe28thACMSIGKDDConfer-
enceonKnowledgeDiscoveryandDataMining.KDD’22.AssociationforComputingMachinery,
NewYork,NY,USA,pp2296-2306
ZengA,ChenM,ZhangL,XuQ(2022)Aretransformerseffectivefortimeseriesforecasting?
ZhangX,HeK,BaoY(2021)Error-feedbackstochasticmodelingstrategyfortimeseriesforecastingwith
convolutionalneuralnetworks.Neurocomputing459:234–248
ZhouY,ZhangM,LinK-P(2022)Timeseriesforecastingbythenovelgaussianprocesswaveletself-join
adjacent-feedbackloopreservoirmodel.ExpertSystAppl198:116772
ZhouT,MaZ,wangX,WenQ,SunL,YaoT,YinW,JinR(2022a)Film:frequencyimprovedlegendre
memorymodelforlong-termtimeseriesforecasting.In:AdvancesinNeuralInformationProcessing
Systems.arXiv:2205.08897
ZhouT,MaZ,WenQ,WangX,SunL,JinR(2022b)FEDformer:Frequencyenhanceddecomposed
transformerforlong-termseriesforecasting.In:ChaudhuriK,JegelkaS,SongL,SzepesvariC,Niu
G,SabatoS(eds),Proceedingsofthe39thInternationalConferenceonMachineLearning.Vol.162
ofProceedingsofMachineLearningResearch.PMLR,pp27268–27286
ZhouH,ZhangS,PengJ,ZhangS,LiJ,XiongH,ZhangW(2021)Informer:Beyondefficienttransformerfor
longsequencetime-seriesforecasting.In:TheThirty-FifthAAAIConferenceonArtificialIntelligence,
AAAI2021,VirtualConference.vol35.AAAIPress,pp11106–11115
123

832 H.Hewamalageetal.
ZhouT,ZhuJ,WangX,MaZ,WenQ,SunL,JinR(2022c)Treedrnet:arobustdeepmodelforlongterm
timeseriesforecasting.arXiv:2206.12106
Publisher’sNote SpringerNatureremainsneutralwithregardtojurisdictionalclaimsinpublishedmaps
andinstitutionalaffiliations.
123