---
conversion_metadata:
  converted_at: "2026-11-18T13:47:37Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Dobos et al., 2023.pdf"
  source_pdf_sha256: "33e94495839337bfb34f023051720201fb1cff469e47007c7e38c64bd7ccd0dd"
  page_count: 25
  markdown_char_count: 306353
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

Contents lists available at ScienceDirect

Computers and Chemical Engineering

journal homepage: www.elsevier.com/locate/compchemeng

A comparative study of anomaly detection methods for gross error 
detection problems

Daniel Dobos a, Tien Thanh Nguyen a,*, Truong Dang a, Allan Wilson b, Helen Corbett b, 
John McCall a, Phil Stockton b 
a National Subsea Centre, Robert Gordon University, Aberdeen, UK 
b Accord ESL, Aberdeen, UK

A R T I C L E  I N F O

A B S T R A C T

Keywords: 
Gross error detection 
Machine learning 
Anomaly detection 
Deep Learning

The  chemical  industry  requires  highly  accurate  and  reliable  measurements  to  ensure  smooth  operation  and 
effective  monitoring  of  processing  facilities.  However,  measured  data  inevitably  contains  errors  from  various 
sources. Traditionally in flow systems, data reconciliation through mass balancing is applied to reduce error by 
estimating  balanced  flows.  However,  this  approach  can  only  handle  random  errors.  For  non-random  errors 
(called gross errors, GEs) which are caused by measurement bias, instrument failures, or process leaks, among 
others, this approach would return incorrect results. In recent years, many gross error detection (GED) methods 
have been proposed by the research community. It is recognised that the basic principle of GED is a special case 
of the detection of outliers (or anomalies) in data analytics. With the developments of Machine Learning (ML) 
research, patterns in the data can be discovered to provide effective detection of anomalous instances. In this 
paper, we present a comprehensive study of the application of ML-based Anomaly Detection methods (ADMs) in 
the GED context on a number of synthetic datasets and compare the results with several established GED ap-
proaches. We also perform data transformation on the measurement data and compare its associated results to 
the original results, as well as investigate the effects of training size on the detection performance. One class 
Support Vector Machine outperformed other ADMs and five selected statistical tests for GED on Accuracy, F1 
Score, and Overall Power while Interquartile Range (IQR) method obtained the best selectivity outcome among 
the top 6 AMDs and the five statistical tests. The results indicate that ADMs can potentially be applied to GED 
problems.

1. Introduction

In the chemical industry, highly accurate and reliable measurements 
play  an  important  role  in  process  condition  monitoring,  control,  and 
operational  optimisation.  Efficiency  analysis  and  improved  measure-
ment accuracy lead not only to more profitable operations but can also 
be  useful  for  detecting  operational  faults.  Unfortunately,  due  to  the 
nature of measurement, measured data inevitably contains errors from 
several sources such as power supply fluctuations, network transmission 
and  signal  conversion  noise,  analog  input  filtering,  and  changes  in 
ambient  conditions  (Jordache  and  Narashimhan,  1999).  We  describe 
this  type  of  error  as  random  measurement  error.  It  generally  has  a 
normal distribution with zero mean and known variance.

Data reconciliation aims to eliminate random errors by reconciling 
measurements to process constraints e.g., mass or energy balance. Data

Reconciliation (DR) emerged in the mid-1960s and since then it has been 
applied  to  many  areas  such  as  the  chemical  and  energy  industries 
(Loyola-Fuentes  and  Smith,  2019).  Established  data  reconciliation 
techniques use mathematical methods, such as least-squares, to adjust 
measurements  utilising  process  model  equations  such  as  equilibrium 
equations  and  conservation  laws  (Jordache  and  Narashimhan,  1999). 
Those  data  points  that  require  to  be  adjusted  more  than  an  expected 
amount are flagged up as potential errors for further investigation.

It  is  widely  recognized  that  the  techniques  of  reconciliation  work 
under the assumption that only random errors are present in the data. If 
non-random  errors  (called  gross  errors,  GEs)  caused  by,  for  example, 
instrument failure, measurement bias, or process leaks, are also present, 
the reconciled result can be very inaccurate and even infeasible (Jord-
ache and Narashimhan, 1999). Detecting GEs is thus an important step 
before obtaining final reconciled estimates.

* Corresponding author.

E-mail address: t.nguyen11@rgu.ac.uk (T.T. Nguyen).

https://doi.org/10.1016/j.compchemeng.2023.108263 
Received 8 January 2023; Received in revised form 17 March 2023; Accepted 17 April 2023

---

<!-- PAGE 2 -->

D. Dobos et al.

In the past years, several gross error detection (GED) methods were 
introduced  and  most  of  them  are  based  on  statistical  tests.  The  first 
statistical GED method was proposed by Reilly and Carpani (1963) in 
1963. Since then, further methods such as the measurement test (Crowe 
and Garcia Campos, 1983), and the nodal test (Mah et al., 1976) have 
been proposed and widely applied. Although statistical tests are widely 
used by industries, two of their obvious shortcomings should be noticed. 
First, the statistical tests work on process data which is corrected with 
the  help  of  steady-state  material  and  balance  models  of  the  process 
(Jordache and Narashimhan, 1999). In the existing literature, GED and 
DR models work under the assumption that model equations capture the 
process  without  any  mathematical  error.  In  practice,  however,  the 
models  could  be  inaccurate,  highly  likely  leading  to  uncertainties  in 
states  which  violate  the  underlying  assumption.  Moreover,  statistical 
tests for GED only look at a snapshot in time but there are patterns in 
data that can help to understand how a system or a particular meter is 
performing  over  time.  With  the  help  of  Machine  Learning  (ML)  ap-
proaches, patterns in data can be discovered to obtain useful knowledge 
for  decision-making.  While  improving  upon  statistical  GEDs,  new  ap-
proaches from Machine Learning (ML) such as Neural Networks (Reddy 
and  Mavrovouniotis,  1998)  and  ensembles  of  GE  detectors  (Nguyen 
et al., 2020), have also been developed and many of them have proved to 
be suitable for applications. From this point of view, this paper aims to 
explore  the  potential  of  a  data-driven  approach  utilising  ML  for  the 
problem of GED.

The basic principle of GED is a special case of the detection of outliers 
(or  anomalies)  in  data  analytics  (Jordache  and  Narashimhan,  1999). 
Anomalies are patterns that do not conform to a well-defined notion of 
behaviours (Chandola et al., 2009). Anomaly detection (AD) refers to 
the  labelling of  observations as  anomalous through methods,  models, 
and items based on data (Ruff et al., 2021). Nowadays, many applica-
tions of AD can be found in diverse areas, such as cybersecurity (Patcha 
and Park, 2007), fraud detection (Abdallah et al., 2016), industrial fault 
and damage detection (Carrera et al., 2015), medical diagnosis (Schlegl 
et al., 2019), event data in earth sciences (Wu et al., 2019), and physics 
(Cerri et al., 2019). A notable example of AD is in the aerospace area 
where anomalous readings from a spacecraft sensor could signify a fault 
of  components  in  the  spacecraft  (Fujimaki  et  al.,  2005).  AD  is  also 
related to novelty detection, which aims to detect previously unobserved 
patterns in the data, with the difference being that novel patterns are 
usually incorporated into the normal model after detection (Chandola 
et  al.,  2009).  Despite  many  ADMs  being  introduced,  AD  has  been 
considered a challenging topic, due to large variability within datasets 
and the lack of anomalous events for training (Ruff et al., 2021).

It is noted that many methods based on ML have been introduced for 
various applications where ML refers to the use of algorithms that learn 
from  data  to  perform  human-level  tasks  such  as  recognition  and  un-
derstanding. In recent years, a new subfield of ML called Deep Learning 
(DL)  has  achieved  state-of-the-art  results  in  many  areas.  DL  utilizes 
model architecture with processing layers to learn data representations 
with  multiple  abstraction  levels  (LeCun  et  al.,  2015).  With  DL,  it  be-
comes  possible  to  automatically  learn  relevant  features,  with  excep-
tional success in comparison to traditional methods. DL is the driving 
force behind many artificial intelligence (AI) applications and services 
that  improve  automation,  performing  analytical  and  physical  tasks 
without human intervention. DL-based approaches to AD have delivered 
improved results on complex datasets and renewed interest in this area, 
with a great variety of new methods being introduced (Ruff et al., 2021). 
To  our  knowledge,  there  has  been  no  review  of  ML  and  anomaly 
detection methods (ADMs) for GED. There are also no existing papers 
where DL-based methods were used for the GED problem in the litera-
ture or where a broader comparison was made with the different ADMs. 
We believe that it is important to (i) raise awareness in the chemical 
engineering  community  of  an  important  application  of  ML/DL  to  the 
GED problem and (ii) showcase how newer ML/DL approaches can be 
used and performed on a number of benchmark systems. This motivates

us to conduct an extensive review of the ADMs and evaluate their per-
formances when solving the problem of GED so as to explore their po-
tential in practical GED applications. 
Our contributions are as follows:

• It is recognized that there are already published systems that aim at 
creating diverse benchmarks for DR and GED (do Valle et al., 2018), 
however,  they  have  been  used  effectively  for  conventional  ap-
proaches without focusing on ML/DL as well as any comparisons of 
existing methods. To apply ADMs to the problem of GED, training 
data is required from which to exploit the pattern of gross errors. To 
our knowledge, there is a lack of training datasets for the problem of 
GED in the literature which prevents the application of ADMs to this 
problem.  In  this  study,  we  generate  a  number  of  measurement 
datasets,  including  training  and  testing  data,  associated  with  16 
systems introduced in the literature.

• We conduct an extensive review of existing ADMs based on ML and 
DL.  The  main  approaches  in  the  literature  will  be  delineated  and 
examples  for  each  approach  will  be  provided.  Our  review  also 
highlights the main challenges currently faced and potential research 
directions.

• We  propose  a  learning  system  to  detect  GEs  by  using  ADMs.  Our 
model  describes  a  data  pipeline  consisting  of  multiple  sequential 
steps  from  data  pre-processing  to  detection  model  training  and 
deployment.  Our  study  aims  to  introduce  a  pipeline  on  how  to 
implement and deploy an AD-based framework for the GED problem, 
starting  from  the  raw  measurement  data  to  the  trained  detection 
model.

• We train 19 ADMs on the training datasets associated with the 16 
systems to generate detection models. These models are applied to 
test datasets to determine whether anomalies are present in them. 
The performance of ADM models is evaluated against a number of 
established  performance  metrics.  We  explore  what  novelty  and 
performance improvement ADMs can bring to the GED problem as 
well as provide a guidance of choosing an ADM in specific situations.

The  paper  is  organized  as  follows.  In  Section  2,  methods  for  GE 
detection and identification for steady-state cases, along with ML and 
DL-based ADMs are introduced. In Section 3, the general model of a GED 
system  using  ADMs  and  all  settings  for  the  comparative  study  are 
described. Experimental results are presented in Section 4; here the re-
sults of the ADMs and several existing GED methods are compared when 
using datasets generated from 16 systems collected from the literature. 
Finally, our conclusions are presented in Section 5.

2. Background and literature review

2.1. Methods for gross error detection and identification

There  are  four  notable  requirements  when  designing  any  GED 
method (Jordache and Narashimhan, 1999) (i) detect the presence of 
one or more GEs (the detection problem) (ii) identify and locate the 
single GE (the identification problem) (iii) identify and locate multiple 
gross  errors  (MGE)  present  in  the  system  (the  MGE  identification 
problem) (iv) GE magnitude estimation problem. In this section, we will 
mention  several  existing  GED  methods  for  steady-state  cases  (Jiang 
et al., 2014).

It is assumed that random error present in any measurement follows 
a normal distribution with zero mean and known variance. Therefore, 
the  normalised  error  which  follows  the  standard  normal  distribution 
mostly falls inside a confidence interval at a given or chosen significance 
level. This statistical principle is the basis of statistical tests to detect 
GEs. The statistical tests are commonly based on hypothesis testing by 
choosing between the null hypothesis H0 “no gross error is present” and 
the alternative hypothesis H1 “one or more gross errors are present”. 
The null hypothesis is accepted or rejected by comparing a test statistic

---

<!-- PAGE 3 -->

D. Dobos et al.

to an appropriate critical value. One of the most widely used statistical 
tests is the multivariate global test (GT) (Reilly and Carpani, 1963) in 
which the test statistic is calculated based on the vector of constraint 
residuals  and  its  covariance  matrix.  The  constraint  test  or  nodal  test 
(NT) (Mah et al., 1976) works on each constraint residual separately by 
exploiting  diagonal  terms  of  the  covariance  matrix  of  constraint  re-
siduals. Crowe (1989) introduced the maximum power constraint test 
based  on  a  linear  transformation  of  constraint  residuals  raising  the 
probability of detecting GEs above that of the NT. The measurement test 
(Crowe  and  Garcia  Campos,  1983)  (MT)  meanwhile  treats  each  mea-
surement  separately  when  detecting  GEs  on  each  stream.  MT  uses 
measurement adjustments which are the differences between measure-
ments and associated reconciled estimates to calculate the test statistic. 
Since MT or NT includes a set of univariate tests for streams or nodes and 
each test uses the same critical value, the probability of Type I error of 
one of the univariate tests in MT and NT will be higher than the specified 
value of the significance level. To overcome this issue, Mah and Tam-
hane  (1982)  proposed  to  modify  the  significance  level  based  on  the 
Sidak inequality so as to control the Type I error probability. Rollins and 
Davis  (1992)  proposed  another  modification  of  the  significance  level 
based  on  the  Bonferroni  confidence  interval.  Narasimhan  and  Mah 
(1987) introduced the Generalized Likelihood Ratio (GLR) test which 
aims to maximise a ratio of posterior probabilities of obtaining residual 
vectors under the H0 and H1 hypotheses to find GEs. Another approach 
which is used for gross error detection is Inter Quartile Range (IQR), in 
which  an  instance  outside  of  the  range  between  the  first  and  third 
quartile  is  considered  anomalous  (Laurikkala  et  al.,  2000).  Tong  and 
Crowe  (1995)  mentioned  the  limitations  of  several  multivariate  and 
univariate tests including GT, MT, and NT relating to ignorance of the 
covariance between each pair of elements in the covariance matrices. 
They  then  proposed  principal  component  tests  which  provide  more 
advantages by exploiting the entire information of the covariance matrix 
of constraint residuals and measurement adjustments through Principal 
Component  Analysis 
the 
above-mentioned methods aims to solve the detection problem. The NT, 
MT, GLR, and PCA tests also aim to identify and locate GEs while the 
GLR test can also estimate the GE value.

(PCA)-based  projections.  Each  of

For  the  MGE  identification  problem,  several  methods  have  been 
introduced with one of three main strategies: (i) serial elimination (ii) 
serial compensation, and (iii) collective (or simultaneous) compensa-
tion (Prata et al., 2010).

Describing the serial elimination strategy, Rosenberg et al. (1987) 
reviewed the early work in Ripps (1965), Nogita (1972), and Romagnoli 
and Stephanopolous (1981) such that when a GE is detected by using a 
GED  method  like  GT  or  MT,  the  measurements  are  then  removed 
sequentially in a group of specific size until no suspect set of measure-
ments  can  be  found.  Yang  et  al.  (1995)  used  the  serial  elimination 
strategy in designing a combined test from MT and NT. MT is applied to 
discover  a  potential  stream  list  containing  the  GEs  and  then  NT  is 
applied on nodes associated with streams in that list to obtain the stream 
with  the  highest  test  statistic.  This  stream  will  be  removed  from  the 
measurements and the iteration is run until no GEs are found. Congli 
et  al.  (2006)  changed  the  order  of  the  MT-NT  combined  method  by 
applying  NT  first  to  detect  potential  nodes  containing  GEs  and  then 
applying MT on streams associated with these nodes. Jiang et al. (2014) 
applied GT and serial elimination strategy together to detect and iden-
tify  GE  for  operational  data  in  power  plants.  The  detection  results  of 
their  method  were  then  validated  by  checking  on-site  inspection  and 
maintenance records in order to ensure a reliable detection outcome.

In  the  serial  compensation  strategy,  GEs  are  also  detected  but 
instead of removing them from the measurement as in the elimination 
strategy,  they  are  replaced  by  estimated  values.  Wang  et  al.  (2004) 
applied  this  strategy  to  modify  the  combined  MT-NT  of  (Yang  et  al., 
1995) so that the coefficient matrix remained unchanged, reducing early 
termination of the combined test.

all GEs simultaneously in a single iteration. Keller et al. (1994) used the 
magnitudes estimated collectively by GLR (Narasimhan and Mah, 1987) 
to  compensate  for  the  GEs  in  case  GEs  are  present  in  the  systems. 
S´anchez  et  al.  (1999)  introduced  a  two-stage  algorithm  to  simulta-
neously estimate biases and leaks in process plants. In the first stage, 
starting with each constraint, data reconciliation is applied to determine 
the associated objective function. The global test is run in each case by 
using the value of the objective function. If the null hypothesis H0 of this 
test is rejected, all measurements involved in the considered constraint 
and a leak from the corresponding node are added to the list of suspected 
gross  errors.  In  the  second  stage,  each  combination  including  several 
candidates in the suspected list is evaluated. The combinations contain 
GEs  if  they  raise  the  lowest  objective  function  value  and  satisfy  the 
global  test  i.e.,  H0  hypothesis  is  accepted.  Loyola-Fuentes  and  Smith 
(2019)  used  the  GT  for  GED  and  modified  the  simultaneous  work  of 
(Reilly  and  Carpani,  1963)  with  a  non-linear  programming  imple-
mentation in order to detect GE in crude oil pre-heat trains undergoing 
shell-side and tube-side fouling deposition.

The importance of using historical information relating to past fail-
ure  data  on  measuring  instruments  for  further  enhancement  of  test 
procedure  performance  emerged  in  the  late  1990s.  The  Bayesian 
approach proposed by Tamhane et al. (1988) was the first attempt to 
employ  such  historical  information  to  model  the  occurrences  of  GEs. 
Under distribution assumptions for the random error and binary indi-
cator  of  GE  on  each  measurement,  the  authors  utilised  the  Bayesian 
method  to  model  the  posterior  probability  of  the  indicator  given  his-
torical  information.  According  to  Bayes’  rule,  the  GE  indicator  was 
determined by maximizing the posterior probability. Yuan et al. (2015) 
proposed a hierarchical Bayesian framework to solve both GED and DR 
problems.  The  measurement  model  was  given  in  the  same  way  as  in 
Tamhane  et  al.  (1988)  concerning  the  GE  indicator  and  magnitude, 
however, the posterior probability was proposed in a more complicated 
form by estimating the indicator and magnitude of GE, the reconciled 
measurement,  and  covariance  matrices  given  by  historical  data.  The 
complicated posterior probability was broken down into three inference 
layers  for  reconciled  measurement  and  GE  magnitude  (layer  1), 
covariance matrices (layer 2), and GE indicator (layer 3) under Bayes 
rule. In recent years, with a proliferation of applications of ML in many 
areas, several ML-based models trained on historical data were intro-
duced  to  detect  and  identify  GEs.  Reddy  and  Mavrovouniotis  (1998) 
used  a  3-layer  neural  network  including  one  input  layer,  one  hidden 
layer, and one output layer, to estimate the value of each measurement 
and its associated residual error. For each test sample, if the sum of the 
squares of the residuals does not fall within the established confidence 
limits, this sample is highly likely to contain a GE. Gerber et al. (2014) 
treated  GED  as  a  classification  problem  in  which  the  ground  truth  of 
each measurement is encoded into binary value for detection and cat-
egorical value for the identification task. The authors experimented with 
3 classifiers namely decision tree, linear, and quadratic discriminative 
analysis  on  10  datasets  generated  from  a  simple  two-product  splitter 
process. Nguyen et al. (2020) proposed an ensemble of GED methods in 
which  the  outputs  of  each  method  given  in  the  form  of  p-values  are 
combined  by  using  the  Fisher  combination  method  for  the  final  GED 
conclusion. The proposed ensemble was further improved by searching 
for a suitable subset of methods in the ensemble for each sample. The 
authors  used  Particle  Swarm  Optimization  (PSO),  an  effective 
swarm-based continuous optimization method, for the search process. 
Dobos  et  al.  (2021)  also  introduced  an  ensemble  of  GED  methods  in 
which the outputs of all methods in the ensemble are combined by using 
a  weighted  combining  method  i.e.,  each  method  is  associated  with  a 
specific weighted value in the combining.

2.2. Anomaly detection methods

2.2.1. Traditional machine learning methods for anomaly detection

Finally, collective compensation strategy methods attempt to detect

ML refers to a class of algorithms that learn from data to perform

---

<!-- PAGE 4 -->

D. Dobos et al.

human-level tasks with reasonable accuracy. In the past years, although 
many ML methods have been introduced to detect anomalous samples 
from the data, there exists a number of challenges that make the design 
of  an  effective  ML  method  for  AD  difficult.  Firstly,  the  amount  of 
labelled anomalous data is lacking, which has an adverse impact on the 
training of ML models. Secondly, each domain has a different notion of 
anomaly, which makes it difficult to transfer a technique developed in 
one domain to another. Thirdly, data often contains noise that is very 
hard to distinguish from the real anomalies, and this negatively affects 
the performance of the ML model. Fourthly, in many areas, the concept 
of  anomaly  evolves  over  time  and  the  ML  model  must  be  updated 
accordingly.  In  this  section,  we  will  review  the  major  approaches  in 
applying ML to AD.

ML techniques for AD can be divided into several broad categories: 
density estimation and probability-based methods, one-class classifica-
tion  methods,  reconstruction-based  methods,  and  proximity-based 
methods.  Density-based  ADMs  are  based  on  the  principle  in  which 
outliers  are  usually  in  low-density  regions  as  opposed  to  normal  in-
stances (Li et al., 2022). One of the simplest methods in this class is the 
"three-sigma"  rule,  which  considers  points  more  than  three  standard 
deviations from the mean to be anomalies (Bakar et al., 2006). Classic 
density  estimation  methods  for  AD  include  kernel  density  estimator 
(Kim  and  Scott, 2012), Gaussian Mixture Model  (GMM)  (Amruthnath 
and Gupta, 2018), and histogram estimator (Ruff et al., 2021). It should 
be noted that the number of required parameters for these models in-
crease exponentially as the number of dimensions increases. In Li et al. 
(2022),  Zheng  et  al.  proposed  ECOD,  which  first  finds  the  empirical 
cumulative distribution for each data dimension, then estimates the tail 
probabilities  per  dimension.  Finally,  an  outlier  score  is  calculated  by 
aggregating  estimated  tail  probabilities  across  dimensions.  COPOD, 
proposed by Li et al. (2020), is built on the concept of copulas, which are 
functions that can separate marginal distributions of a given multivar-
iate distribution, which allows separate modelling of each dimension. 
An empirical copula is first constructed which is then used to predict tail 
probabilities of each data point. Pevny (2016) proposed LODA, which 
uses a number of one-dimensional histograms constructed using random 
projection  to  approximate  the  joint  probability,  followed  by  an 
ensemble  of histogram  detectors. In  Goldstein and  Dengel  (2012) the 
authors introduced HBOS, which calculates histograms using dynamic 
bin  width  for  each  dimension,  and  the  product  of  the  inverse  of  the 
estimated density is used as the final anomaly score. We can see a dif-
ference  between  HBOS  and  ECOD  and  COPOD  in  which  while  HBOS 
constructs histograms using random projection to approximate the joint 
probability, and the density in each histogram is used as an anomaly 
score,  ECOD  and  COPOD  model  the  distribution  of  each  dimension 
separately before estimating the tail probabilities for the outlier detec-
tion.  Although  the  histogram-based  techniques  are  relatively  simple, 
they  may  struggle  to  capture  the  interactions  between  different  attri-
butes.  It  is  noted  that  density-based  ADMs  work  based  on  statistical 
assumptions  regarding  the  data  they  are  applied  to.  Therefore,  their 
performance is strongly influenced by the robustness of these assump-
tions. Those methods often provide confidence intervals along with their 
outputs,  ensuring  statistically  justifiable  results  with  guaranteed  mar-
gins  of  error,  as  long  as  the  underlying  density  and  probabilistic  as-
sumptions are satisfied (Chandola et al., 2009).

One-class ADMs find an optimal decision boundary to differentiate 
the abnormal instances by learning from normal instances only during 
training so that the trained model can identify anomalous cases it has 
never  seen  before  (Chandola  et  al.,  2009).  The  objective  of  one-class 
classification  is  to  learn  the  decision  boundary  using  unlabelled  data 
which minimizes the falsely raised alarms for normal instances (type I 
error) and undetected true anomalies (type II error) (Ruff et al., 2021) 
These methods are based on the argument that full density estimation is 
not necessary for AD, since only one single density level set is needed 
(Tax  and  Duin,  2004).  One-class  classification  can  be  seen  as  binary 
classification  in  which  only  accessing  normal  data  is  available.  The

one-class classification objective is then to minimize the falsely raised 
alarms for normal instances and missed anomalies (Ruff et al., 2021). In 
this category, one-class Support Vector Machine (OCSVM) (Wang et al., 
2007) is a popular technique for unsupervised AD. OCSVM works on the 
basic idea of minimizing the hypersphere of the single class of examples 
in training data and considers all the other samples outside the hyper-
sphere to be outliers or out of training data distribution. Another notable 
method  is  Support  Vector  Data  Description  (SVDD)  (Tax  and  Duin, 
2004) which is based on the observation that a good data description 
covers all the target data but no superfluous space. A spherically shaped 
boundary is created around the dataset using a few training instances to 
separate  the  normal  and  abnormal  instances.  Elliptic  Envelope,  pro-
posed in Hardin and Rocke (2004) seeks to find the subset of training 
instances whose covariance matrix has the lowest determinant (Rous-
seeuw  and  Driessen,  1999),  and  the  constructed  ellipse  which  covers 
these instances is then used to determine whether a point is anomalous 
or not. It is noted that one-class ADMs trained a model on normal in-
stances only to create a decision boundary so that the model can identify 
anomalous cases it has never seen before. One-class ADMs do not put 
any  statistical  assumptions  about  the  data  distribution  like  other  ap-
proaches such as density and probability-based, which make one-class 
ADMs  more  generalised  than  their  peers  (Ruff  et  al.,  2021).  On  the 
other hand, one-class ADMs return binary output on each test instance, 
which can also be seen as a disadvantage when a meaningful anomaly 
score in the form of probability is desired for decision-making (Chan-
dola et al., 2009).

Reconstruction-based  methods  for  AD  meanwhile  learn  a  model 
which can reconstruct normal instances while failing at reconstructing 
anomalous instances (Ruff et al., 2021). Most of these models, such as 
Principal Component Analysis (PCA) (Shyu et al., 2003), are motivated 
by geometrical considerations, but some are connected to density esti-
mation.  There  are  two  assumptions  underlying  these  methods:  the 
manifold and prototype assumptions. The manifold assumption asserts 
that the data is mostly represented by some lower dimension manifold 
which resides in the data space, while the prototype assumption asserts 
that  there  exists  a  finite  number  of  prototypical  elements  in  the  data 
space which reasonably characterizes the data. One of the most popular 
reconstruction-based  methods  is  autoencoders,  which  is  a  neural 
network consisting of two parts: encoder and decoder (Ruff et al., 2018). 
The  encoder  embeds  the  input  data  into  a  lower-dimensional  space 
while the decoder reconstructs the resulting embedding into the original 
space. The autoencoder is then trained to minimize the reconstruction 
error between the input and the output of the decoder, which forces the 
network to learn the best representation of the data in the hidden layer. 
The data instances with high reconstruction errors are assumed to be 
anomalies.  Another  example  is  Variational  Autoencoder  (VAE)  which 
adopts a stochastic autoencoding process by encoding and decoding the 
parameters  through  the  encoder  and  decoder  network  but  unlike 
autoencoders, VAE assumes that the latent representation has Gaussian 
distribution, and the VAE is trained to minimize the mean reconstruction 
errors (Kingma and Welling, 2019). In Shyu et al. (2003), the authors 
proposed to use PCA for anomaly detection based on the observation 
that the first few principal components explain most of the variance in 
the data and large values of the last components represent significant 
deviations  from  the  normal  instances.  The  principal  components  are 
extracted, and an instance is classified as anomalous if the sum of the 
first or last components exceeds a certain threshold. Kriegel et al. (2009) 
proposed SOD which detects anomalies using the deviations from the 
neighbours of each instance in the axis-parallel subspace spanned by the 
neighbours. Among these methods, autoencoders and VAE project the 
data into a lower dimension before projecting back to the original space 
by  using  a  neural  network.  The  anomalies  would  have  higher  recon-
struction errors compared to normal instances. Other methods such as 
PCA meanwhile use principal components of the data for reconstruction. 
Reconstruction-based ADMs are capable of handling high-dimensional 
datasets due to their ability to perform dimensionality reduction. They

---

<!-- PAGE 5 -->

D. Dobos et al.

can also serve as a pre-processing step for input data before applying a 
different method in another category (Chandola et al., 2009). However, 
it should be noted that certain reconstruction-based methods, such as 
PCA and autoencoder, are not suitable for datasets with high levels of 
noise as they may yield poor results (Chalapathy et al., 2017).

Proximity-based  ADMs  separate  anomalous instances  from  normal 
instances  using  a  predefined  proximity  metric.  In  proximity-based 
methods,  an  instance  is  anomalous  if  its  locality,  or  proximity,  is 
sparsely populated. There are three ways of defining proximity: cluster- 
based,  distance-based,  and  density-based  (Aggarwal,  2017).  In  the 
cluster-based approach, the dataset is divided into a number of clusters 
and  an  instance  is  classified  as  anomalous  depending  on  its 
non-membership in the clusters, its distance from the nearest cluster, or 
the size of the closest cluster. In the distance-based approach, the dis-
tance from an instance to its nearest neighbours is used to define prox-
imity, while in the density-based approach, the number of other points 
in a local region is used to define which instance is anomalous. In Liu 
et al. (2009), the authors proposed Isolation Forest, which is based on 
the observation that tree structure can be constructed to isolate anom-
alous  instances  at  the  root.  An  ensemble  of  these  isolation  trees  is 
created to detect the anomalous instances which have shorter average 
path  lengths  than  the  normal  instances.  Local  Outlier  Factor  (LOF), 
proposed in Breunig et al. (2000), computes the local density deviation 
of a given data point compared to its neighbours. The instances with a 
significantly lower density than their neighbours are considered anom-
alous. Angiulli and Pizzuti (2002) proposed to use the sum of distances 
from  an  instance  to  its  k-nearest  neighbours  as  the  anomaly  scores, 
which  are  efficiently  calculated  by  linearizing  the  search  space.  In 
Kriegel et al. (2008), the authors noted that approaches based on dis-
tance calculation are not effective on high-dimensional data due to the 
curse of dimensionality. They proposed Angle-Based Outlier Detection 
(ABOD) which uses the variance of the angles between a point and all 
other  pairs  of  points  in  the  dataset  as  the  anomaly  score.  Almardeny 
et al. (2020) proposed Rotation-based Outlier Detection (ROD), which 
first decomposes the full attribute space into different subspaces, then 
rotates  the  data  instances  about  the  geometric  mean  to  construct  the 
anomaly  score.  In  Tang  et  al.  (2002)  the  authors  noted  that  LOF 
implicitly assumes that the data is distributed spherically, which might 
be restrictive. The authors proposed a Connectivity-based Outlier Factor 
(COF) method, based on the concept of chaining distance, which is the 
minimum  of  the  sum  of  the  distance  of  the  k  neighbours  and  the 
instance. The authors noted that chaining distance can be used as  an 
approximation for local density of the neighbourhood while the ratio of 
the chain distance of a data point to the average chain distance of all 
nearest neighbours at that point is used to define the anomaly score. In 
Arning et al. (1996), the authors proposed Linear Method for Deviation 
Detection  (LMDD),  a  linear-complexity  algorithm  which  minimises 
dissimilarity between instances to detect the anomalies using a dissim-
ilarity  function  and  a  smoothing  factor.  Among  these  methods, 
density-based methods such as LOF uses the number of other points in a 
local  region  as  a  criterion  to  detect  anomalies.  In  contrast, 
distance-based methods such as COF and LMDD use the distance from an 
instance  to  its  nearest  neighbours  as  a  proximity  measure,  while 
cluster-based  methods  like  ROD  separates  the  data  into  a  number  of 
clusters so that an instance is classified based on its membership values 
in the clusters. Proximity-based ADMs have an advantage from the fact 
that they do not require any statistical assumptions about the data, and 
thus that makes them suitable for many types of datasets. By contrast, 
there are some disadvantages of proximity-based ADMs in which their 
performances  are  largely  dependent  on  the  proximity  measure  to 
distinguish between normal and anomalous instances, the computation 
requirements for the testing phase might be high, and if the data has 
either  normal  instances  without  enough  neighbours  or  abnormal  in-
stances with enough neighbours then there will be missed anomalies.

2.2.2. Deep learning methods for anomaly detection

DL is an emerging subfield of ML which utilizes model architecture 
with  processing  layers  to  learn  data  representations  with  multiple 
abstraction levels (LeCun et al., 2015). With DL, it becomes possible to 
automatically  learn  relevant  features,  with  exceptional  success  over 
traditional methods (Hinton et al., 2012), especially in computer vision 
(Krizhevsky  et  al.,  2012).  DL-based  approaches  to  AD  have  delivered 
improved state-of-the-art results on complex datasets and renewed in-
terest in this area, with a great variety of new methods being introduced 
(Ruff et al., 2021). Unlike traditional methods, DL-based approaches to 
AD  mitigate  the  burden  of  feature  engineering  and  enables  effective, 
scalable solutions. The main approaches in applying DL to AD are: deep 
autoencoders  variant,  deep  one-class  classification,  deep  generative 
models, such as Generative Adversarial Networks (GAN), variants, and 
self-supervised methods (Ruff et al., 2021).

An autoencoder consists of two parts: the encoder and the decoder. 
The encoder maps the input to a smaller dimension to extract salient 
features,  and  the  decoder  maps  these  features  back  to  the  original 
dimension  to  reconstruct  the  input  (Ruff  et  al.,  2021).  Some  popular 
variants of deep autoencoders for AD include denoising autoencoders 
(Zhou  and  Paffenroth,  2017),  variational  autoencoders  (VAE)  (Ruff 
et  al.,  2021),  Adversarial  Autoencoders  (Principi  et  al.,  2017),  and 
Recurrent Neural Network (RNN)-based autoencoders (Lu et al., 2017). 
An example of Adversarial Autoencoder in AD is SO-GAAL (Liu et al., 
2020),  which  uses  a  mini-max  game  between  a  generator  and  a 
discriminator to generate informative potential. The generator directly 
generates artificial anomalies which are closed to real data through the 
guidance of the discriminator. Artificial anomalies enable the discrimi-
nator to learn to distinguish between normal instances and anomalies 
based  on  a  separation  boundary  between  them.  In  Chalapathy  et  al. 
(2017), the authors proposed an improvement to Robust PCA (Candes 
et  al.,  2010)  by  replacing  linear  projection  with  a  deep  and  robust 
autoencoder, which allows the method to capture complex non-linear 
structures  for  AD.  In  Aytekin  et  al.  (2018),  showed  that  adding  L2 
normalization  for  the  training  of  deep  autoencoders  results  in  more 
separable  clusters.  Based  on  this  observation,  the  authors  performed 
k-mean clustering on the resulting L2 normalized representation of the 
deep autoencoder, and the distances from the centroids to each sample 
can  be  used  for  AD.  In  Gong  et  al.  (2019),  the  authors  noted  the 
assumption  that  anomalies  always  correspond  to  high  reconstruction 
error might not always be correct and used a memory module (Weston 
et al., 2015) to augment the autoencoder. Given an input, the method 
firsts obtain an encoding from the encoder, which is then used to query 
the most relevant items in the memory for reconstruction. In the training 
stage, the memory content is encouraged to represent the normal data. 
Liu et al. (2021) proposed a robust framework based on collaborative 
autoencoders to jointly identify normal observations in the dataset while 
learning its feature representation for AD.

One-class Support Vector Machine (OCSVM) (Wang et al., 2007) is 
one  of  the  most  popular  one-class  classification  techniques  for  AD. 
However, it is known that the complexity of SVM grows quadratically 
with the number of training instances, which is a serious challenge for 
high-dimensional  datasets  (Huang  and  LeCun,  2006).  In  Erfani  et  al. 
(2016),  the  authors  proposed  to  use  Deep  Belief  Network  (DBN)  for 
feature  extraction  before  applying  OCSVM  for  AD.  Ruff  et  al.  (2018) 
observed that most deep ADMs involve networks trained on a separate 
task which is then adapted to AD. The authors proposed Deep SVDD, 
which uses a deep neural network jointly trained to map the data into a 
hypersphere of minimal volume. Deep SVDD does not suffer from two 
limitations of OCSVM and the original SVDD relating to quadratically 
scaling  with  the  number  of  samples  and  large  amount  of  memory 
requirement to store the support vectors. An important problem usually 
encountered  in  deep  one-class  classification  is  feature  map  collapse 
without  regularization  (Ruff  et  al.,  2021).  Possible  solutions  for  this 
problem include regularization (Wu et al., 2020), freezing the embed-
dings  (Erfani  et  al.,  2016),  or  using  pseudo-labelling  (Golan  and

---

<!-- PAGE 6 -->

D. Dobos et al.

Fig. 1. The model of a gross error detection system using machine learning-based anomaly detection methods.

El-Yaniv, 2018). A variant of one-class SVM for time-series is introduced 
in (Shen et al., 2020) in which a dilated recurrent neural network with 
skip connections is used to capture temporal connections. A one-class 
objective  for  time  series  is  then  obtained  by  using  multiple  hyper-
spheres in a hierarchical clustering process. Oza and Patel (2019) pro-
posed  a  one-class  Convolutional  Neural  Network  (CNN),  in  which  a 
pre-trained  CNN  is  trained  using  pseudo-negative  class  created  from 
zero-centered  Gaussian  noise  in  the  latent  space.  Unlike  other  ap-
proaches, this method allows the use of transfer learning (Weiss et al., 
2016) for AD.

Deep  generative-based  ADMs  use  deep  generative  models  such  as 
GAN to generate artificial anomalies and a discriminator will learn to 
differentiate between an anomaly and a normal instance. A GAN consists 
of a generator and a discriminator network in which these two networks 
are  adversarially  trained  with  the  generator  trained  to  deceive  the 
discriminator, and the discriminator trained to differentiate between the 
input and the output by the generator Ruff et al. (2021). In Perera et al. 
(2019), the authors proposed OCGAN, which exclusively constrains the 
latent space to represent the given class. An adversarial discriminator is 
used in the input space. A GAN-inspired method is proposed in Sabo-
krou et al. (2018), in which two deep networks compete for AD. One 
network  performs  novelty  detection,  while  the  other  enhances  the 
normal samples and distorts the outliers. The method proposed in Pid-
horskyi et al. (2018) followed a probabilistic approach and computed 
the probability that a sample was generated by the inlier distribution. 
This is achieved by linearizing the parameterized manifold capturing the 
underlying inlier distribution and factorizing the probability calculation 
using local coordinates of the manifold tangent space. It should be noted 
that GAN suffers from significant problems relating to training stability 
(Ruff et al., 2021). Zenati et al. (2018) proposed Adversarially Learned 
Anomaly  Detection  (ALAD),  which  used  bi-directional  GAN  to  adver-
sarially  derive  learned  features  for  AD  while  ensuring  GAN  stability 
during training, which leads to significantly improved performance. In 
Akcay et al. (2018), the authors introduced GANomaly, which used a 
conditional  GAN  to  jointly  model  the  generation  of  high-dimensional 
image 
space. 
Encoder-decoder-encoder  subnetworks  allowed  the  mapping  of  the 
input image to its latent representation, and the distance between the 
generated output image and the latent vectors are minimized. Among 
these methods, OCGAN is trained similarly to the original GAN, while 
other methods use different types of GAN such as bi-directional GAN, 
conditional  GAN,  and  encoder-decoder-encoder  subnetworks  (e.g. 
GANomaly) to adversarially derive learned features for AD. It is noted 
that  the  instances  generated  by  using  deep  generative  ADMs  models 
such as GAN are shown to be realistic compared to the real data. With 
the  involvement  of  generated  instances  in  the  adversarial  training 
methods, the deep generative ADMs models might obtain good perfor-
mance on some kinds of datasets. The drawback meanwhile is that these 
models  are  trained  using  an  alternating  optimization  scheme,  which 
usually  does  not  provide  stable  outputs  i.e.  different  runs  may  yield 
different outputs (Ruff et al., 2021).

inference

latent

space

and

the

of

Self-supervised learning-based ADMs use a predefined auxiliary task 
to help the model distinguish between anomalies and normal instances 
without using labelled data (Ruff et al., 2021; Zhang et al., 2022). A wide

range of auxiliary tasks has been proposed in self-supervised learning, 
such  as  colorization,  rotation,  cropping,  or  masked  word  prediction. 
Recent studies have also demonstrated that the representations learned 
from self-supervised tasks can improve AD performance, provided that 
the anomaly score and the auxiliary task are chosen correctly (Hojjati 
et  al.,  2022).  There  are  two  types  of  self-supervised  learning  for  AD: 
self-predictive  methods  and  contrastive  methods.  In  self-predictive 
methods,  a  transformation  is  applied  to  the  input  sample  and  the 
model  either  predicts  the  applied  transformation  or  reconstructs  the 
original  input.  An  example  of  self-predictive  methods  is  CutPaste  (Li 
et al., 2021), which notes that geometric transformations such as rota-
tion and translation are effective in learning semantic concepts but not 
regularity. In CutPaste, small random rectangular regions are cut and 
pasted at another location. A deep network is then trained to distinguish 
normal images from these images. Another example is the method in 
Zhang et al., (2022) which used an auxiliary classification task in which 
normal  examples  are  combined  with  instances  sampled  from  several 
distributions, such as Gaussian and Poisson, for the method to learn the 
normal  data  features.  In  contrastive  methods,  the  objective  of  the 
auxiliary  task  is  to  emphasize  the  contrast  between  “positive”  and 
”negative” samples to make the models learn more effectively. In Tack 
et al. (2020), the authors proposed Contrasting Shifted instances (CSI), 
which seeks to contrast a given example not only with other instances 
but  also  distributionally  shifted  augmentations  of  itself.  It  should  be 
noted  that  despite  many  successes  in  multiple  areas,  until  recently 
self-supervised learning AD has been mostly applied to image data and 
other  types  of  data  in  which  the  auxiliary  task  can  be  easily  defined 
(Hojjati et al., 2022), which might not be the case for many domains. 
Self-supervised ADMs have a significant advantage in which the pretext 
tasks which these methods use do not require ground truth labels when 
training the detection model. This makes them suitable for a wider range 
of datasets where obtaining ground truth information can be costly or 
unavailable  (Ruff  et  al.,  2021).  On  the  other  hand,  the  appropriate 
pretext task needs to be carefully chosen to obtain a good performance. 
For example, Hojjati et al. (2022) suggested that some methods based on 
pretext  tasks  like  geometric  transformations  and  contrastive  methods 
work  well  for  detecting  semantic  anomalies,  whereas  other  methods 
based  on  pixel-level  transformations  are  more  appropriate  for  defect 
detection. Since it is difficult to define the auxiliary task for GED, in this 
paper we do not include self-supervised ADMs in our experiments.

3. Experimental studies

Fig. 1 shows how a ML-based AD model for GED works. Measure-
ment data for training are first processed, for example, missing values 
are removed, or some measurements are transformed and normalized 
before becoming the training data. A ML-based ADM is then trained on 
the training data to generate a detection model. Among ML paradigms 
with  different  settings, supervised  and  unsupervised  ML are  the  most 
popular  ones.  In  supervised  learning,  we  have  a  labelled  dataset  D 
including N observations (x, yx),  where x = (x1, x2, …, xD) is a  feature 
vector that belongs to the input domain, and yx  is the class label of x 
which belongs to the target domain. The relationship between x and yx 
can be described by an unknown function f  i.e., yx = f(x). Supervised

---

<!-- PAGE 7 -->

D. Dobos et al.

Table 1 
The main approaches in anomaly detection using machine learning and deep 
learning.

Approach

References

Deep Learning (DL) 
based, or Machine 
Learning (ML) 
based

ML

Reconstruction- 
based models

One-class 
classification models

Density estimation 
and probability 
models

Proximity-based 
models

DL

Reconstruction- 
based models

One-class 
classification models

Deep generative 
models

Self-supervised 
models

Autoencoders (Ruff et al., 2018), 
PCA (Shyu et al., 2003), SOD ( 
Kriegel et al., 2009) 
One-class SVM (Wang et al., 2007), 
SVDD (Tax and Duin, 2004), 
Elliptic Envelope (Hardin and 
Rocke, 2004) 
GMM (Amruthnath and Gupta, 
2018), Kernel density estimator ( 
Kim and Scott, 2012), Histogram 
estimator (Ruff et al., 2021), ECOD 
(Li et al., 2022), COPOD (Li et al., 
2020), LODA (Pevny, 2016), HBOS 
(Goldstein and Dengel, 2012) 
Isolation Forest (Liu et al., 2009), 
LOF (Breunig et al., 2000), ( 
Angiulli and Pizzuti, 2002), ABOD ( 
Kriegel et al., 2008), (Almardeny 
et al., 2020), COF (Tang et al., 
2002), KNN (Ruff et al., 2021), 
LMDD (Arning et al., 1996), ROD ( 
Almardeny et al., 2020) 
Denoising autoencoders (Zhou and 
Paffenroth, 2017), Variational 
autoencoders (VAE) (Ruff et al., 
2021), Robust autoencoder ( 
Chalapathy et al., 2017), 
L2-normalized deep autoencoder ( 
Aytekin et al., 2018), 
Memory-augmented deep 
autoencoder (Gong et al., 2019), 
Collaborative deep autoencoder ( 
Liu et al., 2021), Adversarial 
Autoencoder (Principi et al., 2017), 
RNN-based autoencoder (Lu et al., 
2017), SO-GAAL (Liu et al., 2020) 
Hybrid DBN-1SVM (Erfani et al., 
2016), Deep SVDD (Ruff et al., 
2018), RNN-based OCSVM (Shen 
et al., 2020), One-class CNN (Oza 
and Patel, 2019), Robust Deep PCA 
(Chalapathy et al., 2017) 
OCGAN (Perera et al., 2019), ( 
Sabokrou et al., 2018), (Pidhorskyi 
et al., 2018), ALAD (Zenati et al., 
2018), GANomaly (Akcay et al., 
2018) 
CSI (Tack et al., 2020), (Zhang 
et al., 2022), CutPaste (Li et al., 
2021)

ML algorithms aim to propose an approximation (also called hypothesis) 
g for the function f. On that basis, we apply g to predict the class label of 
unseen  samples.  On  the  other  hand,  the  class  label  yx  is  not  given  in 
unsupervised  learning  so  the  learning  algorithm  focuses  on  exploring 
hidden knowledge and patterns of the data from N feature vectors only. 
For the GED problem, when the GE information of measurement data is 
given,  we  can  train  a  supervised  ML  algorithm  on  the  training  data. 
Several  methods  mentioned  in  Section  2  like  the  Bayesian  approach 
(Yuan et al., 2015; Dobos et al., 2021) and Neural Network (Reddy and 
Mavrovouniotis, 1998) used this ML paradigm to train a GED system. 
However, to our knowledge and experience, the requirement concerning 
available GE information is hard to fulfil in real-life applications because 
of an expensive checking inspection on the historical measurement data. 
The setting of unsupervised ML meanwhile seems to be more realistic 
and feasible for the problem of GED. The details of each component and 
process of the proposed model in Fig. 1 are given as follows:

Data preparation: Due to the heterogeneous origin and setup of data 
acquisition  devices,  real-world  data  may  be  collected  with  either 
redundant, incomplete, or inconsistent information. Applying ML algo-
rithms  to  that  raw  data  may  not  obtain  high-quality  results  as  they 
would  fail  to  identify  patterns  effectively.  Therefore,  collected  mea-
surement data may need to be prepared before it can be used as training 
data for an ADM. Data preparation is the process of sorting and filtering 
the raw data to remove unnecessary and inaccurate data to make it in a 
suitable form for further analysis and processing. There is no unique set 
of tasks in the data preparation process, however, the process for GED 
systems typically involves several main tasks including (i) data struc-
turing:  the  data  is  modelled  and  organized  to  meet  the  analytics  re-
quirements (ii) data cleansing: missing and inconsistent information on 
the data is imputed and resolved (iii) data selection: a subset of redun-
dant readings was selected (iv) data transformation: the data is trans-
formed into a unified and usable format.

Data preparation  was  found  in  several  existing  studies  concerning 
the GED problem including the data transformation in the PCA test of 
Tong and Crowe (1995) and data selection and transformation in the 
PCA and Neural Network-based method of Reddy and Mavrovouniotis 
(1998). PCA serves as the foundation for multivariate data analysis using 
projection methods. It is frequently used to obtain lower-dimensional 
data  while  retaining  most  of  the  data’s  variation  by  projecting  each 
data point onto only the first few principal components. PCA is impor-
tant in terms of representing multivariate data in a smaller set of vari-
ables which can improve the observation of trends, clusters, and outliers 
in the data. The measurement selection procedure in redundant readings 
was also mentioned in Reddy and Mavrovouniotis (1998) in which 44 
variables  were  selected  among  65  variables  of  readings.  The  selected 
variables  were  then  transformed  by  three  sequential  steps:  replacing 
exhibited  strong  linear  correlation  by  their  first  principal  component 
score, mean-centering, and scaling into a specific range.

In this study, we use PCA and Random Projection on measurement 
data for the data transformation. Like PCA, Random Projection (John-
son and Lindenstrauss, 1984; Nguyen et al., 2019) linear transformation 
in which the pairwise distance between pairs of points can be preserved 
with a specific probability and distortion level ε  before and after con-
ducting  a  projection.  Random  projections  are  useful  in  dimension 
reduction if the dimension of the projected data is chosen to be lower 
than that of the original data. Random projections are simply obtained 
by  using  a  p × q  random  matrix  R = {rij} where  p  and  q  are  the  di-
mensions of the original data and projected data, respectively) and the 
{rij} are  random  variables  such  that  E(rij) = 0, Var(rij) = 1.  Several 
forms of {rij} are given by Nguyen et al. (2019):

√

• Plus-minus-one  or  Bernoulli  random  projection:  R = 1/

̅̅̅
{rij}
q
where rij  is randomly chosen from {(cid:0) 1, 1} such that Pr(rij = 1) =
Pr(rij = (cid:0) 1) = 1/2.

• Achlioptas random projection: R = 1/
{ (cid:0)
, 0,
from 
) = 1/6 and Pr(rij =
) = Pr(rij = (cid:0)
̅̅̅
√
• Normal  random  projection:  R = 1/
{rij} where  rij  is  distributed 
q
according to N (0, 1) distribution.

̅̅̅
√
{rij} where rij  is randomly 
q
√
̅̅̅
}
3
such 
that 
) = 2/3.

chosen 
Pr(rij =

̅̅̅
3

̅̅̅
3

̅̅̅
3

̅̅̅
3

√

√

√

√

Training data: The training data is the output of data preparation in 
a  well-prepared  instance  to  train  a  detection  model.  In  the  model  in 
Fig. 1, the training dataset is fed to an ADM to teach it how to detect the 
presence of GEs. In this study, we generated training data on 16 systems 
collected from the literature (please find these systems’ information in 
Fig.  S5-S20  in  the  Supplement  Material).  Our  study  covered  a  large 
range of systems, starting from only 3 streams up to 50 streams. All the 
selected systems were introduced in the benchmark paper from the GED 
problem (do Valle et al., 2018). Table S.9. in the Supplement Material 
shows  the  number  of  streams  of  the  benchmark  scenarios,  and  the 
characteristics  of  the  streams  (parallel  stream,  recycled  stream,  or

---

<!-- PAGE 8 -->

D. Dobos et al.

Table 2 
Anomaly detection models used in the experiments and their hyperparameter 
settings.

Model name

Library

Hyper-parameters

Isolation Forest

(denoted by iForest)

Local Outlier Factor 
(denoted by LOF)

One-class SVM

(denoted by OCSVM)

Elliptic Envelope

KNN 
ECOD 
COPOD 
ABOD 
ROD 
LODA

Autoencoder

Scikit- 
learn 
Scikit- 
learn 
Scikit- 
learn 
Scikit- 
learn 
PyOD 
PyOD 
PyOD 
PyOD 
PyOD 
PyOD

PyOD

VAE

PyOD

SO-GAAL

PyOD

Deep SVDD

PyOD

PCA 
LMDD 
COF 
HBOS 
SOD

PyOD 
PyOD 
PyOD 
PyOD 
PyOD

Number of trees: 500.

Number of neighbours: 5.

RBF kernel. Nu: 0.5.

Proportion of outliers in the dataset: 0.1.

Number of neighbours: 5. 
Proportion of outliers in the dataset: 0.1. 
Proportion of outliers in the dataset: 0.1. 
Number of neighbours: 5. 
Proportion of outliers in the dataset: 0.1. 
Number of histogram bins: 10. Number of 
random cuts: 100. 
Number of hidden neurons per layer: ( 
Krizhevsky et al., 2012; Congli et al., 2006;  
Congli et al., 2006; Krizhevsky et al., 2012). 
Activation function: ReLU. Number of 
epochs: 100. Optimiser: Adam. 
Number of neurons in encoder: [128], ( 
Krizhevsky et al., 2012; Congli et al., 2006). 
Number of neurons in decoder: (Congli et al., 
2006; Krizhevsky et al., 2012),[128]. 
Number of epochs: 100. Optimiser: Adam. 
Discriminator learning rate: 0.01. Generator 
learning rate: 0.0001. Stop epoch: 20. 
Optimiser: SGD. 
Number of neurons per hidden layer: ( 
Krizhevsky et al., 2012; Congli et al., 2006). 
Activation function: ReLU. Number of 
epochs: 100. Optimiser: Adam. 
Proportion of outliers in the dataset: 0.1. 
Number of iterations: 50. 
Number of neighbours: 20. 
Number of bins: 10. 
Number of neighbours: 20.

measurement) that can be used as a reference when selecting the right 
datasets for the experiments. In these systems, the true values of mea-
surements  and  the  variances  of  random  errors  associated  with  all 
streams  were given.  First,  the  random  error  was  generated under the 
assumption of a normal distribution with zero mean and given variance. 
The  generated  random  errors  for  all  streams  were  added  to  the  true 
measurements to create the base case data i.e., no-GEs data. Then GEs 
were generated for all streams and added to those base cases. In this 
work, each GE was generated under a uniform distribution between (cid:0)
25% to +25% of the associated measurement value. The training data 
for  a  system  of  m  streams  contains  1000  samples  with  non-GE,  10 
samples with GE on the mth  stream. Hence, the training data includes m 
∗10 + 1000  samples  x = (x1, x2, …, xD).  The  ground  truth  of  GE  pre-
sentation is not required for the training since we experiment on unsu-
pervised  ADMs. The  details  of  the  systems  in  the  experiments  can  be 
found in the Supplemental Material.

ADM and Detection Model: To train ADMs effectively, it is neces-
sary to have properly initialized hyper-parameters. Each method has a 
different set of hyper-parameters that normally affect its performance. In 
DL-based methods, the number of neurons in each layer and the number 
of layers are two important hyper-parameters to specify the architecture 
of the DL system. The optimiser which would find the optimal weights of 
neurons  in  the  network  can  yield  very  different  detection  results  ac-
cording to different choices, although recent optimisers such as Adam 
have improved the optimisation process considerably. The learning rate 
of  the  optimiser  is  also  an  important  hyper-parameter  since  small 
learning rates might make the computational time increase while large 
learning rates might make the model oscillate. Finally, the number of 
epochs, which is the number of times a DL-based method passes through

the dataset during training, needs to be determined carefully to reduce 
underfitting or overfitting situations during the training. Meanwhile, the 
parameters of ML-based methods are usually approach-dependent. For 
example,  the  proximity  approach  such  as  LOF  and  KNN  requires  the 
number  of  neighbours  from  which  the  anomalies  can  be  determined. 
Tree-based methods like Isolation Forest require a number of trees from 
which  to  create  an  ensemble  of  trees  for  collaborated  detection.  The 
density-based methods like LODA require the number of histogram bins 
and the number of random cuts to determine the density of the training 
data.

In  the  experiments,  we  used  19  ML  or  DL-based  ADMs  from  4 
different  categories  of  ADMs  (please  see  Table  1)  to  ensure  that  the 
selected methods cover all approaches to handle anomalous instances. 
The selected methods have been introduced recently or are state-of-the- 
art models for AD (Chandola et al., 2009) and have not yet been applied 
to the problem of GED. Four ML-based methods namely Isolation Forest 
(Liu  et  al.,  2009),  LOF  (Breunig  et  al.,  2000),  One-class  SVM  (Wang 
et  al.,  2007),  and  Elliptic  Envelope  (Hardin  and  Rocke,  2004)  are 
implemented by using the Scikit-learn library (Pedregosa, 2011), while 
the  remaining  methods  are  implemented  by  using  the  PyOD  library 
(Zhao  et  al.,  2019)  in  which  three  models,  VAE  (Ruff  et  al.,  2021), 
SO-GAAL  (Liu  et  al.,  2020),  and  Deep  SVDD  (Ruff  et  al.,  2018)  are 
DL-based  while  the  remaining  are  ML-based  methods.  Among  the 
methods  implemented  in  the  Scikit-learn  library,  two  are  one-class 
classification models (One-class SVM and Elliptic Envelope) while the 
other  two  are  proximity-based  methods  (Isolation  Forest  and  LOF). 
Meanwhile, among the methods implemented in the PyOD library, five 
methods are proximity-based (ABOD (Kriegel et al., 2008), COF (Tang 
et al., 2002), KNN (Ruff et al., 2021), LMDD (Arning et al., 1996), ROD 
(Almardeny  et  al.,  2020)),  four  methods  are  density  estimation  and 
probability-based  (ECOD  (Li  et  al.,  2022),  COPOD  (Li  et  al.,  2020), 
LODA  (Pevny,  2016),  HBOS  (Goldstein  and  Dengel,  2012)),  five 
methods are reconstruction-based (Autoencoder (Ruff et al., 2018), VAE 
(Ruff et al., 2021), PCA (Shyu et al., 2003), SOD (Kriegel et al., 2009), 
SO-GAAL (Liu et al., 2020)), and one method is one-class classification 
method (Deep SVDD (Ruff et al., 2018)).

In the experiment, we used the values of the hyperparameters pro-
vided by the authors of the original papers or ML/DL libraries, which in 
our opinion can give a good basis for comparison for two reasons. First, 
practitioners may face challenges to use some models arising from areas 
in  which  they  are  not  experts  because  of  the  requirements  on  the 
knowledge and experience for the tuning parameter procedure. While it 
may  be  possible  through  tuning  to  achieve  better  performances  on 
specific datasets, we aim to demonstrate that competitive results to the 
benchmark algorithms (statistical tests) can be obtained with the pre- 
defined hyperparameters, obviating the need for an additional tuning 
overhead  for  each  application.  By  using  the  default  or  suggested 
hyperparameters’ value for the models, we can provide a more achiev-
able result that would fit most applications. Besides, although tuning the 
hyperparameters  of  experimental  methods  can  improve  GE  detection 
results, it normally would take longer if we would try to showcase the 
methods  with  different  hyperparameters,  especially  for  DL-based 
models.  The detailed  hyper-parameter  settings  of  each  method  in  the 
experiment are given in Table 2.

Testing process: In the model in Fig. 1, a test sample is first passed 
through the data preparation process. All preparation steps applied to 
measurement data for training once again will be applied to each test 
sample in the same order. The data preparation step outputs the suitable 
format to input to the detection model. In this study, test samples were 
also generated on 16 systems to study the performance of ADMs. We 
generated  two  test  datasets  for  each  system  in  which  each  GE  was 
generated under a uniform distribution between (cid:0) 5% and +5% of the 
associated measurement value for the first one, and between (cid:0) 10% and 
+10%  of  the  associated  measurement  value  for  the  second  one.  It  is 
recognised that the first test dataset is more challenging than the second 
one for the GED task because of the smaller magnitudes of GEs. The data

---

<!-- PAGE 9 -->

D. Dobos et al.

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

D
D
V
S
p
e
e
D

L
A
A
G
O
S

-

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

e
p
o
l
e
v
n
e

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

4
8
2
0

.

2
8
1
0

.

3
1
1
0

.

6
8
1
0

.

9
3
1
0

.

5
2
1
0

.

6
2
1
0

.

9
1
1
0

.

5
9
1
0

.

0
0
1
0

.

3
5
1
0

.

0
1
1
0

.

5
7
0
0

.

3
8
1
0

.

2
7
1
0

.

3
3
0
0

.

3
4
1
0

.

2
6
4
0

.

3
9
3
0

.

6
0
4
0

.

5
9
3
0

.

3
0
3
0

.

2
1
2
0

.

3
3
2
0

.

9
1
2
0

.

3
2
2
0

.

9
8
2
0

.

1
1
2
0

.

3
9
2
0

.

3
8
1
0

.

6
1
2
0

.

5
6
1
0

.

7
1
2
0

.

6
7
2
0

.

7
8
2
0

.

1
7
1
0

.

0
5
2
0

.

2
7
1
0

.

2
3
1
0

.

1
6
1
0

.

7
8
2
0

.

2
9
2
0

.

4
7
2
0

.

0
0
1
0

.

3
5
2
0

.

5
1
1
0

.

9
7
0
0

.

5
8
1
0

.

5
9
1
0

.

1
9
0
0

.

0
9
1
0

.

1
5
4
0

.

2
9
3
0

.

6
5
1
0

.

6
0
4
0

.

3
7
4
0

.

6
0
4
0

.

7
2
3
0

.

7
6
4
0

.

7
7
2
0

.

2
6
3
0

.

3
4
2
0

.

7
1
3
0

.

5
7
2
0

.

7
9
3
0

.

3
6
1
0

.

4
3
3
0

.

0
4
3
0

.

8
5
4
0

.

7
9
4
0

.

8
7
7
0

.

1
6
5
0

.

2
5
3
0

.

6
0
2
0

.

3
1
3
0

.

1
2
2
0

.

6
1
2
0

.

0
1
2
0

.

7
8
1
0

.

5
0
6
0

.

5
6
1
0

.

3
8
0
0

.

0
7
0
0

.

0
2
0
0

.

9
0
3
0

.

9
8
2
0

.

3
6
1
0

.

2
5
1
0

.

9
5
1
0

.

5
4
1
0

.

4
0
2
0

.

6
6
1
0

.

6
6
1
0

.

5
5
1
0

.

9
9
0
0

.

5
3
1
0

.

8
2
2
0

.

5
0
2
0

.

7
3
1
0

.

2
1
2
0

.

7
4
1
0

.

3
7
1
0

.

7
0
4
0

.

2
9
2
0

.

7
7
0
0

.

3
4
1
0

.

1
1
1
0

.

4
9
1
0

.

1
9
0
0

.

3
8
0
0

.

7
7
0
0

.

7
9
1
0

.

7
7
0
0

.

7
7
0
0

.

8
5
1
0

.

0
4
0
0

.

4
3
0
0

.

0
2
0
0

.

0
3
1
0

.

2
7
4
0

.

1
2
5
0

.

4
8
7
0

.

9
0
6
0

.

7
3
3
0

.

6
0
2
0

.

3
0
3
0

.

3
4
2
0

.

6
2
2
0

.

8
2
2
0

.

4
8
1
0

.

3
9
5
0

.

9
5
1
0

.

5
8
0
0

.

1
7
0
0

.

0
2
0
0

.

5
1
3
0

.

4
5
4
0

.

8
8
4
0

.

6
4
7
0

.

6
8
5
0

.

9
0
3
0

.

6
0
2
0

.

2
9
2
0

.

9
1
2
0

.

9
0
2
0

.

2
0
2
0

.

9
6
1
0

.

5
2
5
0

.

9
5
1
0

.

0
8
0
0

.

8
6
0
0

.

0
2
0
0

.

6
9
2
0

.

4
9
3
0

.

1
6
3
0

.

6
4
2
0

.

6
7
4
0

.

9
8
1
0

.

4
0
2
0

.

8
6
1
0

.

5
9
1
0

.

1
7
1
0

.

6
4
1
0

.

6
8
1
0

.

7
7
1
0

.

1
7
1
0

.

1
5
1
0

.

8
4
1
0

.

4
3
1
0

.

0
2
2
0

.

1
1
3
0

.

3
1
2
0

.

0
6
1
0

.

2
2
2
0

.

5
9
1
0

.

9
9
1
0

.

7
9
1
0

.

3
6
1
0

.

6
6
1
0

.

7
3
1
0

.

2
5
1
0

.

8
5
1
0

.

8
4
1
0

.

9
4
1
0

.

8
9
0
0

.

9
3
1
0

.

5
7
1
0

.

3
6
4
0

.

5
3
5
0

.

5
0
5
0

.

0
2
6
0

.

8
4
3
0

.

2
1
2
0

.

7
3
3
0

.

1
0
2
0

.

3
9
1
0

.

8
3
3
0

.

9
9
1
0

.

6
0
6
0

.

5
4
1
0

.

5
0
1
0

.

3
6
0
0

.

1
3
0
0

.

6
0
3
0

.

0
6
3
0

.

5
1
2
0

.

0
2
1
0

.

1
1
2
0

.

7
0
2
0

.

8
0
2
0

.

9
8
1
0

.

0
8
1
0

.

3
7
1
0

.

3
2
1
0

.

6
6
1
0

.

7
5
1
0

.

2
5
1
0

.

9
1
1
0

.

0
4
1
0

.

1
5
1
0

.

9
7
1
0

.

3
2
3
0

.

4
2
2
0

.

2
6
1
0

.

5
1
2
0

.

1
1
2
0

.

6
0
2
0

.

0
9
1
0

.

7
8
1
0

.

2
6
1
0

.

2
5
1
0

.

3
7
1
0

.

3
7
1
0

.

2
5
1
0

.

1
5
1
0

.

7
5
1
0

.

6
6
1
0

.

8
8
1
0

.

7
9
4
0

.

1
6
5
0

.

7
1
5
0

.

7
3
6
0

.

6
7
3
0

.

0
1
2
0

.

1
8
3
0

.

2
3
2
0

.

4
7
1
0

.

4
4
3
0

.

7
1
2
0

.

9
6
5
0

.

8
7
1
0

.

1
9
2
0

.

4
6
1
0

.

7
7
0
0

.

9
3
3
0

.

1
9
4
0

.

2
7
5
0

.

4
0
8
0

.

6
4
6
0

.

8
6
3
0

.

9
0
2
0

.

7
5
3
0

.

6
4
2
0

.

5
5
2
0

.

1
5
3
0

.

4
8
1
0

.

5
3
6
0

.

7
6
1
0

.

6
5
2
0

.

2
8
0
0

.

3
3
0
0

.

4
5
3
0

.

7
8
6
0

.

8
8
7
0

.

6
5
7
0

.

8
3
8
0

.

9
2
7
0

.

4
1
5
0

.

3
8
6
0

.

7
1
9
0

.

3
2
9
0

.

5
8
6
0

.

3
2
9
0

.

6
8
7
0

.

8
7
5
0

.

7
4
9
0

.

1
9
6
0

.

0
8
9
0

.

7
7
7
.
0

4
5
4
0

.

7
2
5
0

.

3
5
5
0

.

1
3
6
0

.

7
5
3
0

.

5
0
2
0

.

8
5
3
0

.

1
1
2
0

.

6
9
1
0

.

4
5
3
0

.

4
7
1
0

.

3
7
5
0

.

3
9
0
0

.

6
6
0
0

.

2
5
0
0

.

2
3
0
0

.

2
0
3
0

.

9
9
4
0

.

0
3
4
0

.

1
2
4
0

.

5
7
4
0

.

7
0
3
0

.

3
1
2
0

.

3
4
2
0

.

9
5
2
0

.

4
1
2
0

.

8
4
2
0

.

9
9
1
0

.

5
6
2
0

.

1
8
1
0

.

8
2
3
0

.

8
4
2
0

.

5
5
3
0

.

5
0
3
0

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

.
s
E
G

f
o
%
5
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A

l
a
t
n
e
m

i
r
e
p
x
e

9
1

e
h
t

f
o

y
c
a
r
u
c
c
A
e
h
T

3

e
l
b
a
T

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

D
D
V
S
p
e
e
D

L
A
A
G
O
S

-

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

e
p
o
l
e
v
n
e

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

7
0
3
0

.

1
1
2
0

.

9
0
1
0

.

3
9
1
0

.

2
7
1
0

.

3
4
1
0

.

5
3
1
0

.

0
5
1
0

.

6
5
1
0

.

8
0
1
0

.

1
2
1
0

.

8
2
1
0

.

5
3
1
0

.

5
7
0
0

.

9
1
2
0

.

7
3
0
0

.

0
5
1
0

.

9
0
8
0

.

0
4
5
0

.

5
0
5
0

.

9
7
4
0

.

1
1
4
0

.

9
3
2
0

.

2
7
2
0

.

3
9
2
0

.

5
0
3
0

.

0
7
4
0

.

6
1
3
0

.

4
6
3
0

.

5
4
2
0

.

4
6
2
0

.

0
8
2
0

.

8
0
3
0

.

1
8
3
0

.

8
9
2
0

.

0
8
1
0

.

2
5
1
0

.

0
7
1
0

.

7
4
1
0

.

6
8
1
0

.

8
8
1
0

.

6
6
2
0

.

3
7
2
0

.

3
0
1
0

.

2
4
1
0

.

5
9
0
0

.

9
2
1
0

.

7
7
0
0

.

1
7
1
0

.

9
4
0
0

.

4
6
1
0

.

6
7
4
0

.

5
7
4
0

.

4
1
3
0

.

5
8
4
0

.

0
5
4
0

.

2
7
3
0

.

5
6
3
0

.

3
4
3
0

.

8
7
1
0

.

7
9
2
0

.

9
1
2
0

.

3
6
3
0

.

6
6
1
0

.

3
6
2
0

.

5
8
2
0

.

5
0
4
0

.

1
4
3
0

.

1
2
8
0

.

7
9
8
0

.

8
9
9
0

.

7
2
9
0

.

3
6
7
0

.

8
4
2
0

.

3
6
5
0

.

2
9
5
0

.

5
0
5
0

.

3
7
7
0

.

3
6
5
0

.

6
5
9
0

.

7
7
2
0

.

4
5
7
0

.

4
4
3
0

.

0
2
0
0

.

5
2
6
0

.

3
3
5
0

.

2
7
3
0

.

9
5
4
0

.

5
3
2
0

.

6
1
2
0

.

6
0
2
0

.

8
1
2
0

.

4
8
1
0

.

5
8
1
0

.

4
4
1
0

.

8
9
1
0

.

4
4
6
0

.

1
9
1
0

.

3
3
3
0

.

8
5
2
0

.

2
2
2
0

.

7
8
2
0

.

5
0
5
0

.

4
9
2
0

.

6
6
1
0

.

3
4
1
0

.

1
1
1
0

.

1
0
2
0

.

2
2
2
0

.

3
8
0
0

.

7
7
0
0

.

3
7
1
0

.

7
7
0
0

.

0
2
3
0

.

7
9
1
0

.

0
4
0
0

.

4
3
0
0

.

0
2
0
0

.

6
6
1
0

.

0
3
8
0

.

6
9
8
0

.

8
9
9
0

.

0
4
9
0

.

6
5
7
0

.

9
5
2
0

.

6
6
5
0

.

6
2
6
0

.

0
2
5
0

.

7
8
7
0

.

0
5
5
0

.

9
5
9
0

.

3
7
2
0

.

8
5
7
0

.

7
4
3
0

.

0
2
0
0

.

0
3
6
0

.

5
0
8
0

.

6
8
8
0

.

8
9
9
0

.

0
3
9
0

.

6
2
7
0

.

8
4
2
0

.

0
6
5
0

.

1
8
5
0

.

9
9
4
0

.

7
6
7
0

.

3
1
5
0

.

9
4
9
0

.

0
7
2
0

.

3
5
7
0

.

6
3
3
0

.

0
2
0
0

.

5
1
6
0

.

0
5
6
0

.

0
0
3
0

.

0
9
2
0

.

7
8
8
0

.

6
9
3
0

.

7
5
2
0

.

4
1
3
0

.

2
5
4
0

.

3
6
2
0

.

3
0
5
0

.

6
8
2
0

.

8
6
3
0

.

3
6
2
0

.

8
3
5
0

.

1
4
2
0

.

8
2
1
0

.

4
8
3
0

.

1
2
3
0

.

5
9
1
0

.

3
7
1
0

.

8
8
1
0

.

7
8
1
0

.

8
0
2
0

.

0
0
2
0

.

2
5
1
0

.

3
7
1
0

.

8
5
1
0

.

6
4
1
0

.

9
5
1
0

.

4
4
1
0

.

5
3
1
0

.

9
0
1
0

.

3
4
1
0

.

4
7
1
0

.

7
4
8
0

.

5
4
8
0

.

7
3
7
0

.

0
8
8
0

.

3
1
6
0

.

5
5
2
0

.

3
3
5
0

.

6
9
3
0

.

7
7
3
0

.

5
9
5
0

.

4
5
3
0

.

8
8
7
0

.

3
1
2
0

.

3
0
3
0

.

7
5
1
0

.

7
5
0
0

.

7
9
4
0

.

4
4
3
0

.

9
9
1
0

.

7
1
1
0

.

2
9
1
0

.

5
8
1
0

.

3
1
2
0

.

9
6
1
0

.

0
5
1
0

.

1
5
1
0

.

9
1
1
0

.

9
2
1
0

.

5
4
1
0

.

8
2
1
0

.

9
0
1
0

.

0
2
1
0

.

4
5
1
0

.

4
6
1
0

.

3
2
3
0

.

1
2
2
0

.

5
6
1
0

.

3
1
2
0

.

7
9
1
0

.

2
1
2
0

.

7
7
1
0

.

2
7
1
0

.

2
6
1
0

.

6
5
1
0

.

0
5
1
0

.

4
6
1
0

.

8
4
1
0

.

8
4
1
0

.

1
5
1
0

.

2
7
1
0

.

3
8
1
0

.

7
6
8
0

.

8
7
8
0

.

5
7
7
0

.

7
0
9
0

.

8
8
6
0

.

6
4
2
0

.

9
6
5
0

.

6
4
4
0

.

0
6
3
0

.

9
8
6
0

.

6
6
3
0

.

7
6
7
0

.

0
8
2
0

.

4
3
6
0

.

6
0
4
0

.

8
7
2
0

.

2
7
5
0

.

1
6
8
0

.

5
8
8
0

.

7
9
9
0

.

6
1
9
0

.

8
3
7
0

.

8
5
2
0

.

9
6
5
0

.

8
3
6
0

.

4
1
5
0

.

5
6
7
0

.

8
5
5
0

.

0
2
9
0

.

9
7
2
0

.

2
6
7
0

.

6
6
3
0

.

9
3
0
0

.

9
2
6
0

.

9
4
8
0

.

2
0
9
0

.

5
4
8
0

.

6
2
9
0

.

8
8
8
0

.

3
7
5
0

.

0
6
7
0

.

7
1
9
0

.

3
2
9
0

.

1
7
8
0

.

3
2
9
0

.

2
8
8
0

.

8
5
6
0

.

2
5
9
0

.

3
1
8
0

.

0
8
9
0

.

4
5
8
0

.

1
9
7
0

.

7
4
8
0

.

9
7
7
0

.

0
8
8
0

.

0
7
5
0

.

2
3
2
0

.

0
5
5
0

.

8
9
3
0

.

8
8
3
0

.

1
4
7
0

.

3
0
3
0

.

2
0
8
0

.

5
9
0
0

.

7
6
0
0

.

5
5
0
0

.

7
3
0
0

.

1
7
4
0

.

6
6
8
0

.

4
1
8
0

.

0
7
6
0

.

7
8
8
0

.

8
2
6
0

.

5
4
2
0

.

5
6
3
0

.

4
2
5
0

.

9
4
3
0

.

6
5
4
0

.

2
7
3
0

.

9
5
4
0

.

6
6
2
0

.

2
8
4
0

.

8
6
3
0

.

5
2
5
0

.

7
1
5
0

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

.
s
E
G

f
o
%
0
1
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A

l
a
t
n
e
m

i
r
e
p
x
e

9
1

e
h
t

f
o

y
c
a
r
u
c
c
A
e
h
T

4

e
l
b
a
T

---

<!-- PAGE 10 -->

D. Dobos et al.

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

D
D
V
S
p
e
e
D

L
A
A
G
O
S

-

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

e
p
o
l
e
v
n
E

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

6
5
0
0

.

7
4
0
0

.

9
3
0
0

.

2
5
0
0

.

1
3
0
0

.

1
0
0
0

.

9
3
0
0

.

9
3
0
0

.

8
2
1
0

.

1
3
0
0

.

3
8
0
0

.

6
3
0
0

.

7
1
0
0

.

9
4
1
0

.

3
4
1
0

.

3
1
0
0

.

7
5
0
0

.

1
1
3
0

.

9
0
3
0

.

1
6
3
0

.

4
0
3
0

.

7
2
2
0

.

4
1
1
0

.

6
6
1
0

.

7
5
1
0

.

7
6
1
0

.

0
4
2
0

.

1
5
1
0

.

0
4
2
0

.

9
3
1
0

.

7
8
1
0

.

8
3
1
0

.

3
0
2
0

.

3
1
2
0

.

4
6
0
0

.

5
3
0
0

.

7
8
1
0

.

8
3
0
0

.

3
2
0
0

.

4
4
0
0

.

0
2
2
0

.

9
2
2
0

.

4
1
2
0

.

1
3
0
0

.

2
9
1
0

.

1
4
0
0

.

1
2
0
0

.

1
5
1
0

.

7
6
1
0

.

3
7
0
0

.

8
0
1
0

.

6
3
3
0

.

3
1
3
0

.

6
8
0
0

.

5
1
3
0

.

9
3
4
0

.

0
7
3
0

.

1
7
2
0

.

9
4
4
0

.

4
3
2
0

.

8
2
3
0

.

0
9
1
0

.

4
6
2
0

.

1
4
2
0

.

2
8
3
0

.

6
3
1
0

.

4
2
3
0

.

2
9
2
0

.

7
0
3
0

.

3
2
4
0

.

2
6
7
0

.

4
9
4
0

.

8
7
2
0

.

5
0
1
0

.

3
5
2
0

.

5
5
1
0

.

4
5
1
0

.

0
5
1
0

.

2
2
1
0

.

5
7
5
0

.

8
1
1
0

.

5
4
0
0

.

7
3
0
0

.

0
0
0
0

.

9
4
2
0

.

3
8
0
0

.

6
3
0
0

.

1
9
0
0

.

4
3
0
0

.

8
4
0
0

.

6
0
1
0

.

6
9
0
0

.

2
0
1
0

.

6
9
0
0

.

7
3
0
0

.

3
7
0
0

.

2
7
1
0

.

6
6
1
0

.

8
0
1
0

.

2
9
1
0

.

4
3
1
0

.

8
9
0
0

.

3
4
2
0

.

0
9
1
0

.

0
0
0
0

.

0
0
0
0

.

0
0
0
0

.

1
9
0
0

.

0
0
0
0

.

0
0
0
0

.

0
0
0
0

.

2
4
1
0

.

0
0
0
0

.

0
0
0
0

.

1
1
1
0

.

0
0
0
0

.

0
0
0
0

.

0
0
0
0

.

9
4
0
0

.

6
2
3
0

.

0
5
4
0

.

7
6
7
0

.

0
5
5
0

.

9
5
2
0

.

7
0
1
0

.

2
4
2
0

.

0
8
1
0

.

5
6
1
0

.

9
6
1
0

.

9
1
1
0

.

1
6
5
0

.

1
1
1
0

.

7
4
0
0

.

8
3
0
0

.

0
0
0
0

.

6
5
2
0

.

3
0
3
0

.

3
1
4
0

.

6
2
7
0

.

4
2
5
0

.

8
2
2
0

.

6
0
1
0

.

9
2
2
0

.

3
5
1
0

.

6
4
1
0

.

1
4
1
0

.

3
0
1
0

.

7
8
4
0

.

1
1
1
0

.

2
4
0
0

.

5
3
0
0

.

0
0
0
0

.

4
3
2
0

.

8
1
2
0

.

0
7
2
0

.

5
8
1
0

.

6
9
3
0

.

7
9
0
0

.

3
0
1
0

.

2
9
0
0

.

8
2
1
0

.

7
0
1
0

.

5
8
0
0

.

5
2
1
0

.

5
1
1
0

.

5
2
1
0

.

8
1
1
0

.

0
2
1
0

.

9
1
1
0

.

0
5
1
0

.

7
9
0
0

.

4
8
0
0

.

1
9
0
0

.

4
9
0
0

.

8
9
0
0

.

8
9
0
0

.

3
2
1
0

.

1
9
0
0

.

1
0
1
0

.

2
7
0
0

.

5
8
0
0

.

9
8
0
0

.

9
9
0
0

.

5
1
1
0

.

7
6
0
0

.

3
2
1
0

.

5
9
0
0

.

4
1
3
0

.

8
6
4
0

.

7
6
4
0

.

4
6
5
0

.

4
7
2
0

.

3
1
1
0

.

7
7
2
0

.

5
3
1
0

.

1
3
1
0

.

9
8
2
0

.

9
3
1
0

.

7
7
5
0

.

6
9
0
0

.

8
6
0
0

.

0
3
0
0

.

2
1
0
0

.

7
4
2
0

.

3
5
1
0

.

5
8
0
0

.

7
4
0
0

.

0
8
0
0

.

9
0
1
0

.

8
0
1
0

.

2
1
1
0

.

8
0
1
0

.

7
0
1
0

.

6
5
0
0

.

9
9
0
0

.

8
8
0
0

.

2
0
1
0

.

3
8
0
0

.

1
1
1
0

.

5
3
1
0

.

9
9
0
0

.

6
1
1
0

.

1
0
1
0

.

5
9
0
0

.

0
9
0
0

.

9
1
1
0

.

6
0
1
0

.

6
1
1
0

.

9
1
1
0

.

6
9
0
0

.

8
8
0
0

.

8
0
1
0

.

7
0
1
0

.

5
0
1
0

.

8
1
1
0

.

9
2
1
0

.

1
5
1
0

.

0
1
1
0

.

3
6
3
0

.

0
0
5
0

.

3
8
4
0

.

3
8
5
0

.

5
0
3
0

.

0
1
1
0

.

6
2
3
0

.

9
6
1
0

.

1
1
1
0

.

6
9
2
0

.

9
5
1
0

.

5
3
5
0

.

3
3
1
0

.

3
6
2
0

.

7
3
1
0

.

9
5
0
0

.

3
8
2
0

.

9
4
3
0

.

1
1
5
0

.

0
9
7
0

.

4
9
5
0

.

5
9
2
0

.

9
0
1
0

.

0
0
3
0

.

4
8
1
0

.

7
9
1
0

.

2
0
3
0

.

9
1
1
0

.

6
0
6
0

.

0
2
1
0

.

6
2
2
0

.

0
5
0
0

.

4
1
0
0

.

8
9
2
0

.

9
3
7
0

.

0
3
8
0

.

3
7
7
0

.

0
8
8
0

.

7
5
7
0

.

4
1
5
0

.

8
9
6
0

.

0
0
0
1

.

0
0
0
1

.

7
9
6
0

.

0
0
0
1

.

7
0
8
0

.

5
8
5
0

.

4
8
9
0

.

0
0
7
0

.

0
0
0
1

.

0
1
8
0

.

7
0
3
0

.

0
6
4
0

.

9
1
5
0

.

8
7
5
0

.

4
8
2
0

.

5
0
1
0

.

1
0
3
0

.

7
4
1
0

.

6
3
1
0

.

6
0
3
0

.

2
1
1
0

.

0
4
5
0

.

9
3
0
0

.

8
2
0
0

.

9
1
0
0

.

3
1
0
0

.

3
4
2
0

.

5
6
3
0

.

5
4
3
0

.

7
7
3
0

.

4
9
3
0

.

7
2
2
0

.

5
1
1
0

.

7
7
1
0

.

0
0
2
0

.

4
5
1
0

.

3
9
1
0

.

7
3
1
0

.

7
0
2
0

.

6
3
1
0

.

4
0
3
0

.

6
2
2
0

.

5
4
3
0

.

4
4
2
0

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

.
s
E
G

f
o
%
5
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A

l
a
t
n
e
m

i
r
e
p
x
e

9
1

e
h
t

f
o

P
O
e
h
T

5

e
l
b
a
T

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

D
D
V
S
p
e
e
D

L
A
A
G
O
S

-

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

e
p
o
l
e
v
n
E

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

3
0
1
0

.

0
9
0
0

.

5
3
0
0

.

7
6
0
0

.

9
6
0
0

.

1
2
0
0

.

9
4
0
0

.

3
7
0
0

.

6
8
0
0

.

9
3
0
0

.

8
4
0
0

.

5
5
0
0

.

1
8
0
0

.

7
3
0
0

.

1
9
1
0

.

8
1
0
0

.

6
6
0
0

.

9
7
7
0

.

9
7
4
0

.

8
6
4
0

.

3
0
4
0

.

0
5
3
0

.

4
4
1
0

.

9
0
2
0

.

9
3
2
0

.

8
5
2
0

.

5
3
4
0

.

5
6
2
0

.

8
1
3
0

.

4
0
2
0

.

7
3
2
0

.

8
5
2
0

.

6
9
2
0

.

4
3
3
0

.

5
7
0
0

.

0
5
0
0

.

2
8
0
0

.

7
3
0
0

.

2
4
0
0

.

0
7
0
0

.

9
0
1
0

.

3
0
2
0

.

3
1
2
0

.

4
3
0
0

.

0
7
0
0

.

0
2
0
0

.

4
7
0
0

.

9
3
0
0

.

1
4
1
0

.

0
3
0
0

.

1
8
0
0

.

4
4
3
0

.

9
9
3
0

.

8
5
2
0

.

0
0
4
0

.

1
9
3
0

.

8
1
3
0

.

5
0
3
0

.

3
9
2
0

.

6
1
1
0

.

5
4
2
0

.

7
5
1
0

.

0
1
3
0

.

7
1
1
0

.

4
3
2
0

.

3
6
2
0

.

8
9
3
0

.

4
8
2
0

.

8
9
7
0

.

0
9
8
0

.

0
0
0
1

.

1
2
9
0

.

9
3
7
0

.

3
5
1
0

.

5
2
5
0

.

1
6
5
0

.

0
7
4
0

.

7
5
7
0

.

0
3
5
0

.

5
5
9
0

.

6
3
2
0

.

4
4
7
0

.

1
2
3
0

.

0
0
0
0

.

0
0
6
0

.

8
0
4
0

.

9
7
2
0

.

7
2
4
0

.

7
2
1
0

.

1
3
1
0

.

6
0
1
0

.

2
5
1
0

.

2
2
1
0

.

7
2
1
0

.

8
8
0
0

.

1
4
1
0

.

3
2
6
0

.

3
5
1
0

.

3
1
3
0

.

1
4
2
0

.

1
1
2
0

.

8
2
2
0

.

7
7
3
0

.

0
9
1
0

.

1
0
1
0

.

0
0
0
0

.

0
0
0
0

.

6
9
0
0

.

5
5
1
0

.

0
0
0
0

.

0
0
0
0

.

7
1
1
0

.

0
0
0
0

.

0
7
2
0

.

5
5
1
0

.

0
0
0
0

.

0
0
0
0

.

0
0
0
0

.

1
9
0
0

.

0
1
8
0

.

9
8
8
0

.

0
0
0
1

.

5
3
9
0

.

2
3
7
0

.

7
6
1
0

.

0
3
5
0

.

9
9
5
0

.

6
8
4
0

.

1
7
7
0

.

5
1
5
0

.

8
5
9
0

.

2
3
2
0

.

8
4
7
0

.

4
2
3
0

.

0
0
0
0

.

6
0
6
0

.

3
7
7
0

.

7
7
8
0

.

0
0
0
1

.

4
2
9
0

.

8
9
6
0

.

5
5
1
0

.

2
2
5
0

.

8
4
5
0

.

3
6
4
0

.

0
5
7
0

.

5
7
4
0

.

6
4
9
0

.

0
3
2
0

.

2
4
7
0

.

3
1
3
0

.

0
0
0
0

.

9
8
5
0

.

5
6
5
0

.

9
9
1
0

.

6
3
2
0

.

5
7
8
0

.

9
2
3
0

.

5
6
1
0

.

4
5
2
0

.

1
1
4
0

.

2
1
2
0

.

8
6
4
0

.

2
3
2
0

.

3
2
3
0

.

2
2
2
0

.

2
2
5
0

.

6
1
2
0

.

3
1
1
0

.

4
3
3
0

.

6
9
0
0

.

1
6
0
0

.

5
0
1
0

.

3
5
0
0

.

6
8
0
0

.

6
0
1
0

.

2
2
1
0

.

6
7
0
0

.

7
0
1
0

.

5
9
0
0

.

6
7
0
0

.

9
8
0
0

.

3
9
0
0

.

0
0
1
0

.

8
7
0
0

.

7
2
1
0

.

2
9
0
0

.

6
2
8
0

.

1
3
8
0

.

9
1
7
0

.

7
6
8
0

.

2
7
5
0

.

2
6
1
0

.

2
9
4
0

.

6
4
3
0

.

2
3
3
0

.

8
6
5
0

.

7
0
3
0

.

5
7
7
0

.

8
6
1
0

.

4
7
2
0

.

7
2
1
0

.

9
3
0
0

.

3
6
4
0

.

6
2
1
0

.

6
6
0
0

.

4
4
0
0

.

8
5
0
0

.

3
8
0
0

.

7
0
1
0

.

6
8
0
0

.

3
7
0
0

.

2
8
0
0

.

2
5
0
0

.

7
5
0
0

.

4
7
0
0

.

4
7
0
0

.

2
7
0
0

.

9
8
0
0

.

8
3
1
0

.

0
8
0
0

.

4
1
1
0

.

8
9
0
0

.

9
9
0
0

.

8
8
0
0

.

1
0
1
0

.

1
1
1
0

.

8
9
0
0

.

1
0
1
0

.

6
9
0
0

.

3
9
0
0

.

2
8
0
0

.

7
9
0
0

.

8
9
0
0

.

5
1
1
0

.

2
2
1
0

.

7
5
1
0

.

4
0
1
0

.

8
5
8
0

.

9
6
8
0

.

2
6
7
0

.

8
9
8
0

.

6
5
6
0

.

3
5
1
0

.

4
3
5
0

.

2
0
4
0

.

4
1
3
0

.

7
6
6
0

.

0
2
3
0

.

0
5
7
0

.

1
4
2
0

.

0
2
6
0

.

7
8
3
0

.

4
6
2
0

.

3
4
5
0

.

9
4
8
0

.

7
7
8
0

.

0
0
0
1

.

0
1
9
0

.

2
1
7
0

.

5
6
1
0

.

4
3
5
0

.

2
1
6
0

.

9
7
4
0

.

8
4
7
0

.

4
2
5
0

.

5
1
9
0

.

9
3
2
0

.

2
5
7
0

.

4
4
3
0

.

0
2
0
0

.

5
0
6
0

.

7
6
9
0

.

6
6
9
0

.

0
7
8
0

.

8
8
9
0

.

5
3
9
0

.

2
8
5
0

.

5
8
7
0

.

0
0
0
1

.

0
0
0
1

.

6
9
8
0

.

0
0
0
1

.

2
1
9
0

.

9
6
6
0

.

8
8
9
0

.

7
2
8
0

.

0
0
0
1

.

9
9
8
0

.

4
5
7
0

.

4
3
8
0

.

3
6
7
0

.

9
6
8
0

.

3
2
5
0

.

6
3
1
0

.

0
1
5
0

.

0
5
3
0

.

4
4
3
0

.

3
2
7
0

.

1
5
2
0

.

8
8
7
0

.

2
4
0
0

.

0
3
0
0

.

2
2
0
0

.

8
1
0
0

.

5
3
4
0

.

8
5
8
0

.

4
9
7
0

.

7
4
6
0

.

6
7
8
0

.

0
9
5
0

.

2
5
1
0

.

9
0
3
0

.

9
8
4
0

.

2
0
3
0

.

8
1
4
0

.

5
2
3
0

.

8
1
4
0

.

6
2
2
0

.

4
6
4
0

.

0
5
3
0

.

9
1
5
0

.

4
8
4
0

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

.
s
E
G

f
o
%
0
1
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A

l
a
t
n
e
m

i
r
e
p
x
e

9
1

e
h
t

f
o

P
O
e
h
T

6

e
l
b
a
T

---

<!-- PAGE 11 -->

D. Dobos et al.

Table 7 
The Friedman test results for 19 methods on 32 datasets.

Metric

Accuracy 
F1 
OP 
Selectivity

Chi-squared

331.74 
331.41 
333.29 
344.8

df

18 
18 
18 
18

p-value

< 2.2e-16 
< 2.2e-16 
< 2.2e-16 
< 2.2e-16

generation for testing data is the same as the training data generation. 
According  to  a  system  with  m  streams, we  generated  the  test  data  of 
(m +1) ∗ 1000 samples in which 1000 samples with no-GE, 1000 sam-
ples with GE on the mth  stream. The information details of experimental 
datasets generated from 16 systems are shown in Table A1.

The  performances  of  all  ADMs  on  the  test  samples  were  reported 
according to 4 performance metrics namely Overall power (OP), Selec-
tivity,  Accuracy,  and  F1-Score.  OP  and  Selectivity  are  two  popular 
metrics  when  evaluating  the  performance  of  GED  methods  while  Ac-
curacy and F1-Score are two popular metrics used in the ML community 
to evaluate the performance of ML methods. We illustrate the confusion 
matrix which summarises how successful an ADM is at predicting sam-
ples  belonging  to  GE  or  non-GE  class.  Four  performance  metrics  are 
computed based on the confusion matrix by using the Eqs. (1)–(4). Ac-
curacy aims to measure all the correctly identified cases i.e., considering 
both true positive and true negative cases of a GE detector. The OP is 
intuitively the ability of a GE detector to find all the positive samples i.e., 
GE samples. The Selectivity meanwhile is intuitively the ability of a GE 
detector not to label as positive a sample that is negative i.e., non-GE. It 
is recognised that the OP is the Recall while the Selectivity is the Pre-
cision, two popular performance matrices used in the ML community. 
The  F1  score  takes  into  consideration  both  False  Negative  and  False 
Positive in the detection results as the metric is the harmonic mean of the 
Precision (Selectivity) and Recall (OP).

Actual GE

GE = Yes

GE = No

Predicted GE

GE = Yes 
GE = No

True Positive (TP) 
False Positive (FP)

False Negative (FN) 
True Negative (TN)

Accuracy =

Number of samples correctly detected
Number of simulation samples made

=

TP + TN
TP + TN + FP + FN

(1)

OP = Recall =

Number of gross errors correctly identified
Number of gross errors simulated

=

TP

TP + FN (2)

Selectivity = Precision =

Number of gross errors correctly identified
Total number of gross errors detected

=

TP
TP + FP

F1 =

2 × Precision × Recall
Precision + Recall

(3)

(4)

We used the  Friedman  test (Garcia and  Herrera, 2008)  to test the 
difference between the performances concerning each of these 4 metrics 
of 19 experimental ADMs on 32 test datasets. The Friedman test is used 
to  test  the  null  hypothesis  that  all  methods  perform  equally  on  the 
datasets. If the null hypothesis is rejected i.e., the p-value of the Fried-
man  test  is  smaller  than  a  specific  threshold,  a  post-hoc  test  is  then 
conducted. In this case, we used Nemenyi post-hoc test for all pairwise 
comparisons  based  on  the  rankings  of  ADMs  on  all  experimental  test 
datasets.  Two  methods  are  considered  to  perform  differently  with  a 
statistical  significance  if  the  p-value computed  from the  post-hoc  test 
statistic is smaller than an adjusted value of confidence level computed 
from  Nemenyi’s  procedure.  In  this  work,  the  confidence  level  of  the 
Nemenyi test was set to 0.05.

4. Experimental results and discussions

4.1. Comparison among ADMs

Tables 3-6 show the accuracy and OP results of the 19 experimental 
ADMs on the 32 test datasets. The F1 Score and Selectivity results of the 
ADMs  can be found  in  the Supplemental  Material.  The Friedman  test 
returns  p-values  smaller  than  2.2E-16  for  each  performance  metric 
which  means  we  reject  the  null  hypothesis  of  “no  difference  in  the 
performances of all ADMs” (Table 7). The Nemenyi post-hoc test results 
in Figs.2-5 show a similar pattern relating to the accuracy, F1 score, and 
OP  in  which  OCSVM  ranks  first  among  19  methods  on  these  perfor-
mance metrics.

4.1.1. Comparison based on detection accuracy

For accuracy, the Nemenyi post-hoc test result indicates that OCSVM 
ranks first among all experimental methods and is better than 15 ADMs 
(PCA,  iForest,  LMDD,  Autoencoder,  ABOD,  HBOS,  LOF,  LODA,  Deep 
SVDD,  ECOD,  COF,  ROD,  COPOD,  SOD,  SO-GAAL).  Elliptic  Envelop 
ranks second and is better than 9 ADMs (LOF, LODA, Deep SVDD, ECOD, 
COF, ROD, COPOD, SOD, SO-GAAL). The top 5 ADMs ranked based on 
accuracy are OCSVM, Elliptic Envelope, KNN, VAE, and PCA in which 
the Nemenyi test indicates that there are no differences in the perfor-
mance  of  OCSVM,  Elliptic  Envelope,  KNN,  and  VAE.  The  5  poorest 
methods based on accuracy are COF, ROD, COPOD, SOD, and SO-GAAL. 
In detail, OCSVM obtains an average accuracy of 0.777 on 5% GE 
datasets, which  is higher  than the  second-best method (Elliptic  Enve-
lope) by more than 40%. There are 9 ADMs (iForest, LOF, Elliptic En-
velope, KNN, ABOD, Autoencoder, VAE, PCA, and LMDD) which obtain 
accuracies  between  30%  and  35%.  SO-GAAL  and  SOD  are  the  two 
poorest methods in this experiment in which their average accuracies 
are  only  about  14%.  It  is  observed  that  P16  is  the  most  challenging 
dataset for the experimental methods in which 10 methods obtained the 
poorest results on this dataset compared to those on the other datasets. 
Meanwhile, on the P1 dataset, 8 methods obtained the highest value of 
accuracy among their results on 16 datasets.

On  10%  GE  datasets,  the  accuracies  of  13  methods  increase  at 
different rates while the performances of the others remain the same or 
even poorer than their performances on 5% GE datasets. Autoencoder 
and PCA are two methods with the most significant increase of 0.319 
and 0.316. By contrast, COF, COPOD, and ECOD show a decrease in their 
accuracies (0.190 to 0.164 of COF, 0.179 to 0.164 of COPOD, and 0.188 
to  0.183  of  ECOD).  Even  though  the  average  accuracy  of  OCSVM  in-
creases  by  only  0.077,  this  method  is  still  the  best  ADM  on  10%  GE 
datasets (0.854 vs. 0.630 of the second-rank method VAE).

On 5% GE cases, OCSVM ranks first on 15 datasets. This method is 
outperformed by Elliptic Envelope, VAE, and PCA on the P3 datasets, 
obtaining  5%  smaller  accuracy  than  the  first  ranked  method  (Elliptic 
Envelope).  When  the  magnitude  of  GEs  increases  to  10%,  the  better 
performance  of  OCSVM  is  not  as  clear  as  in  the  5%  cases  in  which 
OCSVM ranks first on 12 datasets. On the P1 and P4 dataset, OCSVM 
ranks fourth while on P3 and P12 datasets, OCSVM ranks fifth among all 
methods. The differences between the accuracy of OCSVM and the top 
performance methods on the P1 and P5 dataset are not significant. On 
the P1 dataset, for example, the accuracy of OCSVM is 0.849, which is 
about  2%  smaller  than  the  top  3  methods  on  this  dataset  (0.861  of 
Elliptic Envelope, 0.866 of iForest, and 0.87 of KNN). On the P4 dataset, 
OCSVM obtained  an  accuracy of  0.926 which  is  slightly smaller  than 
that of PCA (0.927), Autoencoder (0.930), and VAE (0.940). Meanwhile, 
on P3 and P12 datasets, although OCSVM performed well, it was out-
performed by some ADMs, for example, 0.845 vs. 0.998 of Autoencoder, 
VAE, and PCA on the P3 dataset.

4.1.2. Comparison based on overall power

For OP, the null hypothesis that all methods performed similarly is 
rejected. The Nemenyi post-hoc test result in Fig. 3 shows that OCSVM

---

<!-- PAGE 12 -->

D. Dobos et al.

Fig. 2. Nemenyi test results on Accuracies of 19 ADMs 
OCSVM > PCA, iForest, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
Elliptic Envelope > LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
KNN > LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
VAE, PCA, iForest, LMDD > Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
Autoencoder > ECOD, COF, ROD, COPOD, SOD, SO-GAAL.

Fig. 3. Nemenyi test results on OPs of 19 ADMs 
OCSVM > VAE, iForest, PCA, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
Elliptic Envelope > LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
KNN > LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
VAE, PCA, iForest > Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL.

---

<!-- PAGE 13 -->

D. Dobos et al.

Fig. 4. Nemenyi test results on selectivity values of 19 ADMs 
SOD, Elliptic Envelope, COPOD > iForest, ROD, LOF, LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL 
VAE > LOF, LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL 
PCA, Autoencoder, COF > LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL 
KNN, ABOD > ECOD, OCSVM, Deep SVDD, SO-GAAL 
iForest, ROD, LOF > OCSVM, Deep SVDD, SO-GAAL.

obtains  better  results  compared  to  the  VAE,  iForest,  PCA,  LMDD, 
Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, 
COPOD,  SOD,  and  SO-GAAL  on  the  32  datasets.  On  5%  GE  datasets, 
OCSVM ranks first on 15 datasets and ranks second on the P3 datasets. 
On 10% GE datasets, OCSVM ranks first on 14 datasets and ranks fifth on 
the P3 and P12  dataset. Compared to the results relating to accuracy 
where OCSVM ranks fourth on the P1 and P4 dataset for OP, OCSVM 
ranks first on these datasets. It is noted that OP is the Recall, which is 
intuitively the ability of a GE detector to find all the GE samples. This 
means  OCSVM  has  a  powerful  ability  to  detect  GE  samples  in  a  test 
dataset.

Once again, the Elliptic Envelope is the second-best method in our 
experiment. Although this method did not perform well on the 5% GE 
datasets like P6, P11, P15, and P16, on the 10% GE datasets, its OP result 
increases  significantly  on  13  datasets  except  P4  dataset  (an  increase 
from 0.880 to 0.910), P6 dataset (an increase from 0.109 to 0.165) and 
P16 dataset (an increase from 0.014 to 0.020). On P1 and P14 dataset, 
for example, the OPs of the Elliptic Envelope increase about 50% when 
GE magnitude increases from 5% to 10%. VAE performed in the same 
manner  as  Elliptic  Envelope  in  which  it  did  not  obtain  high  perfor-
mances on 5% GE datasets but improved the performances on 10% GE 
datasets. This method unfortunately could not detect any GE samples on 
P16 dataset (its OP is 0.000 which means its true positive is 0.000).

4.1.3. Comparison based on selectivity

The performances of all ADMs for Selectivity are shown in Table S1 
and S2 in the Supplemental Material. We again reported the Nemenyi 
post-hoc test results in Fig. 4 for the pairwise comparison. On this per-
formance metric, SOD, Elliptic Envelope, COPOD, VAE, and PCA are the 
top  5  methods.  It  is  observed  that  18  ADMs  obtain  high  values  of 
selectivity on the 5% GE datasets except for SO-GAAL on some datasets. 
On  10%  GE  datasets,  the  results  of  those  18  methods  relating  to  the

selectivity are even better than those on 5% GE datasets: many methods 
obtained Selectivity of 99%.

The Nemenyi test results indicate that SOD, Elliptic Envelope, and 
COPOD are better than iForest, ROD, LOF, LMDD, LODA, HBOS, ECOD, 
OCSVM, Deep SVDD, and SO-GAAL. It is noted that SOD is the second 
poorest method among 19 ADMs on the other performance metrics. The 
high value of the selectivity of SOD is from its small value of false pos-
itive because this method is only able to detect a very small number of 
GE samples and most of these detections are correct. A similar obser-
vation can be found in the case of COPOD.

In contrast, Elliptic Envelope and VAE are two methods obtaining the 
second  and  fourth  ranks  concerning the  Selectivity  metric.  This  dem-
onstrates the ability of these methods not to label as positive a sample 
that  is  negative  i.e.,  non-GE.  OCSVM,  meanwhile,  was  slightly  out-
performed by some ADMs concerning the Selectivity metric (OCSVM’s 
average Selectivity score was 0.931 for up to 5% GEs compared to the 
best  average  Selectivity  score  was  0.978  of  COPOD),  although  this 
method  ranks  first  concerning  the  other  performance  metrics.  That 
means OCSVM tends to predict non-GE samples to have GEs, resulting in 
slightly high values of the false positive (or slightly low values of the 
Selectivity).

4.1.4. Comparison based on F1 score

We compared the ADMs based on the F1 Score (please see the results 
in Table.S3 and Table.S4 in the Supplemental Material). In this case, the 
p-value obtained by using the Friedman test is smaller than 0.05. Hence, 
we rejected the null hypotheses and conducted the post-hoc test for all 
pairwise comparisons among the 19 methods. A similar pattern can be 
observed from the Nemenyi test results on accuracy and Overall Power. 
Based on the Nemenyi test, OCSVM is better than iForest, PCA, LMDD, 
Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, 
COPOD, SOD, SO-GAAL. The second-ranked method Elliptic Envelope

---

<!-- PAGE 14 -->

D. Dobos et al.

Fig. 5. Nemenyi test results on F1 scores of 19 ADMs 
OCSVM > iForest, PCA, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
Elliptic Envelope > LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
KNN > LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
VAE, PCA, iForest > Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL 
LMDD > ECOD, COF, ROD, COPOD, SOD, SO-GAAL.

meanwhile is better than LOF, LODA, Deep SVDD, ECOD, COF, ROD, 
COPOD, SOD, and SO-GAAL. Once again, OCSVM ranks first among 19 
methods,  followed  by  Elliptic  Envelope  and  KNN.  The  top  5  poorest 
methods are COF, ROD, COPOD, SOD, and SO-GAAL.

On 5% GE datasets, OCSVM ranks first on up to 15 datasets for F1 
score. This method performed poorly on the P3 dataset only, ranking 
fourth on this dataset and obtaining a 3% smaller value for the F1 score 
than the first-rank method. On 10% GE datasets, OCSVM ranked first on 
13 datasets, ranked second on P4 dataset, and ranked fifth on P3 and P12 
datasets. It is noted that OCSVM ranks fourth on P1 and P4 dataset with 
10% GE for accuracy. The high values of F1 score of OCSVM indicate 
that  this  method  obtained  a  good  balance  between  the  Selectivity 
(Precision) and OP (Recall) since F1 Score is the harmonic mean of those 
metrics.

To sum up, the experimental results and the statistical test results

indicate that:

-  OCSVM is the best ADM in the experiment concerning accuracy, F1 
score, and OP. This method has a strong ability to detect GE samples 
(high values of OP or Recall) and achieves a balance between Pre-
cision (Selectivity) and Recall (OP) (high values of F1 score). OCSVM 
obtained slightly smaller values of selectivity compared to the other 
methods. This indicates that OCSVM tends to assign the positive label 
to non-GE samples slightly more than other methods.

- Elliptic Envelope is the second-best ADM for the GED in our exper-
iment,  maintaining  the  second  rank  for  four  performance  metrics. 
Although this method did not perform well on 5% GE datasets, its 
performance  improved  significantly  on  10%  GE  datasets.  Elliptic 
Envelop underperformed compared to OCSVM in general but is much 
better than that competitor on the selectivity metrics. In practice, the 
Elliptic Envelope can be considered in datasets with large values of 
the magnitude of GEs.

-  Other ADMs like KNN, PCA, iForest, and VAE performed in the same 
manner as Elliptic Envelope, performing poorly on 5% GE datasets 
but performing well on 10% GE datasets. These methods maintained 
the middle ranks concerning 4 performance metrics.

-  SO-GAAL, SOD, COPOD, ROD, COF, ECOD, Deep SVDD, and LODA 
are the poorest methods to detect GE in our experiments. Although 
SOD obtained the best results relating to selectivity, this method can 
correctly detect a very small number of GE samples.

We put some explanations about the performance differences among 
experimental methods. It is noted that the 16 systems we used in the 
experiments  contain  linear  relationships  between  streams  (do  Valle 
et al., 2018). As a result, the methods like OCSVM or Elliptic Envelope 
which provide decision boundaries between normal and abnormal in-
stances with consideration to the linear relations on data attributes can 
obtain  high  performance  on  the  experimental  datasets.  Besides,  KNN 
and  PCA  obtained  good  results  on  10%  GE  datasets  but  performed 
poorly  on  5%  GE  datasets.  This  could  be  due  to  their  sensitivity  to 
certain  parameters  such  as  the  proportion  of  outliers  in  the  dataset. 
Previous  research  (Haakon  et  al.,  2007)  showed  that  PCA  is  highly 
sensitive to its parameters. Additionally, since PCA transforms data to a 
different space, anomalous instances may exhibit either better or worse 
discriminative  characteristics  when  distinguished  from  normal  in-
stances.  Therefore,  while  PCA  may  perform  well  on  some  datasets,  it 
may perform poorly on others.

Poor-performing methods such as ECOD and COPOD were shown to 
be ineffective in detecting dependency anomalies in previous research 
(Songqiao et al., 2022) (ECOD and COPOD ranked 1st and 3rd as the 
poorest methods in their experiments to detect dependency anomalies). 
In  our  datasets,  instances  were  generated  according  to  process  con-
straints (such as equations of mass or energy balance) between streams, 
resulting  in  dependent  relationships  between  stream  variances.  This

---

<!-- PAGE 15 -->

D. Dobos et al.

Fig. 6. The accuracies of 4 selected ADMs on the P4 dataset (10% GE) with different data transformation methods.

explains why ECOD and COPOD performed poorly on the experimental 
datasets.

4.2. The impacts of data preparation

We investigate the impacts of data preparation on the performance of 
ADMs on the experimental datasets. The training data was transformed 
by  using  PCA  or  RP  before  feeding  into  an  ADM.  Fig.  6  shows  the

Accuracy  of  4  selected  ADMs  on  the  experimental  systems  with  a 
different number of retained components or dimensions. The red dashed 
lines in these figures show the accuracy of an ADM on the original P4 
dataset with 10% of GE. We denoted “Method Name+PCA”, “Method 
Name+Normal”,  “Method  Name+Bernoulli”,  and  “Method  Name-
+Achlioptas” as the names of an ADM training on dataset transformed 
by using a data transformation method. The figures of the other methods 
as well as the figures relating to OP, F1-Score, and Selectivity outputs

---

<!-- PAGE 16 -->

D. Dobos et al.

Fig. 7. The performance of 6 selected ADMs on P1 datasets.

Fig. 8. The performance of 6 selected ADMs on P2 datasets.

can be found in Fig S1-S4 in the Supplemental Material.

It is observed that using either PCA or Random Projection does not 
boost the performance of OCSVM. When 1,2,3, and 4 components (di-
mensions) were chosen, the accuracies of OCSVM on those transformed 
datasets are smaller than the accuracy of OCSVM on the original dataset. 
When the number of retained components (dimensions) were 5 and 6, 
the  accuracies  associated  with  PCA,  normal  RP,  Bernoulli  RP,  and 
Achlioptas RP are equal to the original accuracy.

By contrast, using data transformation can improve the performance 
of LMDD, COPOD, and HBOS to varying degrees. Concerning COPOD, 
the COPOD + PCA case attains 25.3%, 29.2%, 25.5%, 26.3%, 23.8%, 
and  22%  with  1,  2,  3,  4,  5,  and  6  retained  components  respectively 
which  are  2%(cid:0) 9%  higher  than  the  original  result  of  COPOD.  When 
using  RP,  COPOD  can  improve  its  performance  in  all  cases  except 
COPOD + Achlioptas with 1 dimension. The most improved case is by

using Normal RP in which the accuracy of COPOD increases by up to 
13.8%.

Significant  improvements  can  be  observed  in  the  cases  associated 
with HBOS. By using Bernoulli RP, the accuracy of HBOS can improve by 
up to more than 30% with 2, 3, 4, 5, and 6 dimensions. Normal RP also 
can boost the performance of HBOS + Normal with smaller increases 
from 10% to 30%. HBOS + Achlioptas meanwhile does not show any 
improvement when 1, 3, 4, and  5 dimensions  were used. Finally, the 
results  associated  with  LMDD  method  show  a  different  pattern 
compared  to  those  of  OCSVM,  COPOD,  and  HBOS.  While  using  1 
component or dimension helped to significantly increase the accuracy of 
LMDD (more than 50% increase), the results are even poorer than the 
original one when more than 1 component or dimension was used.

To  sum  up,  the  experiments  demonstrate  that  using  a  data  trans-
formation method like PCA or RP can improve the performance of an

---

<!-- PAGE 17 -->

D. Dobos et al.

Fig. 9. The performance of 6 selected ADMs on P3 datasets.

Fig. 10. The performance of 6 selected ADMs on P4 datasets.

ADM with different significances. For the best-performing methods data 
transformation/dimensional  reduction  does  not  significantly  improve 
GED  performance.  For  the  poorest  performing  methods,  it  does  help, 
however not significantly to challenge the best-performing methods. In 
practice, a data transformation method can be used on the measurement 
data  before  it  is  fed  into  an  ADM.  To  determine  which  data  trans-
formation methods will be used for a particular dataset and ADM, we 
can evaluate them on a validation set and compare their performances. 
It is widely recognized that if a method performs well on the validation 
set, it can likely obtain high performance on the test data.

4.3. The impacts of size of training data

We investigated impacts of the size of training dataset on the per-
formance of ADMs for the GED. Figs. 7-10 show the performances of the

top  6  ADMs  namely  OCSVM,  KNN,  VAE,  PCA,  Elliptic  Envelope,  and 
iForest on 4 systems with two different training sizes: training dataset 1 
(1000 non-GEs and m*10 observations where GEs are present on each 
stream) and training dataset 2 (10,000 non-GEs observations and m*100 
observations  where  GEs  are  present  on  each  stream).  Dataset  2  is  10 
times larger than dataset 1 however the ratio of GEs to non-GEs has been 
maintained.

It can be seen that using different numbers of training samples may 
impact  the  performance  of  some  methods.  On  P1  and  P2  system,  the 
performance of VAE and OCSVM improve slightly when more training 
samples are available. In detail, on P1 system, the OP of VAE is 34.1% 
(5%) and 84.5% (10%) on the training dataset 2 which is better than the 
OP of VAE on the training dataset 1 by 1.5% (5%) and 3.5% (10%). On 
P2 dataset, the OP of OCSVM slightly increases from 82.98% (5%) and 
96.57% (10%) (on the training dataset 1) to 83.8% (5%) and 97.11%

---

<!-- PAGE 18 -->

D. Dobos et al.

2
2
8
5
1

.

7
4
2
9
2

.

3
8
2
8
9

.

4
2
9
8
2

.

3
8
7
7
4

.

3
6
5
7
3

.

2
5
1
1
7

.

5
0
3
8
9

.

3
8
3
8

.

8
1
8
5
1
1

.

9
3
6
7
9

.

4
7
2
9
9

.

1
2
5
6
6
1

.

6
6
6
9
5
3

.

.

3
3
1
8
4

.

4
9
3
9
2
6
1

4
8
2
6
1
2

.

4
0
0
0

.

9
0
0
0

.

4
0
0
0

.

5
0
0
0

.

5
0
0
0

.

7
0
0
0

.

8
0
0
0

.

9
0
0
0

.

9
0
0
0

.

9
0
0
0

.

4
1
0
0

.

6
2
0
0

.

3
3
0
0

.

3
9
1
0

.

1
3
1

.

1
0
0

.

2
6
1

.

5
0
2
3

.

8
7
9
9

.

9
1
2
6
3

.

8
0
2
6
1

.

4
2
9
2
1

.

7
6
6
4
2

.

5
8
7
9
2

.

7
8
1
6
3

.

7
1
5
9

.

5
8
6
5
3

.

7
4
2
5
3

.

6
8
4
6
6

.

.

6
1
4

2
6
6
2
8
1

.

9
3
1
7
6
2

.

.

3
0
2
9
2
2
1

5
9
2
7
2
1

.

8
3
3
4
1

.

4
1
2
1
6

.

8
4
2
8
4
3

.

6
4
0
9
1
1

.

8
8
9
0
9

.

2
8
7
5
2
2

.

4
5
6
8
9
2

.

2
8
8
8
4
3

.

5
2
0
5
4
4

.

8
5
9
6
4
3

.

8
8
6
5
4
3

.

7
0
5
0
6
7

.

6
0
1
6

.

.

8
9
3
0
8
5
2

.

2
2
9
8
3
9
3

.

3
2
3
8
2
5
2

,

.

9
0
3
4
0
2
2

2
0
0
0

.

4
0
0
0

.

5
1
0
0

.

4
0
0
0

.

8
0
0
0

.

7
0
0
0

.

1
1
0
0

.

2
1
0
0

.

5
1
0
0

.

5
3
0
0

.

4
1
0
0

.

5
1
0
0

.

4
2
0
0

.

7
6
0
0

.

2
9
0
0

.

8
4
2
0

.

6
3
0
0

.

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

D
O
S

S
O
B
H

F
O
C

D
D
M
L

A
C
P

4
1
2
9
2

.

6
9
0
8
9

.

8
2
7
8
2

.

8
2
6
7
4

.

6
9
4
7
3

.

8
2
6
3
8

.

7
6
9
7
9

.

7
0
1
7

.

2
3
6
9

.

8
0
1
5
1
1

.

9
4
6
7
9

.

8
7
8
8
9

.

.

4
1
6
6
1

3
7
9
9
5
3

.

9
7
9
9
7
4

.

.

5
5
6
3
2
6
1

3
0
3
5
1
2

.

8
2
0
0

.

1
5
0
0

.

2
0
1
0

.

8
4
0
0

.

4
6
0
0

.

5
5
0
0

.

3
8
0
0

.

1
9
0
0

.

1
0
1
0

.

9
0
1
0

.

9
3
1
0

.

9
3
1
0

.

7
3
1
0

.

6
2
2
0

.

8
7
2
0

.

6
4
5
0

.

7
3
1
0

.

4
5
2
0
1

.

5
7
2
3

.

2
8
6
9

.

.

2
6
3

6
8
5
6
1

.

2
2
9
2
1

.

5
4
1
5
2

.

8
4
8
9
2

.

2
4
2
6
3

.

3
1
8
5
3

.

1
4
3
6
3

.

4
4
3
6
6

.

.

4
6
3
8
1

8
1
2
4

.

2
7
8
4
6
2

.

.

2
5
1
6
1
1

9
7
1
3
2
1

.

5
7
6
7
4
3

.

1
8
1
1
6

.

2
6
8
8
1
1

.

2
3
8
0
6

.

6
0
9
5
2
2

.

2
2
8
8
9
2

.

2
3
9
0
9

.

2
8
3
4
4
4

.

2
1
8
6
4
3

.

2
8
4
7
4
3

.

1
6
4
1
6
7

.

.

3
1
8
4
3

.

2
3
1

.

7
6
1
4
9
4
2

.

1
2
8
4
1
9
3

.

2
7
9
5
4
5
2

,

.

9
9
3
8
0
2
2

8
2
0
0

.

1
5
0
0

.

5
6
1
0

.

8
4
0
0

.

3
1
0

.

8
1
1
0

.

1
4
1
0

.

9
4
1
0

.

2
6
1
0

.

5
6
1
0

.

8
5
1
0

.

6
6
1
0

.

5
9
1
0

.

5
4
3
0

.

8
2
0

.

3
8
1
0

.

3
6
0

.

p
e
e
D

D
D
V
S

3
3
1
0
2

.

8
0
8
2
3

.

1
4
7
7
5

.

3
7
3
2
3

.

3
7
0
1
4

.

6
8
3
4
3

.

3
1
9
8
4

.

1
8
9
2
5

.

2
6
4
7
5

.

6
1
1
1
6

.

6
8
1
7
5

.

2
5
7
7
5

.

1
8
1
4
7

.

.

8
3
7
0
1

1
0
0
4
2
1

.

4
7
3
5
5
1

.

9
2
4
3
6

.

L
A
A
G

-

O
S

2
1
1
4
1
1

.

2
8
8
2
1
2

.

8
1
5
4
4
1

.

4
1
7
5
2
1

.

3
3
3
3
7
1

.

7
4
0
9
8
1

.

7
3
1
5
0
2

.

9
4
5
2
2
2

.

7
2
7
8
0
2

.

8
3
4
9
0
2

.

7
8
1
1
7
2

.

9
5
7
9
9
3

.

7
3
9
4
6
4

.

1
0
7
6
3
2

.

.

9
9
7
6
6

.

3
1
2
1
1

6
7
5
6

.

6
6
8
2
2

.

3
0
9
7
3

.

7
4
6
6
6

.

8
9
0
7
3

.

3
2
9
6
4

.

1
6
9
8
3

.

4
2
9
9
5

.

6
2
5
6
6

.

8
5
9
4
7

.

4
1
1
6
6

.

8
9
0
8
6

.

7
2
8
5
8

.

.

6
5
3
3
1

3
1
5
6

.

7
5
0
4
5
1

.

.

2
8
0
9
0
2

5
0
1
7
7

.

7
4
5
1
2

.

5
5
1
3
3

.

9
5
9
5

.

6
0
1
3
3

.

9
9
0
1
4

.

5
1
4
4
3

.

4
5
8
3
5

.

2
9
3
8
5

.

9
8
7
7
5

.

3
0
5
7
6

.

6
8
0
8
5

.

6
4
5
8
5

.

7
0
7
5
7

.

.

6
6
2
0
2
1

.

5
2
4
9
3
1

.

8
1
1
3
9
1

0
0
1
9
6

.

3
8
0
0

.

1
1
1
0

.

6
6
1
0

.

9
0
1
0

.

5
2
1
0

.

9
1
1
0

.

3
4
1
0

.

5
5
1
0

.

2
6
1
0

.

2
7
1
0

.

6
1
0

.

9
5
1
0

.

4
9
1
0

.

3
6
2
0

.

5
9
2
0

.

7
1
3
0

.

1
7
1
0

.

6
8
0
2

.

5
3
8
3

.

9
9
6
3
4

.

3
5
3
0
1

.

6
7
9
3

.

6
6
2
2
2

.

9
8
4
0
3

.

9
2
8
0
4

.

5
7
0
7
5

.

2
2
0
3
4

.

1
3
9
3
4

.

6
5
2
6

.

5
1
6
6
0
1

.

8
9
8
1
4
4

.

7
4
9
9
7
6

.

.

2
2
3
6
7
1
4

.

7
3
0
7
5
3

4
8
9
1

.

8
0
2
1

.

8
1
5
2

.

5
4
8
1

.

8
8
3
1

.

8
7
3
2

.

3
4
2
2

.

6
6
3
2

.

5
8
2
4

.

4
9
0
2

.

2
7
1
3

.

8
6
1
4

.

2
9
9
4

.

6
7
1
8

.

3
2
9
2

.

9
6
2

.

6
2
1

.

7
0
0
0

.

2
0
0

.

8
6
0
0

.

9
1
0
0

.

2
3
0
0

.

6
2
0
0

.

8
4
0
0

.

7
5
0
0

.

7
6
0
0

.

8
7
0
0

.

7
6
0
0

.

7
6
0
0

.

9
1
1
0

.

7
5
2
0

.

6
3
0

.

6
0
1

.

7
4
1
0

.

7
0
0
0

.

2
0
0

.

8
6
0
0

.

9
1
0
0

.

2
3
0
0

.

6
2
0
0

.

8
4
0
0

.

7
5
0
0

.

7
6
0
0

.

8
7
0
0

.

8
6
0
0

.

7
6
0
0

.

9
1
1
0

.

1
7
2
0

.

0
6
3
0

.

0
4
0
1

.

7
4
1
0

.

8
1
0
0

.

3
1
2
0

.

2
3
6
0

.

9
4
5
0

.

4
5
2
0

.

3
9
7
0

.

8
8
4
0

.

3
1
5
0

.

4
7
1
2

.

4
1
2
0

.

2
0
3
1

.

8
1
2
0

.

7
9
4
0

.

7
0
7
0

.

2
2
1
1

.

3
2
6
0

.

7
2
0

.

e
p
o
l
e
v
n
e

4
2
1
1

.

4
2
8
2

.

9
5
9
6

.

8
3
7
2

.

9
6
6
2

.

8
5
6
2

.

2
4
6
2

.

0
4
7
3

.

4
2
1
3

.

4
5
4
5

.

2
2
7
3

.

3
4
9
6

.

4
1
3
0
1

.

7
3
2
8
2

.

2
5
7
7
1

.

0
5
3
7
9

.

1
9
3
2
1

.

9
0
5
0

.

5
4
6
1

.

4
1
8
7

.

0
5
8
1

.

2
8
3
3

.

4
0
1
2

.

6
0
9
3

.

3
6
7
4
2

.

7
0
3
5
3

.

5
9
5
5
2

.

4
4
6
8

.

3
8
4
1
1

.

4
7
5
9
9

.

8
6
3
2
5

.

3
2
4
7

.

9
7
6
5
9
8

.

8
7
8
3
7

.

8
1
0
0

.

1
1
2
0

.

3
5
6
0

.

5
6
5
0

.

4
5
2
0

.

4
9
7
0

.

9
8
4
0

.

4
1
5
0

.

5
7
1
2

.

4
1
2
0

.

4
1
3
1

.

5
8
4
0

.

6
5
4
0

.

7
2
6
0

.

3
5
9
0

.

5
2
6
0

.

7
2
0

.

5
0
3
1

.

1
2
6
1

.

1
9
2
2

.

7
8
5
1

.

9
2
8
1

.

2
0
8
1

.

6
0
1
2

.

4
9
1
2

.

4
6
3
2

.

1
6
4
2

.

5
2
3
2

.

7
7
2
2

.

6
5
9
2

.

3
1
3
4

.

6
6
8
4

.

6
1
0
0
1

.

5
9
8
2

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

.
s
E
G

f
o
%
5
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A
9
1

f
o

s
d
n
o
c
e
s

n
i

s
e
m

i
t

g
n
i
n
i
a
r
T

8

.
e
l
b
a
T

p
e
e
D

D
D
V
S

2
0
3
0

.

9
3
0

.

8
2
7
0

.

3
9
3
0

.

9
8
4
0

.

8
8
4
0

.

6
0
6
0

.

9
8
6
0

.

6
1
7
0

.

6
4
7
0

.

8
8
6
0

.

5
9
8
0

.

9
6
0

.

6
6
5
1

.

1
0
1
2

.

1
0
8
0

.

3
3
1

.

L
A
A
G

-

O
S

9
7
2
0

.

1
0
4
0

.

7
8
6
0

.

8
8
3
0

.

3
9
4
0

.

2
6
4
0

.

8
9
5
0

.

3
5
6
0

.

5
1
7
0

.

1
4
7
0

.

5
8
6
0

.

3
0
7
0

.

9
7
8
0

.

4
1
3
1

.

1
6
5
1

.

1
2
1
2

.

3
9
7
0

.

E
A
V

r
e
d
o
c
n
e
o
t
u
A

A
D
O
L

D
O
R

D
O
B
A

D
O
P
O
C

D
O
C
E

N
N
K

c
i
t
p
i
l
l
E

M
V
S
C
O

F
O
L

t
s
e
r
o
F
i

e
p
o
l
e
v
n
e

3
0
4
0

.

3
4
0

.

2
6
7
0

.

9
2
4
0

.

2
3
5
0

.

1
3
6
0

.

9
2
6
0

.

3
2
8
0

.

9
4
7
0

.

7
8
7
0

.

5
4
7
0

.

5
7
0

.

6
9
0

.

1
0
4
1

.

3
3
6
1

.

8
4
3
2

.

6
7
8
0

.

2
3
3
0

.

4
0

.

4
0
7
0

.

6
9
3
0

.

4
9
4
0

.

8
2
5
0

.

3
9
5
0

.

5
3
7
0

.

6
4
7
0

.

7
8
6
0

.

7
1
7
0

.

3
9
0

.

1
5
3
1

.

8
3
5
1

.

7
2
2
2

.

7
1
8
0

.

7
0

.

9
8
0
0

.

8
5
1
0

.

2
9
2
0

.

8
4
1
0

.

1
9
1
0

.

7
7
1
0

.

7
2
2
0

.

4
5
2
0

.

3
7
2
0

.

7
8
2
0

.

3
6
2
0

.

7
3
3
0

.

7
8
4
0

.

1
3
8
0

.

3
0
3
0

.

6
5
0

.

7
2
0

.

1
6
5
0

.

2
3
0

.

5
8
1
4

.

9
9
2
0

.

8
2
8
0

.

6
4
9
1

.

8
2
9
2

.

2
4
0
4

.

9
2
6
5

.

2
1
0
4

.

1
0
3
1

.

3
0
4

.

2
5
0

.

7
0
6
0

.

6
3
2
1

.

3
2
6
2

.

3
9
2
1

.

7
6
8
1

.

7
0
5
2

.

9
9
2
2

.

2
9
5
2

.

7
6
5
4

.

6
3
2
2

.

1
1
4
3

.

5
4
5
5

.

5
5
1

.

.

8
5
7
8
2
1

4
1
0
8
6

.

6
0
6
0
1

.

6
0
0
0
3

.

.

2
2
4
5
2
0
1

6
0
9
0
4
1

.

2
3
0
9
7

.

6
6
3
3
1

.

8
3
0
0

.

6
8
0
0

.

5
4
2
0

.

3
8
0
0

.

2
2
1
0

.

3
0
1
0

.

1
7
1
0

.

9
9
1
0

.

9
2
2
0

.

1
6
2
0

.

3
2
0

.

3
2
0

.

9
8
3
0

.

2
3
8
0

.

3
9
7
2

.

1
5
4
0

.

2
1

.

8
3
0
0

.

7
8
0
0

.

2
4
2
0

.

5
8
0
0

.

3
2
1
0

.

4
0
1
0

.

4
7
1
0

.

4
0
2
0

.

1
3
2
0

.

5
6
2
0

.

1
3
2
0

.

3
3
2
0

.

2
9
3
0

.

1
3
8
0

.

3
2
2
1

.

7
0
8
2

.

4
5
4
0

.

5
5
3
0

.

4
5
8
0

.

1
9
0

.

.

9
1

2
7
3
1

.

4
1
1
1

.

7
1
9
1

.

3
1
6
1

.

5
5
8
1

.

1
9
4
1

.

7
7
6
2

.

1
9
2
9

.

1
8
3

.

7
9
8
7
2

.

1
2
7
3

.

2
0
2
8
8
2

.

4
0
9
3
2

.

7
2
0
0

.

5
0
0

.

7
6
1
0

.

7
4
0
0

.

5
2
1
0

.

9
1
1
0

.

1
4
1
0

.

7
5
1
0

.

8
6
1
0

.

8
5
1
0

.

4
7
1
0

.

6
0
2
0

.

3
0
3
0

.

5
4
3
0

.

9
3
6
0

.

7
8
1
0

.

6
1
0

.

7
8
3
0

.

1
8
1
1

.

1
5
5
4

.

5
1
2
1

.

7
9
0
2

.

5
6
5
1

.

3
3
1
3

.

6
5
0
8

.

7
5
3
5

.

7
9
8
7

.

8
4
5
4

.

2
2
5
8

.

6
9
8

.

2
4
0
1
3

.

6
4
3
0
3

.

.

1
1
9
8
9
1

1
6
8
9
1

.

2
4
0
0

.

6
3
2
0

.

9
2
7
0

.

5
9
2
0

.

6
0
6
0

.

9
2
4
0

.

8
5
9
0

.

4
7
5
0

.

8
3
7
0

.

9
1
5
2

.

2
7
3
0

.

6
2
5
1

.

7
4
3
0

.

7
8
6
0

.

7
1
9
0

.

3
4
4
1

.

6
7
7
0

.

8
9
5
0

.

8
5
8
0

.

2
4
4
1

.

6
3
8
0

.

5
5
0
1

.

5
7
0
1

.

7
1
3
1

.

4
7
3
1

.

7
8
5
1

.

7
8
4
1

.

6
2
4
1

.

8
3
0
2

.

2
6
1
3

.

4
4
5
3

.

9
3
5
7

.

9
2
9
1

.

3
5
1

.

1
P

2
P

3
P

4
P

5
P

6
P

7
P

8
P

9
P

0
1
P

1
1
P

2
1
P

3
1
P

4
1
P

5
1
P

6
1
P

e
v
A

.
s
E
G

f
o
%
5
±
h
t
i

w
s
t
e
s
a
t
a
d

6
1

e
h
t

n
o

s

M
D
A
9
1

f
o

s
d
n
o
c
e
s

n
i

s
e
m

i
t

g
n
i
t
s
e
T

9

.
e
l
b
a
T

---

<!-- PAGE 19 -->

D. Dobos et al.

Table. 10 
The F1 Score of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±5% of GEs.

iForest

OCSVM

Elliptic envelope

P1 
P2 
P3 
P4 
P5 
P6 
P7 
P8 
P9 
P10 
P11 
P12 
P13 
P14 
P15 
P16 
Ave

0.522 
0.509 
0.546 
0.563 
0.368 
0.204 
0.299 
0.331 
0.265 
0.323 
0.241 
0.342 
0.238 
0.465 
0.367 
0.512 
0.381

0.780 
0.870 
0.854 
0.903 
0.832 
0.649 
0.800 
0.957 
0.960 
0.804 
0.960 
0.875 
0.723 
0.973 
0.814 
0.990 
0.859

0.507 
0.672 
0.881 
0.742 
0.454 
0.195 
0.459 
0.309 
0.328 
0.463 
0.212 
0.754 
0.214 
0.368 
0.095 
0.027 
0.418

KNN

0.520 
0.661 
0.649 
0.734 
0.465 
0.195 
0.489 
0.287 
0.199 
0.456 
0.272 
0.696 
0.234 
0.416 
0.240 
0.111 
0.414

VAE

0.481 
0.617 
0.867 
0.707 
0.410 
0.190 
0.387 
0.304 
0.282 
0.289 
0.212 
0.718 
0.199 
0.091 
0.073 
0.000 
0.364

PCA

0.460 
0.591 
0.864 
0.659 
0.433 
0.189 
0.401 
0.267 
0.267 
0.260 
0.218 
0.729 
0.210 
0.086 
0.071 
0.000 
0.357

Table. 11 
The F1 Score of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±10% of GEs.

iForest

OCSVM

Elliptic envelope

P1 
P2 
P3 
P4 
P5 
P6 
P7 
P8 
P9 
P10 
P11 
P12 
P13 
P14 
P15 
P16 
Ave

0.906 
0.880 
0.784 
0.930 
0.738 
0.260 
0.470 
0.653 
0.461 
0.588 
0.488 
0.588 
0.367 
0.633 
0.516 
0.682 
0.622

0.906 
0.944 
0.912 
0.958 
0.937 
0.705 
0.856 
0.957 
0.960 
0.928 
0.960 
0.934 
0.786 
0.975 
0.895 
0.990 
0.913

0.901 
0.929 
0.998 
0.949 
0.829 
0.280 
0.693 
0.756 
0.646 
0.856 
0.686 
0.955 
0.384 
0.858 
0.512 
0.039 
0.704

KNN

0.906 
0.924 
0.862 
0.943 
0.789 
0.262 
0.693 
0.571 
0.476 
0.799 
0.482 
0.856 
0.386 
0.765 
0.557 
0.418 
0.668

VAE

0.877 
0.936 
0.999 
0.964 
0.842 
0.283 
0.689 
0.746 
0.652 
0.870 
0.678 
0.977 
0.375 
0.856 
0.490 
0.000 
0.702

PCA

0.870 
0.937 
0.999 
0.956 
0.847 
0.263 
0.686 
0.716 
0.637 
0.861 
0.691 
0.976 
0.381 
0.853 
0.486 
0.000 
0.697

Table. 12 
The Selectivity of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±5% of GEs.

iForest

OCSVM

Elliptic envelope

P1 
P2 
P3 
P4 
P5 
P6 
P7 
P8 
P9 
P10 
P11 
P12 
P13 
P14 
P15 
P16 
Ave

0.919 
0.972 
0.990 
0.983 
0.972 
0.892 
0.949 
0.962 
0.966 
0.985 
0.967 
0.984 
0.957 
0.987 
0.981 
0.993 
0.966

0.826 
0.915 
0.954 
0.927 
0.925 
0.882 
0.936 
0.917 
0.923 
0.951 
0.923 
0.954 
0.945 
0.962 
0.971 
0.980 
0.931

0.926 
0.982 
0.997 
0.989 
0.981 
0.894 
0.974 
0.967 
0.983 
0.998 
0.974 
0.998 
0.958 
1.000 
0.990 
1.000 
0.976

KNN

0.916 
0.977 
0.989 
0.989 
0.978 
0.896 
0.978 
0.960 
0.950 
0.992 
0.956 
0.995 
0.956 
0.995 
0.985 
1.000 
0.970

VAE

0.917 
0.981 
0.998 
0.989 
0.979 
0.885 
0.967 
0.968 
0.979 
0.995 
0.978 
0.996 
0.959 
1.000 
0.993 
0.000 
0.912

PCA

0.913 
0.979 
0.998 
0.987 
0.977 
0.889 
0.969 
0.968 
0.978 
0.995 
0.977 
0.996 
0.957 
1.000 
0.991 
0.000 
0.911

GT

0.237 
0.414 
0.503 
0.686 
0.847 
0.192 
0.349 
0.185 
0.291 
0.552 
0.213 
0.676 
0.095 
0.522 
0.195 
0.717 
0.417

GT

0.573 
0.758 
0.694 
0.922 
0.913 
0.194 
0.619 
0.460 
0.549 
0.822 
0.551 
0.857 
0.176 
0.835 
0.470 
0.894 
0.643

GT

0.901 
0.980 
0.990 
0.984 
0.913 
0.883 
0.971 
0.954 
0.951 
0.980 
0.965 
0.992 
0.956 
0.996 
0.983 
0.998 
0.962

MT

0.237 
0.622 
0.656 
0.828 
0.898 
0.451 
0.690 
0.487 
0.641 
0.838 
0.657 
0.854 
0.592 
0.896 
0.795 
0.971 
0.694

MT

0.573 
0.829 
0.778 
0.955 
0.932 
0.491 
0.809 
0.703 
0.768 
0.946 
0.860 
0.932 
0.708 
0.955 
0.883 
0.977 
0.819

MT

0.901 
0.958 
0.971 
0.949 
0.897 
0.879 
0.942 
0.942 
0.940 
0.955 
0.943 
0.965 
0.948 
0.975 
0.970 
0.983 
0.945

NT

0.237 
0.498 
0.591 
0.782 
0.879 
0.332 
0.596 
0.414 
0.563 
0.775 
0.567 
0.818 
0.442 
0.845 
0.665 
0.945 
0.622

NT

0.573 
0.784 
0.739 
0.953 
0.923 
0.370 
0.751 
0.638 
0.721 
0.931 
0.804 
0.920 
0.550 
0.918 
0.799 
0.964 
0.771

NT

0.901 
0.960 
0.976 
0.959 
0.901 
0.878 
0.946 
0.944 
0.939 
0.956 
0.947 
0.972 
0.947 
0.975 
0.972 
0.986 
0.947

GLR

0.237 
0.622 
0.656 
0.828 
0.898 
0.451 
0.690 
0.487 
0.641 
0.838 
0.657 
0.854 
0.592 
0.896 
0.795 
0.971 
0.694

GLR

0.573 
0.829 
0.778 
0.955 
0.932 
0.491 
0.809 
0.703 
0.768 
0.946 
0.860 
0.932 
0.708 
0.955 
0.883 
0.977 
0.819

GLR

0.901 
0.958 
0.971 
0.949 
0.897 
0.879 
0.942 
0.942 
0.940 
0.955 
0.943 
0.965 
0.948 
0.975 
0.970 
0.983 
0.945

IQR

0.066 
0.495 
0.945 
0.658 
0.383 
0.069 
0.422 
0.257 
0.350 
0.711 
0.314 
0.837 
0.194 
0.872 
0.489 
0.990 
0.503

IQR

0.598 
0.893 
0.998 
0.936 
0.824 
0.113 
0.681 
0.789 
0.673 
0.932 
0.825 
0.977 
0.421 
0.961 
0.930 
0.995 
0.784

IQR

0.972 
0.997 
0.997 
0.997 
0.991 
0.894 
0.988 
0.978 
0.982 
0.991 
0.976 
0.995 
0.959 
0.994 
0.985 
0.995 
0.981

(10%) (on the training dataset 2). A similar pattern can be found in the 
performance of VAE and OCSVM relating to accuracy and F1 score. On 
P4 system, the performance of 5 methods (VAE, KNN, PCA, OCSVM, and 
Elliptic Envelope) improve with more training samples except for iForest 
on the P4 10% GE dataset.

By contrast, on P1 and P2 system, Elliptic Envelope, KNN, PCA, and 
iForest performed slightly poorer on training dataset 2 than on training

set 1. For example, the F1 score of Elliptic Envelope is 50.69% (5%) and 
90.14%  (10%)  on  the  training  dataset  1  and  50.1%  (5%)  and  89.9% 
(10%) on the training dataset 2 of P1 system, respectively. The F1 score 
of  iForest  decreased  from  52.22%  (5%)  and  90.56%  (10%)  to  50.5% 
(5%) and 89.6% (10%) when more training samples were used. On P3 
system with 5% GE, the reductions in the performance Elliptic Envelope, 
KNN, PCA, and iForest are more significant than those on the P1 and P2

---

<!-- PAGE 20 -->

D. Dobos et al.

Table. 13 
The Selectivity of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±10% of GEs.

iForest

OCSVM

Elliptic envelope

P1 
P2 
P3 
P4 
P5 
P6 
P7 
P8 
P9 
P10 
P11 
P12 
P13 
P14 
P15 
P16 
Ave

0.960 
0.987 
0.993 
0.991 
0.987 
0.914 
0.974 
0.982 
0.976 
0.991 
0.986 
0.991 
0.973 
0.992 
0.987 
0.995 
0.980

0.852 
0.924 
0.958 
0.930 
0.939 
0.892 
0.941 
0.917 
0.923 
0.963 
0.923 
0.959 
0.953 
0.963 
0.975 
0.980 
0.937

0.961 
0.987 
0.997 
0.992 
0.991 
0.926 
0.987 
0.990 
0.989 
0.999 
0.994 
0.998 
0.980 
1.000 
0.998 
1.000 
0.987

KNN

0.960 
0.987 
0.993 
0.993 
0.989 
0.917 
0.986 
0.984 
0.978 
0.996 
0.981 
0.996 
0.976 
0.998 
0.995 
1.000 
0.983

VAE

0.956 
0.989 
0.998 
0.995 
0.991 
0.921 
0.988 
0.990 
0.988 
0.999 
0.995 
0.998 
0.982 
1.000 
0.999 
0.000 
0.924

PCA

0.956 
0.989 
0.998 
0.994 
0.992 
0.921 
0.989 
0.990 
0.989 
0.999 
0.995 
0.997 
0.981 
1.000 
0.999 
0.000 
0.924

GT

0.966 
0.990 
0.992 
0.991 
0.925 
0.908 
0.988 
0.983 
0.972 
0.987 
0.992 
0.994 
0.980 
0.998 
0.995 
0.999 
0.979

MT

0.966 
0.972 
0.979 
0.962 
0.907 
0.891 
0.951 
0.965 
0.952 
0.961 
0.963 
0.968 
0.956 
0.978 
0.975 
0.984 
0.958

NT

0.966 
0.977 
0.984 
0.971 
0.912 
0.898 
0.960 
0.969 
0.953 
0.966 
0.968 
0.976 
0.959 
0.979 
0.979 
0.986 
0.963

GLR

0.966 
0.972 
0.979 
0.962 
0.907 
0.891 
0.951 
0.965 
0.952 
0.961 
0.963 
0.968 
0.956 
0.978 
0.975 
0.984 
0.958

IQR

0.998 
0.999 
0.997 
1.0 
0.997 
0.940 
0.993 
0.995 
0.992 
0.994 
0.995 
0.995 
0.985 
0.995 
0.995 
0.994 
0.9915

Fig.11. Nemenyi test results on Accuracy when comparing 6 ADMs to 5 statistical tests 
OCSVM > NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT 
MT, GLR> VAE, KNN, PCA, iForest, GT 
NT > iForest, GT.

system. VAE for example obtained 76.72% of OP on the training dataset 
1 while this method only obtained 57.5% of OP on the training dataset 2. 
To sum up, the size of training datasets may affect the performances 
of  ADMs  on  experimental  systems  with  different  significances.  Some 
methods obtained better results while some methods performed poorer 
when more training samples were used. When applying an ADM on a 
training dataset, the method tries to distinguish between GE and non-GE 
samples to form a detection-making strategy on test samples. Using more 
training samples may change the discriminative ability of the training 
data  that  affect  the  performance  of  the  detection-making  strategy  of 
ADMs.

4.4. The training and testing time

Table 8 shows the training time of 19 ADMs on the 16 datasets with 
±5% of GEs. The experiments were conducted on a PC with a Core i7 
processor and 128GB RAM. For iForest, LOF, OCSVM, Elliptic Envelope, 
KNN,  ECOD,  COPOD,  ABOD,  LODA,  Autoencoder,  VAE,  Deep  SVDD, 
PCA, COF, HBOS, in most cases their training times never exceed five 
minutes, except for OCSVM and COF on the P16 dataset, which took 896 
and 1230 s (or 15 and 20 min) for training respectively.

Meanwhile,  ROD,  SO-GAAL,  LMDD,  and  SOD  took  much  higher 
training  time  than  the  others,  requiring  a  training  time  of  357.037,

236.701, 2204.309, and 216.284 s on average, respectively. The training 
time  of  ROD  is  the  smallest  among  these  4  methods  on  the  P1-P15 
datasets.  In  detail,  for  the  P1  dataset,  ROD  took  around  2  s  for 
training while SO-GAAL, LMDD, and SOD required 65.76, 14.338, and 
15.822  s  respectively.  From  P2  to  P15,  SO-GAAL  required  at  most 
464.937 s (on P15) which is lower than the required training time of 
ROD on P15 by more than 200 s, while SOD had the highest training 
time at around 360 s on the P14 dataset. For the P16 dataset, SO-GAAL 
took  just  around  10  min  for  training,  while  ROD  and  SOD  required 
4176.322  and  1629.394  s,  which  is  higher  by  6.15  and  3.39  times 
compared to the time for training on the P15 dataset. Finally, the sets of 
training time of LMDD on the P1-P13 dataset were from 14 s to almost 
13 min, but on P14, P15, and P16 dataset the required times for training 
were more than 25,000 s or almost 7 h, which is the highest among all 
methods on all datasets.

Table 9 shows the testing time for the 19 ADMs on the 16 datasets. 
The methods which did not require more than 5 min for training also had 
small testing time. Even though SO-GAAL required from 1 to 7.73 min 
for training, it only required less than 1 s for testing on all datasets. For 
the ROD method, on P1 to P15, the required testing time was from more 
than 0.5 s to around 2 min. However, on the P16 dataset, the testing time 
of this method was up to 17 min. The testing time required for LMDD 
and SOD were comparable to the training time, especially for LMDD on

---

<!-- PAGE 21 -->

D. Dobos et al.

Fig. 12. Nemenyi test results on OP when comparing 6 ADMs to 5 statistical tests 
OCSVM > NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT 
MT, GLR> VAE, KNN, PCA, iForest, GT 
NT > iForest, GT.

Fig. 13. Nemenyi test results on Selectivity when comparing 6 ADMs to 5 statistical tests 
IQR, Elliptic Envelope > GT, iForest, NT, MT, GLR, OCSVM 
VAE, KNN, PCA > NT, MT, GLR, OCSVM 
GT, iForest > MT, GLR, OCSVM.

the P16 dataset which required roughly 7 h.

The reported training and testing time of ADMs on the 16 datasets 
demonstrate that these methods are practical when used to detect GEs.

4.5. Comparison with conventional methods

We chose the top 6 ADMs in the above experiments to compare with 
several conventional GED methods. Five statistical tests namely GT, MT, 
NT, IQR, and GLR were selected as the baselines. The statistics of MT GT, 
NT, and GLR were calculated based on uncertainties of streams provided 
in  the  original  studies  (see  Fig  S5-S20).  The  significant  level  of  these 
tests was set to 0.05. We did not compare with other serial elimination, 
serial  compensation,  and  collective  compensation  methods  because 
those methods aim to investigate the location of GEs on the measure-
ment data while ADMs output the binary results indicating whether GE 
presents  on  the  measurement  data  or  not.  We  did  not  compare  with 
other supervised ML methods such as the ensemble methods in Nguyen 
et al. (2020), Dobos et al. (2021) or probabilistic-based methods such as

Bayesian Network in Yuan et al. (2015) because those methods require 
ground  truth  information  of  GE  for  the  training  data  which  is  not 
necessary to train unsupervised ADMs. Tables 10-13 show the F1 Score 
and Selectivity of the top 6 ADMs and 5 statistical tests on the experi-
mental datasets. The Accuracy and OP of these methods can be found in 
Table.S.5-Table.S.8 in the Supplemental Material.

The  Friedman  test  shows  that  there  are  differences  in  the  perfor-
mances of the top 6 ADMs and the 5 statistical tests on all four perfor-
mance  metrics.  Figs.  11-14  show  the  Nemenyi  post-hoc  test  when 
comparing each pairwise of experimental methods. It can be seen that 
OCSVM ranks first, followed by MT, GLR, NT, IQR, and Elliptic Envelop 
while PCA, iForest, and GT are the 3 poorest methods on Accuracy, F1 
score, and OP.

For  F1  Score,  Accuracy,  and  OP,  OCSVM  is  better  than  NT,  IQR, 
Elliptic Envelope, VAE, KNN, PCA, iForest, and GT. MT and GLR perform 
exactly  similar  and  are  better  than  VAE,  KNN,  PCA,  iForest,  and  GT. 
While NT is better than iForest and GT and there are no statistical dif-
ferences in the performances of MT, GLR, NT, IQR, and Elliptic Envelop.

---

<!-- PAGE 22 -->

D. Dobos et al.

Fig. 14. Nemenyi test results on F1 Score when comparing 6 ADMs to 5 statistical tests 
OCSVM > NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT 
MT, GLR> VAE, KNN, PCA, iForest, GT 
NT > iForest, GT.

Table A1 
Information  of  experimental  datasets  (with  ±5%  of  GEs  or  ±10%  of  GEs) 
generated from 16 systems.

# of training instances

# of testing instances

# of dimensions

P1 
P2 
P3 
P4 
P5 
P6 
P7 
P8 
P9 
P10 
P11 
P12 
P13 
P14 
P15 
P16

4000 
7000 
13,000 
7000 
9000 
8000 
11,000 
12,000 
13,000 
14,000 
13,000 
13,000 
17,000 
25,000 
29,000 
51,000

4000 
7000 
13,000 
7000 
9000 
8000 
11,000 
12,000 
13,000 
14,000 
13,000 
13,000 
17,000 
25,000 
29,000 
51,000

3 
6 
12 
6 
8 
7 
10 
11 
12 
13 
12 
12 
16 
24 
28 
50

On average, OCSVM obtained 85.9% and 91.3% for F1 Score on 5% and 
10%  GE  dataset  respectively.  Those  values  are  about  15%  and  10% 
better  than  the  average  values  of  the  second-best  methods  (MT  and 
GLR). On 5% GE datasets, OCSVM performed poorer than MT and GLR 
on  P5  and  P10  system  only.  By  contrast,  iForest,  GT,  KNN,  and  PCA 
obtained  38.1%,  41.7%,  41.4%,  and  35.7%  of  F1  Score  on  average. 
Although  the  performances  of  those  methods  improved  on  10%  GE 
datasets, they are still the poorest among all 10 experimental methods. 
For Selectivity, IQR and Elliptic Envelope are better than GT, iForest, 
NT, MT, GLR, and OCSVM based on the Nemenyi test. Meanwhile, VAE, 
KNN, and PCA are better than NT, MT, GLR, and OCSVM; GT and iForest 
are better than MT, GLR, and OCSVM. OCSVM predicted the presence of 
GE on non-GE samples a little more than some methods, resulting in its 
slightly low value of Selectivity (Precision). The difference between the 
Selectivity of OCSVM compared to those of the best ADMs (IQR) is about 
5% only. IQR is the confident method in which its Selectivity is 98.1% 
and 99.15% on average on 5% and 10% GE datasets. Elliptic Envelop 
performed  well  when  considering  the  Selectivity  as  this  method  ob-
tained 97.6% and 98.7% on average on 5% and 10% GE datasets. The 
NT, MT, and GLR performed poorer than all ADMs except OCSVM. That 
means those statistical tests have a strong tendency to label as positive (i. 
e., has GE) a sample that is negative (i.e., has no GE).

To conclude, OCSVM, MT, and GLR are the top three methods in the

experiments  concerning  OP,  F1  Score,  and  Accuracy.  However,  these 
methods label a sample as positive a little more than the other methods 
like  IQR  and  Elliptic  Envelop,  resulting  in  slightly  lower  values  of 
Selectivity (Precision).

The ADMs can be effectively used to detect GEs on the measurement 
data since two ADMs namely OCSVM and Elliptic Envelop outperform 
the others as well as the statistical tests. It is noted that ADMs can be 
used  if  historical  measurement  data  is  available,  making  ADMs  more 
practical  than  supervised  ML  methods  for  the  GED  task  (Reddy  and 
Mavrovouniotis, 1998) (Nguyen et al., 2020) since labelling the training 
samples to train supervised ML (i.e., associating each measurement data 
with  GE  information)  requires  huge  cost  and  effort.  It  should  also  be 
noted  that  the  statistical  tests  require  uncertainty  estimation  of  each 
stream in the system based on experts’  input and are therefore disad-
vantageous compared to ADMs.

Although OCSVM outperforms the others on F1 Score, Accuracy, and 
OP,  this  method  outputted  a  higher  value  of  false  positive  than  the 
others, which makes this method less reliable because of labelling non- 
GE  samples  as  GE  samples.  This  also  happened  with  MT  and  GLR’s 
outputs.

5. Conclusions

In this paper, we have introduced an application of ADMs to detect 
GEs  on  measurement  data  when  historical  data  is  available.  We  first 
reviewed the developments of GE techniques including statistical tests, 
serial  elimination,  serial  compensation,  collective  compensation 
methods, and several ML-based methods. We also conducted an inten-
sive review of ML-based and DL-based ADMs. The experimental frame-
work was introduced with several steps: data preparation, training data 
generation, training a GED model, and detecting on testing data.

The  experiments  were  conducted  with  19  selected  ADMs  on  syn-
thetic datasets generated from 16 systems in the literature. We gener-
ated 16 training datasets and 32 testing datasets with 5% and 10% of GE 
on each stream in each system. We used 4 performance metrics namely 
Accuracy, Overall Power (OP), Selectivity, and F1 Score to report the 
performance of the 19 ADMs on the testing datasets.

The experimental results indicate that:

• The top 6 ADMs including OCSVM, Elliptic Envelop, KNN, PCA, VAE, 
and iForest were obtained from the experimental results and Nem-
enyi test results. OCSVM outperformed the other ADMs based on OP, 
Accuracy, and F1 Score. OCSVM achieved slightly lower Selectivity

---

<!-- PAGE 23 -->

D. Dobos et al.

Table A2 
Abbreviations used in the paper.

Abbreviation  Meaning

Abbreviation  Meaning

GE

GED

ML

ADM

DL 
AI

Gross Error

SOD

Gross Error Detection

OCGAN

Machine Learning

LODA

Anomaly Detection 
Method 
Deep Learning 
Artificial Intelligence

HBOS

KNN 
SO-GAAL

MGE

Multiple Gross Error

Deep SVDD

GT 
NT

MT 
GLR

PCA

PCO

GMM

OCSVM

SVDD

PCA

VAE

LOF 
ABOD

ROD

COF

LMDD

ECOD

COPOD

Global Test 
Constraint Test or 
Nodal Test 
Measurement Test 
Generalized Likelihood 
Ratio 
Principal Component 
Analysis 
Particle Swarm 
Optimization 
Gaussian Mixture 
Model 
One-class Support 
Vector Machine 
Support Vector Data 
Description 
Principal Component 
Analysis 
Variational 
Autoencoder 
Local Outlier Factor 
Angle-Based Outlier 
Detection 
Rotation-based Outlier 
Detection 
Connectivity-based 
Outlier Factor 
Linear Method for 
Deviation Detection 
Empirical-Cumulative- 
distribution-based 
Outlier Detection 
Copula-based Outlier 
Detector

DR 
GAN

IQR 
RNN

DBN

CNN

ALAD

CSI

iForest

OP

TP

FP 
FN

TN

df

Ave

CD

Subspace Outlier 
Degree 
One-class Generative 
Adversarial Network 
Lightweight online 
detector of anomalies 
Histogram-based 
Outlier Score 
K-Nearest Neighbours 
Single-Objective 
Generative Adversarial 
Active Learning 
Deep Support Vector 
Data Description 
Data Reconciliation 
Generative Adversarial 
Networks 
Interquartile Range 
Recurrent Neural 
Network 
Deep Belief Network

Convolutional Neural 
Network 
Adversarially Learned 
Anomaly Detection 
Contrasting Shifted 
instances 
Isolation Forest

Overall power

True Positive

False Positive 
False Negative

True Negative

Degrees of freedom

Average

Critical Difference

a subjective opinion from experts and is therefore not applicable to 
automated AD. However, when the historical data is not available to 
train ADMs, MT or GLR should be the first choice for applications.  
• Applying  data  transformation  to  the  measurement  data  before 
training with an ADM can increase the performance of some ADM, 
especially the worst-performance ones. In this study, we applied two 
data transformation and dimension reduction methods namely PCA 
and Random Projection to the measurement data. Experimental re-
sults showed that the performances of some ADMs improved with 
different significances. In practice, the data transformation method 
and its hyper-parameters can be determined by evaluating the per-
formance of ADM on a validation set.

• The size of the training data affects the performance of the ADMs to 
varying degrees. In some methods like OCSVM or VAE, using more 
training samples to train an ADM could improve its performance. On 
the other hand,  the performances of some methods like iForest  or 
PCA are downgraded when more training samples were used.

Some  future  work  can be considered  (i) searching  for the  optimal 
hyper-parameters of an ADM on a particular dataset to further improve 
its performance (ii) exploring approaches to reduce the high false pos-
itive of some ADMs to make their detection results more reliable (iii) 
developing ADMs-based ensemble to obtain better results than using a 
single ADM.

CRediT authorship contribution statement

Daniel Dobos: Methodology, Data curation, Writing – original draft. 
Tien  Thanh  Nguyen:  Conceptualization,  Methodology,  Writing  – 
original  draft,  Supervision.  Truong  Dang:  Validation,  Visualization. 
Allan Wilson: Methodology, Supervision, Writing –  review & editing. 
Helen Corbett: Validation, Writing – review & editing. John McCall: 
Methodology,  Supervision,  Project  administration.  Phil  Stockton: 
Conceptualization, Project administration, Writing – review & editing.

Declaration of Competing Interest

The authors declares that they have no conflict of interest.

RP

Random Projection

Data will be made available on request.

Data availability

than several ADMs however this was not sufficient to undermine its 
overall performance.

• We observed the sensitivity of KNN and PCA based on their perfor-
mances in the experiments. Their performance should be evaluated 
on  a  validation  set  before  deciding  whether  they  are  selected  for 
applications.  Besides,  methods  like  ECOD  and  COPOD  performed 
poorly because they are ineffective in detecting dependency anom-
alies. These methods thus should not be used to detect the GEs for 
systems 
relationships  between  stream 
variances.

including  dependent

• The  ADMs  can  potentially  be  applied  to  detect  GEs  on  the  mea-
surement  data  when  historical  data  is  available.  Based  on  the 
experimental results, OCSVM should be the first choice for GED ap-
plications, especially for linear systems.

• We compared the top 6 ADMs to the 5 statistical tests namely IQR, 
NT,  MT,  GLR,  and  GT.  Experimental  results  showed  that  OCSVM, 
MT, and GLR are the top 3 methods based on OP, Accuracy, and F1 
Score. Like OCSVM, MT, and GLR obtained slightly high values of 
false positive that make their detection results slightly less reliable. 
The statistical tests need the information of balance equations and 
information uncertainty in the calculation, which is usually based on

Acknowledgement

This  work  was  supported  by  Innovate  UK  [grant  number

KTP011488].

Appendix

Supplementary materials

Supplementary material associated with this article can be found, in

the online version, at doi:10.1016/j.compchemeng.2023.108263.

References

Abdallah, A., Maarof, M.A., Zainal, A., 2016. Fraud detection system: a survey. J. Netw.

Comput. Appl. 68, 90–113.

Aggarwal, C.C., 2017. Proximity-based outlier detection. Outlier Analysis, pp. 111–147. 
Akcay, S., Atapour-Abarghouei, A., Breckon, T.P., 2018. GANomaly: semi supervised 
anomaly detection via adversarial training. In: Asian Conference on Computer 
Vision, pp. 622–637.

---

<!-- PAGE 24 -->

D. Dobos et al.

Almardeny, Y., Boujnah, N., Grant, F., 2020. A novel outlier detection method for

Kim, J., Scott, C.D., 2012. Robust kernel density estimation. J. Mach. Learn. Res. 13,

multivariate data. IEEE Trans. Knowl. Data Eng. 34, 4052–4062.

2529–2565.

Amruthnath, N., Gupta, T., 2018. A research study on unsupervised machine learning 
algorithms for early fault detection in predictive maintenance. In: International 
Conference on Industrial Engineering and Applications, pp. 355–361.

Angiulli, F., Pizzuti, C., 2002. Fast outlier detection in high dimensional spaces. In:

European Conference on Principles of Data Mining and Knowledge Discovery, 
pp. 15–27.

Arning, A., Agrawal, R., Raghavan, P., 1996. A linear method for deviation detection in

large databases. In: Proceedings of the Second International Conference on 
Knowledge Discovery and Data Mining, pp. 164–169.

Aytekin, C., Ni, X., Cricri, F., Aksu, E., 2018. Clustering and unsupervised anomaly

detection with l2 normalized deep auto-encoder representations. In: International 
Joint Conference on Neural Networks (IJCNN), pp. 1–6.

Bakar, Z.A., Mohemad, R., Ahmad, A., Deris, M.M., 2006. A comparative study for outlier 
detection techniques in data mining. In: IEEE Conference on Cybernetics and 
Intelligent Systems, pp. 1–6.

Breunig, M.M., Kriegel, H.P., Ng, R.T., Sander, J., 2000. LOF: identifying density-based 
local outliers. In: ACM SIGMOD International Conference on Management of Data, 
pp. 93–104.

E. Candes, X. Li, Y. Ma, J. Wright. Robust principal component analysis? Recovering low- 
rank matrices from sparse errors, IEEE Sensor Array and Multichannel Signal 
Processing Workshop. (2010) 201–204.

Carrera, D., Boracchi, G., Foi, A., 2015. Detecting anomalous structures by convolutional 
sparse models. In: International Joint Conference on Neural Networks (IJCNN), 
pp. 1–8.

Cerri, O., Nguyen, T.Q., Pierini, M., Spiropulu, M., Vlimant, J.R., 2019. Variational

autoencoders for new physics mining at the large hadron collider. J. High Energy 
Phys. 36.

Chalapathy, R., Menon, A.K., Chawla, S., 2017. Robust, deep and inductive anomaly

detection. Mach. Learn. Knowl. Disc. Databases 36–51.

Chandola, V., Banerjee, A., Kumar, V., 2009. Anomaly detection: a survey. ACM Comput.

Surv. 41.

Congli, M., Hongye, S., Jian, C., 2006. An NT-MT combined method for gross error

detection and data reconciliation. Chin. J. Chem. Eng. 14, 592–596.

Crowe, C.M., Garcia Campos, Y.A., 1983. Reconciliation of process flow rates by matrix

projection part I: linear case. Am. Inst. Chem. Eng. J. 29, 881–888.

Crowe, C.M., 1989. Test of maximum power for detection of gross errors in process

constraints. Am. Inst. Chem. Eng. J. 35, 869–872.

do Valle, E.C., Kalid, R.A., Secchi, A.R., Kiperstok, A., 2018. Collection of benchmark test 
problems for data reconciliation and gross error detection and identification. 
Comput. Chem. Eng. 111, 134–148.

Dobos, D., Nguyen, T.T., McCall, J., Wilson, A., Stockton, P., Corbett, H., 2021. Weighted 
ensemble of gross error detection methods based on particle swarm optimization. In: 
Proceedings of the Genetic and Evolutionary Computation Conference Companion, 
pp. 307–308.

Erfani, S.M., Rajasegarar, S., Karunasekera, S., Leckie, C., 2016. High-dimensional and 
large-scale anomaly detection using a linear one-class SVM with deep learning. 
Pattern Recognit. 58, 121–134.

Fujimaki, R., Yairi, T., Machida, K., 2005. An approach to spacecraft anomaly detection 
problem using kernel feature space. In: Proceedings of the Eleventh ACM SIGKDD 
International Conference on Knowledge Discovery in Data Mining, pp. 401–410. 
Garcia, S., Herrera, F., 2008. An extension on statistical comparisons of classifiers over 
multiple data sets for all pairwise comparisons. J. Mach. Learn. Res. 9, 2579–2596. 
Gerber, E.F., Auret, L., Aldrich, C., 2014. The application of classification methods to the 
gross error detection problems. In: Proceedings of the 19th World Congress The 
international federation of Automatic Control.

Golan, I., El-Yaniv, R., 2018. Deep anomaly detection using geometric transformations.

Adv. Neural Inf. Process. Syst. 31.

Goldstein, M., Dengel, A., 2012. Histogram-based outlier score (HBOS): a fast

unsupervised anomaly detection algorithm. In: 35th German Conference on Artificial 
Intelligence (KI), pp. 59–63.

Gong, D., Liu, L., Le, V., Saha, B., Mansour, M., Venkatesh, S., et al., 2019. Memorizing

normality to detect anomaly: memory-augmented deep autoencoder for 
unsupervised anomaly detection. In: International Conference on Computer Vision 
(ICCV), pp. 1705–1714.

Haakon, R., Augustin, S., Jennifer, R., Christophe, D., 2007. Sensitivity of PCA for traffic 
anomaly detection. SIGMETRICS Perform. Eval. Rev. 35 (1), 109–120. June.  
Hardin, J., Rocke, D., 2004. Outlier detection in the multiple cluster setting using the

minimum covariance determinant estimator. Comput. Stat. Data Anal. 44, 625–638.

Hinton, G., Deng, L., Yu, D., Dahl, G., Mohamed, A., Jaitly, N., 2012. Deep neural

networks for acoustic modelling in speech recognition. Signal Process. Magazine. 
H. Hojjati, T.K.K. Ho, N. Armanfard, Self-supervised anomaly detection: a survey and

outlook, arXiv:2205.05173 [cs]. (2022).

Huang, F.J., LeCun, Y., 2006. Large-scale learning with SVM and convolutional for 
generic object categorization. In: Conference on Computer Vision and Pattern 
Recognition, pp. 284–291.

Jiang, X., Liu, P., Li, Z., 2014. Data reconciliation and gross error detection for

operational data in power plants. Energy 75, 14–23.

Johnson, W., Lindenstrauss, J., 1984. Extensions of Lipschitz mapping into Hilbert space. 
In: Conference in Modern Analysis and Probability, Contemporary Mathematics, 
pp. 189–206.

Jordache, C., Narashimhan, S., 1999. Data Reconciliation and Gross Error Detection. An

Intelligent Use of Process Data. Gulf Professional Publishing.

Keller, J.-Y., Darouach, M., Krzakala, G., 1994. Fault detection of multiple biases or

process leaks in linear steady state systems. Comput. Chem. Eng. 18, 1001–1004.

D.P. Kingma, M. Welling, An introduction to variational autoencoders, arXiv.1906.02691

[cs]. (2019).

Kriegel, H.P., Schubert, M., Zimek, A., 2008. Angle-based outlier detection in high- 
dimensional data. In: ACM SIGKDD International Conference on Knowledge 
Discovery and Data Mining, pp. 444–452.

Kriegel, H.P., Kroger, P., Schubert, E., Zimek, A., 2009. Outlier detection in axis-parallel

subspaces of high dimensional data. Lecture Notes in Computer Science, 
pp. 831–838.

Krizhevsky, A., Sutskever, I., Hinton, G.E., 2012. ImageNet classification with deep

convolutional neural networks. Commun. ACM 60, 84–90.

Laurikkala, J., Juhola, M., Kentala, E., 2000. Informal identification of outliers in 
medical data. In: Fifth International Workshop on Intelligent Data Analysis in 
Medicine and Pharmacology, pp. 20–24.

LeCun, Y., Bengio, Y., Hinton, G., 2015. Deep learning. Nature 521, 436–444. 
Li, Z., Zhao, Y., Botta, N., Ionescu, C., Hu, X., 2020. Copod: copula-based outlier

detection. In: IEEE International Conference on Data Mining (ICDM), 
pp. 1118–1123.

Li, C.L., Sohn, K., Yoon, J., Pfster, T., 2021. Cutpaste: self-supervised learning for

anomaly detection and localization. In: Computer Vision and Pattern Recognition 
(CVPR), pp. 9659–9669.

Li, Z., Zhao, Y., Hu, X., Botta, N., Ionescu, C., Chen, G., 2022. Ecod: unsupervised outlier 
detection using empirical cumulative distribution functions. In: IEEE Transactions on 
Knowledge and Data Engineering.

Liu, F.T., Ting, K., Zhou, Z.H., 2009. Isolation forest. In: IEEE International Conference

on Data Mining, pp. 413–422.

Liu, Y., Li, Z., Zhou, C., Jiang, Y., Sun, J., Wang, M., et al., 2020. Generative adversarial 
active learning for unsupervised outlier detection. IEEE Trans. Knowl. Data Eng. 32, 
1517–1528.

Liu, B., Wang, D., Lin, K., Tan, P.N., Zhou, J., 2021. RCA: a deep collaborative

autoencoder approach for anomaly detection. In: International Joint Conference on 
Artificial Intelligence (IJCAI), pp. 1505–1511.

Loyola-Fuentes, J., Smith, R., 2019. Data reconciliation and gross error detection in 
crude oil pre-heat trains undergoing shell-side and tube-side fouling deposition. 
Energy 183, 368–384.

Lu, W., Cheng, Y., Xiao, C., Chang, S., Huang, S., Liang, B., et al., 2017. Unsupervised 
sequential outlier detection with deep architectures. IEEE Trans. Image Process. 26, 
4321–4330.

Mah, R.S.H., Tamhane, A.C., 1982. Detection of gross errors in process data. Am. Inst.

Chem. Eng. J. 28, 828–830.

Mah, R.S.H., Stanley, G., Downing, D., 1976. Reconciliation and rectification of process

flow and inventory data. Ind. Eng. Chem. Process Des. Dev. 15, 175–183. 
Narasimhan, S., Mah, R., 1987. Generalized likelihood ratio method for gross error

identification. Am. Inst. Chem. Eng. J. 33, 1514–1521.

Nguyen, T.T., Dang, M.T., Liew, A.W.C., Bezdek, J.C., 2019. A weighted multiple

classifier framework based on random projection. Inf. Sci 490, 36–58.

Nguyen, T.T., McCall, J., Wilson, A., Ocheil, L., Corbett, H., Stockton, P., 2020. Evolved 
ensemble of detectors for gross error detection. In: Proceedings of the 2020 Genetic 
and Evolutionary Computation Conference Companion, pp. 281–282.

Nogita, S., 1972. Statistical test and adjustment of process data. IEC Proc. Des. Dev. 
P. Oza, V.M. Patel, One-class convolutional neural network, arXiv:1901.08688v1 [cs].

(2019).

Patcha, A., Park, J.M., 2007. An overview of anomaly detection techniques: existing

solutions and latest technological trends. Comput. Netw. 51, 3448–3470. 
Pedregosa, F., 2011. Scikit-learn: machine Learning in Python. J. Mach. Learn. Res.

(JMLR) 12, 2825–2830.

Perera, P., Nallapati, R., Xiang, B., 2019. OCGAN: one-class novelty detection using 
GANs with constrained latent representations. In: Computer Vision and Pattern 
Recognition, pp. 2893–2901.

Pevny, T., 2016. LODA: lightweight on-line detector of anomalies. Mach. Learn. 102,

275–304.

Pidhorskyi, S., Almohsen, R., Adjeroh, D.A., Doretto, G., 2018. Generative probabilistic 
novelty detection with adversarial autoencoders. In: International Conference on 
Neural Information Processing Systems, pp. 6823–6834.

Prata, D.M., Schwaab, M., Lima, E.L., Pinto, J.C., 2010. Simultaneous robust data

reconciliation and gross error detection through particle swarm optimisation for an 
industrial polypropylene reactor. Chem. Eng. Sci. 65, 4943–4954.

Principi, E., Vesperini, F., Squartini, S., Piazza, F., 2017. Acoustic novelty detection with 
adversarial autoencoders. In: International Joint Conference on Neural Networks 
(IJCNN).

Reddy, V.N., Mavrovouniotis, M.L., 1998. An input-training Neural Network approach 
for gross error detection and sensor replacement. Chem. Eng. Res. Des. 76, 478–489. 
Reilly, P., Carpani, R., 1963. Application of statistical theory of adjustments to material 
balances. In: Proceedings of the 13th Canadian chemical engineering conference.

Ripps, D.L., 1965. Adjustment of Experimental Data. Chem. Eng. Prog. Symp. 
Rollins, D., Davis, J., 1992. Unbiased estimation of gross errors in process measurements.

Am. Inst. Chem. Eng. J. 38, 563–572.

Romagnoli, J.A., Stephanopolous, G., 1981. Rectification of process measurement data in

the presence of gross errors. Chem. Eng. Sci.

Rosenberg, J., Mah, R.S.H., Iordache, C., 1987. Evaluation of schemes for detecting and

identifying gross errors in process data. Ind. Eng. Chem. Res. 26, 555–564. 
Rousseeuw, P., Driessen, K., 1999. A fast algorithm for the minimum covariance

determinant estimator. Technometrics 41, 212–223.

---

<!-- PAGE 25 -->

D. Dobos et al.

Ruff, L., Vandermeulen, R., Goernitz, N., Deecke, L., Siddiqui, S.A., Binder, A., et al., 
2018. Deep one-class classification. In: International Conference on Machine 
Learning, pp. 4393–4402.

Ruff, L., Kauffmann, J.R., Vandermeulen, R.A., Montavon, G., Samek, W., Kloft, M., et al.,

2021. A unifying review of deep and shallow anomaly detection. Proc. IEEE 109. 
S´anchez, M., Romagnoli, J., Jiang, Q., 1999. Simultaneous estimation of biases and leaks

in process plants. Comput. Chem. Eng. 23, 841–857.

Sabokrou, M., Khalooei, M., Fathy, M., Adeli, E., 2018. Adversarially learned one-class 
classifier for novelty detection. In: Computer Vision and Pattern Recognition, 
pp. 3379–3388.

Schlegl, T., Seebock, P., Waldstein, S.M., Langs, G., Schmidt-Erfurth, U., 2019. f-

AnoGAN: fast unsupervised anomaly detection with generative adversarial networks. 
Med. Image Anal. 54.

Shen, L., Li, Z., Kwok, J., 2020. Timeseries anomaly detection using temporal

hierarchical one-class network. Adv. Neural Inf. Process. Syst. 33, 13016–13026. 
Shyu, M.L., Chen, S.C., Sarinnapakorn, K., Chang, L., 2003. A novel anomaly detection 
scheme based on principal component classifier. In: Proceedings of International 
Conference on Data Mining.

Songqiao, H., Xiyang, H., Hailiang, H., Mingqi, J., Yue, Z., 2022. ADBench: anomaly 
detection benchmark. In: Neural Information Processing Systems (NeurIPS).

Tack, J., Mo, S., Jeong, J., Shin, J., 2020. CSI: novelty detection via contrastive learning

on distributionally shifted instances. In: International Conference on Neural 
Information Processing Systems, pp. 11839–11852.

Tong, H., Crowe, C.M., 1995. Detection of gross errors in data reconciliation by Principal

component analysis. Am. Inst. Chem. Eng. J. 41, 1712–1722.

Wang, F., Jia, X.-p., Zheng, S.-q., Yue, J.-c., 2004. An improved MT-NT method for gross 
error detection and data reconciliation. Comput. Chem. Eng. 28, 2189–2192. 
Wang, D., Yeung, D., Tsang, E., 2007. Structured one-class classification. IEEE Trans.

Syst. Man Cybern. 36, 1283–1295.

Weiss, K., Khoshgoftaar, T.M., Wang, D., 2016. A survey of transfer learning. J. Big Data

3.

J. Weston, S. Chopra, A. Bordes, Memory networks, abs/1410.3916 [cs]. (2015). 
Wu, Y., Lin, Y., Zhou, Z., Bolton, D.C., Liu, J., Johnson, P., 2019. Deep detect: a cascaded 
region-based densely connected network for seismic event detection. IEEE Trans. 
Geosci. Remote Sens. 57, 62–75.

Wu, P., Liu, J., Shen, F., 2020. A deep one-class neural network for anomalous event

detection in complex scenes. IEEE Trans. Neural Netw. Learn. Syst. 31, 2609–2622. 
Yang, Y., Ten, R., Jao, L., 1995. A study of gross error detection and data reconciliation in

process industries. Comput. Chem. Eng. 19, 217–222.

Yuan, Y., Khatibisepehr, S., Huang, B., Li, Z., 2015. Bayesian method for simultaneous

gross error detection and data reconciliation. Am. Inst. Chem. Eng. J. 61, 
3232–3248.

Zenati, H., Romain, M., Foo, C.S., Lecouat, B., Chandrasekhar, V.R., 2018. Adversarially 
learned anomaly detection. In: IEEE International Conference on Data Mining 
(ICDM), pp. 727–736.

Zhang, X., Mu, J., Liu, H., Zong, L., Li, Y., 2022. Deep anomaly detection with self-

Tamhane, A.C., Iordache, C., Mah, R.S.H., 1988. A Bayesian approach to gross error

supervised learning and adversarial training. Pattern Recognit. 121.

detection in chemical process data- Part I: model Development. Chemometr. Intell. 
Lab. Syst. 4, 33–45.

Tang, J., Chen, Z., Fu, A.W.C., Cheung, D.W., 2002. Enhancing effectiveness of outlier 
detections for low density patterns. Advances in Knowledge Discovery and Data 
Mining, pp. 535–548.

Tax, D.M., Duin, R.P., 2004. Support vector data description. Mach. Learn. 54, 45–66.

Zhao, Y., Nasrullah, Z., Li, Z., 2019. PyOD: a python toolbox for scalable outlier

detection. J. Mach. Learn. Res. (JMLR) 20, 1–7.

Zhou, C., Paffenroth, R.C., 2017. Anomaly detection with robust deep autoencoders. In: 
ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, 
pp. 665–674.

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

ComputersandChemicalEngineering175(2023)108263
Contents lists available at ScienceDirect
Computers and Chemical Engineering
journal homepage: www.elsevier.com/locate/compchemeng
A comparative study of anomaly detection methods for gross error
detection problems
Daniel Dobosa, Tien Thanh Nguyena,*, Truong Danga, Allan Wilsonb, Helen Corbettb,
John McCalla, Phil Stocktonb
aNational Subsea Centre, Robert Gordon University, Aberdeen, UK
bAccord ESL, Aberdeen, UK
A R T I C L E I N F O A B S T R A C T
Keywords: The chemical industry requires highly accurate and reliable measurements to ensure smooth operation and
Gross error detection effective monitoring of processing facilities. However, measured data inevitably contains errors from various
Machine learning sources. Traditionally in flow systems, data reconciliation through mass balancing is applied to reduce error by
Anomaly detection
estimating balanced flows. However, this approach can only handle random errors. For non-random errors
Deep Learning
(called gross errors, GEs) which are caused by measurement bias, instrument failures, or process leaks, among
others, this approach would return incorrect results. In recent years, many gross error detection (GED) methods
have been proposed by the research community. It is recognised that the basic principle of GED is a special case
of the detection of outliers (or anomalies) in data analytics. With the developments of Machine Learning (ML)
research, patterns in the data can be discovered to provide effective detection of anomalous instances. In this
paper, we present a comprehensive study of the application of ML-based Anomaly Detection methods (ADMs) in
the GED context on a number of synthetic datasets and compare the results with several established GED ap-
proaches. We also perform data transformation on the measurement data and compare its associated results to
the original results, as well as investigate the effects of training size on the detection performance. One class
Support Vector Machine outperformed other ADMs and five selected statistical tests for GED on Accuracy, F1
Score, and Overall Power while Interquartile Range (IQR) method obtained the best selectivity outcome among
the top 6 AMDs and the five statistical tests. The results indicate that ADMs can potentially be applied to GED
problems.
1. Introduction Reconciliation (DR) emerged in the mid-1960s and since then it has been
applied to many areas such as the chemical and energy industries
In the chemical industry, highly accurate and reliable measurements (Loyola-Fuentes and Smith, 2019). Established data reconciliation
play an important role in process condition monitoring, control, and techniques use mathematical methods, such as least-squares, to adjust
operational optimisation. Efficiency analysis and improved measure- measurements utilising process model equations such as equilibrium
ment accuracy lead not only to more profitable operations but can also equations and conservation laws (Jordache and Narashimhan, 1999).
be useful for detecting operational faults. Unfortunately, due to the Those data points that require to be adjusted more than an expected
nature of measurement, measured data inevitably contains errors from amount are flagged up as potential errors for further investigation.
several sources such as power supply fluctuations, network transmission It is widely recognized that the techniques of reconciliation work
and signal conversion noise, analog input filtering, and changes in under the assumption that only random errors are present in the data. If
ambient conditions (Jordache and Narashimhan, 1999). We describe non-random errors (called gross errors, GEs) caused by, for example,
this type of error as random measurement error. It generally has a instrument failure, measurement bias, or process leaks, are also present,
normal distribution with zero mean and known variance. the reconciled result can be very inaccurate and even infeasible (Jord-
Data reconciliation aims to eliminate random errors by reconciling ache and Narashimhan, 1999). Detecting GEs is thus an important step
measurements to process constraints e.g., mass or energy balance. Data before obtaining final reconciled estimates.
* Corresponding author.
E-mail address: t.nguyen11@rgu.ac.uk (T.T. Nguyen).
https://doi.org/10.1016/j.compchemeng.2023.108263
Received 8 January 2023; Received in revised form 17 March 2023; Accepted 17 April 2023
Availableonline19April2023
0098-1354/©2023TheAuthors.PublishedbyElsevierLtd.ThisisanopenaccessarticleundertheCCBYlicense(http://creativecommons.org/licenses/by/4.0/).

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
In the past years, several gross error detection (GED) methods were us to conduct an extensive review of the ADMs and evaluate their per-
introduced and most of them are based on statistical tests. The first formances when solving the problem of GED so as to explore their po-
statistical GED method was proposed by Reilly and Carpani (1963) in tential in practical GED applications.
1963. Since then, further methods such as the measurement test (Crowe Our contributions are as follows:
and Garcia Campos, 1983), and the nodal test (Mah et al., 1976) have
been proposed and widely applied. Although statistical tests are widely • It is recognized that there are already published systems that aim at
used by industries, two of their obvious shortcomings should be noticed. creating diverse benchmarks for DR and GED (do Valle et al., 2018),
First, the statistical tests work on process data which is corrected with however, they have been used effectively for conventional ap-
the help of steady-state material and balance models of the process proaches without focusing on ML/DL as well as any comparisons of
(Jordache and Narashimhan, 1999). In the existing literature, GED and existing methods. To apply ADMs to the problem of GED, training
DR models work under the assumption that model equations capture the data is required from which to exploit the pattern of gross errors. To
process without any mathematical error. In practice, however, the our knowledge, there is a lack of training datasets for the problem of
models could be inaccurate, highly likely leading to uncertainties in GED in the literature which prevents the application of ADMs to this
states which violate the underlying assumption. Moreover, statistical problem. In this study, we generate a number of measurement
tests for GED only look at a snapshot in time but there are patterns in datasets, including training and testing data, associated with 16
data that can help to understand how a system or a particular meter is systems introduced in the literature.
performing over time. With the help of Machine Learning (ML) ap- • We conduct an extensive review of existing ADMs based on ML and
proaches, patterns in data can be discovered to obtain useful knowledge DL. The main approaches in the literature will be delineated and
for decision-making. While improving upon statistical GEDs, new ap- examples for each approach will be provided. Our review also
proaches from Machine Learning (ML) such as Neural Networks (Reddy highlights the main challenges currently faced and potential research
and Mavrovouniotis, 1998) and ensembles of GE detectors (Nguyen directions.
et al., 2020), have also been developed and many of them have proved to • We propose a learning system to detect GEs by using ADMs. Our
be suitable for applications. From this point of view, this paper aims to model describes a data pipeline consisting of multiple sequential
explore the potential of a data-driven approach utilising ML for the steps from data pre-processing to detection model training and
problem of GED. deployment. Our study aims to introduce a pipeline on how to
The basic principle of GED is a special case of the detection of outliers implement and deploy an AD-based framework for the GED problem,
(or anomalies) in data analytics (Jordache and Narashimhan, 1999). starting from the raw measurement data to the trained detection
Anomalies are patterns that do not conform to a well-defined notion of model.
behaviours (Chandola et al., 2009). Anomaly detection (AD) refers to • We train 19 ADMs on the training datasets associated with the 16
the labelling of observations as anomalous through methods, models, systems to generate detection models. These models are applied to
and items based on data (Ruff et al., 2021). Nowadays, many applica- test datasets to determine whether anomalies are present in them.
tions of AD can be found in diverse areas, such as cybersecurity (Patcha The performance of ADM models is evaluated against a number of
and Park, 2007), fraud detection (Abdallah et al., 2016), industrial fault established performance metrics. We explore what novelty and
and damage detection (Carrera et al., 2015), medical diagnosis (Schlegl performance improvement ADMs can bring to the GED problem as
et al., 2019), event data in earth sciences (Wu et al., 2019), and physics well as provide a guidance of choosing an ADM in specific situations.
(Cerri et al., 2019). A notable example of AD is in the aerospace area
where anomalous readings from a spacecraft sensor could signify a fault The paper is organized as follows. In Section 2, methods for GE
of components in the spacecraft (Fujimaki et al., 2005). AD is also detection and identification for steady-state cases, along with ML and
related to novelty detection, which aims to detect previously unobserved DL-based ADMs are introduced. In Section 3, the general model of a GED
patterns in the data, with the difference being that novel patterns are system using ADMs and all settings for the comparative study are
usually incorporated into the normal model after detection (Chandola described. Experimental results are presented in Section 4; here the re-
et al., 2009). Despite many ADMs being introduced, AD has been sults of the ADMs and several existing GED methods are compared when
considered a challenging topic, due to large variability within datasets using datasets generated from 16 systems collected from the literature.
and the lack of anomalous events for training (Ruff et al., 2021). Finally, our conclusions are presented in Section 5.
It is noted that many methods based on ML have been introduced for
various applications where ML refers to the use of algorithms that learn 2. Background and literature review
from data to perform human-level tasks such as recognition and un-
derstanding. In recent years, a new subfield of ML called Deep Learning 2.1. Methods for gross error detection and identification
(DL) has achieved state-of-the-art results in many areas. DL utilizes
model architecture with processing layers to learn data representations There are four notable requirements when designing any GED
with multiple abstraction levels (LeCun et al., 2015). With DL, it be- method (Jordache and Narashimhan, 1999) (i) detect the presence of
comes possible to automatically learn relevant features, with excep- one or more GEs (the detection problem) (ii) identify and locate the
tional success in comparison to traditional methods. DL is the driving single GE (the identification problem) (iii) identify and locate multiple
force behind many artificial intelligence (AI) applications and services gross errors (MGE) present in the system (the MGE identification
that improve automation, performing analytical and physical tasks problem) (iv) GE magnitude estimation problem. In this section, we will
without human intervention. DL-based approaches to AD have delivered mention several existing GED methods for steady-state cases (Jiang
improved results on complex datasets and renewed interest in this area, et al., 2014).
with a great variety of new methods being introduced (Ruff et al., 2021). It is assumed that random error present in any measurement follows
To our knowledge, there has been no review of ML and anomaly a normal distribution with zero mean and known variance. Therefore,
detection methods (ADMs) for GED. There are also no existing papers the normalised error which follows the standard normal distribution
where DL-based methods were used for the GED problem in the litera- mostly falls inside a confidence interval at a given or chosen significance
ture or where a broader comparison was made with the different ADMs. level. This statistical principle is the basis of statistical tests to detect
We believe that it is important to (i) raise awareness in the chemical GEs. The statistical tests are commonly based on hypothesis testing by
engineering community of an important application of ML/DL to the choosing between the null hypothesis H0 “no gross error is present” and
GED problem and (ii) showcase how newer ML/DL approaches can be the alternative hypothesis H1 “one or more gross errors are present”.
used and performed on a number of benchmark systems. This motivates The null hypothesis is accepted or rejected by comparing a test statistic
2

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
to an appropriate critical value. One of the most widely used statistical all GEs simultaneously in a single iteration. Keller et al. (1994) used the
tests is the multivariate global test (GT) (Reilly and Carpani, 1963) in magnitudes estimated collectively by GLR (Narasimhan and Mah, 1987)
which the test statistic is calculated based on the vector of constraint to compensate for the GEs in case GEs are present in the systems.
residuals and its covariance matrix. The constraint test or nodal test Sa´nchez et al. (1999) introduced a two-stage algorithm to simulta-
(NT) (Mah et al., 1976) works on each constraint residual separately by neously estimate biases and leaks in process plants. In the first stage,
exploiting diagonal terms of the covariance matrix of constraint re- starting with each constraint, data reconciliation is applied to determine
siduals. Crowe (1989) introduced the maximum power constraint test the associated objective function. The global test is run in each case by
based on a linear transformation of constraint residuals raising the using the value of the objective function. If the null hypothesis H0 of this
probability of detecting GEs above that of the NT. The measurement test test is rejected, all measurements involved in the considered constraint
(Crowe and Garcia Campos, 1983) (MT) meanwhile treats each mea- and a leak from the corresponding node are added to the list of suspected
surement separately when detecting GEs on each stream. MT uses gross errors. In the second stage, each combination including several
measurement adjustments which are the differences between measure- candidates in the suspected list is evaluated. The combinations contain
ments and associated reconciled estimates to calculate the test statistic. GEs if they raise the lowest objective function value and satisfy the
Since MT or NT includes a set of univariate tests for streams or nodes and global test i.e., H0 hypothesis is accepted. Loyola-Fuentes and Smith
each test uses the same critical value, the probability of Type I error of (2019) used the GT for GED and modified the simultaneous work of
one of the univariate tests in MT and NT will be higher than the specified (Reilly and Carpani, 1963) with a non-linear programming imple-
value of the significance level. To overcome this issue, Mah and Tam- mentation in order to detect GE in crude oil pre-heat trains undergoing
hane (1982) proposed to modify the significance level based on the shell-side and tube-side fouling deposition.
Sidak inequality so as to control the Type I error probability. Rollins and The importance of using historical information relating to past fail-
Davis (1992) proposed another modification of the significance level ure data on measuring instruments for further enhancement of test
based on the Bonferroni confidence interval. Narasimhan and Mah procedure performance emerged in the late 1990s. The Bayesian
(1987) introduced the Generalized Likelihood Ratio (GLR) test which approach proposed by Tamhane et al. (1988) was the first attempt to
aims to maximise a ratio of posterior probabilities of obtaining residual employ such historical information to model the occurrences of GEs.
vectors under the H0 and H1 hypotheses to find GEs. Another approach Under distribution assumptions for the random error and binary indi-
which is used for gross error detection is Inter Quartile Range (IQR), in cator of GE on each measurement, the authors utilised the Bayesian
which an instance outside of the range between the first and third method to model the posterior probability of the indicator given his-
quartile is considered anomalous (Laurikkala et al., 2000). Tong and torical information. According to Bayes’ rule, the GE indicator was
Crowe (1995) mentioned the limitations of several multivariate and determined by maximizing the posterior probability. Yuan et al. (2015)
univariate tests including GT, MT, and NT relating to ignorance of the proposed a hierarchical Bayesian framework to solve both GED and DR
covariance between each pair of elements in the covariance matrices. problems. The measurement model was given in the same way as in
They then proposed principal component tests which provide more Tamhane et al. (1988) concerning the GE indicator and magnitude,
advantages by exploiting the entire information of the covariance matrix however, the posterior probability was proposed in a more complicated
of constraint residuals and measurement adjustments through Principal form by estimating the indicator and magnitude of GE, the reconciled
Component Analysis (PCA)-based projections. Each of the measurement, and covariance matrices given by historical data. The
above-mentioned methods aims to solve the detection problem. The NT, complicated posterior probability was broken down into three inference
MT, GLR, and PCA tests also aim to identify and locate GEs while the layers for reconciled measurement and GE magnitude (layer 1),
GLR test can also estimate the GE value. covariance matrices (layer 2), and GE indicator (layer 3) under Bayes
For the MGE identification problem, several methods have been rule. In recent years, with a proliferation of applications of ML in many
introduced with one of three main strategies: (i) serial elimination (ii) areas, several ML-based models trained on historical data were intro-
serial compensation, and (iii) collective (or simultaneous) compensa- duced to detect and identify GEs. Reddy and Mavrovouniotis (1998)
tion (Prata et al., 2010). used a 3-layer neural network including one input layer, one hidden
Describing the serial elimination strategy, Rosenberg et al. (1987) layer, and one output layer, to estimate the value of each measurement
reviewed the early work in Ripps (1965), Nogita (1972), and Romagnoli and its associated residual error. For each test sample, if the sum of the
and Stephanopolous (1981) such that when a GE is detected by using a squares of the residuals does not fall within the established confidence
GED method like GT or MT, the measurements are then removed limits, this sample is highly likely to contain a GE. Gerber et al. (2014)
sequentially in a group of specific size until no suspect set of measure- treated GED as a classification problem in which the ground truth of
ments can be found. Yang et al. (1995) used the serial elimination each measurement is encoded into binary value for detection and cat-
strategy in designing a combined test from MT and NT. MT is applied to egorical value for the identification task. The authors experimented with
discover a potential stream list containing the GEs and then NT is 3 classifiers namely decision tree, linear, and quadratic discriminative
applied on nodes associated with streams in that list to obtain the stream analysis on 10 datasets generated from a simple two-product splitter
with the highest test statistic. This stream will be removed from the process. Nguyen et al. (2020) proposed an ensemble of GED methods in
measurements and the iteration is run until no GEs are found. Congli which the outputs of each method given in the form of p-values are
et al. (2006) changed the order of the MT-NT combined method by combined by using the Fisher combination method for the final GED
applying NT first to detect potential nodes containing GEs and then conclusion. The proposed ensemble was further improved by searching
applying MT on streams associated with these nodes. Jiang et al. (2014) for a suitable subset of methods in the ensemble for each sample. The
applied GT and serial elimination strategy together to detect and iden- authors used Particle Swarm Optimization (PSO), an effective
tify GE for operational data in power plants. The detection results of swarm-based continuous optimization method, for the search process.
their method were then validated by checking on-site inspection and Dobos et al. (2021) also introduced an ensemble of GED methods in
maintenance records in order to ensure a reliable detection outcome. which the outputs of all methods in the ensemble are combined by using
In the serial compensation strategy, GEs are also detected but a weighted combining method i.e., each method is associated with a
instead of removing them from the measurement as in the elimination specific weighted value in the combining.
strategy, they are replaced by estimated values. Wang et al. (2004)
applied this strategy to modify the combined MT-NT of (Yang et al., 2.2. Anomaly detection methods
1995) so that the coefficient matrix remained unchanged, reducing early
termination of the combined test. 2.2.1. Traditional machine learning methods for anomaly detection
Finally, collective compensation strategy methods attempt to detect ML refers to a class of algorithms that learn from data to perform
3

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
human-level tasks with reasonable accuracy. In the past years, although one-class classification objective is then to minimize the falsely raised
many ML methods have been introduced to detect anomalous samples alarms for normal instances and missed anomalies (Ruff et al., 2021). In
from the data, there exists a number of challenges that make the design this category, one-class Support Vector Machine (OCSVM) (Wang et al.,
of an effective ML method for AD difficult. Firstly, the amount of 2007) is a popular technique for unsupervised AD. OCSVM works on the
labelled anomalous data is lacking, which has an adverse impact on the basic idea of minimizing the hypersphere of the single class of examples
training of ML models. Secondly, each domain has a different notion of in training data and considers all the other samples outside the hyper-
anomaly, which makes it difficult to transfer a technique developed in sphere to be outliers or out of training data distribution. Another notable
one domain to another. Thirdly, data often contains noise that is very method is Support Vector Data Description (SVDD) (Tax and Duin,
hard to distinguish from the real anomalies, and this negatively affects 2004) which is based on the observation that a good data description
the performance of the ML model. Fourthly, in many areas, the concept covers all the target data but no superfluous space. A spherically shaped
of anomaly evolves over time and the ML model must be updated boundary is created around the dataset using a few training instances to
accordingly. In this section, we will review the major approaches in separate the normal and abnormal instances. Elliptic Envelope, pro-
applying ML to AD. posed in Hardin and Rocke (2004) seeks to find the subset of training
ML techniques for AD can be divided into several broad categories: instances whose covariance matrix has the lowest determinant (Rous-
density estimation and probability-based methods, one-class classifica- seeuw and Driessen, 1999), and the constructed ellipse which covers
tion methods, reconstruction-based methods, and proximity-based these instances is then used to determine whether a point is anomalous
methods. Density-based ADMs are based on the principle in which or not. It is noted that one-class ADMs trained a model on normal in-
outliers are usually in low-density regions as opposed to normal in- stances only to create a decision boundary so that the model can identify
stances (Li et al., 2022). One of the simplest methods in this class is the anomalous cases it has never seen before. One-class ADMs do not put
"three-sigma" rule, which considers points more than three standard any statistical assumptions about the data distribution like other ap-
deviations from the mean to be anomalies (Bakar et al., 2006). Classic proaches such as density and probability-based, which make one-class
density estimation methods for AD include kernel density estimator ADMs more generalised than their peers (Ruff et al., 2021). On the
(Kim and Scott, 2012), Gaussian Mixture Model (GMM) (Amruthnath other hand, one-class ADMs return binary output on each test instance,
and Gupta, 2018), and histogram estimator (Ruff et al., 2021). It should which can also be seen as a disadvantage when a meaningful anomaly
be noted that the number of required parameters for these models in- score in the form of probability is desired for decision-making (Chan-
crease exponentially as the number of dimensions increases. In Li et al. dola et al., 2009).
(2022), Zheng et al. proposed ECOD, which first finds the empirical Reconstruction-based methods for AD meanwhile learn a model
cumulative distribution for each data dimension, then estimates the tail which can reconstruct normal instances while failing at reconstructing
probabilities per dimension. Finally, an outlier score is calculated by anomalous instances (Ruff et al., 2021). Most of these models, such as
aggregating estimated tail probabilities across dimensions. COPOD, Principal Component Analysis (PCA) (Shyu et al., 2003), are motivated
proposed by Li et al. (2020), is built on the concept of copulas, which are by geometrical considerations, but some are connected to density esti-
functions that can separate marginal distributions of a given multivar- mation. There are two assumptions underlying these methods: the
iate distribution, which allows separate modelling of each dimension. manifold and prototype assumptions. The manifold assumption asserts
An empirical copula is first constructed which is then used to predict tail that the data is mostly represented by some lower dimension manifold
probabilities of each data point. Pevny (2016) proposed LODA, which which resides in the data space, while the prototype assumption asserts
uses a number of one-dimensional histograms constructed using random that there exists a finite number of prototypical elements in the data
projection to approximate the joint probability, followed by an space which reasonably characterizes the data. One of the most popular
ensemble of histogram detectors. In Goldstein and Dengel (2012) the reconstruction-based methods is autoencoders, which is a neural
authors introduced HBOS, which calculates histograms using dynamic network consisting of two parts: encoder and decoder (Ruff et al., 2018).
bin width for each dimension, and the product of the inverse of the The encoder embeds the input data into a lower-dimensional space
estimated density is used as the final anomaly score. We can see a dif- while the decoder reconstructs the resulting embedding into the original
ference between HBOS and ECOD and COPOD in which while HBOS space. The autoencoder is then trained to minimize the reconstruction
constructs histograms using random projection to approximate the joint error between the input and the output of the decoder, which forces the
probability, and the density in each histogram is used as an anomaly network to learn the best representation of the data in the hidden layer.
score, ECOD and COPOD model the distribution of each dimension The data instances with high reconstruction errors are assumed to be
separately before estimating the tail probabilities for the outlier detec- anomalies. Another example is Variational Autoencoder (VAE) which
tion. Although the histogram-based techniques are relatively simple, adopts a stochastic autoencoding process by encoding and decoding the
they may struggle to capture the interactions between different attri- parameters through the encoder and decoder network but unlike
butes. It is noted that density-based ADMs work based on statistical autoencoders, VAE assumes that the latent representation has Gaussian
assumptions regarding the data they are applied to. Therefore, their distribution, and the VAE is trained to minimize the mean reconstruction
performance is strongly influenced by the robustness of these assump- errors (Kingma and Welling, 2019). In Shyu et al. (2003), the authors
tions. Those methods often provide confidence intervals along with their proposed to use PCA for anomaly detection based on the observation
outputs, ensuring statistically justifiable results with guaranteed mar- that the first few principal components explain most of the variance in
gins of error, as long as the underlying density and probabilistic as- the data and large values of the last components represent significant
sumptions are satisfied (Chandola et al., 2009). deviations from the normal instances. The principal components are
One-class ADMs find an optimal decision boundary to differentiate extracted, and an instance is classified as anomalous if the sum of the
the abnormal instances by learning from normal instances only during first or last components exceeds a certain threshold. Kriegel et al. (2009)
training so that the trained model can identify anomalous cases it has proposed SOD which detects anomalies using the deviations from the
never seen before (Chandola et al., 2009). The objective of one-class neighbours of each instance in the axis-parallel subspace spanned by the
classification is to learn the decision boundary using unlabelled data neighbours. Among these methods, autoencoders and VAE project the
which minimizes the falsely raised alarms for normal instances (type I data into a lower dimension before projecting back to the original space
error) and undetected true anomalies (type II error) (Ruff et al., 2021) by using a neural network. The anomalies would have higher recon-
These methods are based on the argument that full density estimation is struction errors compared to normal instances. Other methods such as
not necessary for AD, since only one single density level set is needed PCA meanwhile use principal components of the data for reconstruction.
(Tax and Duin, 2004). One-class classification can be seen as binary Reconstruction-based ADMs are capable of handling high-dimensional
classification in which only accessing normal data is available. The datasets due to their ability to perform dimensionality reduction. They
4

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
can also serve as a pre-processing step for input data before applying a 2.2.2. Deep learning methods for anomaly detection
different method in another category (Chandola et al., 2009). However, DL is an emerging subfield of ML which utilizes model architecture
it should be noted that certain reconstruction-based methods, such as with processing layers to learn data representations with multiple
PCA and autoencoder, are not suitable for datasets with high levels of abstraction levels (LeCun et al., 2015). With DL, it becomes possible to
noise as they may yield poor results (Chalapathy et al., 2017). automatically learn relevant features, with exceptional success over
Proximity-based ADMs separate anomalous instances from normal traditional methods (Hinton et al., 2012), especially in computer vision
instances using a predefined proximity metric. In proximity-based (Krizhevsky et al., 2012). DL-based approaches to AD have delivered
methods, an instance is anomalous if its locality, or proximity, is improved state-of-the-art results on complex datasets and renewed in-
sparsely populated. There are three ways of defining proximity: cluster- terest in this area, with a great variety of new methods being introduced
based, distance-based, and density-based (Aggarwal, 2017). In the (Ruff et al., 2021). Unlike traditional methods, DL-based approaches to
cluster-based approach, the dataset is divided into a number of clusters AD mitigate the burden of feature engineering and enables effective,
and an instance is classified as anomalous depending on its scalable solutions. The main approaches in applying DL to AD are: deep
non-membership in the clusters, its distance from the nearest cluster, or autoencoders variant, deep one-class classification, deep generative
the size of the closest cluster. In the distance-based approach, the dis- models, such as Generative Adversarial Networks (GAN), variants, and
tance from an instance to its nearest neighbours is used to define prox- self-supervised methods (Ruff et al., 2021).
imity, while in the density-based approach, the number of other points An autoencoder consists of two parts: the encoder and the decoder.
in a local region is used to define which instance is anomalous. In Liu The encoder maps the input to a smaller dimension to extract salient
et al. (2009), the authors proposed Isolation Forest, which is based on features, and the decoder maps these features back to the original
the observation that tree structure can be constructed to isolate anom- dimension to reconstruct the input (Ruff et al., 2021). Some popular
alous instances at the root. An ensemble of these isolation trees is variants of deep autoencoders for AD include denoising autoencoders
created to detect the anomalous instances which have shorter average (Zhou and Paffenroth, 2017), variational autoencoders (VAE) (Ruff
path lengths than the normal instances. Local Outlier Factor (LOF), et al., 2021), Adversarial Autoencoders (Principi et al., 2017), and
proposed in Breunig et al. (2000), computes the local density deviation Recurrent Neural Network (RNN)-based autoencoders (Lu et al., 2017).
of a given data point compared to its neighbours. The instances with a An example of Adversarial Autoencoder in AD is SO-GAAL (Liu et al.,
significantly lower density than their neighbours are considered anom- 2020), which uses a mini-max game between a generator and a
alous. Angiulli and Pizzuti (2002) proposed to use the sum of distances discriminator to generate informative potential. The generator directly
from an instance to its k-nearest neighbours as the anomaly scores, generates artificial anomalies which are closed to real data through the
which are efficiently calculated by linearizing the search space. In guidance of the discriminator. Artificial anomalies enable the discrimi-
Kriegel et al. (2008), the authors noted that approaches based on dis- nator to learn to distinguish between normal instances and anomalies
tance calculation are not effective on high-dimensional data due to the based on a separation boundary between them. In Chalapathy et al.
curse of dimensionality. They proposed Angle-Based Outlier Detection (2017), the authors proposed an improvement to Robust PCA (Candes
(ABOD) which uses the variance of the angles between a point and all et al., 2010) by replacing linear projection with a deep and robust
other pairs of points in the dataset as the anomaly score. Almardeny autoencoder, which allows the method to capture complex non-linear
et al. (2020) proposed Rotation-based Outlier Detection (ROD), which structures for AD. In Aytekin et al. (2018), showed that adding L2
first decomposes the full attribute space into different subspaces, then normalization for the training of deep autoencoders results in more
rotates the data instances about the geometric mean to construct the separable clusters. Based on this observation, the authors performed
anomaly score. In Tang et al. (2002) the authors noted that LOF k-mean clustering on the resulting L2 normalized representation of the
implicitly assumes that the data is distributed spherically, which might deep autoencoder, and the distances from the centroids to each sample
be restrictive. The authors proposed a Connectivity-based Outlier Factor can be used for AD. In Gong et al. (2019), the authors noted the
(COF) method, based on the concept of chaining distance, which is the assumption that anomalies always correspond to high reconstruction
minimum of the sum of the distance of the k neighbours and the error might not always be correct and used a memory module (Weston
instance. The authors noted that chaining distance can be used as an et al., 2015) to augment the autoencoder. Given an input, the method
approximation for local density of the neighbourhood while the ratio of firsts obtain an encoding from the encoder, which is then used to query
the chain distance of a data point to the average chain distance of all the most relevant items in the memory for reconstruction. In the training
nearest neighbours at that point is used to define the anomaly score. In stage, the memory content is encouraged to represent the normal data.
Arning et al. (1996), the authors proposed Linear Method for Deviation Liu et al. (2021) proposed a robust framework based on collaborative
Detection (LMDD), a linear-complexity algorithm which minimises autoencoders to jointly identify normal observations in the dataset while
dissimilarity between instances to detect the anomalies using a dissim- learning its feature representation for AD.
ilarity function and a smoothing factor. Among these methods, One-class Support Vector Machine (OCSVM) (Wang et al., 2007) is
density-based methods such as LOF uses the number of other points in a one of the most popular one-class classification techniques for AD.
local region as a criterion to detect anomalies. In contrast, However, it is known that the complexity of SVM grows quadratically
distance-based methods such as COF and LMDD use the distance from an with the number of training instances, which is a serious challenge for
instance to its nearest neighbours as a proximity measure, while high-dimensional datasets (Huang and LeCun, 2006). In Erfani et al.
cluster-based methods like ROD separates the data into a number of (2016), the authors proposed to use Deep Belief Network (DBN) for
clusters so that an instance is classified based on its membership values feature extraction before applying OCSVM for AD. Ruff et al. (2018)
in the clusters. Proximity-based ADMs have an advantage from the fact observed that most deep ADMs involve networks trained on a separate
that they do not require any statistical assumptions about the data, and task which is then adapted to AD. The authors proposed Deep SVDD,
thus that makes them suitable for many types of datasets. By contrast, which uses a deep neural network jointly trained to map the data into a
there are some disadvantages of proximity-based ADMs in which their hypersphere of minimal volume. Deep SVDD does not suffer from two
performances are largely dependent on the proximity measure to limitations of OCSVM and the original SVDD relating to quadratically
distinguish between normal and anomalous instances, the computation scaling with the number of samples and large amount of memory
requirements for the testing phase might be high, and if the data has requirement to store the support vectors. An important problem usually
either normal instances without enough neighbours or abnormal in- encountered in deep one-class classification is feature map collapse
stances with enough neighbours then there will be missed anomalies. without regularization (Ruff et al., 2021). Possible solutions for this
problem include regularization (Wu et al., 2020), freezing the embed-
dings (Erfani et al., 2016), or using pseudo-labelling (Golan and
5

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 1. The model of a gross error detection system using machine learning-based anomaly detection methods.
El-Yaniv, 2018). A variant of one-class SVM for time-series is introduced range of auxiliary tasks has been proposed in self-supervised learning,
in (Shen et al., 2020) in which a dilated recurrent neural network with such as colorization, rotation, cropping, or masked word prediction.
skip connections is used to capture temporal connections. A one-class Recent studies have also demonstrated that the representations learned
objective for time series is then obtained by using multiple hyper- from self-supervised tasks can improve AD performance, provided that
spheres in a hierarchical clustering process. Oza and Patel (2019) pro- the anomaly score and the auxiliary task are chosen correctly (Hojjati
posed a one-class Convolutional Neural Network (CNN), in which a et al., 2022). There are two types of self-supervised learning for AD:
pre-trained CNN is trained using pseudo-negative class created from self-predictive methods and contrastive methods. In self-predictive
zero-centered Gaussian noise in the latent space. Unlike other ap- methods, a transformation is applied to the input sample and the
proaches, this method allows the use of transfer learning (Weiss et al., model either predicts the applied transformation or reconstructs the
2016) for AD. original input. An example of self-predictive methods is CutPaste (Li
Deep generative-based ADMs use deep generative models such as et al., 2021), which notes that geometric transformations such as rota-
GAN to generate artificial anomalies and a discriminator will learn to tion and translation are effective in learning semantic concepts but not
differentiate between an anomaly and a normal instance. A GAN consists regularity. In CutPaste, small random rectangular regions are cut and
of a generator and a discriminator network in which these two networks pasted at another location. A deep network is then trained to distinguish
are adversarially trained with the generator trained to deceive the normal images from these images. Another example is the method in
discriminator, and the discriminator trained to differentiate between the Zhang et al., (2022) which used an auxiliary classification task in which
input and the output by the generator Ruff et al. (2021). In Perera et al. normal examples are combined with instances sampled from several
(2019), the authors proposed OCGAN, which exclusively constrains the distributions, such as Gaussian and Poisson, for the method to learn the
latent space to represent the given class. An adversarial discriminator is normal data features. In contrastive methods, the objective of the
used in the input space. A GAN-inspired method is proposed in Sabo- auxiliary task is to emphasize the contrast between “positive” and
krou et al. (2018), in which two deep networks compete for AD. One ”negative” samples to make the models learn more effectively. In Tack
network performs novelty detection, while the other enhances the et al. (2020), the authors proposed Contrasting Shifted instances (CSI),
normal samples and distorts the outliers. The method proposed in Pid- which seeks to contrast a given example not only with other instances
horskyi et al. (2018) followed a probabilistic approach and computed but also distributionally shifted augmentations of itself. It should be
the probability that a sample was generated by the inlier distribution. noted that despite many successes in multiple areas, until recently
This is achieved by linearizing the parameterized manifold capturing the self-supervised learning AD has been mostly applied to image data and
underlying inlier distribution and factorizing the probability calculation other types of data in which the auxiliary task can be easily defined
using local coordinates of the manifold tangent space. It should be noted (Hojjati et al., 2022), which might not be the case for many domains.
that GAN suffers from significant problems relating to training stability Self-supervised ADMs have a significant advantage in which the pretext
(Ruff et al., 2021). Zenati et al. (2018) proposed Adversarially Learned tasks which these methods use do not require ground truth labels when
Anomaly Detection (ALAD), which used bi-directional GAN to adver- training the detection model. This makes them suitable for a wider range
sarially derive learned features for AD while ensuring GAN stability of datasets where obtaining ground truth information can be costly or
during training, which leads to significantly improved performance. In unavailable (Ruff et al., 2021). On the other hand, the appropriate
Akcay et al. (2018), the authors introduced GANomaly, which used a pretext task needs to be carefully chosen to obtain a good performance.
conditional GAN to jointly model the generation of high-dimensional For example, Hojjati et al. (2022) suggested that some methods based on
image space and the inference of latent space. pretext tasks like geometric transformations and contrastive methods
Encoder-decoder-encoder subnetworks allowed the mapping of the work well for detecting semantic anomalies, whereas other methods
input image to its latent representation, and the distance between the based on pixel-level transformations are more appropriate for defect
generated output image and the latent vectors are minimized. Among detection. Since it is difficult to define the auxiliary task for GED, in this
these methods, OCGAN is trained similarly to the original GAN, while paper we do not include self-supervised ADMs in our experiments.
other methods use different types of GAN such as bi-directional GAN,
conditional GAN, and encoder-decoder-encoder subnetworks (e.g. 3. Experimental studies
GANomaly) to adversarially derive learned features for AD. It is noted
that the instances generated by using deep generative ADMs models Fig. 1 shows how a ML-based AD model for GED works. Measure-
such as GAN are shown to be realistic compared to the real data. With ment data for training are first processed, for example, missing values
the involvement of generated instances in the adversarial training are removed, or some measurements are transformed and normalized
methods, the deep generative ADMs models might obtain good perfor- before becoming the training data. A ML-based ADM is then trained on
mance on some kinds of datasets. The drawback meanwhile is that these the training data to generate a detection model. Among ML paradigms
models are trained using an alternating optimization scheme, which with different settings, supervised and unsupervised ML are the most
usually does not provide stable outputs i.e. different runs may yield popular ones. In supervised learning, we have a labelled dataset D
different outputs (Ruff et al., 2021). including N observations (x,yx ), where x=(x1 ,x2 ,…,xD ) is a feature
Self-supervised learning-based ADMs use a predefined auxiliary task vector that belongs to the input domain, and yx is the class label of x
to help the model distinguish between anomalies and normal instances which belongs to the target domain. The relationship between x and yx
without using labelled data (Ruff et al., 2021; Zhang et al., 2022). A wide can be described by an unknown function f i.e., yx =f(x). Supervised
6

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Table 1 Data preparation: Due to the heterogeneous origin and setup of data
The main approaches in anomaly detection using machine learning and deep acquisition devices, real-world data may be collected with either
learning. redundant, incomplete, or inconsistent information. Applying ML algo-
Deep Learning (DL) Approach References rithms to that raw data may not obtain high-quality results as they
based, or Machine would fail to identify patterns effectively. Therefore, collected mea-
Learning (ML) surement data may need to be prepared before it can be used as training
based
data for an ADM. Data preparation is the process of sorting and filtering
ML Reconstruction- Autoencoders (Ruff et al., 2018), the raw data to remove unnecessary and inaccurate data to make it in a
based models PCA (Shyu et al., 2003), SOD ( suitable form for further analysis and processing. There is no unique set
Kriegel et al., 2009)
of tasks in the data preparation process, however, the process for GED
One-class One-class SVM (Wang et al., 2007),
classification models SVDD (Tax and Duin, 2004), systems typically involves several main tasks including (i) data struc-
Elliptic Envelope (Hardin and turing: the data is modelled and organized to meet the analytics re-
Rocke, 2004) quirements (ii) data cleansing: missing and inconsistent information on
Density estimation GMM (Amruthnath and Gupta,
the data is imputed and resolved (iii) data selection: a subset of redun-
and probability 2018), Kernel density estimator (
models Kim and Scott, 2012), Histogram dant readings was selected (iv) data transformation: the data is trans-
estimator (Ruff et al., 2021), ECOD formed into a unified and usable format.
(Li et al., 2022), COPOD (Li et al., Data preparation was found in several existing studies concerning
2020), LODA (Pevny, 2016), HBOS the GED problem including the data transformation in the PCA test of
(Goldstein and Dengel, 2012)
Tong and Crowe (1995) and data selection and transformation in the
Proximity-based Isolation Forest (Liu et al., 2009),
models LOF (Breunig et al., 2000), ( PCA and Neural Network-based method of Reddy and Mavrovouniotis
Angiulli and Pizzuti, 2002), ABOD ( (1998). PCA serves as the foundation for multivariate data analysis using
Kriegel et al., 2008), (Almardeny projection methods. It is frequently used to obtain lower-dimensional
et al., 2020), COF (Tang et al., data while retaining most of the data’s variation by projecting each
2002), KNN (Ruff et al., 2021),
data point onto only the first few principal components. PCA is impor-
LMDD (Arning et al., 1996), ROD (
Almardeny et al., 2020) tant in terms of representing multivariate data in a smaller set of vari-
DL Reconstruction- Denoising autoencoders (Zhou and ables which can improve the observation of trends, clusters, and outliers
based models Paffenroth, 2017), Variational in the data. The measurement selection procedure in redundant readings
autoencoders (VAE) (Ruff et al.,
was also mentioned in Reddy and Mavrovouniotis (1998) in which 44
2021), Robust autoencoder (
Chalapathy et al., 2017), variables were selected among 65 variables of readings. The selected
L2-normalized deep autoencoder ( variables were then transformed by three sequential steps: replacing
Aytekin et al., 2018), exhibited strong linear correlation by their first principal component
Memory-augmented deep
score, mean-centering, and scaling into a specific range.
autoencoder (Gong et al., 2019),
In this study, we use PCA and Random Projection on measurement
Collaborative deep autoencoder (
Liu et al., 2021), Adversarial data for the data transformation. Like PCA, Random Projection (John-
Autoencoder (Principi et al., 2017), son and Lindenstrauss, 1984; Nguyen et al., 2019) linear transformation
RNN-based autoencoder (Lu et al., in which the pairwise distance between pairs of points can be preserved
2017), SO-GAAL (Liu et al., 2020) with a specific probability and distortion level ε before and after con-
One-class Hybrid DBN-1SVM (Erfani et al.,
classification models 2016), Deep SVDD (Ruff et al., ducting a projection. Random projections are useful in dimension
2018), RNN-based OCSVM (Shen reduction if the dimension of the projected data is chosen to be lower
et al., 2020), One-class CNN (Oza than that of the original data. Random projections are simply obtained
a
(C
n
h
d
a
P
la
a
p
te
a
l
t
,
h
2
y
0
e
1
t
9
a
),
l .
R
, 2
ob
0
u
1
s
7
t
)
Deep PCA by using a p×q random matrix R={rij } where p and q are the di-
Deep generative OCGAN (Perera et al., 2019), ( mensions of the original data and projected data, respectively) and the
models Sabokrou et al., 2018), (Pidhorskyi {rij } are random variables such that E(rij ) = 0, Var(rij ) = 1. Several
et al., 2018), ALAD (Zenati et al., forms of {rij }are given by Nguyen et al. (2019):
2018), GANomaly (Akcay et al.,
2018) √̅̅̅
Self-supervised CSI (Tack et al., 2020), (Zhang • Plus-minus-one or Bernoulli random projection: R=1/ q{rij }
models et al., 2022), CutPaste (Li et al., where rij is randomly chosen from {(cid:0) 1, 1}such that Pr(rij =1) =
2021) Pr(rij = (cid:0) 1) =1/2.
√̅̅̅
• Achlioptas random projection:
√
R
̅̅̅
=1/
√
q
̅
{
̅̅
rij }where rij is randomly
ML algorithms aim to propose an approximation (also called hypothesis) chosen √̅̅̅ from √̅̅̅ {(cid:0) 3, 0, 3} √̅̅̅ such that
g for the function f. On that basis, we apply g to predict the class label of Pr(rij = 3)=Pr(rij =(cid:0) 3)=1/6 a
√
n
̅
d
̅̅
Pr(rij = 3) =2/3.
unseen samples. On the other hand, the class label yx is not given in • Normal random projection: R=1/ q{rij } where rij is distributed
unsupervised learning so the learning algorithm focuses on exploring according to N (0, 1)distribution.
hidden knowledge and patterns of the data from N feature vectors only.
For the GED problem, when the GE information of measurement data is Training data: The training data is the output of data preparation in
given, we can train a supervised ML algorithm on the training data. a well-prepared instance to train a detection model. In the model in
Several methods mentioned in Section 2 like the Bayesian approach Fig. 1, the training dataset is fed to an ADM to teach it how to detect the
(Yuan et al., 2015; Dobos et al., 2021) and Neural Network (Reddy and presence of GEs. In this study, we generated training data on 16 systems
Mavrovouniotis, 1998) used this ML paradigm to train a GED system. collected from the literature (please find these systems’ information in
However, to our knowledge and experience, the requirement concerning Fig. S5-S20 in the Supplement Material). Our study covered a large
available GE information is hard to fulfil in real-life applications because range of systems, starting from only 3 streams up to 50 streams. All the
of an expensive checking inspection on the historical measurement data. selected systems were introduced in the benchmark paper from the GED
The setting of unsupervised ML meanwhile seems to be more realistic problem (do Valle et al., 2018). Table S.9. in the Supplement Material
and feasible for the problem of GED. The details of each component and shows the number of streams of the benchmark scenarios, and the
process of the proposed model in Fig. 1 are given as follows: characteristics of the streams (parallel stream, recycled stream, or
7

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Table 2 the dataset during training, needs to be determined carefully to reduce
Anomaly detection models used in the experiments and their hyperparameter underfitting or overfitting situations during the training. Meanwhile, the
settings. parameters of ML-based methods are usually approach-dependent. For
Model name Library Hyper-parameters example, the proximity approach such as LOF and KNN requires the
number of neighbours from which the anomalies can be determined.
Isolation Forest Scikit- Number of trees: 500.
(denoted by iForest) learn Tree-based methods like Isolation Forest require a number of trees from
Local Outlier Factor Scikit- Number of neighbours: 5. which to create an ensemble of trees for collaborated detection. The
(denoted by LOF) learn density-based methods like LODA require the number of histogram bins
One-class SVM Scikit- RBF kernel. Nu: 0.5. and the number of random cuts to determine the density of the training
(denoted by OCSVM) learn
data.
Elliptic Envelope Scikit- Proportion of outliers in the dataset: 0.1.
learn In the experiments, we used 19 ML or DL-based ADMs from 4
KNN PyOD Number of neighbours: 5. different categories of ADMs (please see Table 1) to ensure that the
ECOD PyOD Proportion of outliers in the dataset: 0.1. selected methods cover all approaches to handle anomalous instances.
COPOD PyOD Proportion of outliers in the dataset: 0.1.
The selected methods have been introduced recently or are state-of-the-
ABOD PyOD Number of neighbours: 5.
ROD PyOD Proportion of outliers in the dataset: 0.1. art models for AD (Chandola et al., 2009) and have not yet been applied
LODA PyOD Number of histogram bins: 10. Number of to the problem of GED. Four ML-based methods namely Isolation Forest
random cuts: 100. (Liu et al., 2009), LOF (Breunig et al., 2000), One-class SVM (Wang
Autoencoder PyOD Number of hidden neurons per layer: ( et al., 2007), and Elliptic Envelope (Hardin and Rocke, 2004) are
Krizhevsky et al., 2012; Congli et al., 2006;
implemented by using the Scikit-learn library (Pedregosa, 2011), while
Congli et al., 2006; Krizhevsky et al., 2012).
Activation function: ReLU. Number of the remaining methods are implemented by using the PyOD library
epochs: 100. Optimiser: Adam. (Zhao et al., 2019) in which three models, VAE (Ruff et al., 2021),
VAE PyOD Number of neurons in encoder: [128], ( SO-GAAL (Liu et al., 2020), and Deep SVDD (Ruff et al., 2018) are
Krizhevsky et al., 2012; Congli et al., 2006).
DL-based while the remaining are ML-based methods. Among the
Number of neurons in decoder: (Congli et al.,
methods implemented in the Scikit-learn library, two are one-class
2006; Krizhevsky et al., 2012),[128].
Number of epochs: 100. Optimiser: Adam. classification models (One-class SVM and Elliptic Envelope) while the
SO-GAAL PyOD Discriminator learning rate: 0.01. Generator other two are proximity-based methods (Isolation Forest and LOF).
learning rate: 0.0001. Stop epoch: 20. Meanwhile, among the methods implemented in the PyOD library, five
Optimiser: SGD.
methods are proximity-based (ABOD (Kriegel et al., 2008), COF (Tang
Deep SVDD PyOD Number of neurons per hidden layer: (
Krizhevsky et al., 2012; Congli et al., 2006). et al., 2002), KNN (Ruff et al., 2021), LMDD (Arning et al., 1996), ROD
Activation function: ReLU. Number of (Almardeny et al., 2020)), four methods are density estimation and
epochs: 100. Optimiser: Adam. probability-based (ECOD (Li et al., 2022), COPOD (Li et al., 2020),
PCA PyOD Proportion of outliers in the dataset: 0.1.
LODA (Pevny, 2016), HBOS (Goldstein and Dengel, 2012)), five
LMDD PyOD Number of iterations: 50.
methods are reconstruction-based (Autoencoder (Ruff et al., 2018), VAE
COF PyOD Number of neighbours: 20.
HBOS PyOD Number of bins: 10. (Ruff et al., 2021), PCA (Shyu et al., 2003), SOD (Kriegel et al., 2009),
SOD PyOD Number of neighbours: 20. SO-GAAL (Liu et al., 2020)), and one method is one-class classification
method (Deep SVDD (Ruff et al., 2018)).
In the experiment, we used the values of the hyperparameters pro-
measurement) that can be used as a reference when selecting the right
vided by the authors of the original papers or ML/DL libraries, which in
datasets for the experiments. In these systems, the true values of mea-
our opinion can give a good basis for comparison for two reasons. First,
surements and the variances of random errors associated with all
practitioners may face challenges to use some models arising from areas
streams were given. First, the random error was generated under the
in which they are not experts because of the requirements on the
assumption of a normal distribution with zero mean and given variance.
knowledge and experience for the tuning parameter procedure. While it
The generated random errors for all streams were added to the true
may be possible through tuning to achieve better performances on
measurements to create the base case data i.e., no-GEs data. Then GEs
specific datasets, we aim to demonstrate that competitive results to the
were generated for all streams and added to those base cases. In this
work, each GE was generated under a uniform distribution between (cid:0) benchmark algorithms (statistical tests) can be obtained with the pre-
25% to +25% of the associated measurement value. The training data defined hyperparameters, obviating the need for an additional tuning
overhead for each application. By using the default or suggested
for a system of m streams contains 1000 samples with non-GE, 10
hyperparameters’ value for the models, we can provide a more achiev-
samples with GE on the mth stream. Hence, the training data includes m
able result that would fit most applications. Besides, although tuning the
∗10+1000 samples x = (x1 ,x2 ,…,xD ). The ground truth of GE pre-
hyperparameters of experimental methods can improve GE detection
sentation is not required for the training since we experiment on unsu-
results, it normally would take longer if we would try to showcase the
pervised ADMs. The details of the systems in the experiments can be
methods with different hyperparameters, especially for DL-based
found in the Supplemental Material.
models. The detailed hyper-parameter settings of each method in the
ADM and Detection Model: To train ADMs effectively, it is neces-
experiment are given in Table 2.
sary to have properly initialized hyper-parameters. Each method has a
Testing process: In the model in Fig. 1, a test sample is first passed
different set of hyper-parameters that normally affect its performance. In
through the data preparation process. All preparation steps applied to
DL-based methods, the number of neurons in each layer and the number
measurement data for training once again will be applied to each test
of layers are two important hyper-parameters to specify the architecture
sample in the same order. The data preparation step outputs the suitable
of the DL system. The optimiser which would find the optimal weights of
format to input to the detection model. In this study, test samples were
neurons in the network can yield very different detection results ac-
also generated on 16 systems to study the performance of ADMs. We
cording to different choices, although recent optimisers such as Adam
generated two test datasets for each system in which each GE was
have improved the optimisation process considerably. The learning rate generated under a uniform distribution between (cid:0) 5% and +5% of the
of the optimiser is also an important hyper-parameter since small associated measurement value for the first one, and between (cid:0) 10% and
learning rates might make the computational time increase while large +10% of the associated measurement value for the second one. It is
learning rates might make the model oscillate. Finally, the number of
recognised that the first test dataset is more challenging than the second
epochs, which is the number of times a DL-based method passes through
one for the GED task because of the smaller magnitudes of GEs. The data
8

ComputersandChemicalEngineering175(2023)108263
9
3
elbaT
.sEG
fo
%5±
htiw
stesatad
61
eht
no
sMDA
latnemirepxe
91
eht
fo
ycaruccA
ehT
DOS
SOBH
FOC
DDML
ACP
DDVS
peeD
LAAG-OS
EAV
redocneotuA
ADOL
DOR
DOBA
DOPOC
DOCE
NNK
epolevne
citpillE
MVSCO
FOL
tseroFi
482.0
264.0
782.0
154.0
854.0
982.0
704.0
274.0
454.0
493.0
113.0
364.0
063.0
323.0
794.0
194.0
786.0
454.0
994.0
1P
281.0
393.0
171.0
293.0
794.0
361.0
292.0
125.0
884.0
163.0
312.0
535.0
512.0
422.0
165.0
275.0
887.0
725.0
034.0
2P
311.0
604.0
052.0
651.0
877.0
251.0
770.0
487.0
647.0
642.0
061.0
505.0
021.0
261.0
715.0
408.0
657.0
355.0
124.0
3P
681.0
593.0
271.0
604.0
165.0
951.0
341.0
906.0
685.0
674.0
222.0
026.0
112.0
512.0
736.0
646.0
838.0
136.0
574.0
4P
931.0
303.0
231.0
374.0
253.0
541.0
111.0
733.0
903.0
981.0
591.0
843.0
702.0
112.0
673.0
863.0
927.0
753.0
703.0
5P
521.0
212.0
161.0
604.0
602.0
402.0
491.0
602.0
602.0
402.0
991.0
212.0
802.0
602.0
012.0
902.0
415.0
502.0
312.0
6P
621.0
332.0
782.0
723.0
313.0
661.0
190.0
303.0
292.0
861.0
791.0
733.0
981.0
091.0
183.0
753.0
386.0
853.0
342.0
7P
911.0
912.0
292.0
764.0
122.0
661.0
380.0
342.0
912.0
591.0
361.0
102.0
081.0
781.0
232.0
642.0
719.0
112.0
952.0
8P
591.0
322.0
472.0
772.0
612.0
551.0
770.0
622.0
902.0
171.0
661.0
391.0
371.0
261.0
471.0
552.0
329.0
691.0
412.0
9P
001.0
982.0
001.0
263.0
012.0
990.0
791.0
822.0
202.0
641.0
731.0
833.0
321.0
251.0
443.0
153.0
586.0
453.0
842.0
01P
351.0
112.0
352.0
342.0
781.0
531.0
770.0
481.0
961.0
681.0
251.0
991.0
661.0
371.0
712.0
481.0
329.0
471.0
991.0
11P
011.0
392.0
511.0
713.0
506.0
822.0
770.0
395.0
525.0
771.0
851.0
606.0
751.0
371.0
965.0
536.0
687.0
375.0
562.0
21P
570.0
381.0
970.0
572.0
561.0
502.0
851.0
951.0
951.0
171.0
841.0
541.0
251.0
251.0
871.0
761.0
875.0
390.0
181.0
31P
381.0
612.0
581.0
793.0
380.0
731.0
040.0
580.0
080.0
151.0
941.0
501.0
911.0
151.0
192.0
652.0
749.0
660.0
823.0
41P
271.0
561.0
591.0
361.0
070.0
212.0
430.0
170.0
860.0
841.0
890.0
360.0
041.0
751.0
461.0
280.0
196.0
250.0
842.0
51P
330.0
712.0
190.0
433.0
020.0
741.0
020.0
020.0
020.0
431.0
931.0
130.0
151.0
661.0
770.0
330.0
089.0
230.0
553.0
61P
341.0
672.0
091.0
043.0
903.0
371.0
031.0
513.0
692.0
022.0
571.0
603.0
971.0
881.0
933.0
453.0
777.0
203.0
503.0
evA
4
elbaT
.sEG
fo
%01±
htiw
stesatad
61
eht
no
sMDA
latnemirepxe
91
eht
fo
ycaruccA
ehT
DOS
SOBH
FOC
DDML
ACP
DDVS
peeD
LAAG-OS
EAV
redocneotuA
ADOL
DOR
DOBA
DOPOC
DOCE
NNK
epolevne
citpillE
MVSCO
FOL
tseroFi
703.0
908.0
892.0
674.0
128.0
335.0
505.0
038.0
508.0
056.0
123.0
748.0
443.0
323.0
768.0
168.0
948.0
197.0
668.0
1P
112.0
045.0
081.0
574.0
798.0
273.0
492.0
698.0
688.0
003.0
591.0
548.0
991.0
122.0
878.0
588.0
209.0
748.0
418.0
2P
901.0
505.0
251.0
413.0
899.0
954.0
661.0
899.0
899.0
092.0
371.0
737.0
711.0
561.0
577.0
799.0
548.0
977.0
076.0
3P
391.0
974.0
071.0
584.0
729.0
532.0
341.0
049.0
039.0
788.0
881.0
088.0
291.0
312.0
709.0
619.0
629.0
088.0
788.0
4P
271.0
114.0
741.0
054.0
367.0
612.0
111.0
657.0
627.0
693.0
781.0
316.0
581.0
791.0
886.0
837.0
888.0
075.0
826.0
5P
341.0
932.0
681.0
273.0
842.0
602.0
102.0
952.0
842.0
752.0
802.0
552.0
312.0
212.0
642.0
852.0
375.0
232.0
542.0
6P
531.0
272.0
881.0
563.0
365.0
812.0
222.0
665.0
065.0
413.0
002.0
335.0
961.0
771.0
965.0
965.0
067.0
055.0
563.0
7P
051.0
392.0
662.0
343.0
295.0
481.0
380.0
626.0
185.0
254.0
251.0
693.0
051.0
271.0
644.0
836.0
719.0
893.0
425.0
8P
651.0
503.0
372.0
871.0
505.0
581.0
770.0
025.0
994.0
362.0
371.0
773.0
151.0
261.0
063.0
415.0
329.0
883.0
943.0
9P
801.0
074.0
301.0
792.0
377.0
441.0
371.0
787.0
767.0
305.0
851.0
595.0
911.0
651.0
986.0
567.0
178.0
147.0
654.0
01P
121.0
613.0
241.0
912.0
365.0
891.0
770.0
055.0
315.0
682.0
641.0
453.0
921.0
051.0
663.0
855.0
329.0
303.0
273.0
11P
821.0
463.0
590.0
363.0
659.0
446.0
023.0
959.0
949.0
863.0
951.0
887.0
541.0
461.0
767.0
029.0
288.0
208.0
954.0
21P
531.0
542.0
921.0
661.0
772.0
191.0
791.0
372.0
072.0
362.0
441.0
312.0
821.0
841.0
082.0
972.0
856.0
590.0
662.0
31P
570.0
462.0
770.0
362.0
457.0
333.0
040.0
857.0
357.0
835.0
531.0
303.0
901.0
841.0
436.0
267.0
259.0
760.0
284.0
41P
912.0
082.0
171.0
582.0
443.0
852.0
430.0
743.0
633.0
142.0
901.0
751.0
021.0
151.0
604.0
663.0
318.0
550.0
863.0
51P
730.0
803.0
940.0
504.0
020.0
222.0
020.0
020.0
020.0
821.0
341.0
750.0
451.0
271.0
872.0
930.0
089.0
730.0
525.0
61P
051.0
183.0
461.0
143.0
526.0
782.0
661.0
036.0
516.0
483.0
471.0
794.0
461.0
381.0
275.0
926.0
458.0
174.0
715.0
evA
D. Dobos et al.

ComputersandChemicalEngineering175(2023)108263
10
5
elbaT
.sEG
fo
%5±
htiw
stesatad
61
eht
no
sMDA
latnemirepxe
91
eht
fo
PO
ehT
DOS
SOBH
FOC
DDML
ACP
DDVS
peeD
LAAG-OS
EAV
redocneotuA
ADOL
DOR
DOBA
DOPOC
DOCE
NNK
epolevnE
citpillE
MVSCO
FOL
tseroFi
650.0
113.0
460.0
633.0
703.0
380.0
342.0
623.0
303.0
812.0
790.0
413.0
351.0
611.0
363.0
943.0
937.0
703.0
563.0
1P
740.0
903.0
530.0
313.0
324.0
630.0
091.0
054.0
314.0
072.0
480.0
864.0
580.0
101.0
005.0
115.0
038.0
064.0
543.0
2P
930.0
163.0
781.0
680.0
267.0
190.0
000.0
767.0
627.0
581.0
190.0
764.0
740.0
590.0
384.0
097.0
377.0
915.0
773.0
3P
250.0
403.0
830.0
513.0
494.0
430.0
000.0
055.0
425.0
693.0
490.0
465.0
080.0
090.0
385.0
495.0
088.0
875.0
493.0
4P
130.0
722.0
320.0
934.0
872.0
840.0
000.0
952.0
822.0
790.0
890.0
472.0
901.0
911.0
503.0
592.0
757.0
482.0
722.0
5P
100.0
411.0
440.0
073.0
501.0
601.0
190.0
701.0
601.0
301.0
890.0
311.0
801.0
601.0
011.0
901.0
415.0
501.0
511.0
6P
930.0
661.0
022.0
172.0
352.0
690.0
000.0
242.0
922.0
290.0
321.0
772.0
211.0
611.0
623.0
003.0
896.0
103.0
771.0
7P
930.0
751.0
922.0
944.0
551.0
201.0
000.0
081.0
351.0
821.0
190.0
531.0
801.0
911.0
961.0
481.0
000.1
741.0
002.0
8P
821.0
761.0
412.0
432.0
451.0
690.0
000.0
561.0
641.0
701.0
101.0
131.0
701.0
690.0
111.0
791.0
000.1
631.0
451.0
9P
130.0
042.0
130.0
823.0
051.0
730.0
241.0
961.0
141.0
580.0
270.0
982.0
650.0
880.0
692.0
203.0
796.0
603.0
391.0
01P
380.0
151.0
291.0
091.0
221.0
370.0
000.0
911.0
301.0
521.0
580.0
931.0
990.0
801.0
951.0
911.0
000.1
211.0
731.0
11P
630.0
042.0
140.0
462.0
575.0
271.0
000.0
165.0
784.0
511.0
980.0
775.0
880.0
701.0
535.0
606.0
708.0
045.0
702.0
21P
710.0
931.0
120.0
142.0
811.0
661.0
111.0
111.0
111.0
521.0
990.0
690.0
201.0
501.0
331.0
021.0
585.0
930.0
631.0
31P
941.0
781.0
151.0
283.0
540.0
801.0
000.0
740.0
240.0
811.0
511.0
860.0
380.0
811.0
362.0
622.0
489.0
820.0
403.0
41P
341.0
831.0
761.0
631.0
730.0
291.0
000.0
830.0
530.0
021.0
760.0
030.0
111.0
921.0
731.0
050.0
007.0
910.0
622.0
51P
310.0
302.0
370.0
423.0
000.0
431.0
000.0
000.0
000.0
911.0
321.0
210.0
531.0
151.0
950.0
410.0
000.1
310.0
543.0
61P
750.0
312.0
801.0
292.0
942.0
890.0
940.0
652.0
432.0
051.0
590.0
742.0
990.0
011.0
382.0
892.0
018.0
342.0
442.0
evA
6
elbaT
.sEG
fo
%01±
htiw
stesatad
61
eht
no
sMDA
latnemirepxe
91
eht
fo
PO
ehT
DOS
SOBH
FOC
DDML
ACP
DDVS
peeD
LAAG-OS
EAV
redocneotuA
ADOL
DOR
DOBA
DOPOC
DOCE
NNK
epolevnE
citpillE
MVSCO
FOL
tseroFi
301.0
977.0
570.0
443.0
897.0
804.0
773.0
018.0
377.0
565.0
690.0
628.0
621.0
411.0
858.0
948.0
769.0
457.0
858.0
1P
090.0
974.0
050.0
993.0
098.0
972.0
091.0
988.0
778.0
991.0
160.0
138.0
660.0
890.0
968.0
778.0
669.0
438.0
497.0
2P
530.0
864.0
280.0
852.0
000.1
724.0
101.0
000.1
000.1
632.0
501.0
917.0
440.0
990.0
267.0
000.1
078.0
367.0
746.0
3P
760.0
304.0
730.0
004.0
129.0
721.0
000.0
539.0
429.0
578.0
350.0
768.0
850.0
880.0
898.0
019.0
889.0
968.0
678.0
4P
960.0
053.0
240.0
193.0
937.0
131.0
000.0
237.0
896.0
923.0
680.0
275.0
380.0
101.0
656.0
217.0
539.0
325.0
095.0
5P
120.0
441.0
070.0
813.0
351.0
601.0
690.0
761.0
551.0
561.0
601.0
261.0
701.0
111.0
351.0
561.0
285.0
631.0
251.0
6P
940.0
902.0
901.0
503.0
525.0
251.0
551.0
035.0
225.0
452.0
221.0
294.0
680.0
890.0
435.0
435.0
587.0
015.0
903.0
7P
370.0
932.0
302.0
392.0
165.0
221.0
000.0
995.0
845.0
114.0
670.0
643.0
370.0
101.0
204.0
216.0
000.1
053.0
984.0
8P
680.0
852.0
312.0
611.0
074.0
721.0
000.0
684.0
364.0
212.0
701.0
233.0
280.0
690.0
413.0
974.0
000.1
443.0
203.0
9P
930.0
534.0
430.0
542.0
757.0
880.0
711.0
177.0
057.0
864.0
590.0
865.0
250.0
390.0
766.0
847.0
698.0
327.0
814.0
01P
840.0
562.0
070.0
751.0
035.0
141.0
000.0
515.0
574.0
232.0
670.0
703.0
750.0
280.0
023.0
425.0
000.1
152.0
523.0
11P
550.0
813.0
020.0
013.0
559.0
326.0
072.0
859.0
649.0
323.0
980.0
577.0
470.0
790.0
057.0
519.0
219.0
887.0
814.0
21P
180.0
402.0
470.0
711.0
632.0
351.0
551.0
232.0
032.0
222.0
390.0
861.0
470.0
890.0
142.0
932.0
966.0
240.0
622.0
31P
730.0
732.0
930.0
432.0
447.0
313.0
000.0
847.0
247.0
225.0
001.0
472.0
270.0
511.0
026.0
257.0
889.0
030.0
464.0
41P
191.0
852.0
141.0
362.0
123.0
142.0
000.0
423.0
313.0
612.0
870.0
721.0
980.0
221.0
783.0
443.0
728.0
220.0
053.0
51P
810.0
692.0
030.0
893.0
000.0
112.0
000.0
000.0
000.0
311.0
721.0
930.0
831.0
751.0
462.0
020.0
000.1
810.0
915.0
61P
660.0
433.0
180.0
482.0
006.0
822.0
190.0
606.0
985.0
433.0
290.0
364.0
080.0
401.0
345.0
506.0
998.0
534.0
484.0
evA
D. Dobos et al.

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Table 7 4. Experimental results and discussions
The Friedman test results for 19 methods on 32 datasets.
Metric Chi-squared df p-value 4.1. Comparison among ADMs
Accuracy 331.74 18 <2.2e-16
F1 331.41 18 <2.2e-16 Tables 3-6 show the accuracy and OP results of the 19 experimental
OP 333.29 18 <2.2e-16 ADMs on the 32 test datasets. The F1 Score and Selectivity results of the
Selectivity 344.8 18 <2.2e-16 ADMs can be found in the Supplemental Material. The Friedman test
returns p-values smaller than 2.2E-16 for each performance metric
which means we reject the null hypothesis of “no difference in the
generation for testing data is the same as the training data generation.
performances of all ADMs” (Table 7). The Nemenyi post-hoc test results
According to a system with m streams, we generated the test data of
in Figs.2-5 show a similar pattern relating to the accuracy, F1 score, and
(m+1)∗1000 samples in which 1000 samples with no-GE, 1000 sam-
OP in which OCSVM ranks first among 19 methods on these perfor-
ples with GE on the mth stream. The information details of experimental
mance metrics.
datasets generated from 16 systems are shown in Table A1.
The performances of all ADMs on the test samples were reported
4.1.1. Comparison based on detection accuracy
according to 4 performance metrics namely Overall power (OP), Selec-
For accuracy, the Nemenyi post-hoc test result indicates that OCSVM
tivity, Accuracy, and F1-Score. OP and Selectivity are two popular
ranks first among all experimental methods and is better than 15 ADMs
metrics when evaluating the performance of GED methods while Ac-
(PCA, iForest, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep
curacy and F1-Score are two popular metrics used in the ML community
SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL). Elliptic Envelop
to evaluate the performance of ML methods. We illustrate the confusion
ranks second and is better than 9 ADMs (LOF, LODA, Deep SVDD, ECOD,
matrix which summarises how successful an ADM is at predicting sam-
COF, ROD, COPOD, SOD, SO-GAAL). The top 5 ADMs ranked based on
ples belonging to GE or non-GE class. Four performance metrics are
accuracy are OCSVM, Elliptic Envelope, KNN, VAE, and PCA in which
computed based on the confusion matrix by using the Eqs. (1)–(4). Ac-
the Nemenyi test indicates that there are no differences in the perfor-
curacy aims to measure all the correctly identified cases i.e., considering
mance of OCSVM, Elliptic Envelope, KNN, and VAE. The 5 poorest
both true positive and true negative cases of a GE detector. The OP is
methods based on accuracy are COF, ROD, COPOD, SOD, and SO-GAAL.
intuitively the ability of a GE detector to find all the positive samples i.e.,
In detail, OCSVM obtains an average accuracy of 0.777 on 5% GE
GE samples. The Selectivity meanwhile is intuitively the ability of a GE
datasets, which is higher than the second-best method (Elliptic Enve-
detector not to label as positive a sample that is negative i.e., non-GE. It
lope) by more than 40%. There are 9 ADMs (iForest, LOF, Elliptic En-
is recognised that the OP is the Recall while the Selectivity is the Pre-
velope, KNN, ABOD, Autoencoder, VAE, PCA, and LMDD) which obtain
cision, two popular performance matrices used in the ML community.
accuracies between 30% and 35%. SO-GAAL and SOD are the two
The F1 score takes into consideration both False Negative and False
poorest methods in this experiment in which their average accuracies
Positive in the detection results as the metric is the harmonic mean of the
are only about 14%. It is observed that P16 is the most challenging
Precision (Selectivity) and Recall (OP).
dataset for the experimental methods in which 10 methods obtained the
Predicted GE poorest results on this dataset compared to those on the other datasets.
Actual GE GE =Yes GE =No
Meanwhile, on the P1 dataset, 8 methods obtained the highest value of
GE =Yes True Positive (TP) False Negative (FN) accuracy among their results on 16 datasets.
GE =No False Positive (FP) True Negative (TN)
On 10% GE datasets, the accuracies of 13 methods increase at
different rates while the performances of the others remain the same or
Numberofsamplescorrectlydetected TP+TN
Accuracy= = even poorer than their performances on 5% GE datasets. Autoencoder
Numberof simulationsamplesmade TP+TN+FP+FN
and PCA are two methods with the most significant increase of 0.319
(1)
and 0.316. By contrast, COF, COPOD, and ECOD show a decrease in their
Numberof grosserrorscorrectlyidentified TP accuracies (0.190 to 0.164 of COF, 0.179 to 0.164 of COPOD, and 0.188
OP=Recall= Numberof grosserrorssimulated = TP+FN (2) to 0.183 of ECOD). Even though the average accuracy of OCSVM in-
creases by only 0.077, this method is still the best ADM on 10% GE
Numberofgrosserrorscorrectlyidentified datasets (0.854 vs. 0.630 of the second-rank method VAE).
Selectivity=Precision=
Totalnumberof grosserrorsdetected On 5% GE cases, OCSVM ranks first on 15 datasets. This method is
TP outperformed by Elliptic Envelope, VAE, and PCA on the P3 datasets,
= TP+FP (3) obtaining 5% smaller accuracy than the first ranked method (Elliptic
Envelope). When the magnitude of GEs increases to 10%, the better
2 × Precision × Recall performance of OCSVM is not as clear as in the 5% cases in which
F1= (4)
Precision+Recall OCSVM ranks first on 12 datasets. On the P1 and P4 dataset, OCSVM
ranks fourth while on P3 and P12 datasets, OCSVM ranks fifth among all
We used the Friedman test (Garcia and Herrera, 2008) to test the
methods. The differences between the accuracy of OCSVM and the top
difference between the performances concerning each of these 4 metrics
performance methods on the P1 and P5 dataset are not significant. On
of 19 experimental ADMs on 32 test datasets. The Friedman test is used
the P1 dataset, for example, the accuracy of OCSVM is 0.849, which is
to test the null hypothesis that all methods perform equally on the
about 2% smaller than the top 3 methods on this dataset (0.861 of
datasets. If the null hypothesis is rejected i.e., the p-value of the Fried-
Elliptic Envelope, 0.866 of iForest, and 0.87 of KNN). On the P4 dataset,
man test is smaller than a specific threshold, a post-hoc test is then
OCSVM obtained an accuracy of 0.926 which is slightly smaller than
conducted. In this case, we used Nemenyi post-hoc test for all pairwise
that of PCA (0.927), Autoencoder (0.930), and VAE (0.940). Meanwhile,
comparisons based on the rankings of ADMs on all experimental test
on P3 and P12 datasets, although OCSVM performed well, it was out-
datasets. Two methods are considered to perform differently with a
performed by some ADMs, for example, 0.845 vs. 0.998 of Autoencoder,
statistical significance if the p-value computed from the post-hoc test
VAE, and PCA on the P3 dataset.
statistic is smaller than an adjusted value of confidence level computed
from Nemenyi’s procedure. In this work, the confidence level of the
4.1.2. Comparison based on overall power
Nemenyi test was set to 0.05.
For OP, the null hypothesis that all methods performed similarly is
rejected. The Nemenyi post-hoc test result in Fig. 3 shows that OCSVM
11

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 2. Nemenyi test results on Accuracies of 19 ADMs
OCSVM >PCA, iForest, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
Elliptic Envelope >LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
KNN >LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
VAE, PCA, iForest, LMDD >Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
Autoencoder >ECOD, COF, ROD, COPOD, SOD, SO-GAAL.
Fig. 3. Nemenyi test results on OPs of 19 ADMs
OCSVM >VAE, iForest, PCA, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
Elliptic Envelope >LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
KNN >LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
VAE, PCA, iForest >Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL.
12

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 4. Nemenyi test results on selectivity values of 19 ADMs
SOD, Elliptic Envelope, COPOD >iForest, ROD, LOF, LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL
VAE >LOF, LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL
PCA, Autoencoder, COF >LMDD, LODA, HBOS, ECOD, OCSVM, Deep SVDD, SO-GAAL
KNN, ABOD >ECOD, OCSVM, Deep SVDD, SO-GAAL
iForest, ROD, LOF >OCSVM, Deep SVDD, SO-GAAL.
obtains better results compared to the VAE, iForest, PCA, LMDD, selectivity are even better than those on 5% GE datasets: many methods
Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, obtained Selectivity of 99%.
COPOD, SOD, and SO-GAAL on the 32 datasets. On 5% GE datasets, The Nemenyi test results indicate that SOD, Elliptic Envelope, and
OCSVM ranks first on 15 datasets and ranks second on the P3 datasets. COPOD are better than iForest, ROD, LOF, LMDD, LODA, HBOS, ECOD,
On 10% GE datasets, OCSVM ranks first on 14 datasets and ranks fifth on OCSVM, Deep SVDD, and SO-GAAL. It is noted that SOD is the second
the P3 and P12 dataset. Compared to the results relating to accuracy poorest method among 19 ADMs on the other performance metrics. The
where OCSVM ranks fourth on the P1 and P4 dataset for OP, OCSVM high value of the selectivity of SOD is from its small value of false pos-
ranks first on these datasets. It is noted that OP is the Recall, which is itive because this method is only able to detect a very small number of
intuitively the ability of a GE detector to find all the GE samples. This GE samples and most of these detections are correct. A similar obser-
means OCSVM has a powerful ability to detect GE samples in a test vation can be found in the case of COPOD.
dataset. In contrast, Elliptic Envelope and VAE are two methods obtaining the
Once again, the Elliptic Envelope is the second-best method in our second and fourth ranks concerning the Selectivity metric. This dem-
experiment. Although this method did not perform well on the 5% GE onstrates the ability of these methods not to label as positive a sample
datasets like P6, P11, P15, and P16, on the 10% GE datasets, its OP result that is negative i.e., non-GE. OCSVM, meanwhile, was slightly out-
increases significantly on 13 datasets except P4 dataset (an increase performed by some ADMs concerning the Selectivity metric (OCSVM’s
from 0.880 to 0.910), P6 dataset (an increase from 0.109 to 0.165) and average Selectivity score was 0.931 for up to 5% GEs compared to the
P16 dataset (an increase from 0.014 to 0.020). On P1 and P14 dataset, best average Selectivity score was 0.978 of COPOD), although this
for example, the OPs of the Elliptic Envelope increase about 50% when method ranks first concerning the other performance metrics. That
GE magnitude increases from 5% to 10%. VAE performed in the same means OCSVM tends to predict non-GE samples to have GEs, resulting in
manner as Elliptic Envelope in which it did not obtain high perfor- slightly high values of the false positive (or slightly low values of the
mances on 5% GE datasets but improved the performances on 10% GE Selectivity).
datasets. This method unfortunately could not detect any GE samples on
P16 dataset (its OP is 0.000 which means its true positive is 0.000). 4.1.4. Comparison based on F1 score
We compared the ADMs based on the F1 Score (please see the results
4.1.3. Comparison based on selectivity in Table.S3 and Table.S4 in the Supplemental Material). In this case, the
The performances of all ADMs for Selectivity are shown in Table S1 p-value obtained by using the Friedman test is smaller than 0.05. Hence,
and S2 in the Supplemental Material. We again reported the Nemenyi we rejected the null hypotheses and conducted the post-hoc test for all
post-hoc test results in Fig. 4 for the pairwise comparison. On this per- pairwise comparisons among the 19 methods. A similar pattern can be
formance metric, SOD, Elliptic Envelope, COPOD, VAE, and PCA are the observed from the Nemenyi test results on accuracy and Overall Power.
top 5 methods. It is observed that 18 ADMs obtain high values of Based on the Nemenyi test, OCSVM is better than iForest, PCA, LMDD,
selectivity on the 5% GE datasets except for SO-GAAL on some datasets. Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD,
On 10% GE datasets, the results of those 18 methods relating to the COPOD, SOD, SO-GAAL. The second-ranked method Elliptic Envelope
13

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 5. Nemenyi test results on F1 scores of 19 ADMs
OCSVM >iForest, PCA, LMDD, Autoencoder, ABOD, HBOS, LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
Elliptic Envelope >LOF, LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
KNN >LODA, Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
VAE, PCA, iForest >Deep SVDD, ECOD, COF, ROD, COPOD, SOD, SO-GAAL
LMDD >ECOD, COF, ROD, COPOD, SOD, SO-GAAL.
meanwhile is better than LOF, LODA, Deep SVDD, ECOD, COF, ROD, - Other ADMs like KNN, PCA, iForest, and VAE performed in the same
COPOD, SOD, and SO-GAAL. Once again, OCSVM ranks first among 19 manner as Elliptic Envelope, performing poorly on 5% GE datasets
methods, followed by Elliptic Envelope and KNN. The top 5 poorest but performing well on 10% GE datasets. These methods maintained
methods are COF, ROD, COPOD, SOD, and SO-GAAL. the middle ranks concerning 4 performance metrics.
On 5% GE datasets, OCSVM ranks first on up to 15 datasets for F1 - SO-GAAL, SOD, COPOD, ROD, COF, ECOD, Deep SVDD, and LODA
score. This method performed poorly on the P3 dataset only, ranking are the poorest methods to detect GE in our experiments. Although
fourth on this dataset and obtaining a 3% smaller value for the F1 score SOD obtained the best results relating to selectivity, this method can
than the first-rank method. On 10% GE datasets, OCSVM ranked first on correctly detect a very small number of GE samples.
13 datasets, ranked second on P4 dataset, and ranked fifth on P3 and P12
datasets. It is noted that OCSVM ranks fourth on P1 and P4 dataset with We put some explanations about the performance differences among
10% GE for accuracy. The high values of F1 score of OCSVM indicate experimental methods. It is noted that the 16 systems we used in the
that this method obtained a good balance between the Selectivity experiments contain linear relationships between streams (do Valle
(Precision) and OP (Recall) since F1 Score is the harmonic mean of those et al., 2018). As a result, the methods like OCSVM or Elliptic Envelope
metrics. which provide decision boundaries between normal and abnormal in-
To sum up, the experimental results and the statistical test results stances with consideration to the linear relations on data attributes can
indicate that: obtain high performance on the experimental datasets. Besides, KNN
and PCA obtained good results on 10% GE datasets but performed
- OCSVM is the best ADM in the experiment concerning accuracy, F1 poorly on 5% GE datasets. This could be due to their sensitivity to
score, and OP. This method has a strong ability to detect GE samples certain parameters such as the proportion of outliers in the dataset.
(high values of OP or Recall) and achieves a balance between Pre- Previous research (Haakon et al., 2007) showed that PCA is highly
cision (Selectivity) and Recall (OP) (high values of F1 score). OCSVM sensitive to its parameters. Additionally, since PCA transforms data to a
obtained slightly smaller values of selectivity compared to the other different space, anomalous instances may exhibit either better or worse
methods. This indicates that OCSVM tends to assign the positive label discriminative characteristics when distinguished from normal in-
to non-GE samples slightly more than other methods. stances. Therefore, while PCA may perform well on some datasets, it
- Elliptic Envelope is the second-best ADM for the GED in our exper- may perform poorly on others.
iment, maintaining the second rank for four performance metrics. Poor-performing methods such as ECOD and COPOD were shown to
Although this method did not perform well on 5% GE datasets, its be ineffective in detecting dependency anomalies in previous research
performance improved significantly on 10% GE datasets. Elliptic (Songqiao et al., 2022) (ECOD and COPOD ranked 1st and 3rd as the
Envelop underperformed compared to OCSVM in general but is much poorest methods in their experiments to detect dependency anomalies).
better than that competitor on the selectivity metrics. In practice, the In our datasets, instances were generated according to process con-
Elliptic Envelope can be considered in datasets with large values of straints (such as equations of mass or energy balance) between streams,
the magnitude of GEs. resulting in dependent relationships between stream variances. This
14

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 6. The accuracies of 4 selected ADMs on the P4 dataset (10% GE) with different data transformation methods.
explains why ECOD and COPOD performed poorly on the experimental Accuracy of 4 selected ADMs on the experimental systems with a
datasets. different number of retained components or dimensions. The red dashed
lines in these figures show the accuracy of an ADM on the original P4
dataset with 10% of GE. We denoted “Method Name+PCA”, “Method
4.2. The impacts of data preparation Name+Normal”, “Method Name+Bernoulli”, and “Method Name-
+Achlioptas” as the names of an ADM training on dataset transformed
We investigate the impacts of data preparation on the performance of
by using a data transformation method. The figures of the other methods
ADMs on the experimental datasets. The training data was transformed
as well as the figures relating to OP, F1-Score, and Selectivity outputs
by using PCA or RP before feeding into an ADM. Fig. 6 shows the
15

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 7. The performance of 6 selected ADMs on P1 datasets.
Fig. 8. The performance of 6 selected ADMs on P2 datasets.
can be found in Fig S1-S4 in the Supplemental Material. using Normal RP in which the accuracy of COPOD increases by up to
It is observed that using either PCA or Random Projection does not 13.8%.
boost the performance of OCSVM. When 1,2,3, and 4 components (di- Significant improvements can be observed in the cases associated
mensions) were chosen, the accuracies of OCSVM on those transformed with HBOS. By using Bernoulli RP, the accuracy of HBOS can improve by
datasets are smaller than the accuracy of OCSVM on the original dataset. up to more than 30% with 2, 3, 4, 5, and 6 dimensions. Normal RP also
When the number of retained components (dimensions) were 5 and 6, can boost the performance of HBOS +Normal with smaller increases
the accuracies associated with PCA, normal RP, Bernoulli RP, and from 10% to 30%. HBOS +Achlioptas meanwhile does not show any
Achlioptas RP are equal to the original accuracy. improvement when 1, 3, 4, and 5 dimensions were used. Finally, the
By contrast, using data transformation can improve the performance results associated with LMDD method show a different pattern
of LMDD, COPOD, and HBOS to varying degrees. Concerning COPOD, compared to those of OCSVM, COPOD, and HBOS. While using 1
the COPOD +PCA case attains 25.3%, 29.2%, 25.5%, 26.3%, 23.8%, component or dimension helped to significantly increase the accuracy of
and 22% with 1, 2, 3, 4, 5, and 6 retained components respectively LMDD (more than 50% increase), the results are even poorer than the
which are 2%(cid:0) 9% higher than the original result of COPOD. When original one when more than 1 component or dimension was used.
using RP, COPOD can improve its performance in all cases except To sum up, the experiments demonstrate that using a data trans-
COPOD +Achlioptas with 1 dimension. The most improved case is by formation method like PCA or RP can improve the performance of an
16

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 9. The performance of 6 selected ADMs on P3 datasets.
Fig. 10. The performance of 6 selected ADMs on P4 datasets.
ADM with different significances. For the best-performing methods data top 6 ADMs namely OCSVM, KNN, VAE, PCA, Elliptic Envelope, and
transformation/dimensional reduction does not significantly improve iForest on 4 systems with two different training sizes: training dataset 1
GED performance. For the poorest performing methods, it does help, (1000 non-GEs and m*10 observations where GEs are present on each
however not significantly to challenge the best-performing methods. In stream) and training dataset 2 (10,000 non-GEs observations and m*100
practice, a data transformation method can be used on the measurement observations where GEs are present on each stream). Dataset 2 is 10
data before it is fed into an ADM. To determine which data trans- times larger than dataset 1 however the ratio of GEs to non-GEs has been
formation methods will be used for a particular dataset and ADM, we maintained.
can evaluate them on a validation set and compare their performances. It can be seen that using different numbers of training samples may
It is widely recognized that if a method performs well on the validation impact the performance of some methods. On P1 and P2 system, the
set, it can likely obtain high performance on the test data. performance of VAE and OCSVM improve slightly when more training
samples are available. In detail, on P1 system, the OP of VAE is 34.1%
(5%) and 84.5% (10%) on the training dataset 2 which is better than the
4.3. The impacts of size of training data
OP of VAE on the training dataset 1 by 1.5% (5%) and 3.5% (10%). On
P2 dataset, the OP of OCSVM slightly increases from 82.98% (5%) and
We investigated impacts of the size of training dataset on the per-
96.57% (10%) (on the training dataset 1) to 83.8% (5%) and 97.11%
formance of ADMs for the GED. Figs. 7-10 show the performances of the
17

D. Dobos et al.                                                                                                                                                                                                                                    ComputersandChemicalEngineering175(2023)108263
|     |     |     |     |     |     |  493.9261   482.612 |     |     |     |     |     |     |  556.3261   303.512 |
| --- | --- | --- | --- | --- | --- | ------------------- | --- | --- | --- | --- | --- | --- | ------------------- |
 228.51  742.92  382.89  429.82  387.74  365.73  251.17  503.89  818.511  936.79  472.99  125.661  666.953  33.184  412.92  690.89  827.82  826.74  694.73  826.38  769.79  801.511  946.79  878.89  41.661  379.953  979.974
|      |     |     |  38.38 |     |     |     |      |  236.9 |     |  70.17 |     |     |     |
| ---- | --- | --- | ------ | --- | --- | --- | ---- | ------ | --- | ------ | --- | --- | --- |
|  DOS |     |     |        |     |     |     |  DOS |        |     |        |     |     |     |
 SOBH  26.1  400.0  900.0  400.0  500.0  500.0  700.0  800.0  900.0  900.0  900.0  410.0  620.0  330.0  391.0  SOBH  820.0  150.0  201.0  840.0  460.0  550.0  380.0  190.0  101.0  901.0  931.0  931.0  731.0  622.0  872.0  645.0  731.0
|     |     |     |     |  10.0 |          |  13.1             |     |         |         |                         |                 |                         |                            |
| --- | --- | --- | --- | ----- | -------- | ----------------- | --- | ------- | ------- | ----------------------- | --------------- | ----------------------- | -------------------------- |
|     |     |     |     |       |          |  302.9221         |     |         |         |                         |                 |                         |  278.462  25.1611  971.321 |
|     |     |     |     |       |  266.281 |  931.762  592.721 |     |  452.01 |  685.61 |  229.21  541.52  848.92 |  242.63  318.53 |  143.63  443.66  46.381 |                            |
 502.3  879.9  912.63  715.9  802.61  429.21  766.42  587.92  781.63  586.53  742.53  684.66  FOC  572.3  2.63  286.9  81.24
|  FOC |     |     |     |  6.14 |     |     |     |     |     |     |     |     |     |
| ---- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
 27.954,52
|       |                 |                   |                   |                            |  893.0852         |  229.8393  32.382,52  903.4022 |       |               |  576.743  268.811 |  609.522  228.892    |  283.444  218.643    |  284.743  164.167  761.4942 |  128.4193  993.8022 |
| ----- | --------------- | ----------------- | ----------------- | -------------------------- | ----------------- | ------------------------------ | ----- | ------------- | ----------------- | -------------------- | -------------------- | --------------------------- | ------------------- |
|       |                 |  842.843  640.911 |  287.522  456.892 |  288.843  520.544  859.643 |  886.543  705.067 |                                |  DDML |  181.16       |  238.06           |  239.09              |  31.843              |                             |                     |
|  DDML |  833.41  412.16 |  60.16            |  889.09           |                            |                   |                                |       |  2.31         |                   |                      |                      |                             |                     |
|       |                 |                   |                   |                            |                   |                                |       |  820.0  150.0 |  561.0  840.0     |  811.0  141.0  941.0 |  261.0  561.0  851.0 |  661.0  591.0               |  543.0  381.0       |
 200.0  400.0  510.0  400.0  800.0  700.0  110.0  210.0  510.0  530.0  410.0  510.0  420.0  760.0  290.0  842.0  630.0  ACP  31.0  82.0  36.0
 ACP
|     |     |     |     |     |     |  100.421  473.551 |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ----------------- | --- | --- | --- | --- | --- | --- | --- |
 331.02  808.23  147.75  373.23  370.14  683.43  319.84  189.25  264.75  611.16  681.75  257.75  181.47  83.701  924.36  peeD  DDVS  203.0  827.0  393.0  984.0  884.0  606.0  986.0  617.0  647.0  886.0  598.0  665.1  101.2  108.0
|  peeD  DDVS |     |     |     |     |     |     |     |  93.0 |     |     |  96.0 |  33.1 |     |
| ----------- | --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | ----- | ----- | --- |
 LAAG
 211.411  288.212  31.211  815.441  417.521  333.371  740.981  731.502  945.222  727.802  834.902  781.172  957.993  739.464  99.766  107.632  972.0  104.0  786.0  883.0  394.0  264.0  895.0  356.0  517.0  147.0  586.0  307.0  978.0  413.1  165.1  121.2  397.0
|  LAAG |  67.56 |     |     |     |     |     |  -OS |     |     |     |     |     |     |
| ----- | ------ | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- |
 -OS
|     |                 |                         |                 |                         |                         |                           |      |  304.0 |  267.0  924.0  235.0 |  136.0  926.0  328.0 |  947.0  787.0 |  547.0  104.1 |  336.1  843.2  678.0 |
| --- | --------------- | ----------------------- | --------------- | ----------------------- | ----------------------- | ------------------------- | ---- | ------ | -------------------- | -------------------- | ------------- | ------------- | -------------------- |
|     |                 |                         |                 |                         |                         |                           |  EAV |  34.0  |                      |                      |  57.0         |  69.0         |                      |
|     |  668.22  309.73 |  746.66  890.73  329.64 |  169.83  429.95 |  625.66  859.47  411.66 |  890.86  728.58  65.331 |  750.451  280.902  501.77 |      |        |                      |                      |               |               |                      |
 31.56
 EAV
 redocneotuA
 redocneotuA
|     |     |     |     |     |     |     |     |  233.0 |  407.0  693.0  494.0 |  825.0  395.0  537.0 |  647.0  786.0 |  717.0  153.1 |  835.1  722.2  718.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | ------ | -------------------- | -------------------- | ------------- | ------------- | -------------------- |
 39.0
 745.12  551.33  601.33  990.14  514.43  458.35  293.85  987.75  305.76  680.85  645.85  707.57  662.021  524.931  811.391  001.96  4.0  7.0
 95.95
|       |               |                      |                      |               |                      |                      |  ADOL |  980.0  851.0 |  292.0  841.0  191.0 |  771.0  722.0  452.0 |  372.0  782.0  362.0 |  733.0  784.0 |  138.0  303.0 |
| ----- | ------------- | -------------------- | -------------------- | ------------- | -------------------- | -------------------- | ----- | ------------- | -------------------- | -------------------- | -------------------- | ------------- | ------------- |
|       |               |                      |                      |               |                      |                      |       |               |                      |                      |                      |  72.0         |  65.0         |
|  ADOL |  380.0  111.0 |  661.0  901.0  521.0 |  911.0  341.0  551.0 |  261.0  271.0 |  951.0  491.0  362.0 |  592.0  713.0  171.0 |       |               |                      |                      |                      |               |               |
 61.0
 224.5201
 857.821
|     |               |                        |                        |                         |                   |                   |      |  165.0 |  581.4  992.0  828.0 |  649.1  829.2 |  240.4  926.5  210.4 |  10.31  410.86 |  230.97 |
| --- | ------------- | ---------------------- | ---------------------- | ----------------------- | ----------------- | ----------------- | ---- | ------ | -------------------- | ------------- | -------------------- | -------------- | ------- |
|     |               |                        |                        |                         |                   |  223.6714         |  DOR |  23.0  |                      |  25.0         |                      |  30.4          |         |
|     |               |                        |                        |                         |  516.601  898.144 |  749.976  730.753 |      |        |                      |               |                      |                |         |
|     |  680.2  538.3 |  996.34  679.3  353.01 |  652.6  662.22  984.03 |  928.04  570.75  220.34 |  139.34           |                   |      |        |                      |               |                      |                |         |
 DOR
 609.041
|     |     |     |     |     |     |     |  DOBA |  706.0  632.1 |  326.2  392.1  768.1 |  705.2  992.2 |  295.2  765.4  632.2 |  114.3  545.5  606.01 |  600.03  663.31 |
| --- | --- | --- | --- | --- | --- | --- | ----- | ------------- | -------------------- | ------------- | -------------------- | --------------------- | --------------- |
 55.1
|  DOBA |  489.1  802.1 |  815.2  548.1 |  883.1  873.2  342.2 |  663.2  582.4  490.2 |  271.3  861.4 |  299.4  671.8  329.2 |     |     |     |     |     |     |     |
| ----- | ------------- | ------------- | -------------------- | -------------------- | ------------- | -------------------- | --- | --- | --- | --- | --- | --- | --- |
|       |               |  62.1         |                      |                      |  96.2         |                      |     |     |     |     |     |     |     |
 DOPOC
|        |     |     |     |     |     |     |     |  830.0  680.0 |  542.0  380.0  221.0 |  301.0  171.0  991.0 |  922.0  162.0 |  983.0  238.0 |  397.2  154.0 |
| ------ | --- | --- | --- | --- | --- | --- | --- | ------------- | -------------------- | -------------------- | ------------- | ------------- | ------------- |
|  DOPOC |     |     |     |     |     |     |     |               |                      |                      |  32.0         |  32.0         |               |
   .sEG fo %5± htiw stesatad 61 eht no sMDA 91 fo sdnoces ni semit gniniarT  700.0  860.0  910.0  230.0  620.0  840.0  750.0  760.0  870.0  760.0  760.0  911.0  752.0  741.0  2.1
|       |  20.0        |                      |                      |                      |                      |  63.0  60.1          |    .sEG fo %5± htiw stesatad 61 eht no sMDA 91 fo sdnoces ni semit gnitseT |               |                      |                      |                      |                      |                      |
| ----- | ------------ | -------------------- | -------------------- | -------------------- | -------------------- | -------------------- | -------------------------------------------------------------------------- | ------------- | -------------------- | -------------------- | -------------------- | -------------------- | -------------------- |
|       |              |                      |                      |                      |                      |                      |  DOCE                                                                      |  830.0  780.0 |  242.0  580.0  321.0 |  401.0  471.0  402.0 |  132.0  562.0  132.0 |  332.0  293.0  138.0 |  322.1  708.2  454.0 |
|  DOCE |  700.0  20.0 |  860.0  910.0  230.0 |  620.0  840.0  750.0 |  760.0  870.0  860.0 |  760.0  911.0  172.0 |  063.0  040.1  741.0 |                                                                            |               |                      |                      |                      |                      |                      |
 202.882
|     |     |     |     |     |     |     |     |     |     |     |     |  798.72 |  409.32 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------- | ------- |
 810.0  312.0  236.0  945.0  452.0  397.0  884.0  315.0  471.2  412.0  203.1  812.0  794.0  707.0  221.1  326.0  NNK  553.0  458.0  273.1  411.1  719.1  316.1  558.1  194.1  776.2  192.9  12.73
|  NNK      |     |  72.0 |     |     |                 |                         |           |           |  9.1  19.0 |     |  18.3 |     |     |
| --------- | --- | ----- | --- | --- | --------------- | ----------------------- | --------- | --------- | ---------- | --- | ----- | --- | --- |
|  epolevne |     |       |     |     |                 |                         |           |  epolevne |            |     |       |     |     |
|  citpillE |     |       |     |     |  413.01  732.82 |  257.71  053.79  193.21 |  citpillE |           |            |     |       |     |     |
 421.1  428.2  959.6  837.2  966.2  856.2  246.2  047.3  421.3  454.5  227.3  349.6  720.0  761.0  740.0  521.0  911.0  141.0  751.0  861.0  851.0  471.0  602.0  303.0  543.0  936.0  781.0
|     |     |     |     |     |     |     |     |  50.0 |     |  61.0 |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ----- | --- | ----- | --- | --- | --- |
 MVSCO  367.42  703.53  595.52  384.11  475.99  863.25  976.598  878.37  MVSCO  240.13  643.03  119.891  168.91
 905.0  546.1  418.7  058.1  283.3  401.2  609.3  446.8  324.7  783.0  181.1  155.4  512.1  790.2  565.1  331.3  650.8  753.5  798.7  845.4  225.8
 69.8
 FOL  810.0  112.0  356.0  72.0  565.0  452.0  497.0  984.0  415.0  571.2  412.0  413.1  584.0  654.0  726.0  359.0  526.0  FOL  240.0  632.0  927.0  592.0  606.0  924.0  859.0  475.0  837.0  915.2  273.0  625.1  743.0  786.0  719.0  344.1  677.0
|  tseroFi |     |     |     |     |     |  610.01 |  tseroFi |     |     |     |     |     |     |
| -------- | --- | --- | --- | --- | --- | ------- | -------- | --- | --- | --- | --- | --- | --- |
 503.1  126.1  192.2  785.1  928.1  208.1  601.2  491.2  463.2  164.2  523.2  772.2  659.2  313.4  668.4  598.2  895.0  858.0  244.1  638.0  550.1  570.1  713.1  473.1  785.1  784.1  624.1  830.2  261.3  445.3  935.7  929.1
 35.1
|  8 .elbaT |     |     |     |     |     |     |  9 .elbaT |     |     |     |     |     |     |
| --------- | --- | --- | --- | --- | --- | --- | --------- | --- | --- | --- | --- | --- | --- |
 1P  2P  3P  4P  5P  6P  7P  8P  9P  01P  11P  21P  31P  41P  51P  61P  evA  1P  2P  3P  4P  5P  6P  7P  8P  9P  01P  11P  21P  31P  41P  51P  61P  evA
18

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Table. 10
The F1 Score of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±5% of GEs.
iForest OCSVM Elliptic envelope KNN VAE PCA GT MT NT GLR IQR
P1 0.522 0.780 0.507 0.520 0.481 0.460 0.237 0.237 0.237 0.237 0.066
P2 0.509 0.870 0.672 0.661 0.617 0.591 0.414 0.622 0.498 0.622 0.495
P3 0.546 0.854 0.881 0.649 0.867 0.864 0.503 0.656 0.591 0.656 0.945
P4 0.563 0.903 0.742 0.734 0.707 0.659 0.686 0.828 0.782 0.828 0.658
P5 0.368 0.832 0.454 0.465 0.410 0.433 0.847 0.898 0.879 0.898 0.383
P6 0.204 0.649 0.195 0.195 0.190 0.189 0.192 0.451 0.332 0.451 0.069
P7 0.299 0.800 0.459 0.489 0.387 0.401 0.349 0.690 0.596 0.690 0.422
P8 0.331 0.957 0.309 0.287 0.304 0.267 0.185 0.487 0.414 0.487 0.257
P9 0.265 0.960 0.328 0.199 0.282 0.267 0.291 0.641 0.563 0.641 0.350
P10 0.323 0.804 0.463 0.456 0.289 0.260 0.552 0.838 0.775 0.838 0.711
P11 0.241 0.960 0.212 0.272 0.212 0.218 0.213 0.657 0.567 0.657 0.314
P12 0.342 0.875 0.754 0.696 0.718 0.729 0.676 0.854 0.818 0.854 0.837
P13 0.238 0.723 0.214 0.234 0.199 0.210 0.095 0.592 0.442 0.592 0.194
P14 0.465 0.973 0.368 0.416 0.091 0.086 0.522 0.896 0.845 0.896 0.872
P15 0.367 0.814 0.095 0.240 0.073 0.071 0.195 0.795 0.665 0.795 0.489
P16 0.512 0.990 0.027 0.111 0.000 0.000 0.717 0.971 0.945 0.971 0.990
Ave 0.381 0.859 0.418 0.414 0.364 0.357 0.417 0.694 0.622 0.694 0.503
Table. 11
The F1 Score of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±10% of GEs.
iForest OCSVM Elliptic envelope KNN VAE PCA GT MT NT GLR IQR
P1 0.906 0.906 0.901 0.906 0.877 0.870 0.573 0.573 0.573 0.573 0.598
P2 0.880 0.944 0.929 0.924 0.936 0.937 0.758 0.829 0.784 0.829 0.893
P3 0.784 0.912 0.998 0.862 0.999 0.999 0.694 0.778 0.739 0.778 0.998
P4 0.930 0.958 0.949 0.943 0.964 0.956 0.922 0.955 0.953 0.955 0.936
P5 0.738 0.937 0.829 0.789 0.842 0.847 0.913 0.932 0.923 0.932 0.824
P6 0.260 0.705 0.280 0.262 0.283 0.263 0.194 0.491 0.370 0.491 0.113
P7 0.470 0.856 0.693 0.693 0.689 0.686 0.619 0.809 0.751 0.809 0.681
P8 0.653 0.957 0.756 0.571 0.746 0.716 0.460 0.703 0.638 0.703 0.789
P9 0.461 0.960 0.646 0.476 0.652 0.637 0.549 0.768 0.721 0.768 0.673
P10 0.588 0.928 0.856 0.799 0.870 0.861 0.822 0.946 0.931 0.946 0.932
P11 0.488 0.960 0.686 0.482 0.678 0.691 0.551 0.860 0.804 0.860 0.825
P12 0.588 0.934 0.955 0.856 0.977 0.976 0.857 0.932 0.920 0.932 0.977
P13 0.367 0.786 0.384 0.386 0.375 0.381 0.176 0.708 0.550 0.708 0.421
P14 0.633 0.975 0.858 0.765 0.856 0.853 0.835 0.955 0.918 0.955 0.961
P15 0.516 0.895 0.512 0.557 0.490 0.486 0.470 0.883 0.799 0.883 0.930
P16 0.682 0.990 0.039 0.418 0.000 0.000 0.894 0.977 0.964 0.977 0.995
Ave 0.622 0.913 0.704 0.668 0.702 0.697 0.643 0.819 0.771 0.819 0.784
Table. 12
The Selectivity of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±5% of GEs.
iForest OCSVM Elliptic envelope KNN VAE PCA GT MT NT GLR IQR
P1 0.919 0.826 0.926 0.916 0.917 0.913 0.901 0.901 0.901 0.901 0.972
P2 0.972 0.915 0.982 0.977 0.981 0.979 0.980 0.958 0.960 0.958 0.997
P3 0.990 0.954 0.997 0.989 0.998 0.998 0.990 0.971 0.976 0.971 0.997
P4 0.983 0.927 0.989 0.989 0.989 0.987 0.984 0.949 0.959 0.949 0.997
P5 0.972 0.925 0.981 0.978 0.979 0.977 0.913 0.897 0.901 0.897 0.991
P6 0.892 0.882 0.894 0.896 0.885 0.889 0.883 0.879 0.878 0.879 0.894
P7 0.949 0.936 0.974 0.978 0.967 0.969 0.971 0.942 0.946 0.942 0.988
P8 0.962 0.917 0.967 0.960 0.968 0.968 0.954 0.942 0.944 0.942 0.978
P9 0.966 0.923 0.983 0.950 0.979 0.978 0.951 0.940 0.939 0.940 0.982
P10 0.985 0.951 0.998 0.992 0.995 0.995 0.980 0.955 0.956 0.955 0.991
P11 0.967 0.923 0.974 0.956 0.978 0.977 0.965 0.943 0.947 0.943 0.976
P12 0.984 0.954 0.998 0.995 0.996 0.996 0.992 0.965 0.972 0.965 0.995
P13 0.957 0.945 0.958 0.956 0.959 0.957 0.956 0.948 0.947 0.948 0.959
P14 0.987 0.962 1.000 0.995 1.000 1.000 0.996 0.975 0.975 0.975 0.994
P15 0.981 0.971 0.990 0.985 0.993 0.991 0.983 0.970 0.972 0.970 0.985
P16 0.993 0.980 1.000 1.000 0.000 0.000 0.998 0.983 0.986 0.983 0.995
Ave 0.966 0.931 0.976 0.970 0.912 0.911 0.962 0.945 0.947 0.945 0.981
(10%) (on the training dataset 2). A similar pattern can be found in the set 1. For example, the F1 score of Elliptic Envelope is 50.69% (5%) and
performance of VAE and OCSVM relating to accuracy and F1 score. On 90.14% (10%) on the training dataset 1 and 50.1% (5%) and 89.9%
P4 system, the performance of 5 methods (VAE, KNN, PCA, OCSVM, and (10%) on the training dataset 2 of P1 system, respectively. The F1 score
Elliptic Envelope) improve with more training samples except for iForest of iForest decreased from 52.22% (5%) and 90.56% (10%) to 50.5%
on the P4 10% GE dataset. (5%) and 89.6% (10%) when more training samples were used. On P3
By contrast, on P1 and P2 system, Elliptic Envelope, KNN, PCA, and system with 5% GE, the reductions in the performance Elliptic Envelope,
iForest performed slightly poorer on training dataset 2 than on training KNN, PCA, and iForest are more significant than those on the P1 and P2
19

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Table. 13
The Selectivity of the top 6 ADMs and 5 statistical tests on the 16 datasets with ±10% of GEs.
iForest OCSVM Elliptic envelope KNN VAE PCA GT MT NT GLR IQR
P1 0.960 0.852 0.961 0.960 0.956 0.956 0.966 0.966 0.966 0.966 0.998
P2 0.987 0.924 0.987 0.987 0.989 0.989 0.990 0.972 0.977 0.972 0.999
P3 0.993 0.958 0.997 0.993 0.998 0.998 0.992 0.979 0.984 0.979 0.997
P4 0.991 0.930 0.992 0.993 0.995 0.994 0.991 0.962 0.971 0.962 1.0
P5 0.987 0.939 0.991 0.989 0.991 0.992 0.925 0.907 0.912 0.907 0.997
P6 0.914 0.892 0.926 0.917 0.921 0.921 0.908 0.891 0.898 0.891 0.940
P7 0.974 0.941 0.987 0.986 0.988 0.989 0.988 0.951 0.960 0.951 0.993
P8 0.982 0.917 0.990 0.984 0.990 0.990 0.983 0.965 0.969 0.965 0.995
P9 0.976 0.923 0.989 0.978 0.988 0.989 0.972 0.952 0.953 0.952 0.992
P10 0.991 0.963 0.999 0.996 0.999 0.999 0.987 0.961 0.966 0.961 0.994
P11 0.986 0.923 0.994 0.981 0.995 0.995 0.992 0.963 0.968 0.963 0.995
P12 0.991 0.959 0.998 0.996 0.998 0.997 0.994 0.968 0.976 0.968 0.995
P13 0.973 0.953 0.980 0.976 0.982 0.981 0.980 0.956 0.959 0.956 0.985
P14 0.992 0.963 1.000 0.998 1.000 1.000 0.998 0.978 0.979 0.978 0.995
P15 0.987 0.975 0.998 0.995 0.999 0.999 0.995 0.975 0.979 0.975 0.995
P16 0.995 0.980 1.000 1.000 0.000 0.000 0.999 0.984 0.986 0.984 0.994
Ave 0.980 0.937 0.987 0.983 0.924 0.924 0.979 0.958 0.963 0.958 0.9915
Fig.11. Nemenyi test results on Accuracy when comparing 6 ADMs to 5 statistical tests
OCSVM >NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT
MT, GLR>VAE, KNN, PCA, iForest, GT
NT >iForest, GT.
system. VAE for example obtained 76.72% of OP on the training dataset 236.701, 2204.309, and 216.284 s on average, respectively. The training
1 while this method only obtained 57.5% of OP on the training dataset 2. time of ROD is the smallest among these 4 methods on the P1-P15
To sum up, the size of training datasets may affect the performances datasets. In detail, for the P1 dataset, ROD took around 2 s for
of ADMs on experimental systems with different significances. Some training while SO-GAAL, LMDD, and SOD required 65.76, 14.338, and
methods obtained better results while some methods performed poorer 15.822 s respectively. From P2 to P15, SO-GAAL required at most
when more training samples were used. When applying an ADM on a 464.937 s (on P15) which is lower than the required training time of
training dataset, the method tries to distinguish between GE and non-GE ROD on P15 by more than 200 s, while SOD had the highest training
samples to form a detection-making strategy on test samples. Using more time at around 360 s on the P14 dataset. For the P16 dataset, SO-GAAL
training samples may change the discriminative ability of the training took just around 10 min for training, while ROD and SOD required
data that affect the performance of the detection-making strategy of 4176.322 and 1629.394 s, which is higher by 6.15 and 3.39 times
ADMs. compared to the time for training on the P15 dataset. Finally, the sets of
training time of LMDD on the P1-P13 dataset were from 14 s to almost
4.4. The training and testing time 13 min, but on P14, P15, and P16 dataset the required times for training
were more than 25,000 s or almost 7 h, which is the highest among all
Table 8 shows the training time of 19 ADMs on the 16 datasets with methods on all datasets.
±5% of GEs. The experiments were conducted on a PC with a Core i7 Table 9 shows the testing time for the 19 ADMs on the 16 datasets.
processor and 128GB RAM. For iForest, LOF, OCSVM, Elliptic Envelope, The methods which did not require more than 5 min for training also had
KNN, ECOD, COPOD, ABOD, LODA, Autoencoder, VAE, Deep SVDD, small testing time. Even though SO-GAAL required from 1 to 7.73 min
PCA, COF, HBOS, in most cases their training times never exceed five for training, it only required less than 1 s for testing on all datasets. For
minutes, except for OCSVM and COF on the P16 dataset, which took 896 the ROD method, on P1 to P15, the required testing time was from more
and 1230 s (or 15 and 20 min) for training respectively. than 0.5 s to around 2 min. However, on the P16 dataset, the testing time
Meanwhile, ROD, SO-GAAL, LMDD, and SOD took much higher of this method was up to 17 min. The testing time required for LMDD
training time than the others, requiring a training time of 357.037, and SOD were comparable to the training time, especially for LMDD on
20

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 12. Nemenyi test results on OP when comparing 6 ADMs to 5 statistical tests
OCSVM >NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT
MT, GLR>VAE, KNN, PCA, iForest, GT
NT >iForest, GT.
Fig. 13. Nemenyi test results on Selectivity when comparing 6 ADMs to 5 statistical tests
IQR, Elliptic Envelope >GT, iForest, NT, MT, GLR, OCSVM
VAE, KNN, PCA >NT, MT, GLR, OCSVM
GT, iForest >MT, GLR, OCSVM.
the P16 dataset which required roughly 7 h. Bayesian Network in Yuan et al. (2015) because those methods require
The reported training and testing time of ADMs on the 16 datasets ground truth information of GE for the training data which is not
demonstrate that these methods are practical when used to detect GEs. necessary to train unsupervised ADMs. Tables 10-13 show the F1 Score
and Selectivity of the top 6 ADMs and 5 statistical tests on the experi-
mental datasets. The Accuracy and OP of these methods can be found in
4.5. Comparison with conventional methods
Table.S.5-Table.S.8 in the Supplemental Material.
The Friedman test shows that there are differences in the perfor-
We chose the top 6 ADMs in the above experiments to compare with
mances of the top 6 ADMs and the 5 statistical tests on all four perfor-
several conventional GED methods. Five statistical tests namely GT, MT,
mance metrics. Figs. 11-14 show the Nemenyi post-hoc test when
NT, IQR, and GLR were selected as the baselines. The statistics of MT GT,
comparing each pairwise of experimental methods. It can be seen that
NT, and GLR were calculated based on uncertainties of streams provided
OCSVM ranks first, followed by MT, GLR, NT, IQR, and Elliptic Envelop
in the original studies (see Fig S5-S20). The significant level of these
while PCA, iForest, and GT are the 3 poorest methods on Accuracy, F1
tests was set to 0.05. We did not compare with other serial elimination,
score, and OP.
serial compensation, and collective compensation methods because
For F1 Score, Accuracy, and OP, OCSVM is better than NT, IQR,
those methods aim to investigate the location of GEs on the measure-
Elliptic Envelope, VAE, KNN, PCA, iForest, and GT. MT and GLR perform
ment data while ADMs output the binary results indicating whether GE
exactly similar and are better than VAE, KNN, PCA, iForest, and GT.
presents on the measurement data or not. We did not compare with
While NT is better than iForest and GT and there are no statistical dif-
other supervised ML methods such as the ensemble methods in Nguyen
ferences in the performances of MT, GLR, NT, IQR, and Elliptic Envelop.
et al. (2020), Dobos et al. (2021) or probabilistic-based methods such as
21

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Fig. 14. Nemenyi test results on F1 Score when comparing 6 ADMs to 5 statistical tests
OCSVM >NT, IQR, Elliptic Envelope, VAE, KNN, PCA, iForest, GT
MT, GLR>VAE, KNN, PCA, iForest, GT
NT >iForest, GT.
experiments concerning OP, F1 Score, and Accuracy. However, these
Table A1
methods label a sample as positive a little more than the other methods
Information of experimental datasets (with ±5% of GEs or ±10% of GEs)
like IQR and Elliptic Envelop, resulting in slightly lower values of
generated from 16 systems.
Selectivity (Precision).
# of training instances # of testing instances # of dimensions The ADMs can be effectively used to detect GEs on the measurement
P1 4000 4000 3 data since two ADMs namely OCSVM and Elliptic Envelop outperform
P2 7000 7000 6 the others as well as the statistical tests. It is noted that ADMs can be
P3 13,000 13,000 12
used if historical measurement data is available, making ADMs more
P4 7000 7000 6
practical than supervised ML methods for the GED task (Reddy and
P5 9000 9000 8
P6 8000 8000 7 Mavrovouniotis, 1998) (Nguyen et al., 2020) since labelling the training
P7 11,000 11,000 10 samples to train supervised ML (i.e., associating each measurement data
P8 12,000 12,000 11 with GE information) requires huge cost and effort. It should also be
P9 13,000 13,000 12
noted that the statistical tests require uncertainty estimation of each
P10 14,000 14,000 13
P11 13,000 13,000 12 stream in the system based on experts’ input and are therefore disad-
P12 13,000 13,000 12 vantageous compared to ADMs.
P13 17,000 17,000 16 Although OCSVM outperforms the others on F1 Score, Accuracy, and
P14 25,000 25,000 24 OP, this method outputted a higher value of false positive than the
P15 29,000 29,000 28
others, which makes this method less reliable because of labelling non-
P16 51,000 51,000 50
GE samples as GE samples. This also happened with MT and GLR’s
outputs.
On average, OCSVM obtained 85.9% and 91.3% for F1 Score on 5% and
10% GE dataset respectively. Those values are about 15% and 10% 5. Conclusions
better than the average values of the second-best methods (MT and
GLR). On 5% GE datasets, OCSVM performed poorer than MT and GLR In this paper, we have introduced an application of ADMs to detect
on P5 and P10 system only. By contrast, iForest, GT, KNN, and PCA GEs on measurement data when historical data is available. We first
obtained 38.1%, 41.7%, 41.4%, and 35.7% of F1 Score on average. reviewed the developments of GE techniques including statistical tests,
Although the performances of those methods improved on 10% GE serial elimination, serial compensation, collective compensation
datasets, they are still the poorest among all 10 experimental methods. methods, and several ML-based methods. We also conducted an inten-
For Selectivity, IQR and Elliptic Envelope are better than GT, iForest, sive review of ML-based and DL-based ADMs. The experimental frame-
NT, MT, GLR, and OCSVM based on the Nemenyi test. Meanwhile, VAE, work was introduced with several steps: data preparation, training data
KNN, and PCA are better than NT, MT, GLR, and OCSVM; GT and iForest generation, training a GED model, and detecting on testing data.
are better than MT, GLR, and OCSVM. OCSVM predicted the presence of The experiments were conducted with 19 selected ADMs on syn-
GE on non-GE samples a little more than some methods, resulting in its thetic datasets generated from 16 systems in the literature. We gener-
slightly low value of Selectivity (Precision). The difference between the ated 16 training datasets and 32 testing datasets with 5% and 10% of GE
Selectivity of OCSVM compared to those of the best ADMs (IQR) is about on each stream in each system. We used 4 performance metrics namely
5% only. IQR is the confident method in which its Selectivity is 98.1% Accuracy, Overall Power (OP), Selectivity, and F1 Score to report the
and 99.15% on average on 5% and 10% GE datasets. Elliptic Envelop performance of the 19 ADMs on the testing datasets.
performed well when considering the Selectivity as this method ob- The experimental results indicate that:
tained 97.6% and 98.7% on average on 5% and 10% GE datasets. The
NT, MT, and GLR performed poorer than all ADMs except OCSVM. That • The top 6 ADMs including OCSVM, Elliptic Envelop, KNN, PCA, VAE,
means those statistical tests have a strong tendency to label as positive (i. and iForest were obtained from the experimental results and Nem-
e., has GE) a sample that is negative (i.e., has no GE). enyi test results. OCSVM outperformed the other ADMs based on OP,
To conclude, OCSVM, MT, and GLR are the top three methods in the Accuracy, and F1 Score. OCSVM achieved slightly lower Selectivity
22

D. Dobos et al.                                                                                                                                                                              C  o  m   p u  t e  r s  a  n  d   C  h  e m   i c a  l  E  n  g i n  e e  r i n  g 175(2023)108263
Table A2  a subjective opinion from experts and is therefore not applicable to
Abbreviations used in the paper.   automated AD. However, when the historical data is not available to
train ADMs, MT or GLR should be the first choice for applications.
| Abbreviation  Meaning  | Abbreviation  | Meaning  |     |     |     |     |
| ---------------------- | ------------- | -------- | --- | --- | --- | --- |
•
Applying data transformation to the measurement data before
| GE  Gross Error  | SOD  | Subspace Outlier  |     |     |     |     |
| ---------------- | ---- | ----------------- | --- | --- | --- | --- |
Degree  training with an ADM can increase the performance of some ADM,
GED  Gross Error Detection  OCGAN  One-class Generative  especially the worst-performance ones. In this study, we applied two
Adversarial Network  data transformation and dimension reduction methods namely PCA
ML  Machine Learning  LODA  Lightweight online  and Random Projection to the measurement data. Experimental re-
detector of anomalies
sults showed that the performances of some ADMs improved with
| ADM  Anomaly Detection  | HBOS  | Histogram-based  |     |     |     |     |
| ----------------------- | ----- | ---------------- | --- | --- | --- | --- |
different significances. In practice, the data transformation method
| Method  |     | Outlier Score  |     |     |     |     |
| ------- | --- | -------------- | --- | --- | --- | --- |
DL  Deep Learning  KNN  K-Nearest Neighbours  and its hyper-parameters can be determined by evaluating the per-
AI  Artificial Intelligence  SO-GAAL  Single-Objective  formance of ADM on a validation set.
Generative Adversarial  • The size of the training data affects the performance of the ADMs to
Active Learning  varying degrees. In some methods like OCSVM or VAE, using more
| MGE  Multiple Gross Error  | Deep SVDD  | Deep Support Vector  |     |     |     |     |
| -------------------------- | ---------- | -------------------- | --- | --- | --- | --- |
Data Description  training samples to train an ADM could improve its performance. On
GT  Global Test  DR  Data Reconciliation  the other hand, the performances of some methods like iForest or
| NT  Constraint Test or  | GAN  | Generative Adversarial  |     |     |     |     |
| ----------------------- | ---- | ----------------------- | --- | --- | --- | --- |
PCA are downgraded when more training samples were used.
| Nodal Test            |      | Networks             |     |     |     |     |
| --------------------- | ---- | -------------------- | --- | --- | --- | --- |
| MT  Measurement Test  | IQR  | Interquartile Range  |     |     |     |     |
Some future work can be considered (i) searching for the optimal
| GLR  Generalized Likelihood  | RNN  | Recurrent Neural  |     |     |     |     |
| ---------------------------- | ---- | ----------------- | --- | --- | --- | --- |
Ratio  Network  hyper-parameters of an ADM on a particular dataset to further improve
PCA  Principal Component  DBN  Deep Belief Network  its performance (ii) exploring approaches to reduce the high false pos-
Analysis  itive of some ADMs to make their detection results more reliable (iii)
| PCO  Particle Swarm  | CNN  | Convolutional Neural  |     |     |     |     |
| -------------------- | ---- | --------------------- | --- | --- | --- | --- |
developing ADMs-based ensemble to obtain better results than using a
| Optimization  |     | Network  |     |     |     |     |
| ------------- | --- | -------- | --- | --- | --- | --- |
single ADM.
| GMM  Gaussian Mixture     | ALAD  | Adversarially Learned  |     |     |     |     |
| ------------------------- | ----- | ---------------------- | --- | --- | --- | --- |
| Model                     |       | Anomaly Detection      |     |     |     |     |
| OCSVM  One-class Support  | CSI   | Contrasting Shifted    |     |     |     |     |
CRediT authorship contribution statement
| Vector Machine             |          | instances         |     |     |     |     |
| -------------------------- | -------- | ----------------- | --- | --- | --- | --- |
| SVDD  Support Vector Data  | iForest  | Isolation Forest  |     |     |     |     |
Description  Daniel Dobos: Methodology, Data curation, Writing – original draft.
PCA  Principal Component  OP  Overall power  Tien  Thanh  Nguyen:  Conceptualization,  Methodology,  Writing  –
Analysis  original draft, Supervision. Truong Dang: Validation, Visualization.
VAE  Variational  TP  True Positive  Allan Wilson: Methodology, Supervision, Writing – review & editing.
Autoencoder
Helen Corbett: Validation, Writing – review & editing. John McCall:
| LOF  Local Outlier Factor  | FP  | False Positive  |     |     |     |     |
| -------------------------- | --- | --------------- | --- | --- | --- | --- |
ABOD  Angle-Based Outlier  FN  False Negative  Methodology,  Supervision,  Project  administration.  Phil  Stockton:
Detection  Conceptualization, Project administration, Writing – review & editing.
| ROD  Rotation-based Outlier  | TN  | True Negative  |     |     |     |     |
| ---------------------------- | --- | -------------- | --- | --- | --- | --- |
Detection
COF  Connectivity-based  df  Degrees of freedom  Declaration of Competing Interest
Outlier Factor
| LMDD  Linear Method for  | Ave  | Average  |     |     |     |     |
| ------------------------ | ---- | -------- | --- | --- | --- | --- |
The authors declares that they have no conflict of interest.
Deviation Detection
| ECOD  Empirical-Cumulative-  | CD  | Critical Difference  |     |     |     |     |
| ---------------------------- | --- | -------------------- | --- | --- | --- | --- |
distribution-based
Data availability
Outlier Detection
| COPOD  Copula-based Outlier  | RP  | Random Projection   |                                          |     |     |     |
| ---------------------------- | --- | ------------------- | ---------------------------------------- | --- | --- | --- |
| Detector                     |     |                     | Data will be made available on request.  |     |     |     |
than several ADMs however this was not sufficient to undermine its
Acknowledgement
overall performance.
•
We observed the sensitivity of KNN and PCA based on their perfor-
|     |     |     | This  work  was  | supported  | by  Innovate  | UK  [grant  number  |
| --- | --- | --- | ---------------- | ---------- | ------------- | ------------------- |
mances in the experiments. Their performance should be evaluated
KTP011488].
on a validation set before deciding whether they are selected for
applications. Besides, methods like ECOD and COPOD performed
Appendix
poorly because they are ineffective in detecting dependency anom-
alies. These methods thus should not be used to detect the GEs for
| systems  including  | dependent  relationships  | between  stream  |     |     |     |     |
| ------------------- | ------------------------- | ---------------- | --- | --- | --- | --- |
variances.
• The ADMs can potentially be applied to detect GEs on the mea- Supplementary materials
surement data when historical data is available. Based on the
Supplementary material associated with this article can be found, in
experimental results, OCSVM should be the first choice for GED ap-
the online version, at doi:10.1016/j.compchemeng.2023.108263.
plications, especially for linear systems.
•
We compared the top 6 ADMs to the 5 statistical tests namely IQR,
| NT, MT, GLR, and GT. Experimental results showed that OCSVM,  |     |     | References  |     |     |     |
| ------------------------------------------------------------- | --- | --- | ----------- | --- | --- | --- |
MT, and GLR are the top 3 methods based on OP, Accuracy, and F1
Score. Like OCSVM, MT, and GLR obtained slightly high values of  Abdallah, A., Maarof, M.A., Zainal, A., 2016. Fraud detection system: a survey. J. Netw.
Comput. Appl. 68, 90–113.
false positive that make their detection results slightly less reliable.
Aggarwal, C.C., 2017. Proximity-based outlier detection. Outlier Analysis, pp. 111–147.
The statistical tests need the information of balance equations and  Akcay, S., Atapour-Abarghouei, A., Breckon, T.P., 2018. GANomaly: semi supervised
information uncertainty in the calculation, which is usually based on  anomaly detection via adversarial training. In: Asian Conference on Computer
Vision, pp. 622–637.
23

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Almardeny, Y., Boujnah, N., Grant, F., 2020. A novel outlier detection method for Kim, J., Scott, C.D., 2012. Robust kernel density estimation. J. Mach. Learn. Res. 13,
multivariate data. IEEE Trans. Knowl. Data Eng. 34, 4052–4062. 2529–2565.
Amruthnath, N., Gupta, T., 2018. A research study on unsupervised machine learning D.P. Kingma, M. Welling, An introduction to variational autoencoders, arXiv.1906.02691
algorithms for early fault detection in predictive maintenance. In: International [cs]. (2019).
Conference on Industrial Engineering and Applications, pp. 355–361. Kriegel, H.P., Schubert, M., Zimek, A., 2008. Angle-based outlier detection in high-
Angiulli, F., Pizzuti, C., 2002. Fast outlier detection in high dimensional spaces. In: dimensional data. In: ACM SIGKDD International Conference on Knowledge
European Conference on Principles of Data Mining and Knowledge Discovery, Discovery and Data Mining, pp. 444–452.
pp. 15–27. Kriegel, H.P., Kroger, P., Schubert, E., Zimek, A., 2009. Outlier detection in axis-parallel
Arning, A., Agrawal, R., Raghavan, P., 1996. A linear method for deviation detection in subspaces of high dimensional data. Lecture Notes in Computer Science,
large databases. In: Proceedings of the Second International Conference on pp. 831–838.
Knowledge Discovery and Data Mining, pp. 164–169. Krizhevsky, A., Sutskever, I., Hinton, G.E., 2012. ImageNet classification with deep
Aytekin, C., Ni, X., Cricri, F., Aksu, E., 2018. Clustering and unsupervised anomaly convolutional neural networks. Commun. ACM 60, 84–90.
detection with l2 normalized deep auto-encoder representations. In: International Laurikkala, J., Juhola, M., Kentala, E., 2000. Informal identification of outliers in
Joint Conference on Neural Networks (IJCNN), pp. 1–6. medical data. In: Fifth International Workshop on Intelligent Data Analysis in
Bakar, Z.A., Mohemad, R., Ahmad, A., Deris, M.M., 2006. A comparative study for outlier Medicine and Pharmacology, pp. 20–24.
detection techniques in data mining. In: IEEE Conference on Cybernetics and LeCun, Y., Bengio, Y., Hinton, G., 2015. Deep learning. Nature 521, 436–444.
Intelligent Systems, pp. 1–6. Li, Z., Zhao, Y., Botta, N., Ionescu, C., Hu, X., 2020. Copod: copula-based outlier
Breunig, M.M., Kriegel, H.P., Ng, R.T., Sander, J., 2000. LOF: identifying density-based detection. In: IEEE International Conference on Data Mining (ICDM),
local outliers. In: ACM SIGMOD International Conference on Management of Data, pp. 1118–1123.
pp. 93–104. Li, C.L., Sohn, K., Yoon, J., Pfster, T., 2021. Cutpaste: self-supervised learning for
E. Candes, X. Li, Y. Ma, J. Wright. Robust principal component analysis? Recovering low- anomaly detection and localization. In: Computer Vision and Pattern Recognition
rank matrices from sparse errors, IEEE Sensor Array and Multichannel Signal (CVPR), pp. 9659–9669.
Processing Workshop. (2010) 201–204. Li, Z., Zhao, Y., Hu, X., Botta, N., Ionescu, C., Chen, G., 2022. Ecod: unsupervised outlier
Carrera, D., Boracchi, G., Foi, A., 2015. Detecting anomalous structures by convolutional detection using empirical cumulative distribution functions. In: IEEE Transactions on
sparse models. In: International Joint Conference on Neural Networks (IJCNN), Knowledge and Data Engineering.
pp. 1–8. Liu, F.T., Ting, K., Zhou, Z.H., 2009. Isolation forest. In: IEEE International Conference
Cerri, O., Nguyen, T.Q., Pierini, M., Spiropulu, M., Vlimant, J.R., 2019. Variational on Data Mining, pp. 413–422.
autoencoders for new physics mining at the large hadron collider. J. High Energy Liu, Y., Li, Z., Zhou, C., Jiang, Y., Sun, J., Wang, M., et al., 2020. Generative adversarial
Phys. 36. active learning for unsupervised outlier detection. IEEE Trans. Knowl. Data Eng. 32,
Chalapathy, R., Menon, A.K., Chawla, S., 2017. Robust, deep and inductive anomaly 1517–1528.
detection. Mach. Learn. Knowl. Disc. Databases 36–51. Liu, B., Wang, D., Lin, K., Tan, P.N., Zhou, J., 2021. RCA: a deep collaborative
Chandola, V., Banerjee, A., Kumar, V., 2009. Anomaly detection: a survey. ACM Comput. autoencoder approach for anomaly detection. In: International Joint Conference on
Surv. 41. Artificial Intelligence (IJCAI), pp. 1505–1511.
Congli, M., Hongye, S., Jian, C., 2006. An NT-MT combined method for gross error Loyola-Fuentes, J., Smith, R., 2019. Data reconciliation and gross error detection in
detection and data reconciliation. Chin. J. Chem. Eng. 14, 592–596. crude oil pre-heat trains undergoing shell-side and tube-side fouling deposition.
Crowe, C.M., Garcia Campos, Y.A., 1983. Reconciliation of process flow rates by matrix Energy 183, 368–384.
projection part I: linear case. Am. Inst. Chem. Eng. J. 29, 881–888. Lu, W., Cheng, Y., Xiao, C., Chang, S., Huang, S., Liang, B., et al., 2017. Unsupervised
Crowe, C.M., 1989. Test of maximum power for detection of gross errors in process sequential outlier detection with deep architectures. IEEE Trans. Image Process. 26,
constraints. Am. Inst. Chem. Eng. J. 35, 869–872. 4321–4330.
do Valle, E.C., Kalid, R.A., Secchi, A.R., Kiperstok, A., 2018. Collection of benchmark test Mah, R.S.H., Tamhane, A.C., 1982. Detection of gross errors in process data. Am. Inst.
problems for data reconciliation and gross error detection and identification. Chem. Eng. J. 28, 828–830.
Comput. Chem. Eng. 111, 134–148. Mah, R.S.H., Stanley, G., Downing, D., 1976. Reconciliation and rectification of process
Dobos, D., Nguyen, T.T., McCall, J., Wilson, A., Stockton, P., Corbett, H., 2021. Weighted flow and inventory data. Ind. Eng. Chem. Process Des. Dev. 15, 175–183.
ensemble of gross error detection methods based on particle swarm optimization. In: Narasimhan, S., Mah, R., 1987. Generalized likelihood ratio method for gross error
Proceedings of the Genetic and Evolutionary Computation Conference Companion, identification. Am. Inst. Chem. Eng. J. 33, 1514–1521.
pp. 307–308. Nguyen, T.T., Dang, M.T., Liew, A.W.C., Bezdek, J.C., 2019. A weighted multiple
Erfani, S.M., Rajasegarar, S., Karunasekera, S., Leckie, C., 2016. High-dimensional and classifier framework based on random projection. Inf. Sci 490, 36–58.
large-scale anomaly detection using a linear one-class SVM with deep learning. Nguyen, T.T., McCall, J., Wilson, A., Ocheil, L., Corbett, H., Stockton, P., 2020. Evolved
Pattern Recognit. 58, 121–134. ensemble of detectors for gross error detection. In: Proceedings of the 2020 Genetic
Fujimaki, R., Yairi, T., Machida, K., 2005. An approach to spacecraft anomaly detection and Evolutionary Computation Conference Companion, pp. 281–282.
problem using kernel feature space. In: Proceedings of the Eleventh ACM SIGKDD Nogita, S., 1972. Statistical test and adjustment of process data. IEC Proc. Des. Dev.
International Conference on Knowledge Discovery in Data Mining, pp. 401–410. P. Oza, V.M. Patel, One-class convolutional neural network, arXiv:1901.08688v1 [cs].
Garcia, S., Herrera, F., 2008. An extension on statistical comparisons of classifiers over (2019).
multiple data sets for all pairwise comparisons. J. Mach. Learn. Res. 9, 2579–2596. Patcha, A., Park, J.M., 2007. An overview of anomaly detection techniques: existing
Gerber, E.F., Auret, L., Aldrich, C., 2014. The application of classification methods to the solutions and latest technological trends. Comput. Netw. 51, 3448–3470.
gross error detection problems. In: Proceedings of the 19th World Congress The Pedregosa, F., 2011. Scikit-learn: machine Learning in Python. J. Mach. Learn. Res.
international federation of Automatic Control. (JMLR) 12, 2825–2830.
Golan, I., El-Yaniv, R., 2018. Deep anomaly detection using geometric transformations. Perera, P., Nallapati, R., Xiang, B., 2019. OCGAN: one-class novelty detection using
Adv. Neural Inf. Process. Syst. 31. GANs with constrained latent representations. In: Computer Vision and Pattern
Goldstein, M., Dengel, A., 2012. Histogram-based outlier score (HBOS): a fast Recognition, pp. 2893–2901.
unsupervised anomaly detection algorithm. In: 35th German Conference on Artificial Pevny, T., 2016. LODA: lightweight on-line detector of anomalies. Mach. Learn. 102,
Intelligence (KI), pp. 59–63. 275–304.
Gong, D., Liu, L., Le, V., Saha, B., Mansour, M., Venkatesh, S., et al., 2019. Memorizing Pidhorskyi, S., Almohsen, R., Adjeroh, D.A., Doretto, G., 2018. Generative probabilistic
normality to detect anomaly: memory-augmented deep autoencoder for novelty detection with adversarial autoencoders. In: International Conference on
unsupervised anomaly detection. In: International Conference on Computer Vision Neural Information Processing Systems, pp. 6823–6834.
(ICCV), pp. 1705–1714. Prata, D.M., Schwaab, M., Lima, E.L., Pinto, J.C., 2010. Simultaneous robust data
Haakon, R., Augustin, S., Jennifer, R., Christophe, D., 2007. Sensitivity of PCA for traffic reconciliation and gross error detection through particle swarm optimisation for an
anomaly detection. SIGMETRICS Perform. Eval. Rev. 35 (1), 109–120. June. industrial polypropylene reactor. Chem. Eng. Sci. 65, 4943–4954.
Hardin, J., Rocke, D., 2004. Outlier detection in the multiple cluster setting using the Principi, E., Vesperini, F., Squartini, S., Piazza, F., 2017. Acoustic novelty detection with
minimum covariance determinant estimator. Comput. Stat. Data Anal. 44, 625–638. adversarial autoencoders. In: International Joint Conference on Neural Networks
Hinton, G., Deng, L., Yu, D., Dahl, G., Mohamed, A., Jaitly, N., 2012. Deep neural (IJCNN).
networks for acoustic modelling in speech recognition. Signal Process. Magazine. Reddy, V.N., Mavrovouniotis, M.L., 1998. An input-training Neural Network approach
H. Hojjati, T.K.K. Ho, N. Armanfard, Self-supervised anomaly detection: a survey and for gross error detection and sensor replacement. Chem. Eng. Res. Des. 76, 478–489.
outlook, arXiv:2205.05173 [cs]. (2022). Reilly, P., Carpani, R., 1963. Application of statistical theory of adjustments to material
Huang, F.J., LeCun, Y., 2006. Large-scale learning with SVM and convolutional for balances. In: Proceedings of the 13th Canadian chemical engineering conference.
generic object categorization. In: Conference on Computer Vision and Pattern Ripps, D.L., 1965. Adjustment of Experimental Data. Chem. Eng. Prog. Symp.
Recognition, pp. 284–291. Rollins, D., Davis, J., 1992. Unbiased estimation of gross errors in process measurements.
Jiang, X., Liu, P., Li, Z., 2014. Data reconciliation and gross error detection for Am. Inst. Chem. Eng. J. 38, 563–572.
operational data in power plants. Energy 75, 14–23. Romagnoli, J.A., Stephanopolous, G., 1981. Rectification of process measurement data in
Johnson, W., Lindenstrauss, J., 1984. Extensions of Lipschitz mapping into Hilbert space. the presence of gross errors. Chem. Eng. Sci.
In: Conference in Modern Analysis and Probability, Contemporary Mathematics, Rosenberg, J., Mah, R.S.H., Iordache, C., 1987. Evaluation of schemes for detecting and
pp. 189–206. identifying gross errors in process data. Ind. Eng. Chem. Res. 26, 555–564.
Jordache, C., Narashimhan, S., 1999. Data Reconciliation and Gross Error Detection. An Rousseeuw, P., Driessen, K., 1999. A fast algorithm for the minimum covariance
Intelligent Use of Process Data. Gulf Professional Publishing. determinant estimator. Technometrics 41, 212–223.
Keller, J.-Y., Darouach, M., Krzakala, G., 1994. Fault detection of multiple biases or
process leaks in linear steady state systems. Comput. Chem. Eng. 18, 1001–1004.
24

D. Dobos et al. C o m p u t e r s a n d C h e m i c a l E n g i n e e r i n g 175(2023)108263
Ruff, L., Vandermeulen, R., Goernitz, N., Deecke, L., Siddiqui, S.A., Binder, A., et al., Tong, H., Crowe, C.M., 1995. Detection of gross errors in data reconciliation by Principal
2018. Deep one-class classification. In: International Conference on Machine component analysis. Am. Inst. Chem. Eng. J. 41, 1712–1722.
Learning, pp. 4393–4402. Wang, F., Jia, X.-p., Zheng, S.-q., Yue, J.-c., 2004. An improved MT-NT method for gross
Ruff, L., Kauffmann, J.R., Vandermeulen, R.A., Montavon, G., Samek, W., Kloft, M., et al., error detection and data reconciliation. Comput. Chem. Eng. 28, 2189–2192.
2021. A unifying review of deep and shallow anomaly detection. Proc. IEEE 109. Wang, D., Yeung, D., Tsang, E., 2007. Structured one-class classification. IEEE Trans.
Sa´nchez, M., Romagnoli, J., Jiang, Q., 1999. Simultaneous estimation of biases and leaks Syst. Man Cybern. 36, 1283–1295.
in process plants. Comput. Chem. Eng. 23, 841–857. Weiss, K., Khoshgoftaar, T.M., Wang, D., 2016. A survey of transfer learning. J. Big Data
Sabokrou, M., Khalooei, M., Fathy, M., Adeli, E., 2018. Adversarially learned one-class 3.
classifier for novelty detection. In: Computer Vision and Pattern Recognition, J. Weston, S. Chopra, A. Bordes, Memory networks, abs/1410.3916 [cs]. (2015).
pp. 3379–3388. Wu, Y., Lin, Y., Zhou, Z., Bolton, D.C., Liu, J., Johnson, P., 2019. Deep detect: a cascaded
Schlegl, T., Seebock, P., Waldstein, S.M., Langs, G., Schmidt-Erfurth, U., 2019. f- region-based densely connected network for seismic event detection. IEEE Trans.
AnoGAN: fast unsupervised anomaly detection with generative adversarial networks. Geosci. Remote Sens. 57, 62–75.
Med. Image Anal. 54. Wu, P., Liu, J., Shen, F., 2020. A deep one-class neural network for anomalous event
Shen, L., Li, Z., Kwok, J., 2020. Timeseries anomaly detection using temporal detection in complex scenes. IEEE Trans. Neural Netw. Learn. Syst. 31, 2609–2622.
hierarchical one-class network. Adv. Neural Inf. Process. Syst. 33, 13016–13026. Yang, Y., Ten, R., Jao, L., 1995. A study of gross error detection and data reconciliation in
Shyu, M.L., Chen, S.C., Sarinnapakorn, K., Chang, L., 2003. A novel anomaly detection process industries. Comput. Chem. Eng. 19, 217–222.
scheme based on principal component classifier. In: Proceedings of International Yuan, Y., Khatibisepehr, S., Huang, B., Li, Z., 2015. Bayesian method for simultaneous
Conference on Data Mining. gross error detection and data reconciliation. Am. Inst. Chem. Eng. J. 61,
Songqiao, H., Xiyang, H., Hailiang, H., Mingqi, J., Yue, Z., 2022. ADBench: anomaly 3232–3248.
detection benchmark. In: Neural Information Processing Systems (NeurIPS). Zenati, H., Romain, M., Foo, C.S., Lecouat, B., Chandrasekhar, V.R., 2018. Adversarially
Tack, J., Mo, S., Jeong, J., Shin, J., 2020. CSI: novelty detection via contrastive learning learned anomaly detection. In: IEEE International Conference on Data Mining
on distributionally shifted instances. In: International Conference on Neural (ICDM), pp. 727–736.
Information Processing Systems, pp. 11839–11852. Zhang, X., Mu, J., Liu, H., Zong, L., Li, Y., 2022. Deep anomaly detection with self-
Tamhane, A.C., Iordache, C., Mah, R.S.H., 1988. A Bayesian approach to gross error supervised learning and adversarial training. Pattern Recognit. 121.
detection in chemical process data- Part I: model Development. Chemometr. Intell. Zhao, Y., Nasrullah, Z., Li, Z., 2019. PyOD: a python toolbox for scalable outlier
Lab. Syst. 4, 33–45. detection. J. Mach. Learn. Res. (JMLR) 20, 1–7.
Tang, J., Chen, Z., Fu, A.W.C., Cheung, D.W., 2002. Enhancing effectiveness of outlier Zhou, C., Paffenroth, R.C., 2017. Anomaly detection with robust deep autoencoders. In:
detections for low density patterns. Advances in Knowledge Discovery and Data ACM SIGKDD International Conference on Knowledge Discovery and Data Mining,
Mining, pp. 535–548. pp. 665–674.
Tax, D.M., Duin, R.P., 2004. Support vector data description. Mach. Learn. 54, 45–66.
25