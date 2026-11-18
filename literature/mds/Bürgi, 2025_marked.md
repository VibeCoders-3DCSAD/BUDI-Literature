---
conversion_metadata:
  converted_at: "2026-11-18T13:44:33Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Bürgi, 2025.pdf"
  source_pdf_sha256: "90ab013c056fbee2ae553ee90645ed12608f1216de106aff01071f768870456c"
  page_count: 13
  markdown_char_count: 106404
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

Applied Economics

ISSN: 0003-6846 (Print) 1466-4283 (Online) Journal homepage: www.tandfonline.com/journals/raec20

Assessing the accuracy of directional forecasts

Constantin Rudolf Salomo Bürgi

To cite this article: Constantin Rudolf Salomo Bürgi (2025) Assessing the
accuracy of directional forecasts, Applied Economics, 57:48, 7909-7920, DOI:
10.1080/00036846.2024.2393902

To link to this article:  https://doi.org/10.1080/00036846.2024.2393902

© 2024 The Author(s). Published by Informa
UK Limited, trading as Taylor & Francis
Group.

Published online: 25 Aug 2024.

Submit your article to this journal

Article views: 2308

View related articles

View Crossmark data

Citing articles: 4 View citing articles

Full Terms & Conditions of access and use can be found at
https://www.tandfonline.com/action/journalInformation?journalCode=raec20

---

<!-- PAGE 2 -->

APPLIED ECONOMICS                                      
2025, VOL. 57, NO. 48, 7909–7920 
https://doi.org/10.1080/00036846.2024.2393902

Assessing the accuracy of directional forecasts

Constantin Rudolf Salomo Bürgi

University College Dublin, Belfield, Dublin 4, Ireland

ABSTRACT
Directional predictions are used in a variety of settings, including economics, finance, meteorology 
and  medicine.  Since  the  objectives  in  each  setting  can  be  quite  different,  appropriate  tests  for 
assessing the predictions are necessary. After summarizing existing tests, we propose new tests to 
assess the accuracy for cases where getting extreme events wrong is particularly costly and where 
there is serial dependence in small samples. We show in simulations that the latter test has a more 
favourable  power-size  trade-off  relative  to  existing  tests.  The  new  tests  are  then  applied  to  the 
directional  EUR/USD  forecasts  in  the  ifo-Institute’s  World  Economic  Survey  and  to  the  point 
forecasts  in  the  Philadelphia  Fed’s  Survey  of  Professional  Forecasters.  For  the  former,  the  new 
tests  show  that  while  there  is  profitability  and  predictive  accuracy  in  some  cases,  a  simple  time- 
series model is not beaten. For the latter, extreme values are not the main driver of the predictive 
value  up  to  two  quarters  ahead.  This  shows  that  the  additional  tests  allow  a  more  precise 
determination of predictive accuracy and economic value and where it is coming from.

KEYWORDS 
Contingency tables; 
directional accuracy; market 
timing; categorical data; 
World Economic Survey

JEL CLASSIFICATION 
C22; C25; C53; E37; F37

I. Introduction

When  obtaining  forecasts,  some  of  the  most 
immediate  questions  faced  by  a  potential  user  are 
how  to  assess  the  accuracy  of  these  forecasts  and 
what  the  economic  value  of  these  forecasts  is.  In 
order  to  answer  these  questions,  it  is  necessary  to 
determine the gain or loss resulting from the accu-
racy of these forecasts and what would be an appro-
priate  way  to  test  this.  For  point  forecasts,  there 
exists the Diebold and Mariano (1995) test with the 
small  sample  adjustments  by  Harvey,  Leybourne, 
and  Newbold  (1997)  which  provides  a  convenient 
framework  to  assess  the  accuracy  of  forecasts  for 
many settings.1

For directional predictions, a similar framework 
does not exist. Instead, there are a number of spe-
cialized  tests  available  that  are  able  to  assess  the 
accuracy  for  specific  cases.  For  example,  Merton 
(1981)  and  Henriksson  and  Merton  (1981) 
addressed  accuracy  in  the  market  timing  context 
which  was  subsequently  generalized  to  more  than 
two  directions  by  Pesaran  and  Timmermann 
(1992)  with  the  benchmark  being  randomly  pick-
ing the direction. Notable extensions to these tests 
include  Pesaran  and  Timmermann  (2009)  and

Blaskowitz  and  Herwartz  (2014)  that  take  into 
account  the  serial  dependence  or  Anatolyev  and 
Gerko (2005) who control for the size of deviations 
from the cut-off which is useful to assess the profit-
ability of the predictions.

In  this  article,  we  first  summarize  the  existing 
tests  and  then  introduce  three  additional  tests  for 
directional  forecast  accuracy.  The  first  is  an  exten-
sion  of  the  Anatolyev  and  Gerko  (2005)  test.  This 
(small)  extension  uses  the  squared  deviation  from 
the  cut-off  which  is  closer  to  the  quadratic  loss 
functions often used for point forecasts. It is able to 
detect whether predictions are particularly accurate 
for large deviations from the cut-off. The second is 
an 
intuitive  alternative  to  the  Pesaran  and 
Timmermann (2009) and Blaskowitz and Herwartz 
(2014)  tests  that  correct  for  serial  dependence.  We 
show that serial dependence can be treated as strati-
fied  sampling  and  thus  the  methods  by  Cochran 
(1954)  and  Mantel  and  Haenszel  (1959)  can  be 
applied  directly.  That  is,  one  can  use  a  logistic 
regression with  dummy variables for each strata to 
correct  for  serial  dependence.  In  addition  to  being 
very intuitive to apply and not requiring simulation 
methods, this test is less oversized than the Pesaran

