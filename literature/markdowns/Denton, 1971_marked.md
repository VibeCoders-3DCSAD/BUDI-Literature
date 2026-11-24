---
conversion_metadata:
  converted_at: "2026-11-24T04:33:08Z"
  converter_tool: "markitdown"
  converter_version: "0.1.8"
  source_pdf: "Denton, 1971.pdf"
  source_pdf_sha256: "bcf6beda0bd0dc23ee7ed0c147ae70c2f942f67e8f65a2c8d461489446ea1db6"
  page_count: 5
  markdown_char_count: 41812
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

This article was downloaded by: [Michigan State University]
On: 10 February 2015, At: 01:52
Publisher: Taylor & Francis
Informa Ltd Registered in England and Wales Registered Number: 1072954 Registered office: Mortimer House, 37-41
Mortimer Street, London W1T 3JH, UK

Journal of the American Statistical Association
Publication details, including instructions for authors and subscription information:
http://www.tandfonline.com/loi/uasa20

Adjustment of Monthly or Quarterly Series to Annual Totals:
An Approach Based on Quadratic Minimization
Frank T. Denton a
a McMaster University , Hamilton , Ontario
Published online: 05 Apr 2012.

To cite this article: Frank T. Denton (1971) Adjustment of Monthly or Quarterly Series to Annual Totals: An Approach Based on
Quadratic Minimization, Journal of the American Statistical Association, 66:333, 99-102

To link to this article:  http://dx.doi.org/10.1080/01621459.1971.10482227

PLEASE SCROLL DOWN FOR ARTICLE

Taylor & Francis makes every effort to ensure the accuracy of all the information (the “Content”) contained in the
publications on our platform. However, Taylor & Francis, our agents, and our licensors make no representations or
warranties whatsoever as to the accuracy, completeness, or suitability for any purpose of the Content. Any opinions
and views expressed in this publication are the opinions and views of the authors, and are not the views of or endorsed
by Taylor & Francis. The accuracy of the Content should not be relied upon and should be independently verified with
primary sources of information. Taylor and Francis shall not be liable for any losses, actions, claims, proceedings,
demands, costs, expenses, damages, and other liabilities whatsoever or howsoever caused arising directly or indirectly
in connection with, in relation to or arising out of the use of the Content.

This article may be used for research, teaching, and private study purposes. Any substantial or systematic
reproduction, redistribution, reselling, loan, sub-licensing, systematic supply, or distribution in any form to anyone is
expressly forbidden. Terms & Conditions of access and use can be found at http://www.tandfonline.com/page/terms-
and-conditions

---

<!-- PAGE 2 -->

@ Journal of the Amerkan  Statlrtlcal Asaoclation 
March  1971, Volume  66. Number  333 
Theow and Methods Section

Adjustment  of  Monthly  or  Quarterly  Series  to 
Annual Totals:  An  Approach  Based

on  Quadratic  Minimization

FRANK  T.  DENTON*

This  article considers  the problem  of  adjusting  monthly  or  quarterly  time  series 
to  make  them  accord  with  independent  annual  totals  or  averages without  intro- 
ducing  ortiflcial discontinuities. A  general opprooch and some specific procedures 
involving constrained minimization of  a quadratic form  in  the differences between 
revised and  unrevised  series  are proposed.  Some computational  advantages are 
noted. Attention  is given to  the relationships between the adjustment problem and 
earlier  work  by  other authors on the  creation of  monthly or quarterly  series when 
only  annual  figures are available.  An  exomple is provided  to  illustrate the  appli- 
cotion of the proposed  adjustment procedures.

1.  INTRODUCTION 
A  problem  often  encountered  in  the  preparation  of 
economic  time  series  is  that  of  adjusting  monthly  or 
quarterly  values obtained from one source to make them 
accord  with  annual  totals  or  averages  obtained  from 
another.  For  example,  a  frequently  conducted  survey 
restricted  to larger business  establishments  might  be the 
source of  information  on  short-term  (intra-annual)  fluc- 
tuations  of  employment,  output,  profits,  etc.,  while  a 
survey covering all business establishments might provide 
annual figures.  Typically,  one  would  wish  to  make  the 
adjustment in such a way as to distort as little as possible 
the original month-to-month  or quarter-to-quarter  move- 
ments  of  the series. A  simple procedure  is to  distribute 
the discrepancy for a given year among the periods within 
that year,  either in equal amounts or pro r u b .  However, 
if the  discrepancies  are not  uniform  from  year  to year, 
this procedure will introduce an artificial  step or discon- 
tinuity between  the last period of  one year  and the first 
period  of  the next.  The purpose  of  the present  article is 
to  pose  the  adjustment  problem  as  one  of  constrained 
quadratic minimization  and to suggest some specific pro- 
cedures which avoid the difficulty just noted.’

The problem of  adjusting a given monthly or quarterly 
series to accord with  a set of annual figures is related  to 
another problem,  that of  creating a monthly  or quarterly 
series, given only a set of  annual figures. The latter prob-

Frank  T.  Denton is professor  of economics, McMastsr University,  Hamilton.

Ontario.

