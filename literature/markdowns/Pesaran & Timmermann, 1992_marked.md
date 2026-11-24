---
conversion_metadata:
  converted_at: "2026-11-18T13:48:22Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Pesaran & Timmermann, 1992.pdf"
  source_pdf_sha256: "024870a508b1e978d91354b15b46c80dd2d155615484a999a18aaea8f7b85660"
  page_count: 6
  markdown_char_count: 60586
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

This article was downloaded by: [Purdue University]
On: 30 September 2013, At: 11:02
Publisher: Taylor & Francis
Informa Ltd Registered in England and Wales Registered Number: 1072954 Registered office: Mortimer House,
37-41 Mortimer Street, London W1T 3JH, UK

Journal of Business & Economic Statistics
Publication details, including instructions for authors and subscription information:
http://www.tandfonline.com/loi/ubes20

A Simple Nonparametric Test of Predictive Performance
M. Hashem Pesaran a b & Allan Timmermann c
a Faculty of Economics and Politics, University of Cambridge, Cambridge, CB3 9DD, United
Kingdom
b Department of Economics, University of California, Los Angeles, CA, 90024-1477
c Economics Department, Birkbeck College, London, WCIE 7HX, United Kingdom

To cite this article: M. Hashem Pesaran & Allan Timmermann (1992) A Simple Nonparametric Test of Predictive Performance,
Journal of Business & Economic Statistics, 10:4, 461-465

To link to this article:  http://dx.doi.org/10.1080/07350015.1992.10509922

PLEASE SCROLL DOWN FOR ARTICLE

Taylor & Francis makes every effort to ensure the accuracy of all the information (the “Content”) contained in the
publications on our platform. However, Taylor & Francis, our agents, and our licensors make no representations
or warranties whatsoever as to the accuracy, completeness, or suitability for any purpose of the Content. Any
opinions and views expressed in this publication are the opinions and views of the authors, and are not the
views of or endorsed by Taylor & Francis. The accuracy of the Content should not be relied upon and should be
independently verified with primary sources of information. Taylor and Francis shall not be liable for any losses,
actions, claims, proceedings, demands, costs, expenses, damages, and other liabilities whatsoever or howsoever
caused arising directly or indirectly in connection with, in relation to or arising out of the use of the Content.

This article may be used for research, teaching, and private study purposes. Any substantial or systematic
reproduction, redistribution, reselling, loan, sub-licensing, systematic supply, or distribution in any
form to anyone is expressly forbidden. Terms & Conditions of access and use can be found at http://
www.tandfonline.com/page/terms-and-conditions

---

<!-- PAGE 2 -->

0 1992 American  Stat~stical Assoc~ation

Journal  of  Business &  Econorn~c Statistics, October  1992, Vol.  10, NO. 4

A  Simp e Nonparametric Test of 
Predictive Performance

M. Hashem Pesaran

Faculty of  Economics and Politics, University of  Cambridge, Cambridge C83 9D0, United Kingdom, and 
Department of  Economics, University of  California, Los Angeles, CA  90024-1 477

Allan Timmermann

Economics Department, Birkbeck College, London WClE 7HX,  United Kingdom

This article develops a distribution-free procedure for 
testing  the accuracy of  forecasts when the focus of  the 
analysis  is on the correct  prediction  of  the direction  of 
change  in  the  variable  under  consideration.  The  pro- 
posed  test is of  particular  interest in situations in wnich 
the  underlying  probability  distribution  of  forecasts  is 
difficult to derive analytically  as in  large  nonlinear dy- 
namic macroeconometric models or when the forecasts 
are made available only in the form of  qualitative data 
as in  most  surveys on expectations.  [Notable examples 
of these types of  expectations surveys include the trend 
surveys carried out by the IFO-Institute of Munich, the 
Institut  National  de la  Statistique et des Etudes Econ- 
omiques (INSEE) in France, and the Confederation of 
British Industries (CBI). See, for example, Pesaran (1987, 
chap. 8).] The plan  of  the article is  as follows:  Section 
1  introduces  the  test  statistic  in  the  2  x  2  case  and 
derives  its distribution  under fairly  general  conditions. 
Section 2 generalizes the test to the m  x  m case. Section 
3 provides  two applications of  the  test,  a dichotomous 
version of the test to the CBI's Industrial Trends surveys 
of  price  changes and businessmen's  expectations of  these 
changes in the manufacturing sector and a trichotomous 
version  of  the  test  to  the  demand  data  from  business 
surveys of French manufacturing industry conducted by 
INSEE.

1.  THE TEST  IN THE 2  x  2 CASE

