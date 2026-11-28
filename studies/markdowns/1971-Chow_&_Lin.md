---
conversion_metadata:
  converted_at: "2026-11-24T04:31:48Z"
  converter_tool: "markitdown"
  converter_version: "0.1.8"
  source_pdf: "Chow & Lin, 1971.pdf"
  source_pdf_sha256: "86f5834450f101a035456e5093a43932561c3c4836471a32be115403f063d495"
  page_count: 5
  markdown_char_count: 55912
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

Best Linear Unbiased Interpolation, Distribution, and Extrapolation of Time Series by Related
Series
Author(s): Gregory C. Chow and An-loh Lin
Source: The Review of Economics and Statistics, Vol. 53, No. 4 (Nov., 1971), pp. 372-375
Published by: The MIT Press
Stable URL: http://www.jstor.org/stable/1928739 .
Accessed: 10/12/2013 15:26

Your use of the JSTOR archive indicates your acceptance of the Terms & Conditions of Use, available at .
http://www.jstor.org/page/info/about/policies/terms.jsp

.
JSTOR is a not-for-profit service that helps scholars, researchers, and students discover, use, and build upon a wide range of
content in a trusted digital archive. We use information technology and tools to increase productivity and facilitate new forms
of scholarship. For more information about JSTOR, please contact support@jstor.org.

.

The MIT Press is collaborating with JSTOR to digitize, preserve and extend access to The Review of
Economics and Statistics.

http://www.jstor.org

This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

---

<!-- PAGE 2 -->

BEST  LINEAR  UNBIASED  INTERPOLATION, 
DISTRIBUTION,  AND  EXTRAPOLATION  OF  TIME 
SERIES BY  RELATED  SERIES

Gregory  C.  Chow  and  An-loh  Lin

I  Introduction

N  a  very informative paper on  the inter- 
polation of  time  series  by  a  related series, 
Friedman  [2]  called  attention  to  the  two  re- 
lated  problems of  distribution and  extrapola- 
tion.  Given the  value  of  a  time  series  at  the 
beginning of  each quarter for n quarters, say, 
and given  the  value  of  a  related series at  the 
beginning of each month for these 3  n months, 
the problem of  interpolation is  to  estimate the 
first series for the remaining 2 n months.  Given 
the value of a series of flows during each quar- 
ter  for  n  quarters, and the  value  of  a  related 
series for each month, the problem of  distribu- 
tion  is  to  estimate the  first series  for  the  3  n 
months -  presumably  the  sum  of  the  three 
monthly  estimates  for  each  quarter ought  to 
equal  the  observed value  for  the  quarter.  In 
either of  the  above situations, there is  the  as- 
sociated problem of  extrapolation, namely,  of 
estimating a  monthly value  of  the  first  series 
(be  it  a  stock  or  a  flow)  outside  the  sample 
period of  n quarters.  Although Friedman rec- 
ognized  that  these  problems  are  related,  he 
wrote  [2,  p.  730],  "they differ enough so  that 
I  have been unable to  encompass them in  full 
in the same analysis."  It has now appeared, as 
will be shown in this paper, that a unified treat- 
ment of the three problems can be obtained by 
using  explicitly  a  regression model which has 
remained implicit in Friedman's analysis of the 
problem of  interpolation.

As  far  as  the  distribution problem is  con- 
cerned, this  paper has  been influenced by  the 
practice, as  evidenced in  the  works  of  Chang 
and  Liu  [11] and  of  Liu  [4],  of  obtaining 
monthly estimates of some components of GNP 
by  applying  the  quarterly  regressions of  the 
components on some related series to  monthly 
data of the latter series.  There is no guarantee 
from this  method that  the  monthly  estimates 
will add up to the given quarterly totals.  Fur- 
thermore, justification of  this  method has  not

[  372  ]

been  fully  given.  These  deficiencies will  be 
overcome  in  the  following  pages  where  a 
method is  presented for  obtaining best  linear 
unbiased estimates of  a  monthly series by  re- 
gression on related series.  This  method differs 
from and (under stated assumptions) improves 
upon the regression method described above.'

In  section  II,  a  regression model is  formu- 
lated for all three problems, and the best linear 
unbiased estimator is derived for all three pur- 
poses.  As  any  solution  involving  generalized 
least-squares entails  a  problem of  estimating 
the  covariance  matrix  of  the  residuals,  this 
problem will be treated in section III.  Section 
IV contains some concluding remarks.

II  Derivation of the Estimator 
It  is  assumed that monthly observations (if 
available)  of  the series to be estimated satisfy 
a multiple regression relationship with p related 
series  x1,  .  .  .  ,  x.  During  the  sample  period 
of  3  n  months, the  relation is 2

y  -  X+u

(1)

where y is 3 n  X  1, Xis  3 n  X  p, and u is a ran- 
dom vector with mean 0 and covariance matrix 
V. How to select the related series is a question 
to be bypassed in  this paper.  Suffice it  to  say

Insofar  as  our  approach  to  the  three  related  problems 
is  that  of  best  linear unbiased  estimation  by  generalized least 
squares, the  method  is by  no  means novel.  Among  the  many 
previous  applications  of  best  linear  unbiased  estimation,  we 
would  like  to  mention  the  work  of  Goldberger  [3],  since  it 
deals  with  a  prediction  problem  which  is  related  to  the 
"extrapolation"  aspect  of  our  problem.  The  main  difference 
is  that,  in  our  problem,  monthly  observations  on  the  de- 
pendent  variable  are not  available  during  the  sample  period. 
Another  difference,  though  minor,  is  that  Goldberger  pro- 
vides  prediction  of  a  scalar  random  variable,  while  we 
extrapolate  for  a  vector.

2  Throughout  this  paper, we  will  speak  only  of  estimating 
a  monthly  series  given  its  quarterly  data  and  monthly  data 
on  related  series.  The  theory,  with  very  minor  modifica- 
tions,  obviously  applies  to  the  estimation  of  quarterly  series 
from  annual  data,  etc.  A  time  series,  for  a  specified  time, 
is  a  random  variable.  We  speak  of  "estimating"  the  value 
of  this  random  variable,  and  not  of  estimating  the  value  of 
a  fixed  parameter  as  is  often  the  case  in  statistics.

This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

---

<!-- PAGE 3 -->

INTERPOLATION  OF  TIME  SERIES

3 73