I The  problem  is widely  recognized  in  govanment  statistical agencies,  and  it 
appeanr  that  a  variety of  specific procedures have  been devised by  government 
statiiaticians and others for coping with it. One approach of  long standing wan  pro- 
p o d  by B d e  [I]. Friedman  (41 hss dealt extensively with a related but different 
problem, that of  interpolating time series by employing other aeries which are cor- 
related  with them.  Friedman  does not  deal in  any detail  with the problem of  02- 
locating annuel totals or averages among months or ~uartars, which ia the problem 
to which the present artiile is addrsssed.

lem has been explored by Lisman and Sandee  [ 6 ] ,  Glejser 
[ 5 ] ,  and  Boot,  Feibes  and  Lisman  [2].  I n   particular, 
Boot,  Feibes  and  Lisman  have  suggested  an  approach 
which, in essence, may be viewed as a special application 
of the general  approach to the adjustment problem  that 
is proposed here. This matter is taken up in Section 4.

2.  FORMULATION  OF  THE  PROBLEM  AND  A 
GENERAL  APPROACH  TO  ITS  SOLUTION

Assume that we  are concerned with intra-annual  time 
periods of  which there are k per  year, k being an integer. 
Let  the time series of  interest  cover  m years  and consist 
of  n=mk  values.  The original  values  are  represented  in 
column-vector  form  by  z =   [zl z2 . . . z,]’.  Assume  also 
that we have,  from  a  different  source,  a  set of  m annual 
totals2 represented  by  y =   [yl yz . . . y,]’. 
The  problem 
is to adjust the original  vector  z  to obtain  a  new vector 
*  z,]’  by a  method  which  (a)  minimizes the 
z =   [z’  $2 
distortion  of  the  original  series,  in  some  sense,  and  (b) 
satisfies the condition that the k  values of  the new series 
within  each  year  sun1 to the given  annual  total for that 
year.  More  formally,  we  specify  a  penalty  function, 
p ( z ,  z ) ,  and express the problem  as that of choosing z so 
as to minimize p ( z ,  z )  subject to

*

Consider the class of  penalty  functions represented  by 
(z-z)’A(z-z),  a  quadratic  form  in  the  differences be- 
tween  the  original  and  adjusted  time-series  values,  A 
being a symmetric n X n  nonsingular matrix to be specified 
later.  We set up a  Lagrangian  expression and write

u  = (z  - z)‘A(z - 2 )   - 2A’(y  - B’z)

(2.1)

where

L O  o . . . j J

I  It will be seeumed henceforth that the annual figures are in the form of  tolab. 
This meam aimply that if  the original annual figures were averages, they will have 
bwn c o n d  to totaka by multiplying by k.

99

---

<!-- PAGE 3 -->

100

Journal of  the  American  Statistical Association,  March  1971

j  being  a  k-dimensional  column  vector  in  which  each 
element is unity and o being  a k-dimensional  null column 
vector.  B  is  n X m .  The  penalty-minimizing  solution  is 
obtained  by taking partial derivatives  of  u with respect 
to  the elements  of  x  and  A,  equating  them to zero,  and 
solving.  For  convenience,  we  write  r = y - B'z  for  the 
vector  of  discrepancies  between  the  two  sets of  annual 
totals and express the solution in the form

annual  constraints,  is  now  (x-z)'D'D(x-z). 
A = D'D.

I n   short,

It  is  also  possible  to  specify  the  penalty  function in 
terms  of  the  differences between  the  second  or  higher- 
the  original  and  adjusted  series. 
order  differences  of 
Specifying the function in general form,

where I  is the  m X m  identity matrix and 0  is the m X m  
null  matrix.  (It  is  assumed,  of  course,  that  the second- 
order conditions necessary for the solution to be a  mini- 
mum are satisfied.) Using a well-known result for deriving 
the inverse  of  a  partitioned matrix, the solution  for  x  is 
then  found  t o  be x=z+Cr,  where  C=A-lB(B'A-'B)-l. 
Thus the adjusted values are equal to the original values 
plus linear combinations of  the discrepancies between the 
two sets of  annual totals.

3.  SOME  SPECIFIC  SOLUTIONS 
Suppose,  first,  that  A  is  the  identity  matrix,  which 
means that we are minimizing the sum of  squares  of  the 
simple differences between thCe original and revised values. 
I n  this case, C = l / k  B, implying that the penalty function 
is  minimized  b y  distributing  the  discrepancy  for  each 
year  in  equal amounts among the  k periods  within  the 
year. As noted before, this results, in general, in a spurious 
step or discontinuity  between the last period of  one year 
and the first period of  the next.  Clearly, A = I  is likely to 
be a bad specification.

A  more  appealing  possibility  is  to  employ  a  penalty 
function based  on the differences between the jirst  difer- 
ences of  the original and adjusted series:

If  A  is  defined  as  a  backward  difference  operator  (e.g., 
Axt = Z ~ - - X ~ - ~ ) ,  
the penalty function will include the term 
A(z1-zl)  = (xl-zl)  - (zo-zo), the subscript  o  referring  to 
the last  period  of  the year preceding  year  1. Period  o  is 
outside the range over which the series is to be adjusted 
and we  may take  xo and zo as equal and write  A(xl-zl) 
(It is  assumed  that  no  adjustments are to  be 
=z1-z1. 
made  to  the  original  series  for  years  outside  the  range 
from  year  1  to  year  m, inclusive.)  The vector  of  (back- 
ward) f i s t  differences may then be expressed  as D ( z - z ) ,  
where D is an n X n  matrix given b y

1  0

o . . .   0 
1  o . . .   0

0

0

0

0

0 . . . - 1

where  Ah  is  the  hth-diff ererice  operator.  Eliminating 
from the penalty function all values  outside  the adjust- 
. . , 1 -h,  the 
ment range by setting xt = zt for t = 0,  - 1, 
vector of  hth differences is found by h successive applica- 
tions  of  the  D  matrix:  DD  . . . D ( x - z ) ,   so  that  A 
=DID'  . . . D'D  . . . DD.

One of  the attractive features of  the foregoing approach 
is  that  the  matrices  have  some  convenient  properties 
which make them easy to work with.  Let R be an upper 
triangular matrix in which every element on or above the 
principal diagonal is 1 and every element below the prin- 
cipal  diagonal  is  zero.  Using  the  result  D-I  = R',  which 
may  be  verified  by  inspection,  it  is  easily  shown  that 
(DID)-'  = R'R,  (D'D'DD)-l  = R'(D'D)-lR,  etc.,  each  in- 
verse  in the series being obtained from  the previous one 
by premultiplying by R'  and post-multiplying  by R .  This 
makes it unnecessary to invert A ,  which is an n X n  matrix 
and may be very large.  For example, if  A = D'D,  we can 
write the inverse immediately :