Let x,  = ~ ( y ,

I  0 , -  ,) be the predictor  of y, formed with 
respect to the information available at time t  - 1, a , - ,  , 
and  suppose  that  there  are tr  observations  on  (y,, x,). 
The predictive-failure test that we propose here is based 
o n  the proportion  o f  times that the direction of  change 
in y, is correctly predicted in  the sample. The test does 
not require quantitative information on y and uses only 
information  on  the  signs  of  y,  and x,.  Furthermore,  it 
is valued for a wide class of  underlying  probability dis- 
tributions  and  only  requires  that  the  probability  of 
changes in  the direction  of y, (and x,) is  time-invariant 
and does not take the extreme values of  0 and  1. [This 
requirement is  clearly  satisfied  if  the joint  distribution 
of  ( y , ,  x,)  is continuous and stationary. The stationarity

assumption, however, is  not  a  necessary  condition  for 
the test to be valid. For example, the test is applicable 
to nonstationary  distributions  as  long  as y,  and x,  are 
symmetrically  distributed  around 0.1

Consider first the relatively  simple case in which the 
focus of  interest is on the correct prediction of the signs 
of y, and x,.  Introduce the indicator  variables

and

=  0

otherwise,

= 0  otherwise,

2, =  1

if  y,x, > 0

=  0  otherwise.

Let P,  = Pr(y, > 0)  and Px  = Pr(x, > O),  and denote 
by  P the proportion  of  times that the sign of  y,  is pre- 
dicted correctly; then F  = n-I  C;=, 2, = 7. Through- 
out we assume that 1 > P, and Px > 0. (This assumption 
is  likely  to be  satisfied when y, and x, refer to changes 
in  economic variables.)  O n  the assumption that y, and 
x,  are independently distributed  (i.e., x,  has no power 
in  predicting  y,),  n~  has  a  binomial  distribution  with 
mean  nP,,  where 
P ,   =  Pr(Z,  =  1)  =  Pr(y,x,  > 0)

= P,Pr  +  ( 1   - P,)(1  - P.,).

(1) 
In the case in which P,  and Px are known, the predictive- 
failure  test  can  be  based  on the standardized binomial 
variate

which is  asymptotically  distributed as N(0, 1). (An ex- 
ample of  known P ,  and P ,  arises when it is known that

---

<!-- PAGE 3 -->

462

Journal  of  Business  &  Economic Statistics. October  1992

y, and x, are distributed symmetrically around 0, in which 
case P,  =  P,  = +.)

When the probabilities  Pv and P, are not  known, the 
test can be based on S,,  = P  - P:, , which is a Hausman 
(1978) type statistic, and compares P with the estimator 
of  its  expectations obtained  under  the  null-namely, 
P,.  Using (I), we  have P,  = P,P.~ + (1  - P,)(l  - t), 
and on the null  hypothesis that y, and x, are' independ- 
ently distributed, P, and P,, are efficiently estimated by 
and Px = 2?=, X,/n  = X. In this 
P,  = C:=,  Y,/n  = 
case, S,  does not have a binomial distribution. We have 
s,  = (Z - P,)  +  (1  - 2P,)(;I:  - P,)

where it is easily seen that nU2(Z - P:,) a N(0, P,(1  - 
P,)),  n112(X - P,)  3  N(0, P,(1  - P,)),  nlf2(Y - P,)  a; 
N(0, P,(1  - P,)),  and plim  (X - P,)  = plim  (  - P,) 
= 0. Hence using these results in  (2) yields

where  Vs  denotes  the  asymptotic  variance  of  f i S , .  
To  derive  V,,  we  first  note  that  since  P,  is  based  on 
efficient estimators of  P,  and P,,  it is itself  an efficient 
estimator of  P, .  [Asymptotically,  the  minimum  value 
of  var(fiP,), 
say  V,,  is  given  by  the  Cramer-Rao 
lower  bound,

where  8'  =  (P,,  P,),  I,  =  E[(-n-I)  a2e(8)/a0aO'] is 
the  information  matrix,  and  ((8)  is  the  log-likelihood 
function: n-'4(0)  = ?log  P,  + (1  - Y) log(1 - P,)  + 
2 log P,  + (1  - X) log(1  - P,).  It is now easily seen 
that under the null hypothesis  V,  = (2Py - 1)2P.,(1 - 
P,)  + (2P,  - 1)2P,(1  - P,).]  Therefore, using a result 
due to Hausman  (1978),  we  have  n-'VS  = var(S,)  = 
v a r ( ~ )  - var(P,),  where var(P)  = n-'P,(1  - P,!. 
To 
obtain the expression  for v a r ( ~ , ) ,  we  first  write  P,  as 
P,  = 2YX - Y  - X +  1, or

In the general case, a nonparametric test of predictive 
performance  of  x, can  be  based  on  the  standardized 
statistic

where var(p)  = n-'p,(l  - 8,)  and var(p,)  = n - ' ( 2 ~ ,  
- 1):~*(1  - P,)  +  n-l(2Px  - I ) ~ P , ( ~  - P,)  + 
4n-2P,P,(1  - P J ( ~  - P,).  The  last  term  in  the  ex- 
pression  for v a r ( ~ , )  is  asymptotically  negligible.  This 
test  that compares the signs of y, and x, should not  be 
confused with the familiar sign test, which is often used 
to test the hypothesis  that y, and x, have the same dis- 
tribution functions. The sign test proper is based on the 
proportion  of  times that  the sign of  y,  - x, changes in 
the sample. [For a more detailed discussion of  the sign 
test,  see, for example, Bickel  and  Doksum  (1977, sec. 
9.21.1

The s,  test  can  be  readily  extended  to  situations  in 
which the information on y, and x, are categorized into 
more than two classes. Suppose that in the general case 
there  are m  categories  into which  the realizations  of  y 
and x may  fall,  and  let  nij denote  the  number  of  ob- 
servations in  the  Y,  x  X,  category  cross-tabulated  in 
the  form  of  an  m  x  m  contingency  table.  Moreover, 
let n,  and nOi represent  the ith row and the jth  column 
totals. The S, statistic for this general formulation may 
now  be  written  as

rn

i =  1

s,  = P  - P* = C (pli - fioPoi), 
where  PI, =  n,,in,  Pi, =  n,ln,  Po,  = n,/n,  and  n  is 
the  total  number  of  observations. As  before,  ti  =  C 
pIi measures the proportion  of  times that the direc- 
tion  of  change  in  y, (say,  +, = ,   - )   is  correctly  pre- 
dicted,  and  p,  =  Cy!'=, P,,P,~.  The  implicit  null  hy- 
pothesis  underlying  (7)  is given  by

(7)

- -

But  under  the  null  hypothesis, cov(Y, X) =  0,  cov(FY, 
X) =  E(Y)  var(X),  cov(XY,  Y)  =  E(X)  var(F), 
var(Tx>  = E ( ? ~ E ( X ~ )  - [E(Y)E(X)]~, ~ ( 7 )  = P,, 
E(%  =  P,,  var(Y)  = n-lPY(1 - P,),  and  v a r ( 3   = 
n-lP,r(l  - P,).  Using these results in  (4) yields 
n-l  var(P,)  =  (2P,  - 1)2Px(1 - P,)

which  asymptotically  achieves the  Gramer-Rao  lower 
bound  given  previously.

and  in  general  is  far  less  restrictive  than  the  null  hy- 
pothesis of  independence, H,:  Pij = PioP,,  for all (i, j). 
It  is  easily  seen  that  in  the  2  x  2 case  the predictive 
failure  hypothesis,  H z ,  and  the  independence  hypoth- 
esis, No, coincide.  [The equivalence  of  Hz  and  H,  for 
m  =  2  follows  simply  from  the  fact  that  in  this  case 
both hypotheses imply the same single restriction, P,,P,  = 
P,,P,,. 
testing  predictive  per- 
formance  there  is  no merit  in  focusing  on a particular 
cell in  the 2  x  2 contingency table.  This is because  in 
this case the test of  predictive  performance has  only  1 
df  when the row and column frequencies are unknown. 
It  is  important  to  note  that  this  test  differs from  that 
derived by  Henriksson and Merton  (1981) and Merton 
(1981) which assumes known  row and column frequen-

For  the  purpose  of

---

<!-- PAGE 4 -->

Pesaran and Tirnmermann: A  Nonpararnetric Test of  Predictive  Performance

463

cies.  For a  discussion  of  the relative  merits of  the two 
testing  procedures,  see  Pesaran  and  Timmermann 
j1992).J  It  also  follows  that  the  predictive  failure  test 
proposed  in  this  article  and  the  familiar  ,$  goodness- 
of-fit  test  based on contingency tables,

For  example, in  the 2  x  2  case we  have

are asymptotically  equivalent  for the  2  X  2  case.  [ A  
direct proof of this proposition can be obtained from the 
authors on request, one in which  it is shown that under 
the null  hypothesis  the  difference  between  s:  and  the 
goodness-of-fit  statistics  in  finite  samples  lies  in  the 
presence  of 
term 
4n-'P,P,(l  - Py)(l - P,)  in (5), which does not enter 
the ,yYstatistic.]

the  asymptotically  negligible

In  general,  however,  the  predictive  failure  and  the 
x2 tests  are  not  equivalent  and  can  lead  to  different 
conclusions even in large samples. For m  > 2, the inde- 
pendence hypothesis, H,,  implies H,*, but not vice versa, 
and the ,y2 test in general will be rather conservative as 
a  test of  predictive performance. A formal comparison 
of  the local power functions of  the S,  and the X 2  tests 
is given in the Appendix. (Apart from H, and HZ, there 
are also other hypotheses  of  interest that  focus on the 
diagonal  elements  of  the  contingency  table  either  in- 
dividually  o r  jointly .)

T o  derive the asymptotic distribution of S,,  let P'  = 
(Pll,  p12,  . . .  , PIm; p 2 1 >  P22,  . . . ; f',,,l,  Pm2, . . .  , 
Pmm) and, using familiar results on the maximum like- 
lihood ML estimator of  P,,'s,  note  that

where @ is the ML estimator of P ,  P,  is its "true"  value, 
and 1V,  is  an  m2 x  rn2 diagonal  matrix  with  P,  as its 
diagonal elements. For example, in the 2  x  2 case,

Since S,  is  a well-defined function of  P, say f ( ~ )  = 
CE"=,pii - Pi, P,,),  it is easily seen that under ff,*fiL5', 
5  N(0,  V,).  where

and

- -  - PI"  - Po,  for i  # j.

In the general case, the test  of  predictive  performance 
can  be  based  on  the  standardized  statistic  s,  = 
f i ~ ;

lI2S, g  N(0,  I ) ,  where

This test statistic is relatively  easy to compute and is 
particularly  appropriate  when the focus of  the analysis 
is on predicting the overall changes in a variable rather 
than  on  the  general  hypothesis  of  statistical  indepen- 
dence.

3.  TWO APPLlCATlONS 
Here  we  initially  provide  an  application  of  the  test 
to  the  CBI  Industrial  Trends  Surveys.  These  surveys 
cover a significant proportion of the firms in the British 
manufacturing sector and ask each firm about past  and 
expected trends in a number of variables, including their 
average selling prices. The survey results are in the form 
of qualitative responses reporting whether firms expect 
their  prices  to  "go  up,"  "stay  the  same,"  or  to  "go 
down."  Each  firm  is  also  asked  about  past  trends  in 
prices  again in the form of  "up,''  "same,"  and "down" 
categories.  The  test  developed  in  this  artic!e  can  be 
applied either directly to the responses at the firm level, 
or  alternatively  it  could  be  applied  to  the  "average" 
responses  of  firms  over time.  (Unfortunately,  the sur- 
vey  results  published  by  the  CBI  are  in  the  form  of 
average  responses  and  do  not  give  data  on individual 
firms.  But  see  what  follows for  an  application  of  the 
test  to individual responses  from  the INSEE surveys.) 
Different  methods  of  averaging  across  individual  re- 
sponses  were  discussed  in  the  literature  by  Anderson 
(1952),  Theil  (1952),  Carlson  and  Parkin  (1975),  Pe- 
saran (1984), and others. (A review of these procedures 
can  be  found  in  Pesaran  [1987,  chap.  81.)  A  popular 
measure  is  the  balance  statistic,  defined  as  the  differ- 
ence between the percentage of respondents who report 
(or expect)  a  price  increase  and the percentage  of  re- 
spondents who report (or expect) a price decrease. Let 
,_,R:  be the proportion  of  firms  (appropriately weighted 
to account for their size differences) that at time f  - 1 
expect  their  prices  to rise  over  the  period  t  - 1 to  t ,  
and ,-,Ff  be the proportion  of  firms that expect prices 
to  fall.  Moreover,  denote  the  past  actual  trends  cor- 
by  F,. The balance 
responding to 
statistics ,-,B:  = ,-,R:  - 
and B,  = R,  - F, may 
now  be  used  to  measure  the  expected  and  the  actual 
rate of  price changes. The accuracy of  the balance sta- 
tistics  as  quantitative  measures  of  "average"  price 
changes,  however,  depends  o n   the  underlying  distri- 
bution of price changes across firms. (See Pesaran 1987, 
ex.  3.1; Theil  1952). The  application  of  the  nonpara-

by  R, and

---

<!-- PAGE 5 -->

464

Journal  of  Buslness  &  Economic  Statistics, October  1992

Table  7. Contingency Table for Actual  Versus Expected  Changes 
in  Demand (INSEE, January  1985)

Table 2.  Summary  Statistics for  the 3  x  3  Case (demand 
expectations,  INSEE Surveys)

DIDe

t

- -

-

metric  test  developed  in  Section  1  allows  one  to  test 
the  performance  of  x,  =  ,- ,3: - 3, _, as  a  predictor 
of y,  = B,  - B,-,  without  having  to make  any distri- 
butional  assumptions  about  the  processes  generating 
price  changes across firms.

Using  the  CBI Industrial  Trends Surveys of  Pesaran 
(1987, table A. I), we obtain the following estimates for 
the period  1959(1)-1985(4):

P,  =  ,5579,  P,  =  ,7474, 
P ,   =  .5256, V ( P )  =  ,00263,  $'(PA)

=  ,7684,

=  .00068.

Substituting these estimates in (6) now yields s,,  = 5.44, 
which is well above the 95%  critical value of  a standard 
normal variate  and strongly rejects the hypothesis that 
x, and y, are independently distributed. There is a clear 
evidence of  predictive  power in  survey expectations for 
the actual movement of  price  changes.

The  square  of  the s,,  statistic  in  this  case  is  directly 
comparable  with  the  x ~ o o d n e s s - o f - f i t  statistic  given 
in (8). The value of  this latter statistic turned  out to be 
29.3, which  is only marginally  different  from the value 
of  s:  = 29.6. (Recall that in  the 2  x  2 case, the s,  and 
the x2 tests  are asymptotically equivalent.)

O u r  second  application  relates  to  survey  responses 
at  the  level  of  individual  firms  and  applies  the s,  test 
to the realizations (D) and expectations (De) of changes 
in  demand  classified  into  the  three  categories-"in- 
crease"  (+), "stay  the same"  (=), and "decrease"  ( -). 
The source of  the data is INSEE, and they were kindly 
provided to us by Marc Ivaldi. The number and identity 
of  participating firms varies over  time,  and  the survey 
is  based  on  periodic  random  replacement.  (See  Ivaldi 
[1991] for  a more detailed  description  of  the data.)

Table  1 shows  the  observed  frequencies  of  actual 
changes in  demand versus the  expected changes in  de- 
mand  for  January  1985. We  also  considered  the  data 
for March, June, and October  1985 to see whether the 
test outcome is sensitive to seasonal effects. The results 
are summarized  in  Table  2,  and  give  both  the  s,  and 
the x 2  statistics.  For  ease  of  comparison,  we  give  the 
square  of  the s,,  statistic with  the  relevant  5 %  critical 
values in parentheses.  Both  tests clearly  reject the hy- 
pothesis  that there are no predictable relationships  be- 
tween  expected  and  actual  changes  in  demand.  In  a 
way,  as far as the  illustration  of  the differences  of  the 
two tests is concerned  the present  application  is  rather 
unfortunate.  We  would  have  preferred  an  application 
with  a  less clear-cut  outcome, but  we  believe  that  the 
present  application  still  adequately highlights  the main

Date

January  1985

March  1985

June  1985

October  1985

Predictive-failure 
statistic  (s$ 
(X ?)

Goodness-of-fit 
statistic 
(X 3

285.6

(3.84)

194.6

(3.84)

182.8

(3.84)

175.6

(3.84)

41 0.7

(9.49)

254.1

(9.49)

276.1

(9.49)

294.5

(9.49)

differences that exist between the proposed test and the 
goodness-of-fit  test.  T h e  two  tests  focus  on  different 
aspects  of  the  relationships  between  realized  and  ex- 
pected  changes  in  demand  and  can  in  principle  result 
in  different  conclusions.

Finally, it is perhaps worth  emphasizing that the test 
statistics in thepreceding  two applications measure the 
degree  of  association  between  realized  and  expected 
changes in prices and demand and d o  not provide a test 
for  the  rationality  of  expectations.  [For  direct  tests  of 
rational  expectations hypothesis  applied to the French 
Survey data.  see, for example, Gourieroux and Pradel 
(1986) and Ivaldi (1991).] It is possible to imagine cases 
in  which  the rational-expectations  hypothesis  is not re- 
jected, and yet expectations have little predictive power 
(e.g.  stock-market  returns  under  the  efficient-market 
hypothesis).  Similarly,  examples  may  occur  in  which 
there is evidence of  substantial predictive  power in the 
expectations,  although  the  rational-expectations  hy- 
pothesis is rejected. This case arises, for example, when 
the  information  used  to  produce  the  forecasts  is  not 
exploited  optimally.

ACKNOWLEDGMENTS

Helpful comments from Nick  Kiefer, Richard Smith, 
and an anonymous referee of  the journal  are gratefully 
acknowledged.

.

APPENDBX:  ASVMPTOBlC  LOCAL POWER OF 
TESTS FOR HIERARCHICAL HYPOTHESES

Consider the  two  hypotheses  H,:  f ( 8 )   =  0 and H:: 
h(f(8))  =  0,  where  8  is  a  k  x  1 vector  of  unknown 
parameters,  f ( . )   and  h(.)  are  vector  functions  of  di- 
mensions s  and r such that k  > s  2 r  > 0 ,  and h(0) = 
0. Assume also that  the matrix  derivatives df  (0)IaO and 
dhldf  are well  defined and have  full  ranks.

T h e  hypotheses H ,  and H z   have a hierarchical struc- 
ture in the sense that H, implies H,* but not the reverse. 
(Clearly, it is possible to extend the structure to include 
further  hypotheses  and  branches.)  The  independence 
hypothesis  and  the  predictive-failure  hypothesis  dis- 
cussed in  Section 2 are examples of  such  a hierarchical 
structure. In this appendix, we compare the local power 
functions of  the  Wald  tests  of  H, and Hz  and  in  par-

---

<!-- PAGE 6 -->

Pesaran  and Timmermann: A  Nonpararnetric  Test of  Predictive  Performance

465

ticular  examine  the  problem  of choosing  between  the 
two tests when the hypothesis of  interest is H,*. (In the 
case in which H ,  is the hypothesis of interest, the choice 
problem  does not  arise, and a  test  of  H:  will not yield 
the correct size as far as testing H,  is concerned.)

Let  6,  be  the M L  estimator  of  8 based  on n obser- 
vations,  and suppose that &(in - 8,)  has an asymp- 
totic  normal  distribution  with  mean  O  and  the nonsin- 
gular  variance-covariance  matrix  V(0,).  The  Wald 
statistic for tests of  H ,   and Hz  are then  given  by

and

where  0,  is the true value  of  0 ,  and

are s x  k  and r  x  s matrices  of  derivatives  evaluated 
at 8,.

Consider now  the local  alternatives

where S is a fixed vector of constants such that n-'(6'6) 
has  a  finite  limit.  It  is  well  known  that  under  local 
alternatives,  HI,,  the  asymptotic  distributions  of  the 
Wald statistic W ,  and W,* tend to noncentral chi-squared 
variates  with s and r degrees of  freedom, respectively. 
The  noncentrality  parameters  corresponding  to  these 
distributions  are given  by 
w = plim  (W, /  H,,)

and  w *  =  piim  (W," /  H,,),

(A.4)

n-m

n-=

respectively. T o  derive these noncentrality parameters, 
we  first  consider  the  first-order  expansions f(0,,)  = 
f  (0,)  +  F ( H , ) ( ~ ,  - @,IA +  oP(n-9  and  h ( f  (4)) = 
h(f(0,))  +  H(8,)F(0,)(8,  - 0,)  +  o,(n-'),  where 
F(8,)  =  afld8 and H(0,)  = dhidf  evaluated  at  8  =  8,. 
Note also that f (0,)  = 0 and hence h ( f  (8,))  = 0. There- 
fore, using  ( A . 4 )  under local  alternatives, we have

w  = GIF'(FVF')-IF6

and

,,,L  - GIF'H'(HFVF'H')-'HF6,

where for ease of exposition the explicit dependence of 
F, H, and  V on  0,  is  suppressed.

T o  compare the noncentrality parameters  of  the two

tests,  let  77  =  F6  and A  =  FVF', and write

where q*  = A -Ij2q and X  = A li2H'. Hence, in general, 
the ,y2 test of H ,  based on W,, has a larger noncentrality 
parameter than that of the test based on W,*, but it does 
not  follow  from  this  that  the  W ,  test  is  preferable  to 
the W,* test. This is because  the degrees of  freedom of 
the  W ,  are  generally  larger  than  that  of  the  W,* test. 
A s   shown,  for  example,  by  Das  Gupta  and  Perlman 
(1974),  the  asymptotic  power  of  the  ,y2 test  is  strictly 
decreasing in its degrees of  freedom and  increasing  in 
its noncentrality parameter. It is, therefore, not possible 
to rank the Wn and W,* tests on the basis of  their local 
power  functions when the  aim is  to test  H,".

REFERENCES

Anderson,  0 .  (1952),  "The  Business  Test  of  the  IFO-Institute  for 
Economic  Research, Munich.  and  its Theoretical  hlodel,"  Revue 
de  1'Institut International  de  Statisrique,  20,  1-17.

Bickel,  P.  J . ,   and  Doksum,  K.  A.  (1977),  Mathematical  Statistics: 
Basic  Ideas  and  Selected  Topics, Oakland, CA: Holden-Day. 
Carlson,  J.  A.,  and  Parkin,  M.  (1975),  "Inflation  Expectations."

Economics, 43,  123-138.

Das  Gupta,  S., and  Perlman,  M.  D .   (19741,  "Power  of  the  Non- 
central  F-Test:  Effect  of  Additional  Variates  on  Hotelling's  T2- 
Test," Jourrzal of the Anzerican S~arisrical Association, 69, 174-  180. 
Gourieroux, C., and Pradel, J.  (1986), "Direct  Tests of  the  Rational 
Expectation  Hypothesis,"  European  Economic  Review.  30.  265- 
284.

Wausman,  J.  A.  (1978).  "Specification  Tests  in  Econometrics,"

Economerrica,  46,  125 1 - 1272.

Henriksson, R .  D . ,  and  Merton. R. C.  (1981).  "On  Market  Timing 
and  Investment  Performance.  11. Statistical  Procedures  for  Eval- 
uating  Forecasting  Skills," Journal  of  Business.  54.  513-533.

Ivaldi,  M.  (1991),  "Survey  Evidence  on  the  Rationality  of  Expec-

tations,"  mimeo,  GREMAQ, Toulouse.

Merton,  R. C. (1981),  "On  Market  Timing  and  Investment  Perfor- 
mance. I. An Equilibrium Theory of  Value for Market Forecasts," 
Journal  of  Business,  54, 363-406.

Pesaran,  M.  H.  (19841,  "Expectations  Formations  and  blacroeco- 
nomic  Modelling,"  in  Conremporary  iClacroecorzomic  Modelling, 
eds. P. Malgrange and P. A .  iMuetz, Oxford, U.K.: Basil Blackwell. 
- (1987),  The Limits  to  Rational  Expectations  (reprinted  with

corrections.  1989), Oxford,  U.K.: Basil  Blackwell.

Pesaran,  M.  H.. and  Timmermann, A. G .  (1993),  "A  Note  on  the 
Non-parametric  Henriksson-Merton  Test of  Market Timing,"  un- 
published  manuscript.

Theil, H .  (1952),  "On  the Time Shape of  Economic Microvariables 
and the Munich  Business Test,"  Revue de I'Institut  International  de 
Staristique,  20.  105-  120.

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

This article was downloaded by: [Purdue University]
On: 30 September 2013, At: 11:02
Publisher: Taylor & Francis
Informa Ltd Registered in England and Wales Registered Number: 1072954 Registered office: Mortimer House,
37-41 Mortimer Street, London W1T 3JH, UK
Journal of Business & Economic Statistics
Publication details, including instructions for authors and subscription information:
http://www.tandfonline.com/loi/ubes20
A Simple Nonparametric Test of Predictive Performance
M. Hashem Pesaran a b & Allan Timmermann c
a Faculty of Economics and Politics, University of Cambridge, Cambridge, CB3 9DD, United
Kingdom
b Department of Economics, University of California, Los Angeles, CA, 90024-1477
c Economics Department, Birkbeck College, London, WCIE 7HX, United Kingdom
To cite this article: M. Hashem Pesaran & Allan Timmermann (1992) A Simple Nonparametric Test of Predictive Performance,
Journal of Business & Economic Statistics, 10:4, 461-465
To link to this article: http://dx.doi.org/10.1080/07350015.1992.10509922
PLEASE SCROLL DOWN FOR ARTICLE
Taylor & Francis makes every effort to ensure the accuracy of all the information (the “Content”) contained in the
publications on our platform. However, Taylor & Francis, our agents, and our licensors make no representations
or warranties whatsoever as to the accuracy, completeness, or suitability for any purpose of the Content. Any
opinions and views expressed in this publication are the opinions and views of the authors, and are not the
views of or endorsed by Taylor & Francis. The accuracy of the Content should not be relied upon and should be
independently verified with primary sources of information. Taylor and Francis shall not be liable for any losses,
actions, claims, proceedings, demands, costs, expenses, damages, and other liabilities whatsoever or howsoever
caused arising directly or indirectly in connection with, in relation to or arising out of the use of the Content.
This article may be used for research, teaching, and private study purposes. Any substantial or systematic
reproduction, redistribution, reselling, loan, sub-licensing, systematic supply, or distribution in any
form to anyone is expressly forbidden. Terms & Conditions of access and use can be found at http://
www.tandfonline.com/page/terms-and-conditions

0 1992 American Stat~sticaAl ssoc~ation Journal of Business & Econorn~cS tatistics, October 1992, Vol. 10, NO. 4
A Simp e Nonparametric Test of
Predictive Performance
M. Hashem Pesaran
Faculty of Economics and Politics, University of Cambridge, Cambridge C83 9D0, United Kingdom, and
Department of Economics, University of California, Los Angeles, CA 90024-14 77
Allan Timmermann
Economics Department, Birkbeck College, London WClE 7HX, United Kingdom
This article develops a distribution-free procedure for assumption, however, is not a necessary condition for
testing the accuracy of forecasts when the focus of the the test to be valid. For example, the test is applicable
analysis is on the correct prediction of the direction of to nonstationary distributions as long as y, and x, are
change in the variable under consideration. The pro- symmetrically distributed around 0.1
posed test is of particular interest in situations in wnich Consider first the relatively simple case in which the
the underlying probability distribution of forecasts is focus of interest is on the correct prediction of the signs
difficult to derive analytically as in large nonlinear dy- of y, and x,. Introduce the indicator variables
namic macroeconometric models or when the forecasts
are made available only in the form of qualitative data
as in most surveys on expectations. [Notable examples = 0 otherwise,
of these types of expectations surveys include the trend
surveys carried out by the IFO-Institute of Munich, the
Institut National de la Statistique et des Etudes Econ- = 0 otherwise,
omiques (INSEE) in France, and the Confederation of
British Industries (CBI). See, for example, Pesaran (1987, and
chap. 8).] The plan of the article is as follows: Section 2,= 1 if y,x, > 0
1 introduces the test statistic in the 2 x 2 case and
derives its distribution under fairly general conditions. = 0 otherwise.
Section 2 generalizes the test to the m x m case. Section
Let P, = Pr(y, > 0) and Px = Pr(x, > O), and denote
3 provides two applications of the test, a dichotomous
by P the proportion of times that the sign of y, is pre-
version of the test to the CBI's Industrial Trends surveys
dicted correctly; then F = n-I C;=, 2,= 7.T hrough-
of price changes and businessmen's expectations of these
out we assume that 1 > P, and Px > 0. (This assumption
changes in the manufacturing sector and a trichotomous
is likely to be satisfied when y, and x, refer to changes
version of the test to the demand data from business
in economic variables.) On the assumption that y, and
surveys of French manufacturing industry conducted by
x, are independently distributed (i.e., x, has no power
INSEE.
in predicting y,), n~ has a binomial distribution with
mean nP,, where
1. THE TEST IN THE 2 x 2 CASE
I P, = Pr(Z, = 1) = Pr(y,x, > 0)
Let x, = ~ ( y ,0 ,- ,) be the predictor of y, formed with
respect to the information available at time t - 1, a,-, ,
and suppose that there are tr observations on (y,, x,).
The predictive-failure test that we propose here is based
on the proportion of times that the direction of change
+
in y, is correctly predicted in the sample. The test does = P,Pr (1 - P,)(1 - P.,). (1)
not require quantitative information on y and uses only In the case in which P, and Px are known, the predictive-
information on the signs of y, and x,. Furthermore, it failure test can be based on the standardized binomial
is valued for a wide class of underlying probability dis- variate
tributions and only requires that the probability of
changes in the direction of y, (and x,) is time-invariant
and does not take the extreme values of 0 and 1. [This
requirement is clearly satisfied if the joint distribution which is asymptotically distributed as N(0, 1). (An ex-
of (y,,x ,) is continuous and stationary. The stationarity ample of known P,a nd P, arises when it is known that
3102
rebmetpeS
03
20:11
ta
]ytisrevinU
eudruP[
yb
dedaolnwoD

| 462  | Journal of Business & Economic Statistics. October 1992  |     |     |     |     |     |     |     |     |     |     |
| ---- | -------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
y, and x, are distributed symmetrically around 0, in which  In the general case, a nonparametric test of predictive
case P,  = P,  = +.)  performance of x, can be based on the standardized
| When the probabilities Pv and P, are not known, the  |     |     |     |     |     | statistic  |     |     |     |     |     |
| ---------------------------------------------------- | --- | --- | --- | --- | --- | ---------- | --- | --- | --- | --- | --- |
= P - P:, , which is a Hausman
test can be based on S,,
(1978) type statistic, and compares P with the estimator
of its expectations obtained under the null-namely,
t),
| Using (I), we have P,  |     |     | P,P.~+  |             |     |     |     |     |     |     |     |
| ---------------------- | --- | --- | ------- | ----------- | --- | --- | --- | --- | --- | --- | --- |
| P,.                    |     |     | =       | (1 - P,)(l  | -   |     |     |     |     |     |     |
and on the null hypothesis that y, and x, are' independ-  where var(p) = n-'p,(l  8,)  and var(p,)  = n-'(2~,
-
ently distributed, P, and P,, are efficiently estimated by  +  +
|     |     |         |              |     |      | - 1):~*(1 - P,)  |     |     | n-l(2Px  | - I)~P,(~-  P,)  |     |
| --- | --- | ------- | ------------ | --- | ---- | ---------------- | --- | --- | -------- | ---------------- | --- |
|     |     | and Px  | = 2?=X, ,/n  |     | X.   |                  |     |     |          |                  |     |
P,  = C:=,  Y,/n  =  =  I n this  4n-2P,P,(1  - PJ(~ - P,).  The last term in the ex-
case, S, does not have a binomial distribution. We have  pression for var(~,)i s asymptotically negligible. This
+
s,  (Z  - P,)  (1 - 2P,)(;I:  P,)  test that compares the signs of y, and x, should not be
| =   |     |     |     | -   |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
confused with the familiar sign test, which is often used
to test the hypothesis that y, and x, have the same dis-
tribution functions. The sign test proper is based on the
 P:,) a N(0, P,(1  proportion of times that the sign of y, - x, changes in
| where it is easily seen that nU2(Z-  |     |     |     |     | -   |     |     |     |     |     |     |
| ------------------------------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
the sample. [For a more detailed discussion of the sign
| P,)),  n112(X - P,)  |     | 3 N(0, P,(1  | - P,)),  | nlf2(Y - P,)  | a;  |     |     |     |     |     |     |
| -------------------- | --- | ------------ | -------- | ------------- | --- | --- | --- | --- | --- | --- | --- |
N(0, P,(1  P,)),  and plim (X - P,)  = plim (  - P,)  test, see, for example, Bickel and Doksum (1977, sec.
-
|  3102 rebmetpeS 03 20:11 ta ]ytisrevinU eudruP[ yb dedaolnwoD |     |     |     |     |     | 9.21.1  |     |     |     |     |     |
| ------------------------------------------------------------- | --- | --- | --- | --- | --- | ------- | --- | --- | --- | --- | --- |
= 0. Hence using these results in (2) yields
|     |     |     |     |     |     | The s,  | test can be readily extended to situations in  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ------- | ---------------------------------------------- | --- | --- | --- | --- |
where  Vs  denotes the asymptotic variance of  fiS,.  which the information on y, and x, are categorized into
| To derive V,,  |     | we first note that since P, is based on  |     |     |     |     |     |     |     |     |     |
| -------------- | --- | ---------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
more than two classes. Suppose that in the general case
| efficient estimators of P,  |     |     | and P,,  | it is itself an efficient  |     |     |     |     |     |     |     |
| --------------------------- | --- | --- | -------- | -------------------------- | --- | --- | --- | --- | --- | --- | --- |
there are m categories into which the realizations of y
estimator of P, . [Asymptotically, the minimum value  and x may fall, and let nij denote the number of ob-
| of var(fiP,),  |     | say V,,  | is given by the Cramer-Rao  |     |     |                       |     |     |        |                              |     |
| -------------- | --- | -------- | --------------------------- | --- | --- | --------------------- | --- | --- | ------ | ---------------------------- | --- |
|                |     |          |                             |     |     | servations in the Y,  |     |     | x  X,  | category cross-tabulated in  |     |
lower bound,
|     |     |     |     |     |     | the form of an m  |     | x   | m contingency table. Moreover,  |     |     |
| --- | --- | --- | --- | --- | --- | ----------------- | --- | --- | ------------------------------- | --- | --- |
let n,  and nOi represent the ith row and the jth column
totals. The S, statistic for this general formulation may
| where 8'  | = (P,,  | P,),  | = E[(-n-I)  | a2e(8)/a0aO'] is  |     | now be written as  |     |     |     |     |     |
| --------- | ------- | ----- | ----------- | ----------------- | --- | ------------------ | --- | --- | --- | --- | --- |
I,
the information matrix, and ((8) is the log-likelihood  Crn
|     |     |     | +   |     | +   |     | s,  | = P  | P*  | (pli  fioPoi),  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- | --------------- | --- |
function: n-'4(0)  = ?log  P,  (1 -  Y)  log(1 - P,)  -  =  -  (7)
2 log P,  +  (1 -  X)  log(1 - P,).  It is now easily seen  i= 1
|                                    |                                              |     |     |                      |     | where PI, = n,,in, Pi,                        |     |     | = n,ln,  | Po, = n,/n,  | and n is  |
| ---------------------------------- | -------------------------------------------- | --- | --- | -------------------- | --- | --------------------------------------------- | --- | --- | -------- | ------------ | --------- |
| that under the null hypothesis V,  |                                              |     |     | = (2Py - 1)2P.,(1 -  |     |                                               |     |     |          |              |           |
| +                                  |                                              |     |     |                      |     | the total number of observations. As before,  |     |     |          |              | ti  = C   |
| P,)  (2P,                          | - 1)2P,(1 - P,).] Therefore, using a result  |     |     |                      |     |                                               |     |     |          |              |           |
due to Hausman (1978), we have n-'VS  = var(S,)  pIi measures the proportion of times that the direc-
|                                           |     |     |     |     | =           |                             |     |                   |     | +,                       |     |
| ----------------------------------------- | --- | --- | --- | --- | ----------- | --------------------------- | --- | ----------------- | --- | ------------------------ | --- |
|                                           |     |     |     |     |             | tion of change in y, (say,  |     |                   |     | =, -) is correctly pre-  |     |
| var(~)-  var(P,), where var(P) = n-'P,(1  |     |     |     |     | -  .P!, To  |                             |     |                   |     |                          |     |
|                                           |     |     |     |     |             | dicted, and p,              |     | = Cy!'=P, ,,P,~.  |     | The implicit null hy-    |     |
obtain the expression for var(~,),w e first write P, as
P,  = 2YX -  Y  X +  1, or  pothesis underlying (7) is given by
-
and in general is far less restrictive than the null hy-
|     |     |     |     |     |     | pothesis of independence, H,:  |     |     |     | Pij = PioP,, for all (i, j).  |     |
| --- | --- | --- | --- | --- | --- | ------------------------------ | --- | --- | --- | ----------------------------- | --- |
- -  It is easily seen that in the 2 x  2 case the predictive
| But under the null hypothesis, cov(Y, X)  |     |     |     | = 0, cov(FY,  |     |     |     |     |     |     |     |
| ----------------------------------------- | --- | --- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- |
X)  E(Y) var(X),  Y)  failure hypothesis, Hz, and the independence hypoth-
| =   |     |     | cov(XY,  | =  E(X)  | var(F),  |     |     |     |     |     |     |
| --- | --- | --- | -------- | -------- | -------- | --- | --- | --- | --- | --- | --- |
esis, No,co incide. [The equivalence of Hz and H, for
| var(Tx>  | = E(?~E(X~)-  [E(Y)E(X)]~,~  |     |     |     | ( 7 =)  P,,  |     |     |     |     |     |     |
| -------- | ---------------------------- | --- | --- | --- | ------------ | --- | --- | --- | --- | --- | --- |
m  = 2 follows simply from the fact that in this case
| E(%  = P,,  | var(Y) = n-lPY(1 - P,),  |                                    |     | and var(3 =  |     |                                                           |      |               |     |                          |       |
| ----------- | ------------------------ | ---------------------------------- | --- | ------------ | --- | --------------------------------------------------------- | ---- | ------------- | --- | ------------------------ | ----- |
|             |                          |                                    |     |              |     | both hypotheses imply the same single restriction, P,,P,  |      |               |     |                          | =     |
| n-lP,r(l    | -  P,).                  | Using these results in (4) yields  |     |              |     |                                                           |      |               |     |                          |       |
|             |                          |                                    |     |              |     | P,,P,,.                                                   | For  | the  purpose  |     | of  testing  predictive  | per-  |
n-l var(P,)  = (2P,  - 1)2Px(1 - P,)  formance there is no merit in focusing on a particular
cell in the 2 x 2 contingency table. This is because in
this case the test of predictive performance has only 1
df when the row and column frequencies are unknown.
It is important to note that this test differs from that
which asymptotically achieves the Gramer-Rao  lower  derived by Henriksson and Merton (1981) and Merton
bound given previously.  (1981) which assumes known row and column frequen-

Pesaran and Tirnmermann: A Nonpararnetric Test of Predictive Performance 463
cies. For a discussion of the relative merits of the two For example, in the 2 x 2 case we have
testing procedures, see Pesaran and Timmermann
j1992).J It also follows that the predictive failure test
proposed in this article and the familiar ,$ goodness-
of-fit test based on contingency tables,
In the general case, the test of predictive performance
can be based on the standardized statistic s , =
fi~lI2;S, g N(0, I), where
are asymptotically equivalent for the 2 X 2 case. [A
This test statistic is relatively easy to compute and is
direct proof of this proposition can be obtained from the
particularly appropriate when the focus of the analysis
authors on request, one in which it is shown that under
is on predicting the overall changes in a variable rather
the null hypothesis the difference between s: and the
than on the general hypothesis of statistical indepen-
goodness-of-fit statistics in finite samples lies in the
dence.
presence of the asymptotically negligible term
4n-'P,P,(l - Py)(l - P,) in (5), which does not enter 3. TWO APPLlCATlONS
the ,yYstatistic.]
Here we initially provide an application of the test
In general, however, the predictive failure and the
to the CBI Industrial Trends Surveys. These surveys
x2
tests are not equivalent and can lead to different cover a significant proportion of the firms in the British
conclusions even in large samples. For m > 2, the inde-
manufacturing sector and ask each firm about past and
pendence hypothesis, H,, implies H,*, but not vice versa,
expected trends in a number of variables, including their
and the ,y2 test in general will be rather conservative as
average selling prices. The survey results are in the form
a test of predictive performance. A formal comparison of qualitative responses reporting whether firms expect
of the local power functions of the S, and the X2 tests their prices to "go up," "stay the same," or to "go
is given in the Appendix. (Apart from H, and HZ, there
down." Each firm is also asked about past trends in
are also other hypotheses of interest that focus on the
prices again in the form of "up,'' "same," and "down"
diagonal elements of the contingency table either in-
categories. The test developed in this artic!e can be
dividually or jointly .)
applied either directly to the responses at the firm level,
To derive the asymptotic distribution of S,, let P' = or alternatively it could be applied to the "average"
(Pll, p12, . . . , PIm; p21> P22, . . . ; f',,,l, Pm2, . . . , responses of firms over time. (Unfortunately, the sur-
Pmm)a nd, using familiar results on the maximum like-
vey results published by the CBI are in the form of
lihood ML estimator of P,,'s, note that
average responses and do not give data on individual
firms. But see what follows for an application of the
test to individual responses from the INSEE surveys.)
where @ is the ML estimator of P, P, is its "true" value,
Different methods of averaging across individual re-
and 1V, is an m2 x rn2 diagonal matrix with P, as its
sponses were discussed in the literature by Anderson
diagonal elements. For example, in the 2 x 2 case,
(1952), Theil (1952), Carlson and Parkin (1975), Pe-
saran (1984), and others. (A review of these procedures
can be found in Pesaran [1987, chap. 81.) A popular
measure is the balance statistic, defined as the differ-
ence between the percentage of respondents who report
(or expect) a price increase and the percentage of re-
spondents who report (or expect) a price decrease. Let
Since S, is a well-defined function of P, say f ( ~ )= ,_,R: be the proportion of firms (appropriately weighted
CE"=,pii - Pi, P,,), it is easily seen that under ff,*fiL5', to account for their size differences) that at time f - 1
5 N(0, V,). where expect their prices to rise over the period t - 1 to t,
and ,-,Ff be the proportion of firms that expect prices
to fall. Moreover, denote the past actual trends cor-
responding to by R, and by F,. The balance
statistics ,-,B: = ,-,R: - and B, = R, - F, may
and now be used to measure the expected and the actual
rate of price changes. The accuracy of the balance sta-
tistics as quantitative measures of "average" price
changes, however, depends on the underlying distri-
bution of price changes across firms. (See Pesaran 1987,
-- - PI" - Po, for i # j. ex. 3.1; Theil 1952). The application of the nonpara-
3102
rebmetpeS
03
20:11
ta
]ytisrevinU
eudruP[
yb
dedaolnwoD

| 464  Journal of Buslness & Economic Statistics, October 1992  |     |     |     |     |     |     |
| ------------------------------------------------------------- | --- | --- | --- | --- | --- | --- |
Table 7. Contingency Table for Actual Versus Expected Changes  Table 2. Summary Statistics for the 3 x  3 Case (demand
in Demand (INSEE, January 1985)  expectations, INSEE Surveys)
| DIDe  | t   | --   | -   |               | Predictive-failure  | Goodness-of-fit  |
| ----- | --- | ---- | --- | ------------- | ------------------- | ---------------- |
|       |     |      |     |               | statistic (s$       | statistic        |
|       |     |      |     | Date          | (X ?)               | (X 3             |
|       |     |      |     | January 1985  | 285.6               | 41 0.7           |
|       |     |      |     |               | (3.84)              | (9.49)           |
|       |     |      |     | March 1985    | 194.6               | 254.1            |
|       |     |      |     |               | (3.84)              | (9.49)           |
metric test developed in Section 1 allows one to test
|                          |              |                 |     | June 1985     | 182.8   | 276.1   |
| ------------------------ | ------------ | --------------- | --- | ------------- | ------- | ------- |
|                          | ,- ,3: - 3,  | _,              |     |               |         |         |
| the performance of x, =  |              | as a predictor  |     |               | (3.84)  | (9.49)  |
|                          |              |                 |     | October 1985  | 175.6   | 294.5   |
of y,  = B, - B,-, without having to make any distri-
|     |     |     |     |     | (3.84)  | (9.49)  |
| --- | --- | --- | --- | --- | ------- | ------- |
butional assumptions about the processes generating
price changes across firms.
Using the CBI Industrial Trends Surveys of Pesaran
differences that exist between the proposed test and the
(1987, table A. I), we obtain the following estimates for
|     |     |     |     | goodness-of-fit  | test. The two tests focus on different  |     |
| --- | --- | --- | --- | ---------------- | --------------------------------------- | --- |
the period 1959(1)-1985(4):
aspects of the relationships between realized and ex-
P,  = ,5579,  P,  = ,7474,  = ,7684,  pected changes in demand and can in principle result
in different conclusions.
 3102 rebmetpeS 03 20:11 ta ]ytisrevinU eudruP[ yb dedaolnwoD = .5256, V(P)
| P,  | = ,00263,  | $(P'A)  = .00068.  |     |     |     |     |
| --- | ---------- | ------------------ | --- | --- | --- | --- |
Finally, it is perhaps worth emphasizing that the test
statistics in thepreceding two applications measure the
Substituting these estimates in (6) now yields s,, = 5.44,
|     |     |     |     | degree of association  | between realized and expected  |     |
| --- | --- | --- | --- | ---------------------- | ------------------------------ | --- |
which is well above the 95% critical value of a standard
changes in prices and demand and do not provide a test
normal variate and strongly rejects the hypothesis that
for the rationality of expectations. [For direct tests of
x, and y, are independently distributed. There is a clear
rational expectations hypothesis applied to the French
evidence of predictive power in survey expectations for
Survey data. see, for example, Gourieroux and Pradel
the actual movement of price changes.
(1986) and Ivaldi (1991).] It is possible to imagine cases
The square of the s,, statistic in this case is directly
in which the rational-expectations hypothesis is not re-
comparable with the x~oodness-of-fist tatistic given  jected, and yet expectations have little predictive power
in (8). The value of this latter statistic turned out to be
(e.g. stock-market returns under the efficient-market
29.3, which is only marginally different from the value
hypothesis). Similarly, examples may occur in which
= 29.6. (Recall that in the 2 x 2 case, the s, and
of s:  there is evidence of substantial predictive power in the
x2
the  tests are asymptotically equivalent.)
|     |     |     |     | expectations,  although  | the  rational-expectations  | hy-  |
| --- | --- | --- | --- | ------------------------ | --------------------------- | ---- |
Our second application relates to survey responses
pothesis is rejected. This case arises, for example, when
| at the level of individual firms and applies the s,  |     |     | test  |     |     |     |
| ---------------------------------------------------- | --- | --- | ----- | --- | --- | --- |
the information used to produce the forecasts is not
to the realizations (D) and expectations (De) of changes
exploited optimally.
in demand classified into the three categories-"in-
| crease" (+), "stay the same" (=), and "decrease"  |     |     | ( -).  |     |     |     |
| ------------------------------------------------- | --- | --- | ------ | --- | --- | --- |
ACKNOWLEDGMENTS
The source of the data is INSEE, and they were kindly
provided to us by Marc Ivaldi. The number and identity  Helpful comments from Nick Kiefer, Richard Smith,
of participating firms varies over time, and the survey  and an anonymous referee of the journal are gratefully
.
acknowledged.
is based on periodic random replacement. (See Ivaldi
[1991] for a more detailed description of the data.)
|                                             |     |     |         | APPENDBX:  | ASVMPTOBlC LOCAL POWER OF  |     |
| ------------------------------------------- | --- | --- | ------- | ---------- | -------------------------- | --- |
| Table  1 shows the observed frequencies of  |     |     | actual  |            |                            |     |
TESTS FOR HIERARCHICAL HYPOTHESES
changes in demand versus the expected changes in de-
mand for January 1985. We also considered the data  Consider the two hypotheses H,: f(8)  = 0 and H::
for March, June, and October 1985 to see whether the  h(f(8))  = 0, where 8 is a k  x  1 vector of unknown
test outcome is sensitive to seasonal effects. The results  parameters, f(.) and h(.) are vector functions of di-
are summarized in Table 2, and give both the s,  and  mensions s and r such that k > s 2 r > 0, and h(0) =
the x2 statistics. For ease of comparison, we give the  0. Assume also that the matrix derivatives df (0)IaO and
square of the s,, statistic with the relevant 5% critical  dhldf are well defined and have full ranks.
values in parentheses. Both tests clearly reject the hy-  The hypotheses H, and Hz have a hierarchical struc-
pothesis that there are no predictable relationships be-  ture in the sense that H, implies H,* but not the reverse.
tween expected and actual changes in demand. In a  (Clearly, it is possible to extend the structure to include
way, as far as the illustration of the differences of the  further hypotheses and branches.) The independence
two tests is concerned the present application is rather  hypothesis and the predictive-failure  hypothesis  dis-
cussed in Section 2 are examples of such a hierarchical
unfortunate. We would have preferred an application
with a less clear-cut outcome, but we believe that the  structure. In this appendix, we compare the local power
present application still adequately highlights the main  functions of the Wald tests of H, and Hz and in par-

Pesaran and Timmermann: A Nonpararnetric Test of Predictive Performance 465
ticular examine the problem of choosing between the To compare the noncentrality parameters of the two
two tests when the hypothesis of interest is H,*. (In the tests, let 77 = F6 and A = FVF', and write
case in which H, is the hypothesis of interest, the choice
problem does not arise, and a test of H: will not yield
the correct size as far as testing H, is concerned.)
Let 6, be the ML estimator of 8 based on n obser-
vations, and suppose that &(in - 8,) has an asymp- where q* = A -Ij2q and X = A li2H'.H ence, in general,
totic normal distribution with mean O and the nonsin- the ,y2 test of H, based on W,, has a larger noncentrality
gular variance-covariance matrix V(0,). The Wald parameter than that of the test based on W,*,b ut it does
statistic for tests of H, and Hz are then given by not follow from this that the W, test is preferable to
the W,* test. This is because the degrees of freedom of
the W, are generally larger than that of the W,* test.
and As shown, for example, by Das Gupta and Perlman
(1974), the asymptotic power of the ,y2 test is strictly
decreasing in its degrees of freedom and increasing in
where 0, is the true value of 0, and its noncentrality parameter. It is, therefore, not possible
to rank the Wna nd W,* tests on the basis of their local
power functions when the aim is to test H,".
REFERENCES
are s x k and r x s matrices of derivatives evaluated Anderson, 0. (1952), "The Business Test of the IFO-Institute for
at 8,. Economic Research, Munich. and its Theoretical hlodel," Revue
Consider now the local alternatives de 1'Institut International de Statisrique, 20, 1-17.
Bickel, P. J., and Doksum, K. A. (1977), Mathematical Statistics:
Basic Ideas and Selected Topics, Oakland, CA: Holden-Day.
Carlson, J. A., and Parkin, M. (1975), "Inflation Expectations."
where S is a fixed vector of constants such that n-'(6'6) Economics, 43, 123-138.
has a finite limit. It is well known that under local Das Gupta, S., and Perlman, M. D. (19741, "Power of the Non-
alternatives, HI,, the asymptotic distributions of the central F-Test: Effect of Additional Variates on Hotelling's T2-
Wald statistic W, and W,* tend to noncentral chi-squared Test," Jourrzal of the Anzerican S~arisricaAl ssociation, 69, 174- 180.
variates with s and r degrees of freedom, respectively. Gourieroux, C., and Pradel, J. (1986), "Direct Tests of the Rational
Expectation Hypothesis," European Economic Review. 30. 265-
The noncentrality parameters corresponding to these
284.
distributions are given by Wausman, J. A. (1978). "Specification Tests in Econometrics,"
Economerrica, 46, 125 1- 1272.
w = plim (W, / H,,) and w* = piim (W," / H,,), (A.4) Henriksson, R. D., and Merton. R. C. (1981). "On Market Timing
n-m n-= and Investment Performance. 11. Statistical Procedures for Eval-
respectively. To derive these noncentrality parameters, uating Forecasting Skills," Journal of Business. 54. 513-533.
we first consider the first-order expansions f(0,,) = Ivaldi, M. (1991), "Survey Evidence on the Rationality of Expec-
(4)) tations," mimeo, GREMAQ, Toulouse. f (0,) + F(H,)(~,- @,+IA o P(n-9 and h(f = Merton, R. C. (1981), "On Market Timing and Investment Perfor-
h(f(0,)) + H(8,)F(0,)(8, - 0,) + o,(n-'), where mance. I. An Equilibrium Theory of Value for Market Forecasts,"
F(8,) = afld8 and H(0,) = dhidf evaluated at 8 = 8,. Journal of Business, 54, 363-406.
Note also that f (0,) = 0 and hence h(f (8,)) = 0. There- Pesaran, M. H. (19841, "Expectations Formations and blacroeco-
fore, using (A.4) under local alternatives, we have nomic Modelling," in Conremporary iClacroecorzomic Modelling,
eds. P. Malgrange and P. A. iMuetz, Oxford, U.K.: Basil Blackwell.
w = GIF'(FVF')-IF6 -( 1987), The Limits to Rational Expectations (reprinted with
corrections. 1989), Oxford, U.K.B:a sil Blackwell.
and Pesaran, M. H.. and Timmermann, A. G. (1993), "A Note on the
,,,L Non-parametric Henriksson-Merton Test of Market Timing," un-
- GIF'H'(HFVF'H')-'HF6,
published manuscript.
Theil, H. (1952), "On the Time Shape of Economic Microvariables
where for ease of exposition the explicit dependence of
and the Munich Business Test," Revue de I'Institut International de
F, H, and V on 0, is suppressed. Staristique, 20. 105- 120.
3102
rebmetpeS
03
20:11
ta
]ytisrevinU
eudruP[
yb
dedaolnwoD