that they  may include related economic varia- 
bles for the same month, for the preceding or 
even the following month, trend variables, and 
dummy variables.  The related series X  will be 
treated as fixed in the regression model (1)  for 
the  purpose of  statistical  analysis.  Note  also 
that one may choose to transform the variables 
(such  as  taking  logarithms)  before  applying 
the model (1).

Let C be the n  X  3n matrix that converts the 
3  n  monthly observations into  n  quarterly ob- 
servations.  For  interpolation and  distribution 
respectively, this matrix takes the forms

C,=

1  000 
0  00  1  0  0

0

.

.0..

0

..... 
1 00

1  11  0

CD = 1%3  000

1  1  1  0

0

.0. 0 
...  0

111

The  vector of  n  quarterly observations of  the 
dependent variable, to be  subscripted by  a dot 
which signifies being quarterly, will satisfy  the 
regression model

y.  Cy  =  CX/8 +  Cu =  X.,8 + u.

(3)

with

Euu.'  =  V. =  CVC'. 
(4) 
The  problem is  to  estimate a  vector z  of  m 
observations on the dependent variables, where 
z  would  be  identical  with  y  in  the  cases  of 
interpolation and distribution, and would con- 
sist  of  observations outside the  sample period 
in the case of extrapolation. A linear unbiased 
estimator z of z satisfies, for some m X n matrix 
A,

z  =  Ay.  =  A (X.  +u)

(5) 
and, with X,  and u,  denoting variables in  the 
regression model  for  z  (X,  and  u,  identical 
with X  and u in the cases of  interpolation and 
distribution),

E  zz)  =  E  A (X.,8 +u.(Xt, 
0.

(AX.-Xz),= 
The conditions (5)  and (6)  imply

+ u,)]

AX.  -  Xz  =  -; 
Z -Z  =  A u. -uz.

(6)

(7) 
(8)

The  covariance matrix of  (z  -  z)  will  there- 
fore be

cov(i-z)

(Au.-u;)'

=  E(Au.-uz) 
=  A V.A' -  AV. --  Vz.A' +  Vz

(9) 
with  V.z denoting  Eu.uz' and  Vz denoting  Euzuz' 
To  find the best linear unbiased estimator z, 
we  minimize the  trace  of  (9)  with  respect to 
A, subject to the m X p matrix equation AX  - 
X,  =  0  of  (7).  Using an m  X  p matrix M  of 
Lagrange multipliers, we  form the Lagrangian 
expression

L

12  tr  [AV.A'-AV.,-V,.A'+Vz]

-tr