A-'  = (D'U)-l  = I 1  2  3

.

.

.

I
*
*  . 3  .

(3.4)

Of  course,  the  calculations  still require  the  inversion  of 
the m X m  matrix B'A-'B.  However,  this is a  much  less 
formidable  task  than  inverting an n X n  matrix,  as  one 
would have to do if  the A  matrix were less well behaved. 
For  example,  if  one  were  working  with  25  years  of 
monthly data, the A  matrix would  be  300x300 whereas 
B'A-'B  would be only 25 X 2 5 . 3

4.  THE  PROBLEM  O F   CREATING  A  SERIES  AS  A 
SPECIAL  CASE  OF  THE  ADJUSTMENT  PROBLEM

As  noted  already,  several authors have dealt with  the 
problem of  generating a monthly or quarterly series, given 
only  a  set of  annual totals.  I n  particular,  Boot,  Feibes, 
and Lisman  [2] have suggested  that a reasonable  proce- 
dure is to choose values for the series such that the sum 
of  squares  of  either  the  first  or  second  differences  is  a 
minimum,  subject to the annual constraints.  To see the 
relationship  of  this procedure  to  the  adjustment proce- 
dure  described  earlier,  first  let the  original  series to  be 
adjusted  have  constant  values: zt=zt--l  for  all  relevant

The  quadratic  form  to  be  minimized,  subject  to  the

I  For further diacuesios of computational simpli6cations. nee  [3].

---

<!-- PAGE 4 -->

Adjustment of Monthly or  Quarterly  Series

101

ILLUSTRATIVE  EXAMPLES  INVOLVING  ADJUSTMENT  OF  ARTIFICIAL  SERIES  OF  5  YEARS’  DURATION  BASED’ 
ON ALTERNATWE  SP EClFlCAT/ONS  OF  QUADRATIC  PENALTY  FUNCTION  A N D   USING  BACK WARD  DIFFERENCES

Year  and 
q u a r t e r

O r i g i n a l  
series

--

Adjusted  series  based  on  p e n a l t y   f u n c t i o n   involving--

A ( x - Z )

A‘  (x-  z)  A 3  (x-z)