CONTACT Constantin Rudolf Salomo Bürgi 
1Additional extensions like Giacomini and White (2006) expanded the test further to take into account estimation uncertainty when comparing forecasts based on models.
© 2024 The Author(s). Published by Informa UK Limited, trading as Taylor & Francis Group.  
This is an Open Access article distributed under the terms of the Creative Commons Attribution License (http://creativecommons.org/licenses/by/4.0/), which permits unrestricted use, 
distribution, and reproduction in any medium, provided the original work is properly cited. The terms on which this article has been published allow the posting of the Accepted 
Manuscript in a repository by the author(s) or with their consent.

University College Dublin, Belfield, Dublin 4, Ireland

constantin.burgi@ucd.ie

---

<!-- PAGE 3 -->

7910

C. R. S. BÜRGI

and Timmermann (2009) test in small samples while 
retaining  similar  power  unlike  the  Blaskowitz  and 
Herwartz  (2014)  test.2  Motivated  by  treating  serial 
dependence  as  stratified  sampling,  we  introduce 
a third test for contingency tables where the obser-
vations  are  weighted  in  such  a  way  that  the  strata 
become homogeneous under the null. The key ben-
efits  of  this  third test  include  that  a  corrected  con-
tingency  table  can  be  produced  which  corrects  for 
serial dependence and that it allows to test for inde-
pendence  between  categorical  variables  that  have 
more  than  two  states  while  allowing  for  serial 
dependence.

As discussed in McCloskey and Ziliak (2010) and 
Wasserstein and Lazar (2016), using a generic single 
statistical test with a five per cent significance thresh-
old only provides limited insight into whether predic-
tions  are  useful  and  have  economic  value. 
Furthermore, Armstrong (2001) showed that squared 
loss functions might be suboptimal to assess forecast 
accuracy  by  themselves.  The  new  methods  intro-
duced in this paper allow to better pinpoint the dri-
vers of specific results of previous tests and allow for 
more targeted testing. For example, assume  that the 
Pesaran and Timmermann (1992) test shows predic-
tive  accuracy  but  the  Anatolyev  and  Gerko  (2005) 
does not. Then, the new squared loss test introduced 
in  this  paper  can  help  distinguish  whether  extreme 
values are the driver of this result or whether there are 
other  drivers.  This  also  highlights  that  none  of  the 
tests  presented  here  should  stand  on  its  own  but 
rather form part of an array of tests and other factors 
determining predictive accuracy.

After presenting the new tests over the next two 
sections,  a  simulation  is  run  to  show  the  small 
sample  properties  like  the  power  and  size  of  the 
tests  and  compare  them  with  previous  tests.  The 
tests  are  then  applied  to  the  directional  foreign 
exchange forecasts in the World Economic Survey 
(WES) conducted by the ifo-Institute in Munich as 
well as the point forecasts for GDP growth and CPI 
inflation  in  the  Survey  of  Professional  Forecasters 
(SPF) conducted by the Philadelphia Fed. The last 
section concludes.

II. Benchmark case

Assume  a  user  has  T  forecasts  xt  with  two  cate-
gories j 2 f0; 1g for an underlying variable yt  with 
the same categories i 2 f0; 1g. A contingency table 
can be created where each cell captures the propor-
tions  of  observations  falling  in  each  possible  (i,j) 
combination.  Testing  for  statistical  independence 
according  to  the  Pearson  Chi-squared  test  is 
a  typical  way  to  assess  these  forecasts.3  Let  ^πij 
denote  the  estimated  proportions  in  cell  (i,j)  and 
^π�
j ^πijÞ denote  the  corresponding 
ij ¼ ð
expected  proportions.  The  standard  Pearson  Chi- 
squared test statistic for this case is

i ^πijÞð

P

P

P

P

the  null,  H0 : πij ¼ π�
ij
i πijÞð

i; j,  where 
Under 
π�
j πijÞ there  is  statistical  indepen-
ij ¼ ð
dence  which  can  be  interpreted  as  the  forecast 
randomly  guessing  between 
the  directions. 
Rejecting  the  null  of  independence  can  be  inter-
preted  as  the  forecast  being  different  from  ran-
domly  guessing.  For  more  than  two  categories, 
the  Pesaran  and  Timmermann  (1992)  test  should 
be used to test predictive accuracy. Note that in the 
two by two case, the H0  is identical for both tests, 
but the Pesaran and Timmermann (1992) test has 
a higher variance in finite samples.4

III. Squared loss function

In a market timing setting, one might be interested 
in  the  profitability  of  a  prediction  instead  of  just 
directional  accuracy.  While  directional  accuracy 
often  coincides  with  profitability,  this  does  not 
have to be the case. A model that gets most of the 
directions  right  but  misses  particularly  large  mar-
ket  movements  will  have  directional  accuracy  but 
will  still  not  be  profitable.  The  Anatolyev  and 
Gerko  (2005)  test  can  test  for  profitability.  It 
assumes that y�
t  is a continuous variable of market

2While there are many settings where sample size is not an issue like Degiannakis and Filis (2022) or Delis, Degiannakis, and Giannopoulos (2023), we will focus

here on serial dependence in small samples.

3There are a number of corrections available for small samples, including the Fisher exact test, the Yates continuity adjustments, or bootstrapped distributions.

See Mehrotra, Chan, and Berger (2003) for additional methods.

4As mentioned in Pesaran and Timmermann (1992), the variance is equal to the Chi-squared variance plus 4

n π�

11π�

22 > 0, and the difference is only asymptotically

negligible.

---

<!-- PAGE 4 -->

returns which can be converted into the directional 
variable yt  by taking the sign of y�
t

Note that xt  is defined as above (with the exception 
that  it  is  taking  value  1  for  positive  and  −1  for 
negative  here.  Assuming  independence  of  xt  and 
y�
t  for all leads and lags, they show that the estima-
tor for the variance of this expression is

where

and �y� is the mean of y�
t . In order to assess profit-
ability different from zero, the test statistic becomes

t

This test penalizes deviations from the cut-off simi-
lar to a mean absolute prediction error. Replacing 
y�
t  by yt � y�2
in the above equations, penalizes large 
deviations  from  the  cut-off  much  stronger  and  is 
more  like  a  mean  squared  prediction  error.  If  the 
user of the forecasts is particularly concerned about 
avoiding potentially large losses, this squared pre-
diction  error  might  be  more  appropriate.  Since 
yt � y�2
t Þ, one could also take different func-
tions of y�
t  to allow for a much larger array of loss 
functions,  provided  f ðy�
t Þ satisfies  the  regularity 
conditions also required for y�
t  in the AG test.

t ¼ f ðy�

IV. Serial dependence

In this section, we will assume that yt  exhibits serial 
dependence, meaning that the previous direction is 
correlated  with  the  current  direction.  Assume 
a Markov-chain of order one data generating pro-
cess (DGP) for the serial dependence.5 In line with

APPLIED ECONOMICS

7911

the  established  tests  in  Blaskowitz  and  Herwartz 
(2014)  or  Pesaran  and  Timmermann  (2009),  the 
goal here is to check whether forecasts retain pre-
dictive  accuracy  when  serial  dependence  is  taken 
into account. We thus do not check, whether trans-
formations of forecasts have predictive accuracy.6

There  is  a  simple  test  for  directional  accuracy, 
which works for a specific type of serial correlation 
and is reminiscent of Cowles and Jones (1937) test. 
Using the same notation as above, one would set up 
a contingency table like Table 1.

Instead of this setup, one can replace the column 
labels  with  ‘unchanged’  and  ‘changed’  from  the 
previous  period.  ‘unchanged’  implies  yt ¼ yt(cid:0) 1 
and  xt ¼ yt(cid:0) 1  for  the  actual  and  forecast,  respec-
tively; while ‘changed’ implies yt�yt(cid:0) 1  and xt�yt(cid:0) 1 
for  the  actual  and  forecast,  respectively.  The  new 
table can then be used to test predictive accuracy in 
the  presence  of  serial  correlation,  provided  the 
DGP  has  a  symmetric  Markov  transition  matrix. 
In  order  to  see  why  this  works,  it  is  necessary  to 
note  that  this  new  contingency  table  (marginal 
table)  is  actually  the  sum  of  two  separate  contin-
gency tables (conditional tables). There is one con-
ditional  table  for  yt(cid:0) 1 ¼ 0  and  one  for  yt(cid:0) 1 ¼ 1. 
Under the null of no predictive accuracy and with 
a symmetric transition matrix, the two conditional 
tables have the same proportions (they are homo-
geneous). As shown, for example, in Mittal (1991), 
amalgamating homogeneous tables (or strata) pre-
serves the distribution of variables. As a result, the 
standard independence test applied to the marginal 
contingency  table  tests  for  independence  in  the 
presence of serial dependence.7

If  the  transition  matrix  is  not  symmetric,  we 
need  to  check  for  independence  when  the  strata 
are not homogeneous. There are many well-known 
approaches in the literature for such a setting, but

Table 1. A contingency table.
Actual/Forecast
0
1

0
^π11
^π21

1
^π12
^π22

5The method described here can easily be extended to a Markov-chain of order m. For example, an order two Markov-chain has four contingency tables that

need to be combined, two more than the order one Markov-chain.

6For example, forecasts ~xt  might get most predictions correct for yt(cid:0) 1 ¼ 0 and most predictions wrong for yt(cid:0) 1 ¼ 1. Overall, this set of forecasts might not be 
deemed  to  have  any  predictive  accuracy.  However,  using  xt ¼ ~xt  when  yt(cid:0) 1 ¼ 0  and  xt ¼ 1 (cid:0) ~xt  when  yt(cid:0) 1 ¼ 1,  one  might  arrive  at  a  prediction  that  is 
mostly correct throughout and has predictive accuracy. As the adaptations of the tests to detect this are straightforward, we will not further discuss this case.
7Simulation results that show similar power to the below tests for symmetric transition matrices and oversized results for asymmetric transition matrices are

available upon request.

---

<!-- PAGE 5 -->

7912

C. R. S. BÜRGI

they  have  not  been  used  in  the  context  of  serial 
dependence  so  far.  One  approach  is  the  test  by 
Cochran  (1954)  and  Mantel  and  Haenszel  (1959) 
based  on  the  odds  ratio.  Another  one  is  based  on 
a  logistic  regression  in  the  latent  dependent  vari-
able form. Assume y�
t  is the continuous latent vari-
able underlying yt. Then

where  εt  has  the  logistic  (0,1)  distribution  and  αk 
are  dummy  variables  for  each  conditional  table/ 
strata  k.  With  the  notation  from  Table  1,  there 
will  be  two  dummy  variables  included:  the  first 
one takes value one if yt(cid:0) 1 ¼ 1 and zero otherwise 
and the second one takes value one if yt(cid:0) 1 ¼ 0 and 
zero otherwise. Standard methods can then be used 
to test whether β ¼ 0 (e.g. see Logan (1983) or Gail, 
Lubin, and Rubinstein (1981) for more details).

This  model  can  easily  be  extended  to  DGP  of 
orders higher  than one  by  including dummies  for 
each  permutation  of past states.  Specifically, there 
are  2k  dummies  for  k  lags;  one  for  each  possible 
permutation. The DGP of order one is also closely 
related to dynamic logit models as the inclusion of 
the  constant  and  yt(cid:0) 1  is  equivalent  to  including 
a dummy for yt(cid:0) 1 ¼ 0 and one for yt(cid:0) 1 ¼ 1.8

Corrected contingency table

In  some  situations,  one  might  be  in  the  contin-
gency table proportions under the null of indepen-
dence, once serial dependence has been taken into 
account.  For  example,  one  might  be  interested  in 
learning what fraction of predictions are correct vs. 
incorrect  when  taking  serial  dependence  into 
account.  This  can  be  achieved  by  applying  an 
importance  weighting  to  the  observations.9  The 
main  obstacle  here  is  that  the  proportions  could 
be different, depending on the previous state of the 
dependent variable yt(cid:0) 1. One can, however, gener-
ate strata for each state and then reweigh observa-
tions  such  that  the  strata  become  homogeneous 
under the null.

Table 2. Two contingency tables.
Actual/Forecast
0
1

0
^π11
^π21

1
^π12
^π22

Actual/Forecast
0
1

0
^ρ11
^ρ21

1
^ρ12
^ρ22

P

j ^πij  and  ^ρix ¼

In order to balance the weighted row sums and 
column  sums  across  all  strata,  one  can  use  the 
inverse  of  the  row  sums  times  the  inverse  of  the 
column sums as weights.10  More formally, assume 
the strata are arranged as shown in Table 2. Denote 
^πij  the  estimated  proportions  given  the  previous 
state  was  0  and  ^ρij  the  estimated  proportions 
given the previous state was 1.
Further  denote  ^πix ¼

j ^ρij 
i ^πij  and 
the  respective  row  sums  and  ^πxj ¼
^ρxj ¼
i ^ρij  the  respective  column  sums.  In 
order  to  make  the  two  tables  homogeneous,  the 
observations  in  each  of  the  eight  cells  (^πij  and 
^ρij)  must  be  weighted  according  to  the  inverse 
row  and  column  sums  in  the  respective  table. 
Denote  wt;A  the  weights  applied  to  the  observa-
tions  falling  into  the  first  table.  Since  they  take 
the  same  value  for  each  i,j  combination,  it  is 
more  convenient  to  denote  them  by  wij;A.  They 
are  given  by

P

P

P

Similarly,  denoting  wt;B  and  wij;B  the  weights  for 
observations falling into the second table,

Having  now  calculated  the  weights  for  all  obser-
vations,  one  can  now  use  the  standard  methods 
for  weighted  data  to  test  for  predictive  accuracy 
in  the  presence  of  serial  dependence.  That  is, 
one  can  use  the  Chi-squared  test  with  the 
adjustments in Rao and Scott (1984) (henceforth 
denoted  corrected  contingency  table  approach). 
In  addition,  one  can  produce  an  overall

8Just like dynamic logit models can be used to address serial dependence based on the logistic distribution, dynamic probit regressions can be used to address

serial correlation under a normal distribution as for example done in Bürgi and Sinclair (2021) or Proaño and Theobald (2014).

9This is distantly related to the approach in Deming and Stephan (1940).
10If  the  table  uses  frequencies  instead  of  proportions,  there  is  a  second  weighting  step.  Before  summing  up  the  two  tables,  their  observations  need  to  be 
weighted according to the overall frequencies in each table. Also, in the simulation below, the row and column sums are limited to be at least 0.001 and at 
most 0.999.

---

<!-- PAGE 6 -->

weighted  contingency  table  that  shows  the  pro-
portions  when  corrected  for  serial  dependence.

Similar  to  the  approach  of  including  dummy 
variables, 
table 
the  corrected  contingency 
approach  can  easily  be  extended  to  DGPs  with 
more than one lag. As above,  one would have 2k 
strata,  where  k  is  the  number  of  lags.  An  addi-
tional  key  benefit  of  correcting  the  contingency 
tables  is  that  one  is  no  longer  restricted  to 
binary  variables.  This  correction  can  be  applied 
to three-by-three or larger contingency tables, as 
well  as  non-symmetric  contingency  tables  (e.g. 
five-by-two).  It  thus  allows  to  assess  the  inde-
pendence  of  a  broad  set  of  categorical  variables 
in  the  presence  of  serial  dependence.

V. Simulation

we

run

simulations

In  order  to  assess  the  size  and  power  of  the  new 
with 
tests, 
n ¼ 50; 75; 100; 200; 500  observations  and  10,000 
repetitions.  For  the  first  set  of  five  simulation 
results presented in Table 3, we generate two inde-
pendent standard normally distributed variables of 
length n and denote the first one y�
t  with sign yt  and 
denote  xt  the  sign  of  the  second  one.  Aside  from

APPLIED ECONOMICS

7913

showing  the  results  where  xt  and  yt  are  indepen-
dent,  we  also  present  results  where  we  randomly 
replace  a  share  of  ρ ¼ 0:1; 0:3  of  the  xt  with  yt  to 
assess  the  power  of  the  tests.  For  the  last  two 
simulation  results  in  the  table,  we  identify  the 
share  ρ ¼ 0:1; 0:3  of  observations  with  largest  jy�
t j
and replace the corresponding xt  with yt. We com-
pare  the  performance  of  five  statistical  tests.  The 
squared test (AG20052) introduced above, the reg-
ular  Anatolyev  and  Gerko  (2005)  test  (AG2005), 
the  regular  Chi-squared  test  with  bootstrapped 
p-values  (Chi)  in  Equation  (1),  the  Pesaran  and 
Timmermann  (2009)  test  (PT2009)  and  a  logistic 
regression (Logit). Note that the last three only take 
into account the direction and not the magnitude. 
Since  the  AG20052  test  is  particularly  sensitive  to 
large deviations from the cut-off, we would expect 
it  to  have  more  power  detecting  deviations  from 
independence  for  the  last  two  results,  but  less 
power  in  the  first  three  relative  to  the  regular 
Anatolyev  and  Gerko  (2005)  test  (AG2005).  The 
results are shown in Table 3.

As the top block shows, the two AG tests and the 
Logit test have all similar performance. The PT2009 
test is oversized for small samples. When a share of 
the  values  is  replaced  randomly,  as  shown  in  the

Table 3. Simulation results for different loss functions.
Random Replacement, ρ ¼ 0

N
50
75
100
200
500

N

50
75
100
200
500

N

50
75
100
200
500

Chi
0.037
0.037
0.041
0.045
0.046

Chi

0.085
0.109
0.147
0.271
0.586

Chi

0.506
0.697
0.836
0.988
1.000

PT2009
0.059
0.057
0.056
0.053
0.053

Logit
0.046
0.047
0.052
0.053
0.053

AG2005
0.050
0.050
0.052
0.053
0.053

AG20052
0.048
0.053
0.050
0.053
0.052

Random Replacement, ρ ¼ 0:1

Largest Value Replacement, ρ ¼ 0:1

PT2009

0.120
0.144
0.174
0.296
0.607

Logit

0.101
0.131
0.172
0.303
0.608

AG2005

AG20052

0.087
0.106
0.126
0.210
0.427

0.068
0.080
0.092
0.137
0.243

Random Replacement, ρ ¼ 0:3

PT2009

0.572
0.743
0.859
0.990
1.000

Logit

0.547
0.731
0.865
0.991
1.000

AG2005

AG20052

0.403
0.550
0.688
0.927
1.000

0.247
0.343
0.439
0.704
0.975

N

50
75
100
200
500

N

50
75
100
200
500

Chi

0.075
0.107
0.135
0.258
0.593

Chi

0.508
0.747
0.870
0.996
1.000

PT2009

0.105
0.146
0.165
0.286
0.615

Logit

0.090
0.131
0.163
0.289
0.614

AG2005

AG20052

0.255
0.447
0.546
0.890
1.000

0.379
0.718
0.849
0.998
1.000

Largest Value Replacement, ρ ¼ 0:3

PT2009

0.577
0.789
0.888
0.997
1.000

Logit

0.555
0.780
0.895
0.997
1.000

AG2005

AG20052

0.995
1.000
1.000
1.000
1.000

1.000
1.000
1.000
1.000
1.000

This  table  reports  the  share  of  cases  that  reject  the  null  of  no  predictive  accuracy  at  the  5%  level  in  a  simulation  based  on  N  observations  with  10,000 
replications for various test statistics. The simulation is based on independent standard normally distributed variables. ρ captures the fraction of predictions 
replaced with the actual. In the left blocks, observations are randomly replaced, in the right blocks, the largest (absolute) values were replaced.

---

<!-- PAGE 7 -->

7914

C. R. S. BÜRGI

bottom  two  blocks  on  the  left,  the  tests  not  taking 
into account the magnitude all have a similar power 
for  given  size.  The  AG2005  test  has  somewhat  less 
power and the AG20052 test quite a bit less power. 
This  is  to  be  expected,  as  the  magnitude  jy�
t j is 
unrelated  to  the  probability  of  replacement  and 
AG20052 places a higher weight on this magnitude.
This changes if the values far away from the cut- 
off  are  replaced  as  shown  in  the  lower  two  right 
blocks  of  Table  3.  In  this  case,  AG20052  has  sub-
stantially more power than AG2005, while AG2005 
has substantially more power than the other meth-
ods. As expected, there is virtually no difference in 
power  for  the  three  methods  that  do  not  take  the 
magnitude  into  account.  These  differences  in  the 
methods can be used to better analyse the forecasts. 
If the direction is easier to predict for large magni-
tudes,  the  AG2005(2)  approaches  should  have 
lower p-values than the other approaches and con-
versely larger p-values if the magnitudes are irrele-
vant for prediction.

For  the  next  set  of  nine  simulation  results,  we 
randomly  generate  three  pairs  of  Markov-chains 
with states A and B. The probabilities of remaining 
in the same state for each pair of Markov-chains are 
given  by  pA ¼ pB ¼ 0:5,  pA ¼ pB ¼ 0:7,  and 
pA ¼ 0:7; pB ¼ 0:6.11  In  order  to  get  size-adjusted 
power,  we  replace  the  fraction  of  ρ ¼ 0; 0:1; 0:3  of 
the simulated forecasts with the actual values. Next, 
we calculate four test statistics for each pair: the Chi- 
squared test (Chi) as in the previous simulation; the 
corrected  contingency  table  approach  described 
above  (CChi);  the  Pesaran  and  Timmermann 
(2009) test (PT2009); and the test whether β ¼ 0 in 
the logistic regression in Equations 6 (DynLog).12

The left three blocks in Table 4 report the share 
of  replications  where  statistically  significant  rela-
tionships were found under the null for each of the 
four  statistics  based  on  the  5%  significance  level, 
one for each transition probability. Without serial 
dependence,  the  PT2009  test  is  a  bit  oversized  in 
small  samples  but  the  other  tests  show  a  similar

Table 4. Simulation results for different types of serial dependence.
pA ¼ pB ¼ 0:5; ρ ¼ 0:0

pA ¼ pB ¼ 0:5; ρ ¼ 0:1

Chi
N
0.038
50
0.036
75
0.039
100
0.044
200
500
0.049
pA ¼ pB ¼ 0:7; ρ ¼ 0:0

CChi
0.048
0.051
0.047
0.049
0.054

PT2009
0.060
0.060
0.052
0.053
0.055

DynLog
0.048
0.054
0.047
0.050
0.054

Chi
0.075
0.093
0.137
0.250
0.592

CChi
0.090
0.117
0.154
0.265
0.608
pA ¼ pB ¼ 0:7; ρ ¼ 0:1

PT2009
0.104
0.132
0.168
0.277
0.612

DynLog
0.089
0.121
0.157
0.269
0.609

Chi
0.511
0.682
0.868
0.995
1.000

pA ¼ pB ¼ 0:5; ρ ¼ 0:3

CChi
0.516
0.725
0.874
0.995
1.000
pA ¼ pB ¼ 0:7; ρ ¼ 0:3

PT2009
0.564
0.746
0.889
0.996
1.000

DynLog
0.546
0.743
0.883
0.996
1.000

N

Chi

CChi

PT2009

DynLog

Chi

0.058
0.074
50
0.053
0.073
75
0.051
0.078
100
0.049
0.083
200
0.052
0.085
500
pA ¼ 0:7; pB ¼ 0:6; ρ ¼ 0:0

0.059
0.058
0.055
0.053
0.053

0.050
0.053
0.053
0.050
0.052

0.109
0.119
0.175
0.290
0.581

CChi

0.098
0.105
0.139
0.241
0.535

PT2009

DynLog

Chi

0.105
0.123
0.161
0.266
0.589

0.084
0.106
0.143
0.241
0.536

0.502
0.662
0.835
0.990
1.000

CChi

0.473
0.634
0.802
0.985
1.000

PT2009

DynLog

0.515
0.672
0.828
0.988
1.000

0.471
0.643
0.810
0.986
1.000

pA ¼ 0:7; pB ¼ 0:6; ρ ¼ 0:1

pA ¼ 0:7; pB ¼ 0:6; ρ ¼ 0:3

N

50
75
100
200
500

Chi

0.059
0.055
0.057
0.063
0.063

CChi

0.058
0.055
0.051
0.047
0.047

PT2009

DynLog

Chi

0.062
0.059
0.056
0.052
0.052

0.052
0.054
0.051
0.049
0.048

0.094
0.115
0.152
0.281
0.585

CChi

0.098
0.113
0.146
0.259
0.565

PT2009

DynLog

Chi

0.110
0.127
0.162
0.279
0.599

0.094
0.117
0.149
0.266
0.568

0.491
0.669
0.848
0.992
1.000

CChi

0.489
0.667
0.835
0.992
1.000

PT2009

DynLog

0.534
0.704
0.862
0.993
1.000

0.502
0.686
0.849
0.992
1.000

This  table  reports  the  share  of  cases  that  reject  the  null  of  no  predictive  accuracy  at  the  5%  level  in  a  simulation  based  on  N  observations  with  10,000 
replications for various test statistics. The simulation is based on pairs of Markov-chain process with known transition probabilities. ρ captures the fraction of 
predictions replaced with the actual and pA  and pB  capture the transition probabilities of staying in state A and B respectively.

11For samples with fewer observations than 50 or higher probabilities like pA ¼ pB ¼ 0:8 the simulations tend to include cases where the dependent variable 
only takes one value. In this case, the statistics cannot be calculated and hence we are not considering these cases in the simulation. For higher probabilities 
and larger n, the results are qualitatively similar to the ones shown in the table for the lower probabilities.

12We omit the Pesaran and Timmermann (1992) test results as the Chi-squared test is superior for two categories; we also tested a dynamic linear regression 
and the test is oversized in small samples as well, so we omitted those results for brevity; and omit the tests in Blaskowitz and Herwartz (2014), as the Pesaran 
and Timmermann (2009) test has a closed form solution and hence is more comparable. It is of note, however, that the bootstrapping approach in Blaskowitz 
and Herwartz (2014) is less oversized in small samples but has also less power. In addition, this keeps the results in the tables more readable.

---

<!-- PAGE 8 -->

performance. In the presence of serial dependence, 
the  lower  two  left  blocks  show  that  the  PT2009 
statistic is oversized up to around 100 observations 
and  the  CChi  up  to  around  50–75.  The  DynLog 
does  not appear  to  be oversized.  The Chi  squared 
test  that  does  not  correct  for  serial  dependence 
clearly deems more than 5% significant.

The  middle  and  right  three  blocks  provide  the 
results  for  the  size-adjusted  power,  one  for  each 
transition  probability  and  ρ ¼ 0:1; 0:3.  Without 
serial  dependence  in  the  top  two  blocks,  there  is 
almost no difference between the tests. The some-
what oversized PT2009 test appears to have a touch 
more  power  but  remains  very  close  to  the  other 
tests. This suggests that the new tests introduced in 
this paper have a similar power to existing tests but 
are less oversized in small samples.

So  far,  the  simulations  used  a  5%  significance 
threshold. As highlighted in McCloskey and Ziliak 
(2010) and Wasserstein and Lazar (2016), using the 
5%  threshold  might  not  always  be  appropriate. 
Figure  1  shows  the  share  of  rejected  null  hypoth-
eses in small samples for two independent Markov- 
chains  that  have  transition  probabilities  of 
pA ¼ pB ¼ 0:7  for  various  significance  thresholds. 
We  compare  the  three  tests  in  Table  4  that  take 
serial  correlation  into  account,  namely  the  cor-
rected  contingency  table  approach  (CChi),  the 
Pesaran  and  Timmermann  (2009)  test  (PT2009); 
and the test whether β ¼ 0 in the logistic regression 
in  Equations  6  (DynLog).  In  order  to  assess 
tests  are  oversized,  we  show 
whether

the

APPLIED ECONOMICS

7915

intervals

ffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffi
αð1 (cid:0) αÞ=10000

on 
based 
confidence 
p
^α � 2
.  We  find  that  only  the 
test based on the logistic regression is not oversized 
for  50  observations.  For  75  observations,  the  cor-
rected contingency table approach is not oversized 
anymore but the PT2009 test is still oversized. This 
suggests  that  the  results  in  Table  4  for  α ¼ 0:05 
hold for a wider set of significance thresholds.

VI. Applications

The  newly  developed  tests  are  first  applied  to 
a  subset  of  the  directional  exchange  rate  forecasts 
in the World Economic Survey (WES) collected by 
the ifo-Institute in Munich (Boumans and Garnitz  
2017). Every quarter, the WES collected 6 months 
ahead EUR/USD directional forecasts from around 
20–30  experts  in  the  major  countries  that  use  the 
Euro and our sample includes forecasts made in the 
period Q2 1999-Q2 2019, implying 81 predictions 
and  thus  the  small  sample  bias  should  only  be 
minimal.  While  individual  forecasters  provide 
three  categories  (up,  down  and  unchanged),  an 
average  score  by  Euro  Area  country  is  calculated 
across  forecasters  (attributing  a  1  for  up,  0  for 
unchanged  and  −1  for  down  at  the  individual 
level). The sign of the resulting average prediction 
in  each  period  is  used  to  create  the  unweighted 
two-by-two  contingency  table.13  To  obtain  the 
magnitudes  for  the  AG2005(2)  tests,  we  use  the 
realized (squared) log change in the currency over

Figure 1. Test performance for various α.

13We use a two-by-two table to get larger numbers of observations in each cell. Ties are broken by a coin toss.

---

<!-- PAGE 9 -->

7916

C. R. S. BÜRGI

the period in question.14 We report seven statistics: 
regular Chi-squared test (Chi), the auto-correlation 
corrected CChi, the PT2009 test, the dynamic logis-
tic regression (DynLog), the regular logistic regres-
sion  (Logit),  the  AG2005  and  the  AG20052  tests. 
The p-values for each test and country are reported 
in Table 5.

In  line  with  the  results  by  Meese  and  Rogoff 
(1983),  Cheung,  Chinn,  and  Pascual  (2005), 
Altavilla  and  De  Grauwe  (2010),  Tsuchiya  (2014), 
Costantini,  Cuaresma,  and  Hlouskova  (2016)  and 
Baghestani  and  AbuAl-Foul  (2020)  for  example, 
predicting  exchange  rates  is  difficult.  Indeed,  there 
is little evidence that the direction of the EUR/USD 
exchange  rate  can  be  accurately  predicted  in  most 
cases.  For  forecasters  from  Germany,  most  tests 
identify predictive accuracy at the 5% level with the 
exception of the two tests correcting for serial corre-
lation  that  are  not  oversized  (CChi  and  DynLog). 
They  only  identify  predictive  accuracy  at  the  10% 
level.  This  suggests  that  there  is  mixed  evidence 
whether the forecasts beat an AR(1) model, but the 
significant  AG2005(2)  tests  imply  that  one  could 
make  a  profit  using  these  forecasts.  In  our  sample, 
the previous direction is repeated 72% of times. The 
potential  average  return  of  predicting  the  same 
direction  is  3.33%,  higher  than  the  return  made 
with the predictions by German forecasters as their 
potential  return  is  only  2.00%  on  average.  This

suggests  that  while  following  the  predictions  of 
German  forecasters  is  profitable,  just  picking  the 
same  direction  as  last  period  will  lead  to  a  higher 
profit.

The second application is to test, how far out the 
average point forecast of the Survey of Professional 
Forecasters  (SPF)  for  quarterly  real  GDP  and  CPI 
inflation  can  reject  the  null  of  no  predictive  accu-
racy. The sample includes the forecasts made from 
Q4 1968 up to the ones made for Q4 2019, or around 
200  observations  (CPI  predictions  start  in  1981,  so 
around  110  observations  for  CPI).15  The  survey 
collects  forecasts  for  the  current  quarter  (H0)  and 
up  to  four  quarters  ahead  (H4).  We  use  the  first 
release  of  GDP  growth  and  CPI  inflation  as  the 
actual and in order to transform the point forecasts 
into  directional  forecasts,  the  mean  of  the  actual  is 
used as the cut-off. This means that if the average of 
individual  forecasts  for  one  period  predicts  faster 
GDP  growth  or  inflation  than  the  cut-off,  it  takes 
values one and zero otherwise. For the point forecast 
to have predictive value, it should reject the null of 
no predictive value for the weighted statistic.

The p-values of the test statistics are reported in 
Tables 6 and 7. There is clear evidence that forecasts 
have predictive value at the first three horizons for 
GDP in line with Breitung and Knüppel (2021) and 
a bit shorter than Isiklar and Lahiri (2007) and for all 
horizons  for  CPI  inflation.  For  these  horizons,  the

Table 5. P-values across countries.
Country
Germany
France
Italy
Spain
Belgium
Netherlands

Chi
0.043**
0.823
0.188
0.357
0.817
0.822

CChi
0.081*
0.629
0.458
0.117
0.860
0.974

PT2009
0.034**
0.810
0.514
0.027**
0.554
0.845

DynLog
0.069*
0.619
0.391
0.131
0.866
0.990

Logit
0.028**
0.659
0.169
0.333
0.784
0.688

AG2005
0.016**
0.801
0.156
0.346
0.832
0.447

AG20052
0.021**
0.815
0.169
0.350
0.776
0.386

This table reports the p-value of the specified test with 81 observations. *, ** and *** imply significance at 10%, 5% and 1% level, respectively.

Table 6. P-values for real GDP growth.

H0
H1
H2
H3
H4

Chi
0.000***
0.000***
0.000***
0.188
1.000

Cchi
0.000***
0.000***
0.007***
0.315
0.919

PT2009
0.000***
0.001***
0.013**
0.421
0.788

DynLog
0.000***
0.000***
0.011**
0.325
0.916

Logit
0.000***
0.000***
0.000***
0.154
0.923

AG2005
0.000***
0.000***
0.000***
0.190
0.689

AG20052
0.000***
0.000***
0.000***
0.302
0.635

This table reports the p-value of the specified test with around 200 observations. *, ** and *** imply significance at 10%, 5% and 1% level, respectively.

14We use the log change instead s are not symmetric.
15As 2020 is excluded due to the pandemic, longer horizons have a smaller sample than shorter horizons.

---

<!-- PAGE 10 -->

Table 7. P-values for CPI inflation.
Chi
0.000***
0.000***
0.000***
0.004***
0.012**

Cchi
0.000***
0.003***
0.004***
0.023**
0.048**

H0
H1
H2
H3
H4

APPLIED ECONOMICS

7917

PT2009
0.000***
0.408
0.002***
0.285
0.046**

DynLog
0.000***
0.002***
0.002***
0.017**
0.034**

Logit
0.000***
0.000***
0.000***
0.003***
0.006***

AG2005
0.000***
0.000***
0.000***
0.000***
0.001***

AG20052
0.000***
0.021**
0.016**
0.026**
0.032**

This  table  reports  the  p-value  of  the  specified  test  with  around  200  observations.  *,  **  and  ***  imply  significance  at  10%,  5%  and  1%  level,

respectively.

null  of  no  predictive  accuracy  can  be  rejected.  For 
three and four quarters ahead GDP predictions, the 
null  of  no  predictive  accuracy  cannot  be  rejected. 
This implies that the average of the forecasters in the 
SPF cannot accurately predict the direction of GDP 
beyond  two  quarters  ahead  and  has  limited  value. 
When  significant,  all  tests  are  significant  at  the  5% 
level and most are significant at the 1% level. There 
are two things to highlight in the CPI table. Firstly, 
the PT2009 test fails to reject the null of no predic-
tive  accuracy  in  two  cases  and  is  thus  a  bit  of  an 
outlier (it was also an outlier for Spain in Table 5). 
Second,  the  AG20052  test  is  clearly  less  significant 
than the AG2005 test. This suggests that it is not the 
extreme  values  driving  the  results  but  rather  the 
smaller to moderate values.

VII. Conclusion

This  article  summarized  existing  tests  for  predic-
tive  accuracy  of  directional  forecasts  and  intro-
duced  several  new  tests.  These  tests  are  aimed  at 
squared  loss  functions  and  predictive  accuracy  in 
the presence of serial dependence. Compared with 
existing specialized tests, the simulations show that 
the  new  tests  are  less  oversized  in  small  samples 
while maintaining similar power to existing tests.

With the corrected contingency table, we are able 
to show the distribution of the outcomes once serial 
dependence  has  been  taken  into  account.  Future 
research might be able to find new applications for 
these  contingency  tables.  One  application  already 
highlighted above could be the use for independence 
testing  of  higher  dimensional  categorical  data  in 
presence of serial dependence. This could be parti-
cularly important for repeated survey data.

The  application  to  EUR/USD  exchange  rate 
forecasts has reconfirmed the difficulty in predict-
ing exchange rates, while some forecasters are able 
to  make  profitable  predictions  6  months  ahead. 
Comparing  the  performance  of  the  various  tests

suggests  that  where  predictive  accuracy  was 
found,  forecasts  are  no  more  profitable  than 
a model based on serial dependence. In the appli-
cation to the SPF real GDP forecasts, it was shown 
that forecasts beat the benchmark up to two quar-
ters ahead but not beyond for all tests. This differs 
from CPI inflation prediction, where the predictive 
accuracy was found at all horizons.

Acknowledgements

We  would  like  to  thank  Dorine  Boumans,  Leo  Boumans, 
M.  Hashem  Pesaran,  Stefan  Sauer,  Melissa  Verin  and  the 
participants  of  the  international  symposium  of  forecasting 
2022  and  the  ITISE 2023  conference  for their  valuable  com-
ments and support.

Disclosure statement

No potential conflict of interest was reported by the author(s).

Funding

The author(s) reported there is no funding associated with the 
work featured in this article.

ORCID

Constantin  Rudolf  Salomo  Bürgi 
0003-0323-4286

http://orcid.org/0000-

References

Altavilla,  C.,  and  P.  De  Grauwe.  2010.  “Forecasting  and 
Combining  Competing  Models  of  Exchange  Rate 
Determination.”  Applied  Economics  42  (27):  3455–3480.  
https://doi.org/10.1080/00036840802112505  .

Anatolyev,  S.,  and  A.  Gerko.  2005.  “A  Trading  Approach  to 
Testing  for  Predictability.”  Journal  of  Business  &  Economic 
Statistics  23 
(4):  455–461.  https://doi.org/10.1198/ 
073500104000000640  .

Armstrong,  J.  S.  2001.  “Evaluating  Forecasting  Methods.” 
Principles of Forecasting: International Series in Operations

---

<!-- PAGE 11 -->

7918

C. R. S. BÜRGI

Research & Management Science, edited by J. S. Armstrong, 
Vol. 30, 443–472. Boston, MA: Springer. https://doi.org/10. 
1007/978-0-306-47630-3_20 .

Baghestani, H., and B. M. AbuAl-Foul. 2020. “Oil Prices and 
experts’  Forecasts  of  Seven  Exchange  Rates.”  Applied 
Economics  52  (55):  6045–6056.  https://doi.org/10.1080/ 
00036846.2020.1782338  .

Blaskowitz, O., and H. Herwartz. 2014. “Testing the Value of 
Directional Forecasts in the Presence of Serial Correlation.” 
International Journal  of  Forecasting  30  (1):  30–42.  https:// 
doi.org/10.1016/j.ijforecast.2013.06.001  .

Boumans,  D.,  and  J.  Garnitz.  2017.  “Ifo  World  Economic 
Survey  Database–An  International  Economic  Expert 
Survey.”  Jahrbücher  für  Nationalökonomie  und  Statistik 
237 (1): 71–80. https://doi.org/10.1515/jbnst-2015-1028  .
Breitung,  J.,  and  M.  Knüppel.  2021.  “How  Far  Can  We 
Forecast?  Statistical  Tests  of  the  Predictive  Content.” 
Journal  of  Applied  Econometrics  36  (4):  369–392.  https:// 
doi.org/10.1002/jae.2817  .

Bürgi,  C.,  and  T.  M.  Sinclair.  2021.  “What  Does  Forecaster 
Disagreement  Tell  Us  About  the  State  of  the  Economy?” 
Applied Economics Letters 28 (1): 49–53. https://doi.org/10. 
1080/13504851.2020.1730751  .

Cheung,  Y.-W.,  M.  D.  Chinn,  and  A.  G.  Pascual.  2005. 
“Empirical  Exchange  Rate  Models  of  the  Nineties:  Are 
Any  Fit  to  Survive?”  Journal  of  International  Money  & 
Finance 24 (7): 1150–1175. https://doi.org/10.1016/j.jimon 
fin.2005.08.002  .

Cochran, W. G. 1954. “Some Methods for Strengthening the 
Common  χ  2  Tests.”  Biometrics  Bulletin  10  (4):  417–451.  
https://doi.org/10.2307/3001616  .

Errors,  Directional  Accuracy

Costantini,  M.,  J.  C.  Cuaresma,  and  J.  Hlouskova.  2016. 
“Forecasting 
and 
Profitability  of  Currency  Trading:  The  Case  of  Eur/Usd 
Exchange  Rate.”  Journal  of  Forecasting  35  (7):  652–668.  
https://doi.org/10.1002/for.2398  .

Cowles,  A.,  3rd,  and  H.  E.  Jones.  1937.  “Some  a  Posteriori 
Probabilities in Stock Market Action.” Econometrica 5 (3): 
280–294. https://doi.org/10.2307/1905515  .

Degiannakis,  S.,  and  G.  Filis.  2022.  “Oil  Price  Volatility 
Forecasts:  What  Do  Investors  Need  to  Know?”  Journal  of 
International  Money  &  Finance  123:102594.  https://doi. 
org/10.1016/j.jimonfin.2021.102594  .

Delis, P., S. Degiannakis, and K. Giannopoulos. 2023. “What 
Should Be Taken into Consideration When Forecasting Oil 
Implied  Volatility  Index?”  The  Energy  Journal  44  (5): 
231–250. https://doi.org/10.5547/01956574.44.4.pdel  .

Deming, W. E., and F. F. Stephan. 1940. “On a Least Squares 
Adjustment  of  a  Sampled  Frequency  Table  When  the 
Expected  Marginal  Totals  are  Known.”  Annals  of 
Mathematical Statistics 11 (4): 427–444. https://doi.org/10. 
1214/aoms/1177731829  .

Diebold,  F.,  and  R.  Mariano.  1995.  “Comparing  Predictive 
Accuracy.”  Journal  of  Business  &  Economic  Statistics 
13  (3):  253–263.  https://doi.org/10.1080/07350015.1995. 
10524599  .

Gail,  M.  H.,  J.  H.  Lubin,  and  L.  V.  Rubinstein.  1981. 
“Likelihood  Calculations  for  Matched  Case-Control 
Studies  and  Survival  Studies  with  Tied  Death  Times.” 
Biometrika  68  (3):  703–707.  https://doi.org/10.1093/bio 
met/68.3.703  .

Giacomini,  R.,  and  H.  White.  2006.  “Tests  of  Conditional 
Predictive  Ability.”  Econometrica  74  (6):  1545–1578.  
https://doi.org/10.1111/j.1468-0262.2006.00718.x  .

Harvey, D., S. Leybourne, and P. Newbold. 1997. “Testing the 
Equality of Prediction Mean Squared Errors.” International 
Journal  of  Forecasting  13  (2):  281–291.  https://doi.org/10. 
1016/S0169-2070(96)00719-4  .

Henriksson,  R.  D.,  and  R.  C.  Merton.  1981.  “On  Market 
Timing  and  Investment  Performance.  Ii.  Statistical 
Procedures  for  Evaluating  Forecasting  Skills.”  The 
Journal  of  Business  54  (4):  513–533.  https://doi.org/10. 
1086/296144  .

Isiklar,  G.,  and  K.  Lahiri.  2007.  “How  Far  Ahead  Can  We 
from  Cross-Country  Surveys.” 
Forecast?  Evidence 
International  Journal  of  Forecasting  23  (2):  167–187.  
https://doi.org/10.1016/j.ijforecast.2007.01.003  .

Logan, J. A. 1983. “A Multivariate Model for Mobility Tables.” 
The American Journal of Sociology 89 (2): 324–349. https:// 
doi.org/10.1086/227868  .

Mantel,  N.,  and  W.  Haenszel.  1959.  “Statistical  Aspects  of 
the  Analysis  of  Data  from  Retrospective  Studies  of 
Disease.”  Journal  of  the  National  Cancer  Institute 
22  (4):  719–748.

McCloskey,  D.  N.,  and  S.  Ziliak.  2010.  The  Cult  of 
Statistical  Significance:  How  the  Standard  Error  Costs 
Us  Jobs,  Justice,  and  Lives.  Ann  Arbor:  University  of 
Michigan  Press.

Meese, R. A., and K. Rogoff. 1983. “Empirical Exchange Rate 
Models  of  the  Seventies:  Do  They  Fit  Out  of  Sample?” 
Journal of International Economics 14 (1–2): 3–24. https:// 
doi.org/10.1016/0022-1996(83)90017-X  .

Mehrotra,  D.  V.,  I.  S.  Chan,  and  R.  L.  Berger.  2003. 
“A Cautionary Note on Exact Unconditional Inference for 
a  Difference  Between  Two  Independent  Binomial 
Proportions.”  Biometrics  Bulletin  59  (2):  441–450.  https:// 
doi.org/10.1111/1541-0420.00051  .

Merton,  R.  C.  1981.  “On  Market  Timing  and  Investment 
Performance.  I.  an  Equilibrium  Theory  of  Value  for 
Market  Forecasts.”  The  Journal  of  Business  54  (3): 
363–406. https://doi.org/10.1086/296137  .

Mittal, Y. 1991.  “Homogeneity of Subpopulations  and simp-
son’s  Paradox.”  Journal  of  the  American  Statistical 
Association  86  (413):  167–172.  https://doi.org/10.1080/ 
01621459.1991.10475016  .

Pesaran,  M.  H.,  and  A.  Timmermann.  1992.  “A  Simple 
Nonparametric  Test  of  Predictive  Performance.”  Journal 
of  Business  &  Economic  Statistics  10  (4):  461–465.  https:// 
doi.org/10.1080/07350015.1992.10509922  .

Pesaran,  M.  H.,  and  A.  Timmermann.  2009.  “Testing 
Dependence  Among  Serially  Correlated  Multicategory 
the  American  Statistical 
Variables.”

Journal  of

---

<!-- PAGE 12 -->

APPLIED ECONOMICS

7919

Association  104  (485):  325–337.  https://doi.org/10.1198/ 
jasa.2009.0113  .

Estimated  from  Survey  Data.”  Annals  of  Statistics  12  (1): 
46–60. https://doi.org/10.1214/aos/1176346391  .

Proaño,  C.  R.,  and  T.  Theobald.  2014.  “Predicting 
Recessions  with  a  Composite  Real-Time  Dynamic 
Probit  Model.”  International  Journal  of  Forecasting 
30  (4):  898–917.  https://doi.org/10.1016/j.ijforecast. 
2014.02.007  .

Rao,  J.  N.,  and  A.  J.  Scott.  1984.  “On  Chi-Squared  Tests  for 
Multiway  Contingency  Tables  with  Cell  Proportions

Tsuchiya,  Y.  2014.  “A  Directional  Evaluation  of  Corporate 
executives’  Exchange  Rate  Forecasts.”  Applied  Economics 
46  (1):  95–101.  https://doi.org/10.1080/00036846.2013. 
831173  .

Wasserstein, R. L., and N. A. Lazar 2016. “The Asa Statement 
on  P-Values:  Context,  Process,  and  Purpose.”  American 
Statistician 70 (2): 129–133.

---

<!-- PAGE 13 -->

7920

C. R. S. BÜRGI

Appendix The PT2009 test statistics

For the Pesaran and Timmermann (2009) test, the test statistic with two categories is

where

PT2009 ¼ T (cid:0) 2

ð

ÞS(cid:0) 1

xx SxyS(cid:0) 1

yy Syx ! χ2
1ð Þ

where, and X ¼ X1; . . . ; Xt; . . . ; XTÞ0; Y ¼ Y1; . . . ; Yt; . . . ; YTÞ0and

Sxx ¼ X0MX; Sxy ¼ X0MY; Syx ¼ Y0MX; Syy ¼ Y0MY

where IT  is a T-dimensional identity matrix and

M ¼ IT (cid:0) W W0Wð

Þ(cid:0) 1W0

(9)

(10)

(11)

W ¼ 1; Y(cid:0) 1; . . . ; Y(cid:0) m; X(cid:0) 1; . . . ; X(cid:0) m
(12) 
and  1  is  vectors  of  T  ones,  Y(cid:0) 1  is  the  first  lag  of  Y  and  X(cid:0) 1  is  the  first  lag  of  X.  m  should  be  picked  according  to  the  serial 
dependence of the data generating process (and T). In the article, m = 1.

Þ

ð

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

Applied Economics
ISSN: 0003-6846 (Print) 1466-4283 (Online) Journal homepage: www.tandfonline.com/journals/raec20
Assessing the accuracy of directional forecasts
Constantin Rudolf Salomo Bürgi
To cite this article: Constantin Rudolf Salomo Bürgi (2025) Assessing the
accuracy of directional forecasts, Applied Economics, 57:48, 7909-7920, DOI:
10.1080/00036846.2024.2393902
To link to this article: https://doi.org/10.1080/00036846.2024.2393902
© 2024 The Author(s). Published by Informa
UK Limited, trading as Taylor & Francis
Group.
Published online: 25 Aug 2024.
Submit your article to this journal
Article views: 2308
View related articles
View Crossmark data
Citing articles: 4 View citing articles
Full Terms & Conditions of access and use can be found at
https://www.tandfonline.com/action/journalInformation?journalCode=raec20

APPLIED ECONOMICS
2025, VOL. 57, NO. 48, 7909–7920
https://doi.org/10.1080/00036846.2024.2393902
Assessing the accuracy of directional forecasts
Constantin Rudolf Salomo Bürgi
University College Dublin, Belfield, Dublin 4, Ireland
ABSTRACT KEYWORDS
Directional predictions are used in a variety of settings, including economics, finance, meteorology Contingency tables;
and medicine. Since the objectives in each setting can be quite different, appropriate tests for directional accuracy; market
assessing the predictions are necessary. After summarizing existing tests, we propose new tests to timing; categorical data;
World Economic Survey
assess the accuracy for cases where getting extreme events wrong is particularly costly and where
there is serial dependence in small samples. We show in simulations that the latter test has a more
JEL CLASSIFICATION
favourable power-size trade-off relative to existing tests. The new tests are then applied to the C22; C25; C53; E37; F37
directional EUR/USD forecasts in the ifo-Institute’s World Economic Survey and to the point
forecasts in the Philadelphia Fed’s Survey of Professional Forecasters. For the former, the new
tests show that while there is profitability and predictive accuracy in some cases, a simple time-
series model is not beaten. For the latter, extreme values are not the main driver of the predictive
value up to two quarters ahead. This shows that the additional tests allow a more precise
determination of predictive accuracy and economic value and where it is coming from.
I. Introduction
Blaskowitz and Herwartz (2014) that take into
When obtaining forecasts, some of the most account the serial dependence or Anatolyev and
immediate questions faced by a potential user are Gerko (2005) who control for the size of deviations
how to assess the accuracy of these forecasts and from the cut-off which is useful to assess the profit-
what the economic value of these forecasts is. In ability of the predictions.
order to answer these questions, it is necessary to In this article, we first summarize the existing
determine the gain or loss resulting from the accu- tests and then introduce three additional tests for
racy of these forecasts and what would be an appro- directional forecast accuracy. The first is an exten-
priate way to test this. For point forecasts, there sion of the Anatolyev and Gerko (2005) test. This
exists the Diebold and Mariano (1995) test with the (small) extension uses the squared deviation from
small sample adjustments by Harvey, Leybourne, the cut-off which is closer to the quadratic loss
and Newbold (1997) which provides a convenient functions often used for point forecasts. It is able to
framework to assess the accuracy of forecasts for detect whether predictions are particularly accurate
many settings.1 for large deviations from the cut-off. The second is
For directional predictions, a similar framework an intuitive alternative to the Pesaran and
does not exist. Instead, there are a number of spe- Timmermann (2009) and Blaskowitz and Herwartz
cialized tests available that are able to assess the (2014) tests that correct for serial dependence. We
accuracy for specific cases. For example, Merton show that serial dependence can be treated as strati-
(1981) and Henriksson and Merton (1981) fied sampling and thus the methods by Cochran
addressed accuracy in the market timing context (1954) and Mantel and Haenszel (1959) can be
which was subsequently generalized to more than applied directly. That is, one can use a logistic
two directions by Pesaran and Timmermann regression with dummy variables for each strata to
(1992) with the benchmark being randomly pick- correct for serial dependence. In addition to being
ing the direction. Notable extensions to these tests very intuitive to apply and not requiring simulation
include Pesaran and Timmermann (2009) and methods, this test is less oversized than the Pesaran
CONTACT Constantin Rudolf Salomo Bürgi constantin.burgi@ucd.ie University College Dublin, Belfield, Dublin 4, Ireland
1Additional extensions like Giacomini and White (2006) expanded the test further to take into account estimation uncertainty when comparing forecasts based on models.
© 2024 The Author(s). Published by Informa UK Limited, trading as Taylor & Francis Group.
This is an Open Access article distributed under the terms of the Creative Commons Attribution License (http://creativecommons.org/licenses/by/4.0/), which permits unrestricted use,
distribution, and reproduction in any medium, provided the original work is properly cited. The terms on which this article has been published allow the posting of the Accepted
Manuscript in a repository by the author(s) or with their consent.

7910 C. R. S. BÜRGI
and Timmermann (2009) test in small samples while II. Benchmark case
retaining similar power unlike the Blaskowitz and
Assume a user has T forecasts x with two cate-
Herwartz (2014) test.2 Motivated by treating serial t
gories j 2 f0;1g for an underlying variable y with
t
dependence as stratified sampling, we introduce
the same categories i 2 f0;1g. A contingency table
a third test for contingency tables where the obser-
can be created where each cell captures the propor-
vations are weighted in such a way that the strata
tions of observations falling in each possible (i,j)
become homogeneous under the null. The key ben-
combination. Testing for statistical independence
efits of this third test include that a corrected con-
according to the Pearson Chi-squared test is
tingency table can be produced which corrects for
a typical way to assess these forecasts.3 Let π^
serial dependence and that it allows to test for inde- ij
denote the estimated proportions in cell (i,j) and
pendence between categorical variables that have P P
π^� ¼ ð π^ Þð π^ Þ denote the corresponding
more than two states while allowing for serial ij i ij j ij
expected proportions. The standard Pearson Chi-
dependence.
squared test statistic for this case is
As discussed in McCloskey and Ziliak (2010) and
Wasserstein and Lazar (2016), using a generic single
statistical test with a five per cent significance thresh-
old only provides limited insight into whether predic-
tions are useful and have economic value.
Furthermore, Armstrong (2001) showed that squared Under the null, H : π ¼ π�" i;j, where
P P 0 ij ij
loss functions might be suboptimal to assess forecast π� ¼ ð π Þð π Þ there is statistical indepen-
ij i ij j ij
accuracy by themselves. The new methods intro-
dence which can be interpreted as the forecast
duced in this paper allow to better pinpoint the dri-
randomly guessing between the directions.
vers of specific results of previous tests and allow for
Rejecting the null of independence can be inter-
more targeted testing. For example, assume that the
preted as the forecast being different from ran-
Pesaran and Timmermann (1992) test shows predic-
domly guessing. For more than two categories,
tive accuracy but the Anatolyev and Gerko (2005)
the Pesaran and Timmermann (1992) test should
does not. Then, the new squared loss test introduced
be used to test predictive accuracy. Note that in the
in this paper can help distinguish whether extreme
two by two case, the H is identical for both tests,
values are the driver of this result or whether there are 0
but the Pesaran and Timmermann (1992) test has
other drivers. This also highlights that none of the
a higher variance in finite samples.4
tests presented here should stand on its own but
rather form part of an array of tests and other factors
determining predictive accuracy.
III. Squared loss function
After presenting the new tests over the next two
sections, a simulation is run to show the small In a market timing setting, one might be interested
sample properties like the power and size of the in the profitability of a prediction instead of just
tests and compare them with previous tests. The directional accuracy. While directional accuracy
tests are then applied to the directional foreign often coincides with profitability, this does not
exchange forecasts in the World Economic Survey have to be the case. A model that gets most of the
(WES) conducted by the ifo-Institute in Munich as directions right but misses particularly large mar-
well as the point forecasts for GDP growth and CPI ket movements will have directional accuracy but
inflation in the Survey of Professional Forecasters will still not be profitable. The Anatolyev and
(SPF) conducted by the Philadelphia Fed. The last Gerko (2005) test can test for profitability. It
section concludes. assumes that y� is a continuous variable of market
t
2While there are many settings where sample size is not an issue like Degiannakis and Filis (2022) or Delis, Degiannakis, and Giannopoulos (2023), we will focus
here on serial dependence in small samples.
3There are a number of corrections available for small samples, including the Fisher exact test, the Yates continuity adjustments, or bootstrapped distributions.
See Mehrotra, Chan, and Berger (2003) for additional methods.
4As mentioned in Pesaran and Timmermann (1992), the variance is equal to the Chi-squared variance plus 4π�π� >0, and the difference is only asymptotically
n 11 22
negligible.

|     |     |     |     |     |     | APPLIED ECONOMICS | 7911 |
| --- | --- | --- | --- | --- | --- | ----------------- | ---- |
returns which can be converted into the directional  the established tests in Blaskowitz and Herwartz
variable y by taking the sign of y� (2014) or Pesaran and Timmermann (2009), the
|     | t   | t   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
goal here is to check whether forecasts retain pre-
dictive accuracy when serial dependence is taken
into account. We thus do not check, whether trans-
formations of forecasts have predictive accuracy.6
| Note that x | is defined as above (with the exception  |     |     |     |     |     |     |
| ----------- | ---------------------------------------- | --- | --- | --- | --- | --- | --- |
t
There is a simple test for directional accuracy,
that it is taking value 1 for positive and −1 for
which works for a specific type of serial correlation
| negative here. Assuming independence of x |     |     | t  and  |     |     |     |     |
| ----------------------------------------- | --- | --- | ------- | --- | --- | --- | --- |
y� for all leads and lags, they show that the estima- and is reminiscent of Cowles and Jones (1937) test.
t
tor for the variance of this expression is  Using the same notation as above, one would set up
a contingency table like Table 1.
Instead of this setup, one can replace the column
labels with ‘unchanged’ and ‘changed’ from the
|        |     |     |     | previous  period.  | ‘unchanged’  | implies  | y ¼ y t(cid:0) |
| ------ | --- | --- | --- | ------------------ | ------------ | -------- | -------------- |
| where  |     |     |     |                    |              |          | t 1            |
¼
|     |     |     |     | and x t y t(cid:0) 1              | for the actual and forecast, respec- |               |               |
| --- | --- | --- | --- | --------------------------------- | ------------------------------------ | ------------- | ------------- |
|     |     |     |     | tively; while ‘changed’ implies y |                                      | �y and x      | �y            |
|     |     |     |     |                                   |                                      | t t(cid:0) 1  | t t(cid:0) 1  |
for the actual and forecast, respectively. The new
table can then be used to test predictive accuracy in
and �y� is the mean of y�. In order to assess profit- the presence of serial correlation, provided the
t
ability different from zero, the test statistic becomes  DGP has a symmetric Markov transition matrix.
In order to see why this works, it is necessary to
note that this new contingency table (marginal
table) is actually the sum of two separate contin-
This test penalizes deviations from the cut-off simi- gency tables (conditional tables). There is one con-
|     |     |     |     |     | ¼   |     | ¼   |
| --- | --- | --- | --- | --- | --- | --- | --- |
lar to a mean absolute prediction error. Replacing  ditional table for y t(cid:0) 1 0 and one for y t(cid:0) 1 1.
Under the null of no predictive accuracy and with
y�by y �y�2in the above equations, penalizes large
| t  t | t   |     |     |     |     |     |     |
| ---- | --- | --- | --- | --- | --- | --- | --- |
a symmetric transition matrix, the two conditional
deviations from the cut-off much stronger and is
tables have the same proportions (they are homo-
more like a mean squared prediction error. If the
geneous). As shown, for example, in Mittal (1991),
user of the forecasts is particularly concerned about
avoiding potentially large losses, this squared pre- amalgamating homogeneous tables (or strata) pre-
serves the distribution of variables. As a result, the
diction error might be more appropriate. Since
standard independence test applied to the marginal
| y �y�2 | ¼ fðy�Þ, one could also take different func- |     |     |     |     |     |     |
| ------ | -------------------------------------------- | --- | --- | --- | --- | --- | --- |
| t t    | t                                            |     |     |     |     |     |     |
contingency table tests for independence in the
| tions of y� | to allow for a much larger array of loss  |     |     |                                 |     |     |     |
| ----------- | ----------------------------------------- | --- | --- | ------------------------------- | --- | --- | --- |
|             | t                                         |     |     | presence of serial dependence.7 |     |     |     |
 provided fðy�Þ
| functions | ,   | satisfies the regularity  |     |     |     |     |     |
| --------- | --- | ------------------------- | --- | --- | --- | --- | --- |
t
conditions also required for y� If the transition matrix is not symmetric, we
in the AG test.
|     |     | t   |     | need to check for independence when the strata  |     |     |     |
| --- | --- | --- | --- | ----------------------------------------------- | --- | --- | --- |
are not homogeneous. There are many well-known
IV. Serial dependence approaches in the literature for such a setting, but
| In this section, we will assume that y |     | exhibits serial  |     |     |     |     |     |
| -------------------------------------- | --- | ---------------- | --- | --- | --- | --- | --- |
t
dependence, meaning that the previous direction is
Table 1. A contingency table.
| correlated                                       | with  the  current  | direction.  | Assume  |                 |     |     |     |
| ------------------------------------------------ | ------------------- | ----------- | ------- | --------------- | --- | --- | --- |
|                                                  |                     |             |         | Actual/Forecast |     | 0   | 1   |
| a Markov-chain of order one data generating pro- |                     |             |         | 0               |     | π^  | π^  |
|                                                  |                     |             |         |                 |     | 11  | 12  |
cess (DGP) for the serial dependence.5 In line with  1 π^ 21 π^ 22
5The method described here can easily be extended to a Markov-chain of order m. For example, an order two Markov-chain has four contingency tables that
need to be combined, two more than the order one Markov-chain.
6For example, forecasts ~xt might get most predictions correct for yt(cid:0)1 ¼0 and most predictions wrong for yt(cid:0)1 ¼1. Overall, this set of forecasts might not be
deemed to have any predictive accuracy. However, using xt ¼~xt when yt(cid:0)1 ¼0 and xt ¼1(cid:0) ~xt when yt(cid:0)1 ¼1, one might arrive at a prediction that is
mostly correct throughout and has predictive accuracy. As the adaptations of the tests to detect this are straightforward, we will not further discuss this case.
7Simulation results that show similar power to the below tests for symmetric transition matrices and oversized results for asymmetric transition matrices are
available upon request.

| 7912 | C. R. S. BÜRGI |     |     |     |     |     |     |     |     |     |     |
| ---- | -------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
they have not been used in the context of serial  Table 2. Two contingency tables.
dependence so far. One approach is the test by  Actual/Forecast 0 1 Actual/Forecast 0 1
|                                                |     |     |     |     |     | 0   |     | ^π11 π^ | 0   | ^ρ  | ^ρ    |
| ---------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | ------- | --- | --- | ----- |
| Cochran (1954) and Mantel and Haenszel (1959)  |     |     |     |     |     |     |     | 12      |     |     | 11 12 |
|                                                |     |     |     |     |     | 1   |     | ^π21 π^ | 1   | ^ρ  | ^ρ    |
|                                                |     |     |     |     |     |     |     | 22      |     |     | 21 22 |
based on the odds ratio. Another one is based on
a logistic regression in the latent dependent vari-
| able form. Assume y� |     |     | is the continuous latent vari- |     |     |     |     |     |     |     |     |
| -------------------- | --- | --- | ------------------------------ | --- | --- | --- | --- | --- | --- | --- | --- |
In order to balance the weighted row sums and
t
| able underlying y |     | . Then  |     |     |     |                                                 |     |     |     |     |     |
| ----------------- | --- | ------- | --- | --- | --- | ----------------------------------------------- | --- | --- | --- | --- | --- |
|                   |     | t       |     |     |     | column sums across all strata, one can use the  |     |     |     |     |     |
inverse of the row sums times the inverse of the
column sums as weights.10 More formally, assume
the strata are arranged as shown in Table 2. Denote
| where ε                                          | has the logistic (0,1) distribution and α |     |     |     |     |                                                  |         |                    |     |              |     |
| ------------------------------------------------ | ----------------------------------------- | --- | --- | --- | --- | ------------------------------------------------ | ------- | ------------------ | --- | ------------ | --- |
|                                                  | t                                         |     |     |     | k   |                                                  |         |                    |     |              |     |
|                                                  |                                           |     |     |     |     | π^ the estimated proportions given the previous  |         |                    |     |              |     |
| are dummy variables for each conditional table/  |                                           |     |     |     |     | ij                                               |         |                    |     |              |     |
|                                                  |                                           |     |     |     |     | state  was                                       | 0  and  | ^ρ the  estimated  |     | proportions  |     |
| strata k. With the notation from Table 1, there  |                                           |     |     |     |     |                                                  |         | ij                 |     |              |     |
will be two dummy variables included: the first  given the previous state was 1.
|     |     |     |     |     |     |     |     | P   |     |     | P   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
one takes value one if y ¼ 1 and zero otherwise  Further  denote  π^ ¼ π^ and  ^ρ ¼ ^ρ
|     |     |     | t(cid:0) 1 |     |     |     |     | ix  | j ij  | Pix | j ij  |
| --- | --- | --- | ---------- | --- | --- | --- | --- | --- | ----- | --- | ----- |
and the second one takes value one if y ¼ 0 and  the  respective  row  sums  and  π^ ¼ π^ and
|     |     |     |     | t(cid:0) 1 |     | P   |     |     | xj  |     | i ij  |
| --- | --- | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | ----- |
zero otherwise. Standard methods can then be used  ^ρ ¼ ^ρ the  respective  column  sums.  In
|     |     |     |     |     |     | xj  | i ij  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | --- |
¼
to test whether β 0 (e.g. see Logan (1983) or Gail,  order to make the two tables homogeneous, the
Lubin, and Rubinstein (1981) for more details).
|     |     |     |     |     |     | observations in each of the eight cells (π^ |     |     |     |     | and  |
| --- | --- | --- | --- | --- | --- | ------------------------------------------- | --- | --- | --- | --- | ---- |
ij
This model can easily be extended to DGP of
|     |     |     |     |     |     | ^ρ ) must be weighted according to the inverse  |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ----------------------------------------------- | --- | --- | --- | --- | --- |
ij
orders higher than one by including dummies for
|     |     |     |     |     |     | row  and  | column  | sums  in  | the  respective  |     | table.  |
| --- | --- | --- | --- | --- | --- | --------- | ------- | --------- | ---------------- | --- | ------- |
each permutation of past states. Specifically, there
|         |     |     |     |     |     | Denote w | the weights applied to the observa- |     |     |     |     |
| ------- | --- | --- | --- | --- | --- | -------- | ----------------------------------- | --- | --- | --- | --- |
| are 2k  |     |     |     |     |     |          | t;A                                 |     |     |     |     |
dummies for k lags; one for each possible
tions falling into the first table. Since they take
permutation. The DGP of order one is also closely
|     |     |     |     |     |     | the  same  | value  | for  each  i,j  | combination,  |     | it  is  |
| --- | --- | --- | --- | --- | --- | ---------- | ------ | --------------- | ------------- | --- | ------- |
related to dynamic logit models as the inclusion of
|                    |     |     |                             |     |     | more convenient to denote them by w |     |     |     | ij;A | . They  |
| ------------------ | --- | --- | --------------------------- | --- | --- | ----------------------------------- | --- | --- | --- | ---- | ------- |
| the constant and y |     |     | is equivalent to including  |     |     |                                     |     |     |     |      |         |
t(cid:0) 1
|               |     |                   |     |            | 1.8 | are given by  |     |     |     |     |     |
| ------------- | --- | ----------------- | --- | ---------- | --- | ------------- | --- | --- | --- | --- | --- |
| a dummy for y |     | ¼ 0 and one for y |     | ¼          |     |               |     |     |     |     |     |
|               |     | t(cid:0) 1        |     | t(cid:0) 1 |     |               |     |     |     |     |     |
Corrected contingency table
|                                                 |     |     |     |     |     | Similarly, denoting w |     | and w | the weights for  |     |     |
| ----------------------------------------------- | --- | --- | --- | --- | --- | --------------------- | --- | ----- | ---------------- | --- | --- |
| In some situations, one might be in the contin- |     |     |     |     |     |                       |     | t;B   | ij;B             |     |     |
observations falling into the second table,
gency table proportions under the null of indepen-
dence, once serial dependence has been taken into
account. For example, one might be interested in
learning what fraction of predictions are correct vs.
| incorrect  | when  | taking  | serial  dependence  |     | into  |     |     |     |     |     |     |
| ---------- | ----- | ------- | ------------------- | --- | ----- | --- | --- | --- | --- | --- | --- |
account.  This  can  be  achieved  by  applying  an  Having now calculated the weights for all obser-
importance weighting to the observations.9  The  vations, one can now use the standard methods
main obstacle here is that the proportions could  for weighted data to test for predictive accuracy
be different, depending on the previous state of the  in  the  presence  of  serial  dependence.  That  is,
dependent variable y . One can, however, gener- one  can  use  the  Chi-squared  test  with  the
t(cid:0) 1
ate strata for each state and then reweigh observa- adjustments in Rao and Scott (1984) (henceforth
tions such that the strata become homogeneous  denoted corrected contingency table approach).
under the null. In  addition,  one  can  produce  an  overall
8Just like dynamic logit models can be used to address serial dependence based on the logistic distribution, dynamic probit regressions can be used to address
serial correlation under a normal distribution as for example done in Bürgi and Sinclair (2021) or Proaño and Theobald (2014).
9This is distantly related to the approach in Deming and Stephan (1940).
10If the table uses frequencies instead of proportions, there is a second weighting step. Before summing up the two tables, their observations need to be
weighted according to the overall frequencies in each table. Also, in the simulation below, the row and column sums are limited to be at least 0.001 and at
most 0.999.

APPLIED ECONOMICS 7913
weighted contingency table that shows the pro- showing the results where x and y are indepen-
t t
portions when corrected for serial dependence. dent, we also present results where we randomly
Similar to the approach of including dummy replace a share of ρ ¼ 0:1;0:3 of the x with y to
t t
variables, the corrected contingency table assess the power of the tests. For the last two
approach can easily be extended to DGPs with simulation results in the table, we identify the
more than one lag. As above, one would have 2k share ρ ¼ 0:1;0:3 of observations with largest jy�j
t
strata, where k is the number of lags. An addi- and replace the corresponding x with y . We com-
t t
tional key benefit of correcting the contingency pare the performance of five statistical tests. The
tables is that one is no longer restricted to squared test (AG20052) introduced above, the reg-
binary variables. This correction can be applied ular Anatolyev and Gerko (2005) test (AG2005),
to three-by-three or larger contingency tables, as the regular Chi-squared test with bootstrapped
well as non-symmetric contingency tables (e.g. p-values (Chi) in Equation (1), the Pesaran and
five-by-two). It thus allows to assess the inde- Timmermann (2009) test (PT2009) and a logistic
pendence of a broad set of categorical variables regression (Logit). Note that the last three only take
in the presence of serial dependence. into account the direction and not the magnitude.
Since the AG20052 test is particularly sensitive to
large deviations from the cut-off, we would expect
V. Simulation
it to have more power detecting deviations from
In order to assess the size and power of the new independence for the last two results, but less
tests, we run simulations with power in the first three relative to the regular
n ¼ 50;75;100;200;500 observations and 10,000 Anatolyev and Gerko (2005) test (AG2005). The
repetitions. For the first set of five simulation results are shown in Table 3.
results presented in Table 3, we generate two inde- As the top block shows, the two AG tests and the
pendent standard normally distributed variables of Logit test have all similar performance. The PT2009
length n and denote the first one y�with sign y and test is oversized for small samples. When a share of
t t
denote x the sign of the second one. Aside from the values is replaced randomly, as shown in the
t
Table 3. Simulation results for different loss functions.
Random Replacement, ρ¼0
N Chi PT2009 Logit AG2005 AG20052
50 0.037 0.059 0.046 0.050 0.048
75 0.037 0.057 0.047 0.050 0.053
100 0.041 0.056 0.052 0.052 0.050
200 0.045 0.053 0.053 0.053 0.053
500 0.046 0.053 0.053 0.053 0.052
Random Replacement, ρ¼0:1 Largest Value Replacement, ρ¼0:1
N Chi PT2009 Logit AG2005 AG20052 N Chi PT2009 Logit AG2005 AG20052
50 0.085 0.120 0.101 0.087 0.068 50 0.075 0.105 0.090 0.255 0.379
75 0.109 0.144 0.131 0.106 0.080 75 0.107 0.146 0.131 0.447 0.718
100 0.147 0.174 0.172 0.126 0.092 100 0.135 0.165 0.163 0.546 0.849
200 0.271 0.296 0.303 0.210 0.137 200 0.258 0.286 0.289 0.890 0.998
500 0.586 0.607 0.608 0.427 0.243 500 0.593 0.615 0.614 1.000 1.000
Random Replacement, ρ¼0:3 Largest Value Replacement, ρ¼0:3
N Chi PT2009 Logit AG2005 AG20052 N Chi PT2009 Logit AG2005 AG20052
50 0.506 0.572 0.547 0.403 0.247 50 0.508 0.577 0.555 0.995 1.000
75 0.697 0.743 0.731 0.550 0.343 75 0.747 0.789 0.780 1.000 1.000
100 0.836 0.859 0.865 0.688 0.439 100 0.870 0.888 0.895 1.000 1.000
200 0.988 0.990 0.991 0.927 0.704 200 0.996 0.997 0.997 1.000 1.000
500 1.000 1.000 1.000 1.000 0.975 500 1.000 1.000 1.000 1.000 1.000
This table reports the share of cases that reject the null of no predictive accuracy at the 5% level in a simulation based on N observations with 10,000
replications for various test statistics. The simulation is based on independent standard normally distributed variables. ρ captures the fraction of predictions
replaced with the actual. In the left blocks, observations are randomly replaced, in the right blocks, the largest (absolute) values were replaced.

7914 C. R. S. BÜRGI
bottom two blocks on the left, the tests not taking For the next set of nine simulation results, we
into account the magnitude all have a similar power randomly generate three pairs of Markov-chains
for given size. The AG2005 test has somewhat less with states A and B. The probabilities of remaining
power and the AG20052 test quite a bit less power. in the same state for each pair of Markov-chains are
This is to be expected, as the magnitude jy�j is given by p ¼ p ¼ 0:5, p ¼ p ¼ 0:7, and
t A B A B
unrelated to the probability of replacement and p ¼ 0:7;p ¼ 0:6.11 In order to get size-adjusted
A B
AG20052 places a higher weight on this magnitude. power, we replace the fraction of ρ ¼ 0;0:1;0:3 of
This changes if the values far away from the cut- the simulated forecasts with the actual values. Next,
off are replaced as shown in the lower two right we calculate four test statistics for each pair: the Chi-
blocks of Table 3. In this case, AG20052 has sub- squared test (Chi) as in the previous simulation; the
stantially more power than AG2005, while AG2005 corrected contingency table approach described
has substantially more power than the other meth- above (CChi); the Pesaran and Timmermann
ods. As expected, there is virtually no difference in (2009) test (PT2009); and the test whether β ¼ 0 in
power for the three methods that do not take the the logistic regression in Equations 6 (DynLog).12
magnitude into account. These differences in the The left three blocks in Table 4 report the share
methods can be used to better analyse the forecasts. of replications where statistically significant rela-
If the direction is easier to predict for large magni- tionships were found under the null for each of the
tudes, the AG2005(2) approaches should have four statistics based on the 5% significance level,
lower p-values than the other approaches and con- one for each transition probability. Without serial
versely larger p-values if the magnitudes are irrele- dependence, the PT2009 test is a bit oversized in
vant for prediction. small samples but the other tests show a similar
Table 4. Simulation results for different types of serial dependence.
pA ¼pB ¼0:5;ρ¼0:0 pA ¼pB ¼0:5;ρ¼0:1 pA ¼pB ¼0:5;ρ¼0:3
N Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog
50 0.038 0.048 0.060 0.048 0.075 0.090 0.104 0.089 0.511 0.516 0.564 0.546
75 0.036 0.051 0.060 0.054 0.093 0.117 0.132 0.121 0.682 0.725 0.746 0.743
100 0.039 0.047 0.052 0.047 0.137 0.154 0.168 0.157 0.868 0.874 0.889 0.883
200 0.044 0.049 0.053 0.050 0.250 0.265 0.277 0.269 0.995 0.995 0.996 0.996
500 0.049 0.054 0.055 0.054 0.592 0.608 0.612 0.609 1.000 1.000 1.000 1.000
pA ¼pB ¼0:7;ρ¼0:0 pA ¼pB ¼0:7;ρ¼0:1 pA ¼pB ¼0:7;ρ¼0:3
N Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog
50 0.074 0.058 0.059 0.050 0.109 0.098 0.105 0.084 0.502 0.473 0.515 0.471
75 0.073 0.053 0.058 0.053 0.119 0.105 0.123 0.106 0.662 0.634 0.672 0.643
100 0.078 0.051 0.055 0.053 0.175 0.139 0.161 0.143 0.835 0.802 0.828 0.810
200 0.083 0.049 0.053 0.050 0.290 0.241 0.266 0.241 0.990 0.985 0.988 0.986
500 0.085 0.052 0.053 0.052 0.581 0.535 0.589 0.536 1.000 1.000 1.000 1.000
pA ¼0:7;pB ¼0:6;ρ¼0:0 pA ¼0:7;pB ¼0:6;ρ¼0:1 pA ¼0:7;pB ¼0:6;ρ¼0:3
N Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog Chi CChi PT2009 DynLog
50 0.059 0.058 0.062 0.052 0.094 0.098 0.110 0.094 0.491 0.489 0.534 0.502
75 0.055 0.055 0.059 0.054 0.115 0.113 0.127 0.117 0.669 0.667 0.704 0.686
100 0.057 0.051 0.056 0.051 0.152 0.146 0.162 0.149 0.848 0.835 0.862 0.849
200 0.063 0.047 0.052 0.049 0.281 0.259 0.279 0.266 0.992 0.992 0.993 0.992
500 0.063 0.047 0.052 0.048 0.585 0.565 0.599 0.568 1.000 1.000 1.000 1.000
This table reports the share of cases that reject the null of no predictive accuracy at the 5% level in a simulation based on N observations with 10,000
replications for various test statistics. The simulation is based on pairs of Markov-chain process with known transition probabilities. ρ captures the fraction of
predictions replaced with the actual and pA and pB capture the transition probabilities of staying in state A and B respectively.
11For samples with fewer observations than 50 or higher probabilities like pA ¼pB ¼0:8 the simulations tend to include cases where the dependent variable
only takes one value. In this case, the statistics cannot be calculated and hence we are not considering these cases in the simulation. For higher probabilities
and larger n, the results are qualitatively similar to the ones shown in the table for the lower probabilities.
12We omit the Pesaran and Timmermann (1992) test results as the Chi-squared test is superior for two categories; we also tested a dynamic linear regression
and the test is oversized in small samples as well, so we omitted those results for brevity; and omit the tests in Blaskowitz and Herwartz (2014), as the Pesaran
and Timmermann (2009) test has a closed form solution and hence is more comparable. It is of note, however, that the bootstrapping approach in Blaskowitz
and Herwartz (2014) is less oversized in small samples but has also less power. In addition, this keeps the results in the tables more readable.

APPLIED ECONOMICS 7915
performance. In the presence of serial dependence, confidence intervals based on
pffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffi
the lower two left blocks show that the PT2009 α^�2 αð1(cid:0) αÞ=10000. We find that only the
statistic is oversized up to around 100 observations test based on the logistic regression is not oversized
and the CChi up to around 50–75. The DynLog for 50 observations. For 75 observations, the cor-
does not appear to be oversized. The Chi squared rected contingency table approach is not oversized
test that does not correct for serial dependence anymore but the PT2009 test is still oversized. This
clearly deems more than 5% significant. suggests that the results in Table 4 for α ¼ 0:05
The middle and right three blocks provide the hold for a wider set of significance thresholds.
results for the size-adjusted power, one for each
transition probability and ρ ¼ 0:1;0:3. Without
serial dependence in the top two blocks, there is
VI. Applications
almost no difference between the tests. The some-
what oversized PT2009 test appears to have a touch The newly developed tests are first applied to
more power but remains very close to the other a subset of the directional exchange rate forecasts
tests. This suggests that the new tests introduced in in the World Economic Survey (WES) collected by
this paper have a similar power to existing tests but the ifo-Institute in Munich (Boumans and Garnitz
are less oversized in small samples. 2017). Every quarter, the WES collected 6 months
So far, the simulations used a 5% significance ahead EUR/USD directional forecasts from around
threshold. As highlighted in McCloskey and Ziliak 20–30 experts in the major countries that use the
(2010) and Wasserstein and Lazar (2016), using the Euro and our sample includes forecasts made in the
5% threshold might not always be appropriate. period Q2 1999-Q2 2019, implying 81 predictions
Figure 1 shows the share of rejected null hypoth- and thus the small sample bias should only be
eses in small samples for two independent Markov- minimal. While individual forecasters provide
chains that have transition probabilities of three categories (up, down and unchanged), an
p ¼ p ¼ 0:7 for various significance thresholds. average score by Euro Area country is calculated
A B
We compare the three tests in Table 4 that take across forecasters (attributing a 1 for up, 0 for
serial correlation into account, namely the cor- unchanged and −1 for down at the individual
rected contingency table approach (CChi), the level). The sign of the resulting average prediction
Pesaran and Timmermann (2009) test (PT2009); in each period is used to create the unweighted
and the test whether β ¼ 0 in the logistic regression two-by-two contingency table.13 To obtain the
in Equations 6 (DynLog). In order to assess magnitudes for the AG2005(2) tests, we use the
whether the tests are oversized, we show realized (squared) log change in the currency over
Figure 1. Test performance for various α.
13We use a two-by-two table to get larger numbers of observations in each cell. Ties are broken by a coin toss.

7916 C. R. S. BÜRGI
the period in question.14 We report seven statistics:  suggests that while following the predictions of
regular Chi-squared test (Chi), the auto-correlation  German forecasters is profitable, just picking the
corrected CChi, the PT2009 test, the dynamic logis- same direction as last period will lead to a higher
| tic regression (DynLog), the regular logistic regres- |     |     |     | profit. |     |     |     |
| ----------------------------------------------------- | --- | --- | --- | ------- | --- | --- | --- |
sion (Logit), the AG2005 and the AG20052 tests.  The second application is to test, how far out the
The p-values for each test and country are reported  average point forecast of the Survey of Professional
in Table 5. Forecasters (SPF) for quarterly real GDP and CPI
In line with the results by Meese and Rogoff  inflation can reject the null of no predictive accu-
(1983),  Cheung,  Chinn,  and  Pascual  (2005),  racy. The sample includes the forecasts made from
Altavilla and De Grauwe (2010), Tsuchiya (2014),  Q4 1968 up to the ones made for Q4 2019, or around
Costantini, Cuaresma, and Hlouskova (2016) and  200 observations (CPI predictions start in 1981, so
Baghestani and AbuAl-Foul (2020) for example,  around 110 observations for CPI).15  The survey
predicting exchange rates is difficult. Indeed, there  collects forecasts for the current quarter (H0) and
is little evidence that the direction of the EUR/USD  up to four quarters ahead (H4). We use the first
exchange rate can be accurately predicted in most  release of GDP growth and CPI inflation as the
cases. For forecasters from Germany, most tests  actual and in order to transform the point forecasts
identify predictive accuracy at the 5% level with the  into directional forecasts, the mean of the actual is
exception of the two tests correcting for serial corre- used as the cut-off. This means that if the average of
lation that are not oversized (CChi and DynLog).  individual forecasts for one period predicts faster
They only identify predictive accuracy at the 10%  GDP growth or inflation than the cut-off, it takes
level. This suggests that there is mixed evidence  values one and zero otherwise. For the point forecast
whether the forecasts beat an AR(1) model, but the  to have predictive value, it should reject the null of
significant AG2005(2) tests imply that one could  no predictive value for the weighted statistic.
make a profit using these forecasts. In our sample,  The p-values of the test statistics are reported in
the previous direction is repeated 72% of times. The  Tables 6 and 7. There is clear evidence that forecasts
potential average return of predicting the same  have predictive value at the first three horizons for
direction is 3.33%, higher than the return made  GDP in line with Breitung and Knüppel (2021) and
with the predictions by German forecasters as their  a bit shorter than Isiklar and Lahiri (2007) and for all
potential return is only 2.00% on average. This  horizons for CPI inflation. For these horizons, the
Table 5. P-values across countries.
| Country | Chi | CChi | PT2009 | DynLog | Logit | AG2005 | AG20052 |
| ------- | --- | ---- | ------ | ------ | ----- | ------ | ------- |
Germany 0.043** 0.081* 0.034** 0.069* 0.028** 0.016** 0.021**
| France      | 0.823 | 0.629 | 0.810   | 0.619 | 0.659 | 0.801 | 0.815 |
| ----------- | ----- | ----- | ------- | ----- | ----- | ----- | ----- |
| Italy       | 0.188 | 0.458 | 0.514   | 0.391 | 0.169 | 0.156 | 0.169 |
| Spain       | 0.357 | 0.117 | 0.027** | 0.131 | 0.333 | 0.346 | 0.350 |
| Belgium     | 0.817 | 0.860 | 0.554   | 0.866 | 0.784 | 0.832 | 0.776 |
| Netherlands | 0.822 | 0.974 | 0.845   | 0.990 | 0.688 | 0.447 | 0.386 |
This table reports the p-value of the specified test with 81 observations. *, ** and *** imply significance at 10%, 5% and 1% level, respectively.
Table 6. P-values for real GDP growth.
|     | Chi | Cchi | PT2009 | DynLog | Logit | AG2005 | AG20052 |
| --- | --- | ---- | ------ | ------ | ----- | ------ | ------- |
H0 0.000*** 0.000*** 0.000*** 0.000*** 0.000*** 0.000*** 0.000***
H1 0.000*** 0.000*** 0.001*** 0.000*** 0.000*** 0.000*** 0.000***
H2 0.000*** 0.007*** 0.013** 0.011** 0.000*** 0.000*** 0.000***
| H3  | 0.188 | 0.315 | 0.421 | 0.325 | 0.154 | 0.190 | 0.302 |
| --- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| H4  | 1.000 | 0.919 | 0.788 | 0.916 | 0.923 | 0.689 | 0.635 |
This table reports the p-value of the specified test with around 200 observations. *, ** and *** imply significance at 10%, 5% and 1% level, respectively.
14We use the log change instead s are not symmetric.
15As 2020 is excluded due to the pandemic, longer horizons have a smaller sample than shorter horizons.

APPLIED ECONOMICS 7917
Table 7. P-values for CPI inflation.
Chi Cchi PT2009 DynLog Logit AG2005 AG20052
H0 0.000*** 0.000*** 0.000*** 0.000*** 0.000*** 0.000*** 0.000***
H1 0.000*** 0.003*** 0.408 0.002*** 0.000*** 0.000*** 0.021**
H2 0.000*** 0.004*** 0.002*** 0.002*** 0.000*** 0.000*** 0.016**
H3 0.004*** 0.023** 0.285 0.017** 0.003*** 0.000*** 0.026**
H4 0.012** 0.048** 0.046** 0.034** 0.006*** 0.001*** 0.032**
This table reports the p-value of the specified test with around 200 observations. *, ** and *** imply significance at 10%, 5% and 1% level,
respectively.
null of no predictive accuracy can be rejected. For suggests that where predictive accuracy was
three and four quarters ahead GDP predictions, the found, forecasts are no more profitable than
null of no predictive accuracy cannot be rejected. a model based on serial dependence. In the appli-
This implies that the average of the forecasters in the cation to the SPF real GDP forecasts, it was shown
SPF cannot accurately predict the direction of GDP that forecasts beat the benchmark up to two quar-
beyond two quarters ahead and has limited value. ters ahead but not beyond for all tests. This differs
When significant, all tests are significant at the 5% from CPI inflation prediction, where the predictive
level and most are significant at the 1% level. There accuracy was found at all horizons.
are two things to highlight in the CPI table. Firstly,
the PT2009 test fails to reject the null of no predic-
Acknowledgements
tive accuracy in two cases and is thus a bit of an
outlier (it was also an outlier for Spain in Table 5). We would like to thank Dorine Boumans, Leo Boumans,
Second, the AG20052 test is clearly less significant M. Hashem Pesaran, Stefan Sauer, Melissa Verin and the
than the AG2005 test. This suggests that it is not the participants of the international symposium of forecasting
2022 and the ITISE 2023 conference for their valuable com-
extreme values driving the results but rather the
ments and support.
smaller to moderate values.
Disclosure statement
VII. Conclusion
No potential conflict of interest was reported by the author(s).
This article summarized existing tests for predic-
tive accuracy of directional forecasts and intro-
duced several new tests. These tests are aimed at Funding
squared loss functions and predictive accuracy in
The author(s) reported there is no funding associated with the
the presence of serial dependence. Compared with
work featured in this article.
existing specialized tests, the simulations show that
the new tests are less oversized in small samples
while maintaining similar power to existing tests. ORCID
With the corrected contingency table, we are able
Constantin Rudolf Salomo Bürgi http://orcid.org/0000-
to show the distribution of the outcomes once serial
0003-0323-4286
dependence has been taken into account. Future
research might be able to find new applications for
these contingency tables. One application already References
highlighted above could be the use for independence
Altavilla, C., and P. De Grauwe. 2010. “Forecasting and
testing of higher dimensional categorical data in
Combining Competing Models of Exchange Rate
presence of serial dependence. This could be parti- Determination.” Applied Economics 42 (27): 3455–3480.
cularly important for repeated survey data. https://doi.org/10.1080/00036840802112505 .
The application to EUR/USD exchange rate Anatolyev, S., and A. Gerko. 2005. “A Trading Approach to
Testing for Predictability.” Journal of Business & Economic
forecasts has reconfirmed the difficulty in predict-
Statistics 23 (4): 455–461. https://doi.org/10.1198/
ing exchange rates, while some forecasters are able
073500104000000640 .
to make profitable predictions 6 months ahead.
Armstrong, J. S. 2001. “Evaluating Forecasting Methods.”
Comparing the performance of the various tests Principles of Forecasting: International Series in Operations

7918 C. R. S. BÜRGI
Research & Management Science, edited by J. S. Armstrong, Gail, M. H., J. H. Lubin, and L. V. Rubinstein. 1981.
Vol. 30, 443–472. Boston, MA: Springer. https://doi.org/10. “Likelihood Calculations for Matched Case-Control
1007/978-0-306-47630-3_20 . Studies and Survival Studies with Tied Death Times.”
Baghestani, H., and B. M. AbuAl-Foul. 2020. “Oil Prices and Biometrika 68 (3): 703–707. https://doi.org/10.1093/bio
experts’ Forecasts of Seven Exchange Rates.” Applied met/68.3.703 .
Economics 52 (55): 6045–6056. https://doi.org/10.1080/ Giacomini, R., and H. White. 2006. “Tests of Conditional
00036846.2020.1782338 . Predictive Ability.” Econometrica 74 (6): 1545–1578.
Blaskowitz, O., and H. Herwartz. 2014. “Testing the Value of https://doi.org/10.1111/j.1468-0262.2006.00718.x .
Directional Forecasts in the Presence of Serial Correlation.” Harvey, D., S. Leybourne, and P. Newbold. 1997. “Testing the
International Journal of Forecasting 30 (1): 30–42. https:// Equality of Prediction Mean Squared Errors.” International
doi.org/10.1016/j.ijforecast.2013.06.001 . Journal of Forecasting 13 (2): 281–291. https://doi.org/10.
Boumans, D., and J. Garnitz. 2017. “Ifo World Economic 1016/S0169-2070(96)00719-4 .
Survey Database–An International Economic Expert Henriksson, R. D., and R. C. Merton. 1981. “On Market
Survey.” Jahrbücher für Nationalökonomie und Statistik Timing and Investment Performance. Ii. Statistical
237 (1): 71–80. https://doi.org/10.1515/jbnst-2015-1028 . Procedures for Evaluating Forecasting Skills.” The
Breitung, J., and M. Knüppel. 2021. “How Far Can We Journal of Business 54 (4): 513–533. https://doi.org/10.
Forecast? Statistical Tests of the Predictive Content.” 1086/296144 .
Journal of Applied Econometrics 36 (4): 369–392. https:// Isiklar, G., and K. Lahiri. 2007. “How Far Ahead Can We
doi.org/10.1002/jae.2817 . Forecast? Evidence from Cross-Country Surveys.”
Bürgi, C., and T. M. Sinclair. 2021. “What Does Forecaster International Journal of Forecasting 23 (2): 167–187.
Disagreement Tell Us About the State of the Economy?” https://doi.org/10.1016/j.ijforecast.2007.01.003 .
Applied Economics Letters 28 (1): 49–53. https://doi.org/10. Logan, J. A. 1983. “A Multivariate Model for Mobility Tables.”
1080/13504851.2020.1730751 . The American Journal of Sociology 89 (2): 324–349. https://
Cheung, Y.-W., M. D. Chinn, and A. G. Pascual. 2005. doi.org/10.1086/227868 .
“Empirical Exchange Rate Models of the Nineties: Are Mantel, N., and W. Haenszel. 1959. “Statistical Aspects of
Any Fit to Survive?” Journal of International Money & the Analysis of Data from Retrospective Studies of
Finance 24 (7): 1150–1175. https://doi.org/10.1016/j.jimon Disease.” Journal of the National Cancer Institute
fin.2005.08.002 . 22 (4): 719–748.
Cochran, W. G. 1954. “Some Methods for Strengthening the McCloskey, D. N., and S. Ziliak. 2010. The Cult of
Common χ 2 Tests.” Biometrics Bulletin 10 (4): 417–451. Statistical Significance: How the Standard Error Costs
https://doi.org/10.2307/3001616 . Us Jobs, Justice, and Lives. Ann Arbor: University of
Costantini, M., J. C. Cuaresma, and J. Hlouskova. 2016. Michigan Press.
“Forecasting Errors, Directional Accuracy and Meese, R. A., and K. Rogoff. 1983. “Empirical Exchange Rate
Profitability of Currency Trading: The Case of Eur/Usd Models of the Seventies: Do They Fit Out of Sample?”
Exchange Rate.” Journal of Forecasting 35 (7): 652–668. Journal of International Economics 14 (1–2): 3–24. https://
https://doi.org/10.1002/for.2398 . doi.org/10.1016/0022-1996(83)90017-X .
Cowles, A., 3rd, and H. E. Jones. 1937. “Some a Posteriori Mehrotra, D. V., I. S. Chan, and R. L. Berger. 2003.
Probabilities in Stock Market Action.” Econometrica 5 (3): “A Cautionary Note on Exact Unconditional Inference for
280–294. https://doi.org/10.2307/1905515 . a Difference Between Two Independent Binomial
Degiannakis, S., and G. Filis. 2022. “Oil Price Volatility Proportions.” Biometrics Bulletin 59 (2): 441–450. https://
Forecasts: What Do Investors Need to Know?” Journal of doi.org/10.1111/1541-0420.00051 .
International Money & Finance 123:102594. https://doi. Merton, R. C. 1981. “On Market Timing and Investment
org/10.1016/j.jimonfin.2021.102594 . Performance. I. an Equilibrium Theory of Value for
Delis, P., S. Degiannakis, and K. Giannopoulos. 2023. “What Market Forecasts.” The Journal of Business 54 (3):
Should Be Taken into Consideration When Forecasting Oil 363–406. https://doi.org/10.1086/296137 .
Implied Volatility Index?” The Energy Journal 44 (5): Mittal, Y. 1991. “Homogeneity of Subpopulations and simp-
231–250. https://doi.org/10.5547/01956574.44.4.pdel . son’s Paradox.” Journal of the American Statistical
Deming, W. E., and F. F. Stephan. 1940. “On a Least Squares Association 86 (413): 167–172. https://doi.org/10.1080/
Adjustment of a Sampled Frequency Table When the 01621459.1991.10475016 .
Expected Marginal Totals are Known.” Annals of Pesaran, M. H., and A. Timmermann. 1992. “A Simple
Mathematical Statistics 11 (4): 427–444. https://doi.org/10. Nonparametric Test of Predictive Performance.” Journal
1214/aoms/1177731829 . of Business & Economic Statistics 10 (4): 461–465. https://
Diebold, F., and R. Mariano. 1995. “Comparing Predictive doi.org/10.1080/07350015.1992.10509922 .
Accuracy.” Journal of Business & Economic Statistics Pesaran, M. H., and A. Timmermann. 2009. “Testing
13 (3): 253–263. https://doi.org/10.1080/07350015.1995. Dependence Among Serially Correlated Multicategory
10524599 . Variables.” Journal of the American Statistical

APPLIED ECONOMICS 7919
Association 104 (485): 325–337. https://doi.org/10.1198/ Estimated from Survey Data.” Annals of Statistics 12 (1):
jasa.2009.0113 . 46–60. https://doi.org/10.1214/aos/1176346391 .
Proaño, C. R., and T. Theobald. 2014. “Predicting Tsuchiya, Y. 2014. “A Directional Evaluation of Corporate
Recessions with a Composite Real-Time Dynamic executives’ Exchange Rate Forecasts.” Applied Economics
Probit Model.” International Journal of Forecasting 46 (1): 95–101. https://doi.org/10.1080/00036846.2013.
30 (4): 898–917. https://doi.org/10.1016/j.ijforecast. 831173 .
2014.02.007 . Wasserstein, R. L., and N. A. Lazar 2016. “The Asa Statement
Rao, J. N., and A. J. Scott. 1984. “On Chi-Squared Tests for on P-Values: Context, Process, and Purpose.” American
Multiway Contingency Tables with Cell Proportions Statistician 70 (2): 129–133.

7920 C. R. S. BÜRGI
| Appendix The PT2009 test statistics |     |     |     |     |     |     |
| ----------------------------------- | --- | --- | --- | --- | --- | --- |
For the Pesaran and Timmermann (2009) test, the test statistic with two categories is
|     |     | PT2009¼ðT(cid:0) |     | 2ÞS(cid:0) 1S S(cid:0) | 1S !χ2 | (9)  |
| --- | --- | ---------------- | --- | ---------------------- | ------ | ---- |
|     |     |                  |     | xx xy yy               | yx ð1Þ |      |
where
|                |              | S ¼X0MX; | S ¼X0MY;     | S ¼Y0MX;      | S ¼Y0MY | (10)  |
| -------------- | ------------ | -------- | ------------ | ------------- | ------- | ----- |
|                |              | xx       | xy           | yx            | yy      |       |
|                |              | Þ0;Y     |              | Þ0and         |         |       |
| where, and X¼X | ;...;X;...;X | ¼Y       | ;...;Y;...;Y |               |         |       |
|                | 1 t          | T        | 1 t          | T             |         |       |
|                |              |          |              | WðW0WÞ(cid:0) | 1W0     |       |
|                |              |          | M¼I          | T (cid:0)     |         | (11)  |
where I is a T-dimensional identity matrix and
T
|     |     | W   | ¼ð1;Y(cid:0) | ;...;Y(cid:0) ;X(cid:0) | ;...;X(cid:0) Þ | (12)  |
| --- | --- | --- | ------------ | ----------------------- | --------------- | ----- |
|     |     |     |              | 1 m 1                   | m               |       |
and 1 is vectors of T ones, Y(cid:0) 1  is the first lag of Y and X(cid:0) 1  is the first lag of X. m should be picked according to the serial
dependence of the data generating process (and T). In the article, m = 1.