[M'(AX.-Xz)],

(10) 
set  its  partial derivatives equal to  zero, recall- 
ing the rule

a tr ABlaA  -  2 tr BA  aA =  B'

and obtain 
AV  -

(2)

=  MX'.

(11)

(11)

for  A  gives  A  =  MX.'V

Solving 
'  + 
V,.V.-',  which, when substituted in  (7),  gives 
the solution for M:

MX' V.-1X. +  V, V.-lX.-  XZ =  ?'

(12)

or

M

(XVV-')X.()X-

X

-(  VZ.V -i)X

(X  'V  -lX

)-1.

The solution for A is then 
A  =X-(XtV-'X)-X.Vt-l 
+  Vz.V.-[I-X.(X('X

)-'X

'V -'].(13)

The resulting estimator is 
z  =  Ay.  =  XzR +  (Vz.V.-')2u.

where, in obvious notations,

(14)

P =  (X.'V -1X  )-1X.'V -1Y-

(15) 
is  the least  squares estimate of  the  regression 
coefficients using the  n  quarterly observations 
in the sample, and 
[I-X.

(X.'V.1X.)'X.'V.]y.

-

= Y. _X.

(16) 
is the n X  1 vector of residuals in the regression 
using quarterly data.  The  estimate  (14)  con- 
sists of two components. The first, X/,S,  applies 
the  estimated  regression coefficients $9 to  the 
monthly observations of the explanatory varia- 
bles X,  associated with the vector z  to be esti- 
mated. The second is an estimate of the m  X  1 
vector u, of residuals, obtained by applying the 
m  X  n  matrix  VYV1 
of 
coefficients in  the multivariate regression of  u, 
on u., to  the estimated residuals u..

Euzu.')  (Eu.u.')

This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

---

<!-- PAGE 4 -->

374

THE  REVIEW  OF  ECONOMICS  AND  STATISTICS

The  estimator  (14)  is  applicable  to  inter- 
polation of a series of stocks, to distribution of 
a series of  flows, and to extrapolation of  series 
of  stocks  or  flows.  The  treatments of  stocks 
and flows are distinguished only by  the matrix 
C used in converting monthly to quarterly data, 
as  defined by  equation  (2).  For  both  inter- 
polation  and  distribution, the  vector  z  to  be 
estimated  is  the  same  as  the  vector  y  of  3n 
monthly  observations  (mostly  unavailable) 
during the  sample period.  For  extrapolation, 
the  vector z  consists  of  a  few  monthly obser- 
vations  after  the  sample period, but  before  a 
quarterly figure becomes available  (otherwise, 
the  sample period would be  extended and  the 
problem would be  one of  interpolation or dis- 
tribution).

Note  that, except for the defined relation be- 
tween a  quarterly series and a  monthly series, 
which is  really a matter of  specifying the vari- 
ables, our method treats interpolation and dis- 
tribution  identically.  Distribution  has  been 
considered a  different problem from interpola- 
tion probably because of the idea that the three 
monthly estimates ought to  add up to  the  ob- 
served quarterly total, whereas no such require- 
ment exists  in  the  case  of  interpolation.  This 
distinction is  unjustified from the viewpoint of 
the theory of estimation where a good estimator 
is  defined explicitly  in  terms  of  its  sampling 
properties.  It  is  certainly possible for one  set 
of  monthly estimates to have a  smaller sum of 
squared errors than another, even  if  its  quar- 
terly totals  do  not  match the  observed figures 
as  do  the  totals  from the  other.  However, as 
a  consequence of  best linear unbiasedness, our 
method  of  estimation  does  produce  monthly 
estimates whose quarterly totals equal the  ob- 
served,  for  by  (14)  and  with  V_. =  Euu,' 
VC,

C=CXf

+  CVC'V*-,A

X.R U. =  Y..

(17) 
For  interpolation, (17)  simply states  that  the 
quarterly estimates  (obtained by  selecting the 
.  .  .  ,  monthly  series) 
first,  fourth,  seventh, 
are the same as the observed quarterly data.

It  may be useful to record an expression for 
the covariance matrix of estimation errors, de- 
rived  by  substituting  the  right-hand side  of 
(13)  for A  in  (9)  and  by  some  further alge- 
braic manipulations,

cov(2  -  z)  = 
(X 
(X-X'V-1V-)

-  V-.  V. -'X.)

(X.'V

-lX

) -1

+  (V7,-V.V-1Vj.

(18)

III  Estimation of  the Covariance Matrix 
of Residuals

Like  any  other  generalized  least-square  esti- 
mator,  the  estimator  (14)  requires  knowledge 
of  the  covariance  matrix  V. In  practice  V is  un- 
known,  and  has  to  be  estimated  by  assuming 
some  structure  to  the  residuals  in  the  monthly 
regression  (1).  A  few  simple,  but  perhaps  most 
useful,  cases  will  be  briefly  treated  in  this  sec- 
tion,  since  the  subject  is  a  familiar  one  in  con- 
nection  with  the  application  of  generalized  least 
squares.

The  simplest  case

is  to  assume  that  the 
monthly  regression  residuals  are  serially  un- 
correlated,  each  with  variance  o-2.  In  this  case, 
V  =  I..flff,  and  V=  CC'o-2.  For  extrapolation, 
V-. =  Euu'  =  0.  For  interpolation  and  distri- 
C'o-2, where  the  defini- 
bution,  V,.  Euu' 
tions  of  C were  given  in  (2).  For  interpolation, 
one  can  easily  see  that  the  term  (V_.V-1)ui. 
=  C1'i.  in  (14)  assigns  the  regression  residual 
for  (the  beginning  of)  any  quarter  to  (the  be- 
ginning  of)  the  first month  of  that  quarter.  For 
distribution,  the corresponding  term 3CD1U2 allo- 
cates  a  third  of  the  quarterly  residual  (at  an- 
nual  rate,  say)  to  each  of  the  three  months.

is  to  assume

the 
follow  a  first-order  auto-

that

The  second  case

monthly  residuals 
regression 
ut  =  aut,

(19) 
The  autocovariances  of  ut are well-known  to  be

(EEtE =

+  Et

tst  2).

V =  Euu'  -

1  a  a2. 
a  1  a  .. 
a2a  1  .

.

U-

3n-2

-3

aU-1

.,

1-a2

2

1-a2

(20)

For  the  purposes  of  interpolation  and  distribu- 
tion,  one  needs

V_.V.-1 =  VC'(CVC')-1  =  AC'(CAC')-1

(21) 
and  for  the  purpose  of  extrapolation,  one  needs

V- V.-'  =  (Ecu.')(CVC')-1

This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

---

<!-- PAGE 5 -->

INTERPOLATION  OF  TIME  SERIES

3 75

Eu,81 + jul.  EU3n + 1?U3n 
.

.

.

C'(CVC')  -1

Eu3'n  +  Ul

...  EU3n  +  ,,U3n

a3n

=

a2

a

. . .

a  .n+m-.

am+  a

C'(CAC') -1. 
(22)

Either  (21)  or  (22)  requires knowledge of  a 
only, and not of o-2.  Once a consistent estimate 
of a is obtained, the estimate (14)  can be com- 
puted, since  both  jl  and u. can  then  be  com- 
puted by  (15)  and  (16)  respectively.

To obtain a consistent estimate of a, observe 
first that  the  first-order autocorrelation coeffi- 
cient of  the  quarterly residuals is  the  ratio of 
the second element to  the  first element on the 
first  row  of  matrix  V 
CVC'.  For  inter- 
polation, C  -  C,,  and this  ratio is  simply a3. 
For  distribution, C  =  CD, and  this  ratio  is 
easily calculated to be

q=

a5 +  2a4 +  3a3 +  2a2 +  a 
2a2 +  4a +  3

+

(23)

Given q,  it  can  be  seen  that  (23)  as  a  poly- 
nomial equation in a will provide a unique solu- 
tion  for a.3 The  following iterative method of 
estimating a can therefore be suggested.  Given 
an initial guess of  q, take its  cube root as a in 
an  interpolation problem, or  solve  (23)  for  a 
in a distribution problem.  Then use  (20)  and 
(16)  to calculate a  set  of  quarterly regression 
residuals.  From  these  residuals, compute the 
first-order autocorrelation coefficient as the next 
guess of q, and proceed as before.

As  a  third simple case  for estimating V, as- 
sume  that  the  monthly  residuals  are  serially 
uncorrelated, but  have  variances proportional 
'To  see  this,  note  that  q  and  a  will  have  the  same  sign, 
is  always  positive,  and  its 
since  the  denominator  of  (23) 
numerator,  written  as  a[ (a' +  2a3 + 
(a2  +  2a + 
1)],  must  have  the  same sign  as a.  Assume successively  case 
(1)  1  >  q  >  0  and  case  (2)  0  >  q  > 
-  1, write  (23)  as a 
polynomial  in  a,  and  one  can  show,  using  Descartes'  rule 
of  signs,  that  there  is  only  one  real  root  between  0  and  one 
in  case  (1),  and  only  one  real  root  between  0  and  -1 
in 
case  (2).  Hence,  the  solution  for  a  is  unique.

a2  +

a2)

+

to a known function of an explanatory variable, 
or of a certain linear combination (possibly the 
principal component)  of  the explanatory vari- 
ables.  V will then be diagonal, and proportional 
to  a  given  matrix.  The  estimate  (14)  can  be 
computed without difficulty in  this case.

IV  Concluding Remarks 
By  a  fairly  straightforward application  of 
the theory of best linear unbiased estimation to 
a linear regression model, the problems of inter- 
polation,  distribution, and  extrapolation of  a 
time series by  related series can be solved in a 
unified fashion.  The  resulting estimator  (14) 
applies to all these cases.

The usefulness of this method in practice, as 
far as the estimation of monthly economic time 
series is  concerned, surely depends on the val- 
idity  of  the  regression model assumed, or  on 
the  possibility  of  finding related series  which 
will make the regression model a good approxi- 
mation to  reality.  Therefore, empirical works 
are being conducted to apply the method of this 
paper to  the  estimation of  observed quarterly 
and monthly series for the purpose of  testing; 
comparisons are being made with estimates ob- 
tained by  more naive methods of  interpolation 
and distribution, including the method of using 
only  the  first  term of  (14).  These  empirical 
results will be reported in the near future.

REFERENCES

[1]  Chang,  C.,  and  T.  Liu,  "Monthly  Estimates  of 
Certain  National  Product  Components,  1946-49," 
this  REVIEW,  XXXIII  (Aug.  1951),  219-227.

[2]  Friedman, M.,  "The  Interpolation  of  Time  Series 
by  Related  Series," Journal  of  the  American Sta- 
tistical Association,  57  (Dec.  1962),  729-757. 
[3]  Goldberger, A.  S.,  "Best  Linear  Unbiased  Predic- 
tion  in  the  Generalized Linear Regression  Model," 
Journal of  the American Statistical  Association,  57 
(June  1962),  369-375.

[4]  Liu, T.,  "A Monthly Recursive Econometric Model 
of  United  States:  A  Test  of  Feasibility,"  this 
REVIEW,  LI  (Feb.  1969),  1-13.

This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

Best Linear Unbiased Interpolation, Distribution, and Extrapolation of Time Series by Related
Series
Author(s): Gregory C. Chow and An-loh Lin
Source: The Review of Economics and Statistics, Vol. 53, No. 4 (Nov., 1971), pp. 372-375
Published by: The MIT Press
Stable URL: http://www.jstor.org/stable/1928739 .
Accessed: 10/12/2013 15:26
Your use of the JSTOR archive indicates your acceptance of the Terms & Conditions of Use, available at .
http://www.jstor.org/page/info/about/policies/terms.jsp
.
JSTOR is a not-for-profit service that helps scholars, researchers, and students discover, use, and build upon a wide range of
content in a trusted digital archive. We use information technology and tools to increase productivity and facilitate new forms
of scholarship. For more information about JSTOR, please contact support@jstor.org.
.
The MIT Press is collaborating with JSTOR to digitize, preserve and extend access to The Review of
Economics and Statistics.
http://www.jstor.org
This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

|     | BEST LINEAR    |     |            | UNBIASED            | INTERPOLATION,  |      |     |       |     |
| --- | -------------- | --- | ---------- | ------------------- | --------------- | ---- | --- | ----- | --- |
|     | DISTRIBUTION,  |     |            | AND  EXTRAPOLATION  |                 |      | OF  | TIME  |     |
|     |                |     | SERIES BY  | RELATED SERIES      |                 |      |     |       |     |
|     |                |     | Gregory    | C.  Chow            | and  An-loh     | Lin  |     |       |     |
I Introduction  been  fully  given.  These  deficiencies will  be
|     |     |     |     |     | overcome  | in  the  | following  | pages  | where  a  |
| --- | --- | --- | --- | --- | --------- | -------- | ---------- | ------ | --------- |
a very informativep aper on the inter-
| N   |     |     |     |     | method is presented for obtaining best linear  |     |     |     |     |
| --- | --- | --- | --- | --- | ---------------------------------------------- | --- | --- | --- | --- |
polation of time series by a related series,
unbiased estimates of a monthly series by re-
| Friedman [2]  | called attention to the two re-  |     |     |     |     |     |     |     |     |
| ------------- | -------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
gression on related series. This method differs
lated problems of distribution and extrapola-
from and (under stated assumptions) improves
tion.  Given the value of a time series at the
upon the regression method described above.'
beginning of each quarter for n quarters, say,  In section II, a regression model is formu-
and given the value of a related series at the
lated for all three problems, and the best linear
beginning of each month for these 3 n months,  unbiased estimator is derived for all three pur-
the problem of interpolation is to estimate the
poses.  As any solution involving generalized
first series for the remaining 2 n months. Given
|     |     |     |     |     | least-squares entails a problem of  |     |     | estimating  |     |
| --- | --- | --- | --- | --- | ----------------------------------- | --- | --- | ----------- | --- |
the value of a series of flows during each quar-
|     |     |     |     |     | the  covariance matrix of  |     |     | the  residuals, this  |     |
| --- | --- | --- | --- | --- | -------------------------- | --- | --- | --------------------- | --- |
ter for n quarters, and the value of a related
|     |     |     |     |     | problem will be treated in section III.  |     |     |     | Section  |
| --- | --- | --- | --- | --- | ---------------------------------------- | --- | --- | --- | -------- |
series for each month, the problem of distribu-  IV contains some concluding remarks.
tion is to estimate the first series for the 3 n
|     | presumably the  |     | sum  | of  the  three  |     |     |     |     |     |
| --- | --------------- | --- | ---- | --------------- | --- | --- | --- | --- | --- |
months -
II Derivation of the Estimator
monthly estimates for each quarter ought to
equal the observed value for the quarter. In  It is assumed that monthly observations (if
either of the above situations, there is the as-  available) of the series to be estimated satisfy
sociated problem of extrapolation, namely, of  a multiple regression relationshipw  ith p related
, x.
estimating a monthly value of the first series  series x1, .  .  .  During  the sample period
(be it a stock or a flow) outside the sample  of 3 n months, the relation is
2
period of n quarters. Although Friedman rec-
|     |     |     |     |     | y  -  X+u  |     |     |     | (1)  |
| --- | --- | --- | --- | --- | ---------- | --- | --- | --- | ---- |
ognized that  these problems are  related, he  where y is 3 n X  1, Xis  3 n X p, and u is a ran-
wrote [2, p. 730], "they differ enough so that
dom vector with mean 0 and covariance matrix
I have been unable to encompass them in full  V. How to select the related series is a question
in the same analysis." It has now appeared, as  to be bypassed in this paper.
Suffice it to say
will be shown in this paper, that a unified treat-
ment of the three problems can be obtained by  Insofar as our approach to the three related problems
is that of best linear unbiased estimation by generalized least
using explicitly a regression model which has
|     |     |     |     |     | squares, the method is by no means novel.  |     |     | Among the many  |     |
| --- | --- | --- | --- | --- | ------------------------------------------ | --- | --- | --------------- | --- |
remained implicit in Friedman's analysis of the  previous applications of best linear unbiased estimation, we
problem of interpolation.  would like to mention the work of Goldberger [3], since it
|     |                                     |     |     |       | deals with                              | a  prediction  | problem  | which  is  related   | to  the  |
| --- | ----------------------------------- | --- | --- | ----- | --------------------------------------- | -------------- | -------- | -------------------- | -------- |
| As  | far as the distribution problem is  |     |     | con-  |                                         |                |          |                      |          |
|     |                                     |     |     |       | "extrapolation" aspect of our problem.  |                |          | The main difference  |          |
cerned, this paper has been influenced by the  is that,  in our problem, monthly  observations  on the de-
practice, as evidenced in the works of Chang  pendent variable are not available during the sample period.
|          |           |          |       |                | Another difference, though  |        | minor, is that  | Goldberger pro-  |            |
| -------- | --------- | -------- | ----- | -------------- | --------------------------- | ------ | --------------- | ---------------- | ---------- |
| and Liu  | [11] and  | of  Liu  | [4],  | of  obtaining  |                             |        |                 |                  |            |
|          |           |          |       |                | vides  prediction           | of  a  | scalar  random  | variable,        | while  we  |
monthly estimates of some components of GNP
extrapolate for a vector.
by  applying the quarterly regressions of  the  2 Throughout this paper, we will speak only of estimating
a monthly series given its quarterly data and monthly data
components on some related series to monthly
|     |     |     |     |     | on related series.  | The  | theory,  with  | very  minor modifica-  |     |
| --- | --- | --- | --- | --- | ------------------- | ---- | -------------- | ---------------------- | --- |
data of the latter series. There is no guarantee
tions, obviously applies to the estimation of quarterly series
from this method that the monthly estimates  from annual data, etc.  A time series, for a specified time,
will add up to the given quarterly totals.  Fur-  is a random variable.  We speak of "estimating" the value
of this random variable, and not of estimating the value of
thermore, justification of this method has not  a fixed parameter as is often the case in statistics.
[ 372 ]
This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

|     |     |     |     | INTERPOLATION  |     |     |     | OF TIME  |     | SERIES  |     |     | 3 73  |
| --- | --- | --- | --- | -------------- | --- | --- | --- | -------- | --- | ------- | --- | --- | ----- |
that they may include related economic varia-
|     |     |     |     |     |     |     |     | The covariance matrix of  |     |     |     | (z -  z)  will there-  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ------------------------- | --- | --- | --- | ---------------------- | --- |
bles for the same month, for the preceding or
fore be
even the following month, trend variables, and
|     |     |     |     |     |     |     |     |     | cov(i-z)  | =  E(Au.-uz)  |     | (Au.-u;)'  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --------- | ------------- | --- | ---------- | --- |
dummy variables. The related series X will be
|                                               |     |     |     |     |     |     |      |     |     | = A V.A' - AV. --  |     | Vz.A' +  | Vz  (9)  |
| --------------------------------------------- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | ------------------ | --- | -------- | -------- |
| treated as fixed in the regression model (1)  |     |     |     |     |     |     | for  |     |     |                    |     |          |          |
with V.z denoting Eu.uz' and Vz denoting Euzuz'
| the purpose of statistical analysis.  |     |     |     |     |     | Note  | also  |     |     |     |     |     |     |
| ------------------------------------- | --- | --- | --- | --- | --- | ----- | ----- | --- | --- | --- | --- | --- | --- |
that one may choose to transform the variables  To find the best linear unbiased estimator z,
|           |     |                                     |     |     |     |     |     | we minimize the trace of  |     |     |     | (9)  with respect to  |     |
| --------- | --- | ----------------------------------- | --- | --- | --- | --- | --- | ------------------------- | --- | --- | --- | --------------------- | --- |
| (such as  |     | taking logarithms) before applying  |     |     |     |     |     |                           |     |     |     |                       |     |
the model (1).  A, subject to the m X p matrix equation AX -
Let C be the n X 3n matrix that converts the  X,  =  0 of (7).  Using an m X p matrix M of
Lagrange multipliers, we form the Lagrangian
3 n monthly observations into n quarterly ob-
| servations. For interpolation and distribution  |     |     |     |     |     |     |     | expression  |     |     |     |     |     |
| ----------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | ----------- | --- | --- | --- | --- | --- |
respectively, this matrix takes the forms  L  12  tr [AV.A'-AV.,-V,.A'+Vz]
|     |     |     |     |     |     |     |     |     | -tr  | [M'(AX.-Xz)],  |     |     | (10)  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | -------------- | --- | --- | ----- |
1 000  .0..  set its partial derivatives equal to zero, recall-
|     |      |       |        | 0      |        |     |      | ing the rule  |               |                  |           |            |       |
| --- | ---- | ----- | ------ | ------ | ------ | --- | ---- | ------------- | ------------- | ---------------- | --------- | ---------- | ----- |
|     |      | 0 00  | 1 0 0  |        |        |     |      |               |               |                  |           |            |       |
|     | C,=  |       |        | .....  |        |     |      |               |               |                  |           |            |       |
|     |      |       |        |        |        |     |      |               | a tr ABlaA -  | 2 tr BA aA = B'  |           |            |       |
|     |      | 0  .  |        | 1 00   |        |     |      | and obtain    |               |                  |           |            |       |
|     |      |       |        |        |        |     | (2)  | AV            | -             | = MX'.           |           |            | (11)  |
|     |      |       |        |        |        |     |      | Solving       |               | (11)  for        | A  gives  | A = MX.'V  | +     |
|     |      | 1 11  | 0      |        | .0. 0  |     |      |               |               |                  |           |            | '     |
which, when substituted in (7),
|     | =        |      | 1   | 1  1 0  | ...  |     |     | V,.V.-',  |     |     |     |     | gives  |
| --- | -------- | ---- | --- | ------- | ---- | --- | --- | --------- | --- | --- | --- | --- | ------ |
|     | CD  1%3  | 000  |     |         | 0    |     |     |           |     |     |     |     |        |
the solution for M:
|     |     | 0   |     |     |      |     |     |               |     |             |     | XZ = ?'  |       |
| --- | --- | --- | --- | --- | ---- | --- | --- | ------------- | --- | ----------- | --- | -------- | ----- |
|     |     |     |     |     | 111  |     |     | MX' V.-1X. +  |     | V, V.-lX.-  |     |          | (12)  |
or
The vector of n quarterly observations of the
|                                                 |     |     |     |     |     |     |     | M   |               | (XVV-')X.()X-  |            | X     |     |
| ----------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | ------------- | -------------- | ---------- | ----- | --- |
| dependent variable, to be subscripted by a dot  |     |     |     |     |     |     |     |     |               |                | (X 'V -lX  |       |     |
|                                                 |     |     |     |     |     |     |     |     | -( VZ.V- i)X  |                |            | )-1.  |     |
which signifies being quarterly, will satisfy the
The solution for A is then
regression model
A =X-(XtV-'X)-X.Vt-l
|       | y.  Cy = CX/8 +  |             | Cu = X.,8 + u.  |     |     |     | (3)  |                  |                             |     |     |                    |       |
| ----- | ---------------- | ----------- | --------------- | --- | --- | --- | ---- | ---------------- | --------------------------- | --- | --- | ------------------ | ----- |
|       |                  |             |                 |     |     |     |      |                  | +  Vz.V.-[I-X.(X('X         |     |     | )-'X  'V -'].(13)  |       |
| with  |                  |             |                 |     |     |     |      |                  | The resulting estimator is  |     |     |                    |       |
|       | Euu.' =          | V. = CVC'.  |                 |     |     |     |      |                  |                             |     |     |                    |       |
|       |                  |             |                 |     |     |     | (4)  | z = Ay. = XzR +  |                             |     |     |                    | (14)  |
(Vz.V.-')2u.
The problem is to estimate a vector z of m
where, in obvious notations,
observations on the dependent variables, where
|     |                            |     |     |     |                  |     |     |     | P =  (X.'V -1X )-1X.'V -1Y-  |     |     |     | (15)  |
| --- | -------------------------- | --- | --- | --- | ---------------- | --- | --- | --- | ---------------------------- | --- | --- | --- | ----- |
| z   | would be identical with y  |     |     |     | in the cases of  |     |     |     |                              |     |     |     |       |
is the least squares estimate of the regression
interpolation and distribution, and would con-
coefficients using the n quarterly observations
sist of observations outside the sample period
in the sample, and
in the case of extrapolation. A linear unbiased
[I-X.
estimator z of z satisfies, for some m X n matrix  -  (X.'V.1X.)'X.'V.]y.
= Y. _X.
| A,  |     |     |     |     |     |     |     |     |     |     |     |     | (16)  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- |
is the n X 1 vector of residuals in the regression
|               | z = Ay. = A (X.  |                                   | +u)  |     |     |     | (5)  |                        |     |     |                    |     |       |
| ------------- | ---------------- | --------------------------------- | ---- | --- | --- | --- | ---- | ---------------------- | --- | --- | ------------------ | --- | ----- |
|               |                  |                                   |      |     |     |     |      | using quarterly data.  |     |     | The estimate (14)  |     | con-  |
| and, with X,  |                  | and u, denoting variables in the  |      |     |     |     |      |                        |     |     |                    |     |       |
sists of two components. The first, X/,S, applies
| regression model for z  |     |     |     | (X,  | and u,  | identical  |     |     |     |     |     |     |     |
| ----------------------- | --- | --- | --- | ---- | ------- | ---------- | --- | --- | --- | --- | --- | --- | --- |
the estimated regression coefficients $9t o the
with X and u in the cases of interpolation and
monthly observations of the explanatory varia-
distribution),
bles X, associated with the vector z to be esti-
E zz)  = E A (X.,8+ u.(Xt,  + u,)]  mated. The second is an estimate of the m X 1
|     |     |     |     | 0.  |     |     | (6)  |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- |
(AX.-Xz),=  vector u, of residuals, obtained by applying the
| The conditions (5) and (6)  |           |     |     |     | imply  |     |      | m X                                                | n matrix  | VYV1  |     |                    | of  |
| --------------------------- | --------- | --- | --- | --- | ------ | --- | ---- | -------------------------------------------------- | --------- | ----- | --- | ------------------ | --- |
|                             |           |     |     |     |        |     |      |                                                    |           |       |     | Euzu.')  (Eu.u.')  |     |
|                             | AX. - Xz  | =   |     |     |        |     |      |                                                    |           |       |     |                    |     |
|                             |           | -;  |     |     |        |     | (7)  | coefficients in the multivariate regression of u,  |           |       |     |                    |     |
Z -Z  = A u. -uz.  (8)  on u., to the estimated residuals u..
This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

| 374                 |     | THE  | REVIEW OF ECONOMICS AND   |     |     |        |       | STATISTICS  |     |     |     |
| ------------------- | --- | ---- | ------------------------- | --- | --- | ------ | ----- | ----------- | --- | --- | --- |
| The estimator (14)  |     |      | is  applicable to inter-  |     |     |        | - z)  |             |     |     |     |
|                     |     |      |                           |     |     | cov(2  |       | =           |     |     |     |
polation of a series of stocks, to distribution of  - V-. V. -'X.)  ) -1
|     |     |     |     |     |     | (X  |     |     | (X.'V  -lX  |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ----------- | --- | --- |
a series of flows, and to extrapolation of series  (X-X'V-1V-)  +  (V7,-V.V-1Vj.  (18)
| of stocks or flows.  |     | The treatments of stocks  |     |     |     |     |     |     |     |     |     |
| -------------------- | --- | ------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
and flows are distinguished only by the matrix
III Estimation of the Covariance Matrix
C used in converting monthly to quarterly data,
of Residuals
| as defined by equation (2).  |     |     |     | For both inter-  |     |     |     |     |     |     |     |
| ---------------------------- | --- | --- | --- | ---------------- | --- | --- | --- | --- | --- | --- | --- |
polation and distribution, the vector z  to be  Like any other generalized  least-square  esti-
estimated is the same as the vector y  of  3n  requires  knowledge
|     |     |     |     |     |     | mator,  | the estimator  |     | (14)  |     |     |
| --- | --- | --- | --- | --- | --- | ------- | -------------- | --- | ----- | --- | --- |
monthly  observations  (mostly  unavailable)  of the covariance matrix V. In practice  V is un-
during the sample period.  For extrapolation,  known,  and  has  to be  estimated  by  assuming
the vector z consists of a few monthly obser-
|     |     |     |     |     |     | some structure  |     |     | to the residuals  | in the monthly  |     |
| --- | --- | --- | --- | --- | --- | --------------- | --- | --- | ----------------- | --------------- | --- |
vations after the sample period, but before a  regression  (1).  A few simple, but perhaps most
quarterly figure becomes available (otherwise,
|     |     |     |     |     |     | useful,  | cases will be briefly treated  |     |     |     | in this sec-  |
| --- | --- | --- | --- | --- | --- | -------- | ------------------------------ | --- | --- | --- | ------------- |
the sample period would be extended and the  tion, since the subject  is a familiar one in con-
problem would be one of interpolation or dis-  nection with the application  of generalized least
| tribution).  |     |     |     |     |     | squares.  |     |     |     |     |     |
| ------------ | --- | --- | --- | --- | --- | --------- | --- | --- | --- | --- | --- |
Note that, except for the defined relation be-  The  simplest  case  is  to  assume  that  the
tween a quarterly series and a monthly series,
|     |     |     |     |     |     | monthly  |     | regression  | residuals  | are  | serially  un-  |
| --- | --- | --- | --- | --- | --- | -------- | --- | ----------- | ---------- | ---- | -------------- |
which is really a matter of specifying the vari-  correlated,  each with variance o-2. In this case,
ables, our method treats interpolation and dis-  V = I..flff, and V=  CC'o-2. For extrapolation,
tribution identically.  Distribution  has  been  V-. =  Euu'  =  0.  For interpolation  and distri-
considered a different problem from interpola-  bution,  V,.  Euu'  C'o-2, where  the  defini-
tion probably because of the idea that the three
|     |     |     |     |     |     | tions of C were given in (2).  |     |     |     | For interpolation,  |     |
| --- | --- | --- | --- | --- | --- | ------------------------------ | --- | --- | --- | ------------------- | --- |
monthly estimates ought to add up to the ob-  one  can  easily  see  that  the  term  (V_.V-1)ui.
served quarterly total, whereas no such require-
|     |     |     |     |     |     | =  C1'i. in  |     | (14)  | assigns  the regression  |     | residual  |
| --- | --- | --- | --- | --- | --- | ------------ | --- | ----- | ------------------------ | --- | --------- |
ment exists in the case of interpolation. This  for (the  beginning  of)  any quarter to  (the be-
distinction is unjustified from the viewpoint of  ginning of)  the first month of that quarter. For
the theory of estimation where a good estimator  distribution, the corresponding term 3CD1U2a llo-
is defined explicitly in terms of  its  sampling  cates  a third of the quarterly  residual  (at  an-
properties. It is certainly possible for one set
|     |     |     |     |     |     | nual rate, say)  |     |     | to each of the three months.  |     |     |
| --- | --- | --- | --- | --- | --- | ---------------- | --- | --- | ----------------------------- | --- | --- |
of monthly estimates to have a smaller sum of  The  second  case  is  to  assume  that  the
squared errors than another, even if its quar-  residuals  follow  a  first-order  auto-
monthly
| terly totals do not match the observed figures  |     |     |     |              |     | regression  |       |     |          |          |       |
| ----------------------------------------------- | --- | --- | --- | ------------ | --- | ----------- | ----- | --- | -------- | -------- | ----- |
| as do the totals from the other.                |     |     |     | However, as  |     |             |       |     | (EEtE =  |          |       |
|                                                 |     |     |     |              |     | ut =        | aut,  | +   | Et       | tst 2).  | (19)  |
a consequence of best linear unbiasedness, our
|            |                                  |     |     |     |     | The autocovariances  |     |     | of ut are well-known  |     | to be  |
| ---------- | -------------------------------- | --- | --- | --- | --- | -------------------- | --- | --- | --------------------- | --- | ------ |
| method of  | estimation does produce monthly  |     |     |     |     |                      |     |     |                       |     |        |
estimates whose quarterly totals equal the ob-
|     |     |     |     |     |     |     |     |     | 1 a a2.  | U-  |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | --- |
V_. = Euu,'
| served, for by  |     | (14)  | and with  |     |     |     |     |     |                |       |     |
| --------------- | --- | ----- | --------- | --- | --- | --- | --- | --- | -------------- | ----- | --- |
|                 |     |       |           |     |     |     |     |     | a  1 a  ..  .  | 3n-2  |     |
VC,
|     |              |     |     |     |     | V = Euu'  |     |     | a2a  1  .  | -3  |     |
| --- | ------------ | --- | --- | --- | --- | --------- | --- | --- | ---------- | --- | --- |
|     | + CVC'V*-,A  |     |     |     |     |           |     | -   |            |     |     |
C=CXf
|                                                 | X.R U. = Y..  |     |                         |     | (17)  |     |     |     | aU-1  |     |     |
| ----------------------------------------------- | ------------- | --- | ----------------------- | --- | ----- | --- | --- | --- | ----- | --- | --- |
| For interpolation, (17)                         |               |     | simply states that the  |     |       |     |     |     |       |     |     |
| quarterly estimates (obtained by selecting the  |               |     |                         |     |       |     |     |     | .,    |     |     |
2
| first,  | fourth,  | seventh,  | .  .  .  , monthly  |     | series)  |     |     |     |       |       |       |
| ------- | -------- | --------- | ------------------- | --- | -------- | --- | --- | --- | ----- | ----- | ----- |
|         |          |           |                     |     |          |     |     |     | 1-a2  | 1-a2  | (20)  |
are the same as the observed quarterly data.
|     |     |     |     |     |     | For the purposes  |     |     | of interpolation  | and distribu-  |     |
| --- | --- | --- | --- | --- | --- | ----------------- | --- | --- | ----------------- | -------------- | --- |
It may be useful to record an expression for
tion, one needs
the covariance matrix of estimation errors, de-
rived by  substituting the  right-hand side  of  V_.V.-1 =  VC'(CVC')-1  = AC'(CAC')-1  (21)
(13)  for A in (9)  and by some further alge-  and for the purpose of extrapolation,  one needs
| braic manipulations,  |     |     |     |     |     | V- V.-'  |     | =   |     |     |     |
| --------------------- | --- | --- | --- | --- | --- | -------- | --- | --- | --- | --- | --- |
(Ecu.')(CVC')-1
This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions

|     |     |     |     | INTERPOLATION  |     | OF TIME  | SERIES  |     |     | 3 75  |
| --- | --- | --- | --- | -------------- | --- | -------- | ------- | --- | --- | ----- |
to a known function of an explanatory variable,
|     |     | Eu,81+  jul.  | EU3n1+ ? U3n  |     |     |     |     |     |     |     |
| --- | --- | ------------- | ------------- | --- | --- | --- | --- | --- | --- | --- |
or of a certain linear combination (possibly the
|     |     | .   | .  .  | C'(CVC')  | -1  |     |     |     |     |     |
| --- | --- | --- | ----- | --------- | --- | --- | --- | --- | --- | --- |
principal component) of the explanatory vari-
|     |     | Eu3'n  +  Ul  | ...  EU3n  | + ,,U3n  |     |     |     |     |     |     |
| --- | --- | ------------- | ---------- | -------- | --- | --- | --- | --- | --- | --- |
ables. V will then be diagonal, and proportional
|     |     |      |     |     |     | to a given matrix. The estimate (14)  |     |     |     | can be  |
| --- | --- | ---- | --- | --- | --- | ------------------------------------- | --- | --- | --- | ------- |
|     |     | a3n  | a2  | a   |     |                                       |     |     |     |         |
computed without difficulty in this case.
|              | =   |           | . . .                    | C'(CAC') -1.  |       |     |                 |     |         |     |
| ------------ | --- | --------- | ------------------------ | ------------- | ----- | --- | --------------- | --- | ------- | --- |
|              |     | a .n+m-.  | am+                      | a             | (22)  |     |                 |     |         |     |
|              |     |           |                          |               |       |     | IV ConcludingR  |     | emarks  |     |
| Either (21)  |     | or (22)   | requires knowledge of a  |               |       |     |                 |     |         |     |
only, and not of o-2.  Once a consistent estimate  By  a  fairly straightforward application of
the theory of best linear unbiased estimation to
of a is obtained, the estimate (14) can be com-
puted, since both jl and u. can then be com-  a linear regressionm  odel, the problems of inter-
|                         |     |     |     |                |     | polation, distribution, and extrapolation of  |     |     |     | a   |
| ----------------------- | --- | --- | --- | -------------- | --- | --------------------------------------------- | --- | --- | --- | --- |
| puted by (15) and (16)  |     |     |     | respectively.  |     |                                               |     |     |     |     |
To obtain a consistent estimate of a, observe  time series by related series can be solved in a
first that the first-order autocorrelation coeffi-  unified fashion.  The resulting estimator (14)
cient of the quarterly residuals is the ratio of  applies to all these cases.
the second element to the first element on the  The usefulness of this method in practice, as
far as the estimation of monthly economic time
| first row of  |     | matrix V  |     | CVC'.  For inter-  |     |     |     |     |     |     |
| ------------- | --- | --------- | --- | ------------------ | --- | --- | --- | --- | --- | --- |
-
polation, C  C,, and this ratio is simply a3.  series is concerned, surely depends on the val-
For distribution, C  =  CD, and this  idity of the regression model assumed, or on
ratio is
easily calculated to be  the possibility of finding related series which
will make the regression model a good approxi-
|     | a5 +  | 2a4 +  | 3a3 +  2a2 +  | a   |       |                     |     |                             |     |     |
| --- | ----- | ------ | ------------- | --- | ----- | ------------------- | --- | --------------------------- | --- | --- |
|     |       |        | +             |     | (23)  | mation to reality.  |     |                             |     |     |
|     | q=    |        |               |     |       |                     |     | Therefore, empirical works  |     |     |
2a2 + 4a + 3
are being conducted to apply the method of this
| Given q, it can be seen that  |     |     |     | (23)  as a poly-  |     |     |     |     |     |     |
| ----------------------------- | --- | --- | --- | ----------------- | --- | --- | --- | --- | --- | --- |
paper to the estimation of observed quarterly
nomial equation in a will provide a unique solu-
and monthly series for the purpose of testing;
tion for a.3 The following iterative method of
comparisonsa re being made with estimates ob-
estimating a can therefore be suggested. Given
tained by more naive methods of interpolation
an initial guess of q, take its cube root as a in
and distribution, including the method of using
| an interpolation problem, or solve (23)   |     |     |     |     | for a  |                         |     |        |                  |     |
| ----------------------------------------- | --- | --- | --- | --- | ------ | ----------------------- | --- | ------ | ---------------- | --- |
|                                           |     |     |     |     |        | only the first term of  |     | (14).  | These empirical  |     |
| in a distribution problem. Then use (20)  |     |     |     |     | and    |                         |     |        |                  |     |
results will be reported in the near future.
(16)  to calculate a set of quarterly regression
| residuals.  |     | From these residuals, compute the  |     |     |     |     |     |     |     |     |
| ----------- | --- | ---------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
first-ordera utocorrelationc oefficienta s the next  REFERENCES
guess of q, and proceed as before.
|     |     |     |     |     |     | [1]  Chang, C.,  | and T.  | Liu,  "Monthly  | Estimates  | of  |
| --- | --- | --- | --- | --- | --- | ---------------- | ------- | --------------- | ---------- | --- |
As a third simple case for estimating V, as-  Certain National Product Components, 1946-49,"
sume that the monthly residuals are serially  this REVIEW,  XXXIII  (Aug. 1951), 219-227.
|     |     |     |     |     |     | [2]  Friedman, M., "The Interpolation of Time Series  |     |     |     |     |
| --- | --- | --- | --- | --- | --- | ----------------------------------------------------- | --- | --- | --- | --- |
uncorrelated, but have variances proportional
by Related Series," Journal of the American Sta-
'To  see this, note that q and a will have the same sign,  tistical Association, 57 (Dec.  1962), 729-757.
since the denominator  of  (23)  is always  positive,  and its  [3]  Goldberger, A. S., "Best Linear Unbiased Predic-
numerator, written as a[ (a' +  2a3  +  a2)  +  a2 +  (a2  +  2a +  tion in the Generalized Linear Regression Model,"
| 1)],  | must have the same sign as a.  |     |     | Assume successively case  |     |     |     |     |     |     |
| ----- | ------------------------------ | --- | --- | ------------------------- | --- | --- | --- | --- | --- | --- |
Journal of the American Statistical Association, 57
| (1)  | 1 >  q >  | 0 and case (2)  | 0 >  | q >  -  1, write (23)  | as a  |     |     |     |     |     |
| ---- | --------- | --------------- | ---- | ---------------------- | ----- | --- | --- | --- | --- | --- |
(June 1962), 369-375.
| polynomial  |     | in a, and one can show,  |     | using Descartes' rule  |     |                                                       |     |     |     |     |
| ----------- | --- | ------------------------ | --- | ---------------------- | --- | ----------------------------------------------------- | --- | --- | --- | --- |
|             |     |                          |     |                        |     | [4]  Liu, T., "A Monthly Recursive Econometric Model  |     |     |     |     |
of signs, that there is only one real root between 0 and one
|               |     |                                          |     |     |     | of  United  | States:  | A  Test  | of  Feasibility,"  | this  |
| ------------- | --- | ---------------------------------------- | --- | --- | --- | ----------- | -------- | -------- | ------------------ | ----- |
| in case (1),  |     | and only one real root between 0 and -1  |     |     |     | in          |          |          |                    |       |
LI  (Feb. 1969), 1-13.
| case (2).  | Hence, the solution for a is unique.  |     |     |     |     | REVIEW,  |     |     |     |     |
| ---------- | ------------------------------------- | --- | --- | --- | --- | -------- | --- | --- | --- | --- |
This content downloaded from 130.113.111.210 on Tue, 10 Dec 2013 15:26:11 PM
All use subject to JSTOR Terms and Conditions