x-  z 
( T I

Year  1 -  1Q 
2 4  
3 4  
44 
Year  2  -  1Q 
2 4  
34 
4 4

Year  3  -  1Q 
2 4  
3 4  
4 4  
Year  4  -  1Q 
2 4  
34 
4 4

Year  5  -  1Q 
2 4  
3 4  
4 4

50 
100 
150 
100

50 
100 
150 
100

50 
100 
150 
100

50 
100 
150 
100

50 
100 
150 
100

75 
125 
175 
125

50 
100 
150 
100

25 
75 
125 
75

50 
100 
150 
100

75 
125 
175 
125

67 
127 
180 
126

65 
105 
145 
85

27 
73 
123 
78

37 
96 
154 
112

69 
124 
178 
129

62 
125 
182 
130

70 
106 
142 
8 1

24 
72 
124 
80

38 
96 
155 
112

68 
123 
178 
132

59 
123 
184 
134

74 
107 
141 
78

22 
7 1  
125 
81

39 
96 
154 
111

67 
123 
178 
132

56 
122 
200 
122

50 
100 
150 
100

44 
78 
100 
78

50 
100 
150 
100

56 
122 
200 
122

57 
124 
194 
125

58 
107 
146 
89

40 
74 
109 
77

43 
94 
153 
110

58 
123 
190 
129

55 
122 
194 
129

6 1  
109 
145 
85

39 
73 
110 
78

43 
94 
154 
110

58 
121 
189 
13 1

54 
120 
195 
132

62 
111 
144 
83

38 
72 
111 
79

43 
94 
153 
110

58 
122 
190 
130

values  of  t.  Then Z [ A ( ~ , - Z , ) ] ~ = Z ( A Z ~ ) ~ .  Again,  if  the 
original  series has constant Iirst  differences  (Az, = Az,-,), 
then  Z [ A 2 ( x t - ~ J ] 2 =  Z(A2sJ2. Thus  the  first-difference 
and  second-diff erence  versions  of  the  penalty  function 
already  proposed  for  adjusting  a  series  reduce  to  the 
penalty functions proposed  by Boot,  Feibes, and Lisman 
for  creating  a  series  in  cases  where  there  exist  no  initial 
estimates of  monthly  or quarterly movements other than 
a possible estimate of  linear trend.

5.  ALTERNATIVE  SPECIFICATIONS  O F  THE 
PENALTY  FUNCTION

The penalty function for the adjustment problem  can 
be specified in terms of  proportionate differences between 
the original and revised series instead of  arithmetic differ- 
ences. (This might be preferred sometimes on the grounds 
that larger values in the original series should bear a com- 
mensurately  larger share of  the adjustment burden.)  We 
define the proportionate difference in period t as (x,-zr)/zr. 
Letting Z be the n X n diagonal matrix with diagonal ele- 
ments zl,  22,  .  . . , zn, the  new  penalty  function can  be 
written  in  the  form  ( ~ - z ) ’ Z - ~ A Z - ~ ( Z - Z ) .  We  now 
minimize

u = (x - z)’Z-’AZ-’(x  - z )   - 2X’(y  - B’.r)

(5.1)

with respect to the elements of  2 and X  and, following the 
same  route  as  in  Section  2,  obtain  the  result  x 
= z+ZA-lZB(B’ZA-’ZB)-lr. It  may  be  noted  that 
whereas before the adjustment coefficients were  indepen- 
dent of  the values oi the particular series being adjusted, 
this is no longer the case.

Another  type  of  respecification  involves  defining  the 
difference  operator A  (more generally,  A*)  as  a  forward 
operator  (e.g., Axt = ~ ~ + ~ - s , ) .  
The foregoing development 
has been based on the use of  a backward  difference oper- 
ator, but can easily be  adapted to the case of  a forward 
~ p e r a t o r . ~

6.  A N   ILLUSTRATIVE  EXAMPLE

By way of  illustration, the table displays the results of 
adjusting a five-year  artificial quarterly series to a  set of 
artificial  annual  totals,  using  backward  differences  and 
various specifications of  the penalty function. The artifi-

4  A  case  can  also  be  made  for  averaging  the  adjustment  coefficients  bared  on 
backward and  forward differences in some circumstancas.  Discussion  of the  use  01 
backward, forward, or  average coefficients is contained in  [?I.

---

<!-- PAGE 5 -->

102

Journal of the  American  Statistical Association,  March  1971

cia1 series chosen for this purpose has a regular  and pro- 
nounced seasonal pattern but otherwise is invariant from 
year to year. It has values 50,100,150, and 100 in the four 
calendar quarters, so that the series sums to 400 in each 
year.  The annual totals to which the series is  to be  ad- 
justed  are assumed to be  500, 400, 300, 400, and 500 in 
the five successive years.  Additional illustrative  material 
is provided in  [3].

REFERENCES 
[l] Bassie, V. Lewis, “Interpolation Formulae for the Adjustment 
of  Index Numbers,” Paper presented  a t  the Annual  Meetings 
of the American Statistical  Association,  December  1939. 
[2]  Boot,  J. C.  G.,  Feibes,  W.  and  Lisman,  J.  H.  C.,  “Further

Methods  of  Derivation  of  Quarterly  Figures  from Annual 
Data, ” Applied  Statistics,  16, No.  1 (1967), 65-75.

[3] Denton,  Frank  T., “Quadratic Minimization  Procedures for 
Adjusting  Monthly or Quarterly Time Series to Independent 
Annual  Totals,  McMaster  University  Department of  Eco- 
nomics Working Paper 70-01, January 1970 (unpublished). 
[4]  Friedman,  Milton,  “The  Interpolation  of  Time  Series  by 
Related  Series, ” Journal  of the  American Statistical  Associa- 
tion, 57 (December 1962), 729-57.

[5] Glejser,  H., “Une Mdthode  d’fivaluation de Donndes  Men- 
suelles  ii  Partir  d’Indices  Trimestriels  ou  Annuels, ”  cahkT8 
lhonomipue8 de Bruzelles, No. 19 (1966), 10 Trimestre, 45-54. 
[6] Lisman,  J. H. C.  and  Sandee,  J., ‘Derivation  of  Quarterly 
Figures  from  Annual  Data,”  Applied  Stdistics,  13, N O .  2 
(1964), 87-90.

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

This article was downloaded by: [Michigan State University]
On: 10 February 2015, At: 01:52
Publisher: Taylor & Francis
Informa Ltd Registered in England and Wales Registered Number: 1072954 Registered office: Mortimer House, 37-41
Mortimer Street, London W1T 3JH, UK
Journal of the American Statistical Association
Publication details, including instructions for authors and subscription information:
http://www.tandfonline.com/loi/uasa20
Adjustment of Monthly or Quarterly Series to Annual Totals:
An Approach Based on Quadratic Minimization
Frank T. Denton a
a McMaster University , Hamilton , Ontario
Published online: 05 Apr 2012.
To cite this article: Frank T. Denton (1971) Adjustment of Monthly or Quarterly Series to Annual Totals: An Approach Based on
Quadratic Minimization, Journal of the American Statistical Association, 66:333, 99-102
To link to this article: http://dx.doi.org/10.1080/01621459.1971.10482227
PLEASE SCROLL DOWN FOR ARTICLE
Taylor & Francis makes every effort to ensure the accuracy of all the information (the “Content”) contained in the
publications on our platform. However, Taylor & Francis, our agents, and our licensors make no representations or
warranties whatsoever as to the accuracy, completeness, or suitability for any purpose of the Content. Any opinions
and views expressed in this publication are the opinions and views of the authors, and are not the views of or endorsed
by Taylor & Francis. The accuracy of the Content should not be relied upon and should be independently verified with
primary sources of information. Taylor and Francis shall not be liable for any losses, actions, claims, proceedings,
demands, costs, expenses, damages, and other liabilities whatsoever or howsoever caused arising directly or indirectly
in connection with, in relation to or arising out of the use of the Content.
This article may be used for research, teaching, and private study purposes. Any substantial or systematic
reproduction, redistribution, reselling, loan, sub-licensing, systematic supply, or distribution in any form to anyone is
expressly forbidden. Terms & Conditions of access and use can be found at http://www.tandfonline.com/page/terms-
and-conditions

@ Journal of the Amerkan Statlrtlcal Asaoclation
March 1971, Volume 66. Number 333
Theow and Methods Section
of Monthly or
|     |     | Adjustment  |     |     |     |     | Quarterly Series to  |     |     |     |
| --- | --- | ----------- | --- | --- | --- | --- | -------------------- | --- | --- | --- |
Annual Totals: An Approach
Based
on  Quadratic Minimization
| FRANK T.  | DENTON*  |     |     |     |     |     |     |     |     |     |
| --------- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
This article considers the problem of adjusting monthly or quarterly time series  lem has been explored by Lisman and Sandee [6],G  lejser
to make them accord with independent annual totals or averages without intro-  [5], and Boot,  Feibes  and Lisman  [2]. In particular,
ducing ortiflcial discontinuities. A general opprooch and some specific procedures
|     |     |     |     |     | Boot,  | Feibes and Lisman have suggested  |     |     | an approach  |     |
| --- | --- | --- | --- | --- | ------ | --------------------------------- | --- | --- | ------------ | --- |
involving constrained minimization of a quadratic form in the differences between
which, in essence, may be viewed as a special application
revised and unrevised series are proposed. Some computational advantages are
 5102 yraurbeF 01 25:10 ta ]ytisrevinU etatS nagihciM[ yb dedaolnwoD
noted. Attention is given to the relationships between the adjustment problem and  of the general approach to the adjustment problem that
earlier work by other authors on the creation of monthly or quarterly series when  is proposed here. This matter is taken up in Section 4.
only annual figures are available. An exomple is provided to illustrate the appli-
cotion of the proposed adjustment procedures.  2. FORMULATION OF THE PROBLEM AND  A
|     | 1. INTRODUCTION  |     |     |     |     | GENERAL APPROACH TO  |     | ITS SOLUTION  |     |     |
| --- | ---------------- | --- | --- | --- | --- | -------------------- | --- | ------------- | --- | --- |
A problem  often  encountered  in  the preparation  of  Assume that we are concerned with intra-annual time
economic time series is that of  adjusting  monthly  or  periods of which there are k per year, k being an integer.
|     |     |     |     |     | Let the time series of  |     | interest cover m years and consist  |     |     |     |
| --- | --- | --- | --- | --- | ----------------------- | --- | ----------------------------------- | --- | --- | --- |
quarterly values obtained from one source to make them
accord  with  annual  totals or  averages obtained  from  of n=mk values. The original values are represented in
|           |               |                |            |         | column-vector  | form  | by z=  | [zl z2 . . . z,]’.  | Assume also  |     |
| --------- | ------------- | -------------- | ---------- | ------- | -------------- | ----- | ------ | ------------------- | ------------ | --- |
| another.  | For example,  | a  frequently  | conducted  | survey  |                |       |        |                     |              |     |
restricted to larger business establishments might be the  that we have, from a different source, a set of  m annual
source of  information on short-term  (intra-annual)  fluc-  totals2 represented by y= [yl yz . . . y,]’.  The problem
is to adjust the original vector z to obtain a new vector
| tuations of  | employment,  | output, profits,  | etc.,  | while a  |     |     |     |     |     |     |
| ------------ | ------------ | ----------------- | ------ | -------- | --- | --- | --- | --- | --- | --- |
survey covering all business establishments might provide  z= [z’ $2  z,]’  by a method which (a) minimizes the
*  *
annual figures. Typically, one would wish to make the  distortion of  the original series, in some sense, and (b)
adjustment in such a way as to distort as little as possible  satisfies the condition that the k values of  the new series
the original month-to-month or quarter-to-quarter move-  within each year sun1 to the given annual total for that
|           |                                                  |     |     |     | year.  | More  formally,  | we  | specify  a  penalty  |     | function,  |
| --------- | ------------------------------------------------ | --- | --- | --- | ------ | ---------------- | --- | -------------------- | --- | ---------- |
| ments of  | the series. A simple procedure is to distribute  |     |     |     |        |                  |     |                      |     |            |
the discrepancy for a given year among the periods within  p(z, z), and express the problem as that of choosing z so
that year, either in equal amounts or pro rub. However,  as to minimize p(z,z ) subject to
if the discrepancies are not uniform from year to year,
this procedure will introduce an artificial step or discon-
tinuity between the last period of  one year and the first  Consider the class of penalty functions represented by
period of the next. The purpose of  the present article is  (z-z)’A(z-z),  a quadratic form in the differences be-
| to pose the adjustment problem  |     |     | as one of  constrained  |     |        |               |               |              |          |     |
| ------------------------------- | --- | --- | ----------------------- | --- | ------ | ------------- | ------------- | ------------ | -------- | --- |
|                                 |     |     |                         |     | tween  | the original  | and adjusted  | time-series  | values,  | A   |
quadratic minimization and to suggest some specific pro-  being a symmetric n Xn nonsingular matrix to be specified
cedures which avoid the difficulty just noted.’
later. We set up a Lagrangian expression and write
The problem of adjusting a given monthly or quarterly
|     |     |     |     |     |     | u = (z - z)‘A(z -  |     | - 2A’(y  | - B’z)  | (2.1)  |
| --- | --- | --- | --- | --- | --- | ------------------ | --- | -------- | ------- | ------ |
series to accord with a set of annual figures is related to  2)
another problem, that of creating a monthly or quarterly
where
series, given only a set of annual figures. The latter prob-
Frank T. Denton is professor of economics, McMastsr University, Hamilton.
Ontario.
I The problem is widely recognized in govanment statistical agencies, and it
appeanr that a variety of specific procedures have been devised by government
statiiaticians and others for coping with it. One approach of long standing wan pro-
|     |     |     |     |     |     |     |     | L O |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
podb y B d e [ I]. Friedman (41 hss dealt extensively with a related but different  o . . . j J
problem, that of interpolating time series by employing other aeries which are cor-
related with them. Friedman does not deal in any detail with the problem of 02-  I It will be seeumed henceforth that the annual figures are in the form of tolab.
locating annuel totals or averages among months or ~uartarsw, hich ia the problem  This meam aimply that if the original annual figures were averages, they will have
to which the present artiile is addrsssed.
|     |     |     |     |     | bwn c | o n dto  totaka by multiplying by k.  |     |     |     |     |
| --- | --- | --- | --- | --- | ----- | ------------------------------------- | --- | --- | --- | --- |
99

100 Journal of the American Statistical Association, March 1971
j being a k-dimensional column vector in which each annual constraints, is now (x-z)'D'D(x-z). In short,
element is unity and o being a k-dimensional null column A = D'D.
vector. B is nXm. The penalty-minimizing solution is It is also possible to specify the penalty function in
obtained by taking partial derivatives of u with respect terms of the differences between the second or higher-
to the elements of x and A, equating them to zero, and order differences of the original and adjusted series.
solving. For convenience, we write r = y - B'z for the Specifying the function in general form,
vector of discrepancies between the two sets of annual
totals and express the solution in the form
where Ah is the hth-diff ererice operator. Eliminating
from the penalty function all values outside the adjust-
where I is the mXm identity matrix and 0 is the mXm ment range by setting xt = zt for t = 0, - 1, . . , 1- h, the
null matrix. (It is assumed, of course, that the second- vector of hth differences is found by h successive applica-
order conditions necessary for the solution to be a mini- tions of the D matrix: DD . . . D(x-z), so that A
mum are satisfied.) Using a well-known result for deriving =DID' . . . D'D . . . DD.
the inverse of a partitioned matrix, the solution for x is One of the attractive features of the foregoing approach
then found to be x=z+Cr, where C=A-lB(B'A-'B)-l. is that the matrices have some convenient properties
Thus the adjusted values are equal to the original values which make them easy to work with. Let R be an upper
plus linear combinations of the discrepancies between the triangular matrix in which every element on or above the
two sets of annual totals. principal diagonal is 1 and every element below the prin-
cipal diagonal is zero. Using the result D-I = R', which
3. SOME SPECIFIC SOLUTIONS may be verified by inspection, it is easily shown that
Suppose, first, that A is the identity matrix, which (DID)-' = R'R, (D'D'DD)-l = R'(D'D)-lR, etc., each in-
means that we are minimizing the sum of squares of the verse in the series being obtained from the previous one
simple differences between thCe original and revised values. by premultiplying by R' and post-multiplying by R. This
In this case, C = l/k B, implying that the penalty function makes it unnecessary to invert A, which is an n Xn matrix
is minimized by distributing the discrepancy for each and may be very large. For example, if A = D'D, we can
year in equal amounts among the k periods within the write the inverse immediately :
year. As noted before, this results, in general, in a spurious
step or discontinuity between the last period of one year
and the first period of the next. Clearly, A =I is likely to
I
be a bad specification. A-' = (D'U)-l = 1 . 2 . 3 . * . 3 * I. (3.4)
A more appealing possibility is to employ a penalty
function based on the differences between the jirst difer-
ences of the original and adjusted series:
Of course, the calculations still require the inversion of
the mXm matrix B'A-'B. However, this is a much less
If A is defined as a backward difference operator (e.g., formidable task than inverting an nXn matrix, as one
Axt = Z~--X~-t~he) ,p enalty function will include the term would have to do if the A matrix were less well behaved.
A(z1-zl) = (xl-zl) - (zo-zo), the subscript o referring to For example, if one were working with 25 years of
the last period of the year preceding year 1. Period o is monthly data, the A matrix would be 300x300 whereas
outside the range over which the series is to be adjusted B'A-'B would be only 25 X25.3
and we may take xo and zo as equal and write A(xl-zl)
=z1-z1. (It is assumed that no adjustments are to be 4. THE PROBLEM OF CREATING A SERIES AS A
made to the original series for years outside the range SPECIAL CASE OF THE ADJUSTMENT PROBLEM
from year 1 to year m, inclusive.) The vector of (back- As noted already, several authors have dealt with the
ward) fist differences may then be expressed as D(z-z), problem of generating a monthly or quarterly series, given
where D is an n Xn matrix given by only a set of annual totals. In particular, Boot, Feibes,
1 0 o . . . 0 0 and Lisman [2] have suggested that a reasonable proce-
dure is to choose values for the series such that the sum
o . . .
1 0 0 of squares of either the first or second differences is a
minimum, subject to the annual constraints. To see the
relationship of this procedure to the adjustment proce-
dure described earlier, first let the original series to be
0 0 0 . . . - 1 adjusted have constant values: zt=zt--l for all relevant
The quadratic form to be minimized, subject to the
I For further diacuesios of computational simpli6cations. nee [3].
5102
yraurbeF
01
25:10
ta
]ytisrevinU
etatS
nagihciM[
yb
dedaolnwoD

| Adjustment of Monthly or Quarterly Series  |     |     |     |     |     |     |     |     |     | 101  |
| ------------------------------------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- |
ILLUSTRATIVE EXAMPLES INVOLVING ADJUSTMENT  OF  ARTIFICIAL  SERIES OF  5  YEARS’  DURATION BASED’
ON ALTERNATWE SP EClFlCAT/ONS OF  QUADRATIC PENALTY FUNCTION AND USING BACK WARD DIFFERENCES
Year and  Original  --  Adjusted series based on penalty function involving--
| quarter  |     | series  |     |     |     |     |     |     |     |     |
| -------- | --- | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
x- z
|     |     |     |     | A(x-Z)  | A‘  (x- z)  | A3 (x-z)  | ( T I   |     |     |     |
| --- | --- | --- | --- | ------- | ----------- | --------- | ------- | --- | --- | --- |
-
| Year  1  | 1Q  | 50   | 75   | 67   | 62   | 59   | 56   | 57   | 55   | 54   |
| -------- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|          | 24  | 100  | 125  | 127  | 125  | 123  | 122  | 124  | 122  | 120  |
|          |     | 150  | 175  | 180  | 182  | 184  | 200  | 194  | 194  | 195  |
34
|     | 44  | 100  | 125  | 126  | 130  | 134  | 122  | 125  | 129  | 132  |
| --- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
-
| Year 2  | 1Q  | 50   | 50   | 65   | 70   | 74   | 50   | 58   | 61   | 62   |
| ------- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|         |     | 100  | 100  | 105  | 106  | 107  | 100  | 107  | 109  | 111  |
24
|     |     | 150  | 150  | 145  | 142  | 141  | 150  | 146  | 145  | 144  |
| --- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
34
|              | 44  | 100  | 100  | 85  | 81  | 78  | 100  | 89  | 85  | 83  |
| ------------ | --- | ---- | ---- | --- | --- | --- | ---- | --- | --- | --- |
| Year 3 - 1Q  |     | 50   | 25   | 27  | 24  | 22  | 44   | 40  | 39  | 38  |
 5102 yraurbeF 01 25:10 ta ]ytisrevinU etatS nagihciM[ yb dedaolnwoD
|     |     | 100  | 75  | 73  | 72  | 71  | 78  | 74  | 73  | 72  |
| --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- |
24
|     |     |      |      |      |      |      |      |      | 110  | 111  |
| --- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|     | 34  | 150  | 125  | 123  | 124  | 125  | 100  | 109  |      |      |
|     | 44  | 100  | 75   | 78   | 80   | 81   | 78   | 77   | 78   | 79   |
-
| Year 4  | 1Q  | 50   | 50   | 37  | 38  | 39  | 50   | 43  | 43  | 43  |
| ------- | --- | ---- | ---- | --- | --- | --- | ---- | --- | --- | --- |
|         |     | 100  | 100  | 96  | 96  | 96  | 100  | 94  | 94  | 94  |
24
|         |       |      |      |      |      |      |      |      | 154  | 153  |
| ------- | ----- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|         | 34    | 150  | 150  | 154  | 155  | 154  | 150  | 153  |      |      |
|         | 44    | 100  | 100  | 112  | 112  | 111  | 100  | 110  | 110  | 110  |
| Year 5  | - 1Q  | 50   | 75   | 69   | 68   | 67   | 56   | 58   | 58   | 58   |
|         |       | 100  | 125  | 124  | 123  | 123  | 122  | 123  | 121  | 122  |
24
|     | 34  | 150  | 175  | 178  | 178  | 178  | 200  | 190  | 189   | 190  |
| --- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----- | ---- |
|     | 44  | 100  | 125  | 129  | 132  | 132  | 122  | 129  | 13 1  | 130  |
values of  t. Then Z[A(~,-Z,)]~=Z(AZ~)A~g.a in, if  the  u = (x - z)’Z-’AZ-’(x  - z) - 2X’(y - B’.r)
(5.1)
original series has constant Iirst differences (Az, = Az,-,),
with respect to the elements of 2 and X and, following the
then Z [A2(xt-~J]2=Z (A2sJ2. Thus the first-difference
and second-diff erence versions of  the penalty function  same  route  as  in  Section  2,  obtain  the  result  x
|          |           |                |            |                 | = z+ZA-lZB(B’ZA-’ZB)-lrI.t  may  |     |     |     | be  noted  | that  |
| -------- | --------- | -------------- | ---------- | --------------- | -------------------------------- | --- | --- | --- | ---------- | ----- |
| already  | proposed  | for adjusting  | a  series  | reduce  to the  |                                  |     |     |     |            |       |
whereas before the adjustment coefficients were indepen-
penalty functions proposed by Boot, Feibes, and Lisman
dent of the values oi the particular series being adjusted,
for creating a series in cases where there exist no initial
this is no longer the case.
estimates of monthly or quarterly movements other than
a possible estimate of linear trend.  Another type of  respecification  involves defining the
|     |     |     |     |     | difference operator A  |     | (more generally, A*) as a forward  |     |     |     |
| --- | --- | --- | --- | --- | ---------------------- | --- | ---------------------------------- | --- | --- | --- |
5. ALTERNATIVE SPECIFICATIONS OF THE  operator (e.g., Axt = ~~+~-sT,h)e. f oregoing development
PENALTY FUNCTION  has been based on the use of a backward difference oper-
|     |     |     |     |     | ator, but can easily be adapted to the case of  |     |     |     | a forward  |     |
| --- | --- | --- | --- | --- | ----------------------------------------------- | --- | --- | --- | ---------- | --- |
The penalty function for the adjustment problem can
| be specified in terms of proportionate differences between  |     |     |     |     | ~perator.~  |     |     |     |     |     |
| ----------------------------------------------------------- | --- | --- | --- | --- | ----------- | --- | --- | --- | --- | --- |
the original and revised series instead of arithmetic differ-
6. AN ILLUSTRATIVE EXAMPLE
ences. (This might be preferred sometimes on the grounds
that larger values in the original series should bear a com-  By way of illustration, the table displays the results of
adjusting a five-year artificial quarterly series to a set of
mensurately larger share of the adjustment burden.) We
artificial annual totals, using backward differences and
define the proportionate difference in period t as (x,-zr)/zr.
Letting Z be the n X n diagonal matrix with diagonal ele-  various specifications of the penalty function. The artifi-
. . . , zn, the new penalty function can be
| ments zl,  | 22,  |     |     |     |     |     |     |     |     |     |
| ---------- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
written  in  the  form  (~-z)’Z-~AZ-~(Z-ZW).e   now  4 A case can also be made for averaging the adjustment coefficients bared on
minimize  backward and forward differences in some circumstancas. Discussion of the use 01
|     |     |     |     |     | backward, forward, or average coefficients is contained in  |     |     |     | [?I.  |     |
| --- | --- | --- | --- | --- | ----------------------------------------------------------- | --- | --- | --- | ----- | --- |

102 Journal of the American Statistical Association, March 1971
cia1 series chosen for this purpose has a regular and pro- Methods of Derivation of Quarterly Figures from Annual
nounced seasonal pattern but otherwise is invariant from Data, ” Applied Statistics, 16, No. 1 (1967), 65-75.
year to year. It has values 50,100,150, and 100 in the four [3]D enton, Frank T., “Quadratic Minimization Procedures for
Adjusting Monthly or Quarterly Time Series to Independent
calendar quarters, so that the series sums to 400 in each
Annual Totals, McMaster University Department of Eco-
year. The annual totals to which the series is to be ad- nomics Working Paper 70-01,J anuary 1970 (unpublished).
justed are assumed to be 500, 400, 300, 400, and 500 in [4] Friedman, Milton, “The Interpolation of Time Series by
the five successive years. Additional illustrative material Related Series, ” Journal of the American Statistical Associa-
is provided in [3]. tion, 57 (December 1962), 729-57.
[5] Glejser, H., “Une Mdthode d’fivaluation de Donndes Men-
REFERENCES suelles ii Partir d’Indices Trimestriels ou Annuels, ” cahkT8
[l] Bassie, V. Lewis, “Interpolation Formulae for the Adjustment lhonomipue8 de Bruzelles, No. 19 (1966), 10 Trimestre, 45-54.
of Index Numbers,” Paper presented at the Annual Meetings [6] Lisman, J. H. C. and Sandee, J., ‘Derivation of Quarterly
of the American Statistical Association, December 1939. Figures from Annual Data,” Applied Stdistics, 13, NO. 2
[2] Boot, J. C. G., Feibes, W. and Lisman, J. H. C., “Further (1964),8 7-90.
5102
yraurbeF
01
25:10
ta
]ytisrevinU
etatS
nagihciM[
yb
dedaolnwoD