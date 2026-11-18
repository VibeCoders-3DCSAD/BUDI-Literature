---
conversion_metadata:
  converted_at: "2026-11-18T13:48:35Z"
  converter_tool: "markitdown"
  converter_version: "0.1.9"
  source_pdf: "Pradipta et al., 2024.pdf"
  source_pdf_sha256: "fba3614e36f83b9c2a789e47c1753ab8ba835e5f36e0628e24d075292638f157"
  page_count: 12
  markdown_char_count: 90325
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->



<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
SARIMA WITH SLIDING WINDOW IMPLEMENTATION FOR
FORECASTING SEASONAL DEMAND DATA
Made Rama Pradipta1, Arya Sasmita2, Hary Susila3
1,2,3Information Technology, Faculty of Engineering, Udayana University
email: rama16181@gmail.com1, aryasasmita@unud.ac.id2, harysusila@unud.ac.id3
Abstract
Demand forecasting is an essential part of business process management. A comparison of methods is
needed to get the best model to provide good forecasting results. Difficulties in meeting consumer
demands and predicting these requests using demand data at companies CV. ABCD is the main problem
in this research. The SARIMA and decomposition methods are used for comparison and search for the
best model before forecasting. SARIMA with a windowing size of 56, indicating the
smallest MAPE value of 3,91%. The value <10%, so it 1c2an be said to produce an excellent forecasting
value. Forecasting results with SARIMA (1,1,1)(1,1,1) show a meeting between actual and forecasting
data in 2022. Therefore, it can be said the forecast1in2g results for 2023 and 2024 can be used as a
reference for the company CV. ABCD to m(1e,e1t, 1c)u(s1t,o1m,1e)r demand and avoid stock shortages.
.
Keywords: Forecasting, SARIMA, Decomposition, Windowing, Seasonal, Demand
Received: 28-06-2023 | Revised: 27-09-2023 | Accepted: 02-03-2024
DOI: https://doi.org/10.23887/janapati.v13i1.59971
INTRODUCTION is needed [2]. That was done to find the best
Demand forecasting is an essential part model suitable for forecasting the data demand
of business process management. According to of the company CV. ABCD. Several techniques
[1], obtaining reasonably accurate forecasts on can be used, including the SARIMA (Seasonal
future demand for a product based on historical Autoregressive Integrated Moving Average) and
data and current environmental conditions (e.g., decomposition methods.
political, social, economic) is helpful for The SARIMA (Seasonal Autoregressive
companies to be able to plan and manage their Integrated Moving Average) method is a method
business properly. The existence of demand that is often used for forecasting purposes. This
forecasting can help companies to match method is a model developed from the ARIMA
sources, production, transportation, operating model (Box Jenkins) for time series data that
activities, and actions with customer needs [1]. has a seasonal pattern [3], [4]. Meanwhile, in
CV. ABCD is a company engaged in fruit the decomposition method, there is a process
processing into fresh juice products. Hotel is the that divides the four elements of the time series
target market of CV. ABCD because its effects data that are owned, including factors, trends,
are often used at breakfast and in the bar seasonality, and cycles. The division of 4 parts
section. CV. ABCD has 1000 customer data, 700 is carried out to produce a more accurate
active customers, and 400 customer order forecast. There are also two types of
periods daily. CV. ABCD also has ten types of decomposition in the decomposition itself,
products that are traded. However, with so many namely multiplicative and additive
customers owned, consumer demand also often decomposition [2], [5].
experiences a significant increase, so Suryani's research [6] proves that the
companies find it difficult to meet consumer ARIMA method can be used to make
demand due to insufficient stock. predictions. The ARIMA model is the
Based on these problems, it is best model that can be used to predict death in
necessary to forecast future consumer demand. children under five due to pneum(1o,1n,i1a) in that
Thus, the company can have value study. ARIMA model fulfills the
recommendations for safety, minimum, and parameter significance testing stage with an
maximum stock. However, to produce good overall variable value of 0.0(15, 1a,1n)d is the model
forecasts, a comparison of forecasting methods
Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 22

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
that has the lowest forecasting accuracy value  In addition, previous research has shown that
| [6].  |     |     |     |     |     |     | the two approaches can be compared to get the  |     |     |
| ----- | --- | --- | --- | --- | --- | --- | ---------------------------------------------- | --- | --- |
Prianda's  research  [3]  uses  seasonal  best model before forecasting. Several studies
data  input,  showing  that  the  Seasonal  also show that SARIMA is the best forecasting
Autoregressive  Integrated  Moving  Average  model.  However,  several  other  studies  have
(SARIMA)  method  can  predict  by  having  a  shown  that  decomposition  is  the  best
better MAPE level than the ELM method. In this  forecasting model. Therefore, in this research,
study, SARIMA had a MAPE value of 4.97%,  the SARIMA and decomposition methods are
while  ELM had a  MAPE value of 7.62% [3].  used to get the best model for forecasting data
Whereas, Lubis's research [7]  uses seasonal  demand for CV. ABCD. The difference between
data  input  and  shows  that  decomposition  this  study  and  previous  research  is  the
methods,  one  of  which  is  the  Classical  application of a sliding window used to improve
Multiplicative  Decomposition  (CMD)  method,  forecasting accuracy. Output on this research
make predictions time series with a MAPE value  the  company  CV.  ABCD  can  have  a
of 10% which means it has good forecasting  recommendation  value  on  the  recommended
| results [7].  |     |     |     |     |     |     | value of safety stock, minimum, and maximum  |     |     |
| ------------- | --- | --- | --- | --- | --- | --- | -------------------------------------------- | --- | --- |
The  research  by  Fitriastutik  and  stock, and it has the best model for forecasting
| Anityasari     |      | [8]  uses  | seasonal  | data           | input.    | It   | demand data.  |     |     |
| -------------- | ---- | ---------- | --------- | -------------- | --------- | ---- | ------------- | --- | --- |
| shows          | the  | results    |           | of  comparing  |           | the  |               |     |     |
| decomposition  |      | method     |           | with  the      | Seasonal  |      | METHOD        |     |     |
Autoregressive  Integrated  Moving  Average  To  get  a  good  forecasting  model,  it  is
(SARIMA). Based on the data used in this study,  necessary to compare one model with another
the Seasonal ARIMA method is a model with  [2].  Therefore,  this  study  uses  the  SARIMA
|             |     |     |     |                     |     |     | method  and  | decomposition  | as  a  comparison.  |
| ----------- | --- | --- | --- | ------------------- | --- | --- | ------------ | -------------- | ------------------- |
| parameters  |     |     |     |  be the best model  |     |     |              |                |                     |
for  forecasting  the  incre1a2se  in  the  weight  of  This is because the data demand is owned by
waste gener(a0te,1d,1 )b(y0 ,1th,0e) City of Surabaya for  the company CV. ABCD has a seasonal pattern.
2020. Therefore, it can be said that the SARIMA  The  research  method  used  can  be  seen  in
| and decomposition methods can be used as a     |     |     |     |     |     |     | Figure 1.  |     |     |
| ---------------------------------------------- | --- | --- | --- | --- | --- | --- | ---------- | --- | --- |
| comparison method to find the best model [8].  |     |     |     |     |     |     |            |     |     |
Another study by Konarasinghe K [9] shows the
results of a comparison of Decomposition, Holt's
| Winter,  | and  | SARIMA.   |     | Based  on         | the  | data,  |     |     |     |
| -------- | ---- | --------- | --- | ----------------- | ---- | ------ | --- | --- | --- |
| SARIMA   | is   | suitable  |     | for  forecasting  |      | the    |     |     |     |
occupancy of guest nights in Hill Country of Sri
Lanka [9].
The research of Rizki et al. [10] showed
that the multiplicative decomposition (seasonal)
| method      | is  the  | best                 | method    | for  | forecasting  |          |     |     |     |
| ----------- | -------- | -------------------- | --------- | ---- | ------------ | -------- | --- | --- | --- |
| supply      | and      | demand               | analysis  | in   | one          | of  the  |     |     |     |
| motorcycle  |          | tire  manufacturing  |           |      | industries   | in       |     |     |     |
Indonesia with MAD (Mean Absolute Deviation)
| of  303.577,  |     | MSE  | (Mean  | Square  | Error)  | of  |     |     |     |
| ------------- | --- | ---- | ------ | ------- | ------- | --- | --- | --- | --- |
157,938,700,000 and MAPE of 14.15% [10].
The research of Kromkowski et al. [11]
said that a sliding window combination is used
to produce better forecasting accuracy. In the
| study  | of  Dong  | et  | al.  [12]  | using  | the  | sliding  |     |     |     |
| ------ | --------- | --- | ---------- | ------ | ---- | -------- | --- | --- | --- |
window implementation of the ARIMA method.
The results shown in the model's performance,
| the  ARIMA  |         | model  | with  | the  most  | extended  |          |     |     |     |
| ----------- | ------- | ------ | ----- | ---------- | --------- | -------- | --- | --- | --- |
| sample      | window  | (five  |       | years  in  | the       | study),  |     |     |     |
provides the best forecast accuracy [12]. Based
on this research, implementing a sliding window
in the forecasting method can be carried out,
| and  it  | is  possible  |     | to  increase  | the  | results  | of  |     |     |     |
| -------- | ------------- | --- | ------------- | ---- | -------- | --- | --- | --- | --- |
forecasting accuracy.
Based on previous studies, it has been
| shown  | that  | the  SARIMA  |     | and  decomposition  |     |     |     |     |     |
| ------ | ----- | ------------ | --- | ------------------- | --- | --- | --- | --- | --- |
methods can be used to forecast seasonal data.

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 23

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
|     |     |     |     |     |     |     | demand  | data  | obtained  |     | has  | a  period  |     | starting  |
| --- | --- | --- | --- | --- | --- | --- | ------- | ----- | --------- | --- | ---- | ---------- | --- | --------- |
from 2014 – 2019. Demand data is in the form
of monthly periods. Table 1 is an example of
demand data for a company CV. ABCD in 2014
|     |     |     |     |     |     |     | on  the  | first  | five  | data  | types  | (apple,  |     | guava,  |
| --- | --- | --- | --- | --- | --- | --- | -------- | ------ | ----- | ----- | ------ | -------- | --- | ------- |
mango, orange, pineapple).

Table 1. Data Demand CV. ABCD in 2014
|     |     |     |     |     |     |     | Month  | Apple   | Guava   |     | Mango   | Orange  |     | Pineapple  |
| --- | --- | --- | --- | --- | --- | --- | ------ | ------- | ------- | --- | ------- | ------- | --- | ---------- |
|     |     |     |     |     |     |     | 1      | 28,457  | 26,587  |     | 25,457  | 93,732  |     | 45,886     |
|     |     |     |     |     |     |     | 2      | 28,627  | 26,747  |     | 25,609  | 94,294  |     | 46,161     |
|     |     |     |     |     |     |     | 3      | 28,318  | 26,458  |     | 25,332  | 93,274  |     | 45,661     |
|     |     |     |     |     |     |     | 4      | 29,783  | 27,827  |     | 26,643  | 98,100  |     | 48,024     |
|     |     |     |     |     |     |     | 5      | 29,314  | 27,389  |     | 26,224  | 96,556  |     | 47,268     |
|     |     |     |     |     |     |     | 6      | 30,051  | 28,077  |     | 26,882  | 98,983  |     | 48,456     |
|     |     |     |     |     |     |     | 7      | 29,539  | 27,600  |     | 26,425  | 97,299  |     | 47,632     |
|     |     |     |     |     |     |     | 8      | 29,914  | 27,949  |     | 26,760  | 98,532  |     | 48,236     |
|     |     |     |     |     |     |     | 9      | 30,052  | 28,079  |     | 26,884  | 98,988  |     | 48,458     |
|     |     |     |     |     |     |     | 10     | 29,704  | 27,753  |     | 26,572  | 97,841  |     | 47,898     |
|     |     |     |     |     |     |     | 11     | 29,487  | 27,550  |     | 26,378  | 97,125  |     | 47,547     |
|     |     |     |     |     |     |     | 12     | 26,021  | 24,312  |     | 23,278  | 85,709  |     | 41,958     |

B. SARIMA
|     |     |     |     |     |     |     |     | Seasonal ARIMA  |     |     |     |     |     | It is a  |
| --- | --- | --- | --- | --- | --- | --- | --- | --------------- | --- | --- | --- | --- | --- | -------- |

model developed from ARIMA that impro𝑆ves the
integ(r𝑝a,t𝑑e,d𝑞 )(𝑃a,u𝐷to,r𝑄e)gressive
|     |     |     |     |     |     |     | performance  |           | of  |     |           |     |          |      |
| --- | --- | --- | --- | --- | --- | --- | ------------ | --------- | --- | --- | --------- | --- | -------- | ---- |
|     |     |     |     |     |     |     | moving       | averages  |     | in  | seasonal  |     | series.  | The  |
general form of the SARIMA method is stated in
equation 1 below [13], [14].

|     |     |     |     |     |     |     |           | 𝑠𝑒𝑎𝑠𝑜𝑛𝑎𝑙 |        |          𝑑  |      | 𝑠𝑒𝑎 𝑠𝑜𝑛𝑎𝑙 | 𝐷         (1)  |     |
| --- | --- | --- | --- | --- | --- | --- | --------- | -------- | ------ | ----------- | ---- | --------- | -------------- | --- |
|     |     |     |     |     |     |     | 𝜑𝑝(𝐺)𝜑𝑝(𝐺 |          | )(1−𝐺) |             | (1−𝐺 |           | ) 𝑋𝑡           | =   |
                𝑠 𝑒  𝑎 𝑠 𝑜  𝑛 𝑎  𝑙
|     |     |     |     |     |     |     | 𝛾𝑞(𝐺)𝜔𝑄(𝐺                        |            | )𝑒𝑡         |       |                 |                   |          |          |
| --- | --- | --- | --- | --- | --- | --- | -------------------------------- | ---------- | ----------- | ----- | --------------- | ----------------- | -------- | -------- |
|     |     |     |     |     |     |     | In the above formula, the value  |            |             |       |                 |                   |  and     |          |
|     |     |     |     |     |     |     | indicates                        | the        | polynomial  |       | characteristic  |                   |          | of  the  |
|     |     |     |     |     |     |     | non-seasonal autoregressive (A𝜑R |            |             |       |                 | 𝑝 )( a𝐺n)d the𝛾 n |          | 𝑞(o𝐺n)-  |
|     |     |     |     |     |     |     | seasonal                         | component  |             |       | of  the         | moving            | average  |          |
|     |     |     |     |     |     |     | (MA).                            | Term       |             | from  |                 |                   |          | and      |
Figure 1. Research Flow
|     |      |             |     |       |          |            |                         |     |     | indicates  |      | 𝑠a𝑒 𝑎𝑠𝑜𝑛𝑎𝑙seasonal  |           |     |
| --- | ---- | ----------- | --- | ----- | -------- | ---------- | ----------------------- | --- | --- | ---------- | ---- | ------------------- | --------- | --- |
|     | The  | comparison  |     | aims  | to  get  | the  best  |                         |     |     |            | 𝜑𝑝(𝐺 |                     | )         |     |
|     |      |             |     |       |          |            | autore𝑠𝑒g𝑎r𝑠e𝑜s𝑛𝑎s𝑙ive  |     |     | (SAR)      | and  | a                   | seasonal  |     |
forecasting model from the two predetermined
p𝜔o 𝑄 l(y𝐺nomial m)oving average (SMA).
 and
methods. In the SARIMA method, there will be a
 indicates time series differences,
| process  |     | of  identifying,  |     | estimating,  | diagnosing,  |     |                       |     |      |            |     |           |     |          |
| -------- | --- | ----------------- | --- | ------------ | ------------ | --- | --------------------- | --- | ---- | ---------- | --- | --------- | --- | -------- |
|          |     |                   |     |              |              |     | non-se𝑠a𝑒𝑎s𝑠o𝑜n𝑛a𝑎𝑙l  |     | and  | seasonal.  |     | Term( 1−  |     | 𝐺an)d    |
and applying a sliding window. Meanwhile, in
(in1d−ica𝐺te the va)lue of non-seasonal differences in
the decomposition method, the model is divided
|       |                 |     |      |           |     |           | ARIMA and SARIMA. Additionally, on 𝑑 |     |     |     |     |                   |     |  show𝐷s  |
| ----- | --------------- | --- | ---- | --------- | --- | --------- | ------------------------------------ | --- | --- | --- | --- | ----------------- | --- | -------- |
| into  | multiplicative  |     | and  | additive  |     | and  the  |                                      |     |     |     |     |                   |     |          |
|       |                 |     |      |           |     |           | the observed value at time t,        |     |     |     |     |  To indicate the  |     |          |
application of a sliding window. The best model
|     |     |     |     |     |     |     |     |     |     |     |     | (seasonal𝑋)  | 𝑡   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------------ | --- | --- |
will be determined based on the MAPE test.  predicted  error  value,  s  shows
seasonal periods (e.g., s = 12𝑒, 𝑡monthly period),
Then, the best model is used for forecasting to
and   is the backshift operator [13].
| get                          | the  | recommended  |     | value  | of  safety  | stock,  |                     |     |      |           |     |       |      |     |
| ---------------------------- | ---- | ------------ | --- | ------ | ----------- | ------- | ------------------- | --- | ---- | --------- | --- | ----- | ---- | --- |
| minimum, and maximum stock.  |      |              |     |        |             |         | 1.  Identification  |     |      |           |     |       |      |     |
|                              |      |              |     |        |             |         | 𝐺Before             |     | the  | research  |     | data  | can  | be  |
ascertained that the data can be used in the
A. Data Collection
|              |       |             |             |          |      |          | SARIMA   | method,  |      | the         | identification  |       | stage  | is     |
| ------------ | ----- | ----------- | ----------- | -------- | ---- | -------- | -------- | -------- | ---- | ----------- | --------------- | ----- | ------ | ------ |
|              | Data  | collection  |             | methods  |      | through  |          |          |      |             |                 |       |        |        |
|              |       |             |             |          |      |          | carried  | out.     | Not  | stationary  |                 | data  | has    | three  |
| observation  |       | and         | interviews  | with     | the  | company  |          |          |      |             |                 |       |        |        |
conditions: not stationary in the variance, not
manager's CV. ABCD and make observations
|     |     |     |     |     |     |     | stationary  |     | in  the  | mean,  |     | or  both  | are  | not  |
| --- | --- | --- | --- | --- | --- | --- | ----------- | --- | -------- | ------ | --- | --------- | ---- | ---- |
on how the forecasting process has previously
|     |     |     |     |     |     |     | stationary.  |     | Data  | that  | is  not  | stationary  |     | in  the  |
| --- | --- | --- | --- | --- | --- | --- | ------------ | --- | ----- | ----- | -------- | ----------- | --- | -------- |
been done. The material used in this study is
variant can be transformed to make the data
| data  | demand  | for  | the  company's  |     | product  | CV.  |             |     |       |          |                 |     |     |        |
| ----- | ------- | ---- | --------------- | --- | -------- | ---- | ----------- | --- | ----- | -------- | --------------- | --- | --- | ------ |
|       |         |      |                 |     |          |      | stationary  |     | with  | box-cox  | transformation  |     |     | [15].  |
ABCD. Each product also has its demand data,
so each product's demand data will be input into  Meanwhile,  the  data  is  not  stationary  mean
needs to be differentiated for stationary [16].
the research flow that will be carried out. The

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 24

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
Table 2. Transformation Form
|     |     |        |     |     |                 |     |     | the               | statistical  | hypothesis  | in              | Equation  | 3  and       |
| --- | --- | ------ | --- | --- | --------------- | --- | --- | ----------------- | ------------ | ----------- | --------------- | --------- | ------------ |
|     |     | Value  |     |     | Transformation  |     |     | Equation 4 [19].  |              |             |                 |           |              |
|     |     | -1     |     |     |                 |     |     |                   |              |             |                 |           |              |
|     |     |        | 𝜆   |     |                 |     |     |                   |              |             |                 |           |              |
|     |     |        |     |     |                 |     |     |                   |              |             | , White Noise   |           |         (3)  |
1
-0,5
𝑍 𝑡
𝐻0∶𝜌1=𝜌2=⋯=𝜌𝑛=0 Not White Noise          (4)
1
|     |     | 0   |     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
√𝑍𝑡
|     |     | 0,5  |     |     |     |     |     | 𝐻1  ∶𝜌n | 𝑘 o≠t 0,a𝑘cc=ep1,t2e,d3, …w,𝑛hen  |     |     |     |     |
| --- | --- | ---- | --- | --- | --- | --- | --- | ------- | --------------------------------- | --- | --- | --- | --- |
𝑡
|     |     | 1   |     |     |     | 1𝑛 𝑍  |     |     |     |     |          |               |                      |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | --- | -------- | ------------- | -------------------- |
|     |     |     |     |     |     | 𝑡     |     |     |     | .   |   W he n |   P - V a l u | e   <   ,   th e n   |
|     |     |     |     |     |     | √ 𝑍   |     |     |     |     |          |               |                      |
|     |     |     |     |     |     | 𝑡     |     | 𝐻0  |     |     |          | 𝑄 ( 𝐶 ℎ 𝑖 −   | 𝑆 𝑞 𝑢 𝑎 𝑟 𝑒 ) >      |
In Table 2 above, the value   is the initial data.  𝑍 2 not ac cepted, whi c h  m e a n s   i t  d o e s   n o t   m e e t
|     |     |     |     |     |     |     |     | t 𝑋h ( 1 − | 𝛼 ), 𝑑 𝑓 du𝑑e𝑓 =pro𝐾c | − 𝑝 − 𝑞 |            |         | I𝛼f    |
| --- | --- | --- | --- | --- | --- | --- | --- | ---------- | --------------------- | ------- | ---------- | ------- | ------ |
|     |     |     |     |     |     |     |     | e          | r e s i               | e s s   | of  White  | Noise.  | value  |
If data is already stationary after transformation
|                       |     |     |     |            | 𝑡                  |     |     | 𝐻0  |     |     |     |   or  P-Value  | >    |
| --------------------- | --- | --- | --- | ---------- | ------------------ | --- | --- | --- | --- | --- | --- | -------------- | ---- |
| with optimal lambda ( |     |     |     |  =1), th𝑍e | n the data can be  |     |     |     |     |     |     |                |      |
continued at the next stage [6], [15].  then   acceptable m2eans it meets the White
|     |     |                 |     |     |       |            |      |                                      |     | (   | )                                           |     |     |
| --- | --- | --------------- | --- | --- | ----- | ---------- | ---- | ------------------------------------ | --- | --- | ------------------------------------------- | --- | --- |
|     |     |                 |     |     |       |            |      | 𝑄N(o𝐶isℎe𝑖 −res𝑆i𝑞d𝑢u𝑎e𝑟 𝑒p)ro<ce 𝑋s |     | s   | 1   − w 𝛼 i t ,𝑑 h 𝑓  a provisioned valu𝛼e  |     |     |
|     | On  | average, 𝜆data  |     |     | that  | is  still  | non- |                                      |     |     |                                             |     |     |
0
stationary means that a differencing process is  of   =𝐻 5 % = 0, 05 [19].
needed. Suppose at the zero order, the time  Furthermore,  testing  is  repeated  to
ens𝛼ure the best model by conducting a normal
series data is not stationary. In that case, the
stationarity of the data can then be searched  distribution test. Figure 2 is a graphical example
through  the  following  order  so  that  the  of the normal distribution test. The model is the
best if the data is around the red line [20]. The
| stationarity  |     | level  | at  | the  nth  | order  | is  | obtained  |     |     |     |     |     |     |
| ------------- | --- | ------ | --- | --------- | ------ | --- | --------- | --- | --- | --- | --- | --- | --- |
(first difference, second difference, and so on).  closer the data is to the red line, the better the
The differencing formula can be expressed in  model is. Besides that,   accepted if the P-
0
equation 2 [17].  value >  , with   as the significance level. Mark
used 𝐻
|     |     |     |     |     |     |     |     |   which  | is  | often  |     | =  0.05  | =  5%.    |
| --- | --- | --- | --- | --- | --- | --- | --- | -------- | --- | ------ | --- | -------- | --------- |
                            (2)  rejected 𝛼(  acc𝛼epted) if P-value <   [20], [21].
|                                     |             |            |               |     |                       |     |     | 𝛼   |     |     | 𝛼   |     | 𝐻0  |
| ----------------------------------- | ----------- | ---------- | ------------- | --- | --------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
|                                     | 𝑡 th=e  a𝑌𝑡 | 𝑡 −        | 1             |     |                       |     |     |     | 𝐻1  |     |     | 𝛼   |     |
| ∆In𝑌                                |             | b−ov𝑌e   f | ormula value  |     |  is a variable first  |     |     |     |     |     |     |     |     |
| difference at time t. Mark          |             |            |               |     |  is the value of      |     |     |     |     |     |     |     |     |
| the variable Y at time t and t∆-1𝑌  |             |            |               |     | 𝑡                     |     |     |     |     |     |     |     |     |
[17].
𝑌𝑡,𝑌𝑡−1
2.  Estimation
|             | After  |      | the  data   | is  | stationary,  |                  | the  |     |     |     |     |     |     |
| ----------- | ------ | ---- | ----------- | --- | ------------ | ---------------- | ---- | --- | --- | --- | --- | --- | --- |
| parameters  |        | are  | determined  |     | at           | the  estimation  |      |     |     |     |     |     |     |
stage. The parameter determination is based on
| displaying                                 |     | stationary  |          | Autocorrelation  |     |           | Function  |     |                                     |     |     |     |     |
| ------------------------------------------ | --- | ----------- | -------- | ---------------- | --- | --------- | --------- | --- | ----------------------------------- | --- | --- | --- | --- |
| (ACF)                                      |     | and         | Partial  | Autocorrelation  |     |           | Function  |     |                                     |     |     |     |     |
| (PACF)                                     |     | plots.      | Table    | 3  shows         |     | how  ACF  | and       |     |                                     |     |     |     |     |
| PACF behave for seasonal and non-seasonal  |     |             |          |                  |     |           |           |     |                                     |     |     |     |     |
| series [18].                               |     |             |          |                  |     |           |           |     | Figure 2. Normal Distribution Test  |     |     |     |     |
Table 3. Characteristics of ACF and PACF
|     |         |     |                    |      |     |                    |     | C. Decomposition  |                                           |              |     |       |              |
| --- | ------- | --- | ------------------ | ---- | --- | ------------------ | --- | ----------------- | ----------------------------------------- | ------------ | --- | ----- | ------------ |
|     |         |     | Non – Seasonal     |      |     |                    |     |                   | In the decomposition method, the type of  |              |     |       |              |
|     | Model   |     |                    | ACF  |     | PACF               |     |                   |                                           |              |     |       |              |
|     |         |     |                    |      |     |                    |     | decomposition     |                                           | is  divided  |     | into  | two  types:  |
|     | AR (p)  |     | Tail off at lag k  |      |     | Cuts off at lag p  |     |                   |                                           |              |     |       |              |
multiplicative and additive. The decomposition
|     | MA (q)  |     | Cuts off at lag q  |     |     | Tails off at lag k  |     |     |     |     |     |     |     |
| --- | ------- | --- | ------------------ | --- | --- | ------------------- | --- | --- | --- | --- | --- | --- | --- |
process assumes that data is influenced by four
|     | ARMA (p, q)  |     | Tails off  |     |     | Tails off  |     |                                                 |     |     |     |     |     |
| --- | ------------ | --- | ---------- | --- | --- | ---------- | --- | ----------------------------------------------- | --- | --- | --- | --- | --- |
|     |              |     | Seasonal   |     |     |            |     | factors: Trend, Cyclical, Seasonal, and random  |     |     |     |     |     |
Model  ACF  PACF  error  [5].  Equation  5  is  the  formula  of
AR (P)  Tail off at lag K  Cuts off at lag P  decomposition  multiplicative.  Meanwhile,
|     | MA (Q)  |     | Cuts off at lag Q  |     |     | Tails off at lag K  |     |     |     |     |     |     |     |
| --- | ------- | --- | ------------------ | --- | --- | ------------------- | --- | --- | --- | --- | --- | --- | --- |
equation 6 is the formula for the decomposition
|     | ARMA (P, Q)  |     | Tails off  |     |     | Tails off  |     |     |     |     |     |     |     |
| --- | ------------ | --- | ---------- | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- |
additive [22].

3.  Diagnosis
After finding models that are suspected of                   (5)
| being  | able  |     | to  produce  |     | good  | forecasts,  | a   |     |     |     |                                            |     |     |
| ------ | ----- | --- | ------------ | --- | ----- | ----------- | --- | --- | --- | --- | ------------------------------------------ | --- | --- |
|        |       |     |              |     |       |             |     |     |     |     |                                       (6)  |     |     |
𝑌=𝑇.𝑆.𝐶.𝐼
diagnosis is made. At this stage, a diagnostic
test  uses  the  theory  of  White  Noise.  This  I n  th e  eq u ati on  a bove, the value of   is the time
|     |     |     |     |     |     |     |     | 𝑌 = | 𝑇 + 𝑆 + | 𝐶 + 𝐼 |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ------- | ----- | --- | --- | --- |
process is carried out to determine a model's  series value (actual data), the   value is the
|     |     |     |     |     |     |     |     | trend component, the  |     |     |  value is the𝑌 seasonality  |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --------------------- | --- | --- | --------------------------- | --- | --- |
feasibility in selecting the best model. It is also
 value is the cyc𝑇le component,
| necessary to carry out a white noise diagnostic  |     |     |     |     |     |     |     | component, the  |     |     |     |     |     |
| ------------------------------------------------ | --- | --- | --- | --- | --- | --- | --- | --------------- | --- | --- | --- | --- | --- |
test  through  the  Ljung-Box  test  to  determine  and the   value is the 𝑆error or random element
|     |     |     |     |     |     |     |     | [22].  |     | 𝐶   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | ------ | --- | --- | --- | --- | --- |
whether the residue meets the requirements of
|     |     |     |     |     |     |     |     |     | 𝐼   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 25

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
D. Sliding Window  excellent. If the results of the MAPE value are
Windowing,  commonly  called  a  sliding  (10  –  20)  %,  then  it  can  be  said  that  the
window,  forms  the  available  time  series  data  forecasting results are promising. If the results
structure. In the windowing process, changing a  of the MAPE value are (20 – 50) %, then it can
window's size produces the lowest error value  be said that the forecasting results are pretty
[23].  The  sliding  window  stage  forms  the  good. If the results of the MAPE value are > 50
segmentation of weekly or monthly pattern data  %,  then  it  can  be  said  that  the  forecasting
| to predict the next day's data [24].  |         |           |      |          |         | results are wrong.  |     |     |     |     |     |
| ------------------------------------- | ------- | --------- | ---- | -------- | ------- | ------------------- | --- | --- | --- | --- | --- |
|                                       | Figure  | 3  shows  | the  | sliding  | window  |                     |     |     |     |     |     |
process with a window size of 50. The number  RESULT AND DISCUSSION
in  the  box  shows  the  monthly  data  for  the  The results and discussion will consist of
company's CV. ABCD. The number 1 indicates  the  process  of  the  SARIMA  method  in
the 1st month, 2 indicates the 2nd month, 3  determining  the  model,  the  operation  of  the
indicates the 3rd month, and so on. Using a  decomposition method, the MAPE test from a
windowing size of 50, months 1 to 50 will be  comparison of the SARIMA and decomposition
used to predict month 51. Then, later, with a  methods, the application of sliding windows and
windowing size of 50, data from months 2 to 51  the MAPE test for each window size, and the
are  used  to  indicate  the  value  in  the  52nd  results  of  the  recommendations  given.  The
month. And so on until all data is forecasted.  following describes each of these processes.

A. SARIMA (Identification)
|     |     |     |     |     |     |     | At  this  | stage,  | the  | data  identification  |     |
| --- | --- | --- | --- | --- | --- | --- | --------- | ------- | ---- | --------------------- | --- |
process, which includes the process, is carried
|     |     |     |     |     |     | out  | time  series  | plot,   | box–cox  | transformation,  |       |
| --- | --- | --- | --- | --- | --- | ---- | ------------- | ------- | -------- | ---------------- | ----- |
|     |     |     |     |     |     | and  | differences.  | Figure  |          | 4  shows  the    | data  |
demand on the product Apple, which is still not

|     |     |     |     |     |     | stationary  | in  | the  variance  |     | because  the  | data  |
| --- | --- | --- | --- | --- | --- | ----------- | --- | -------------- | --- | ------------- | ----- |
Figure 3. Sliding Window
fluctuations are still not constant. It can also be
E. MAPE Test  seen that the data demand product Apple is still
In order to know the value of forecasting  not  stationary  in  the  average  because  the
changes are not yet around a constant average
errors that occur, a method is needed, Mean
Absolute Percentage Error (MAPE), to see the  value. Based on the series view plot in the data
error  level  between  the  actual  data  and  demand product Apple it can be assumed that
forecasting results. The forecasting results will  the  data  is  seasonal  due  to  fluctuations  in
| be better if the average percentage error value  |     |             |               |           |        | specific periods.  |     |     |     |     |     |
| ------------------------------------------------ | --- | ----------- | ------------- | --------- | ------ | ------------------ | --- | --- | --- | --- | --- |
| produces                                         |     | a  smaller  | value.        | However,  | the    |                    |     |     |     |     |     |
| forecasting                                      |     | results     | will  worsen  | if  the   | value  |                    |     |     |     |     |     |
obtained is more significant. The Mean Absolute
| Percentage  |     | Error  (MAPE)  |     | is  mathematically  |     |     |     |     |     |     |     |
| ----------- | --- | -------------- | --- | ------------------- | --- | --- | --- | --- | --- | --- | --- |
formulated in equation 7 [25].

|                  |                              |                            |            |               (7)  |     |     |     |     |     |     |     |
| ---------------- | ---------------------------- | -------------------------- | ---------- | ------------------ | --- | --- | --- | --- | --- | --- | --- |
|                  |                              | |𝜀𝑖|                       | |𝑋𝑖− 𝐹𝑖|   |                    |     |     |     |     |     |     |     |
|                  |                              | ∑𝑋𝑖  100%                  | ∑ 𝑋𝑖  100% |                    |     |     |     |     |     |     |     |
| 𝑀In 𝐴th𝑃e𝐸 a=bo  |                              | ve 𝑛formu=la , the v𝑛alue  |            |  is actual data,   |     |     |     |     |     |     |     |
| value            |  forecasting value of value  |                            |            |  And value         |     |     |     |     |     |     |     |
𝑖
|  is the number of periods of fo𝑋r |                |      |       | ecasting which  |     |     |     |     |     |     |     |
| --------------------------------- | -------------- | ---- | ----- | --------------- | --- | --- | --- | --- | --- | --- | --- |
| are                               | i𝐹n 𝑖 volved.  | The  | MAPE  | valu𝑋e 𝑖   has  | an  |     |     |     |     |     |     |
𝑛interpretation consisting of 4 parts described in
Figure 4. Apple's Time Series Plots
Table 4 [25].

Figure 5 is a display time series plot multiple
Table 4. MAPE Interpretation
showing the overall comparison trend product.

Results  Interpretation  Based  on  the  results  of  the  time  series  plot
< 10%  Very Good Forecasting Results  multiple analysis, each product has a different
(10 – 20) %  Good Forecasting Results  quantity  range.  The  difference  in  quantity
(20 – 50) %  Fairly Good Forecasting Results  illustrates the level of product interest based on
|     | > 50%  |     | Bad Forecasting Results  |     |     |     |     |     |     |     |     |
| --- | ------ | --- | ------------------------ | --- | --- | --- | --- | --- | --- | --- | --- |
the demanding consumer.

If the results of the MAPE value are < 10%, then
it can be said that the forecasting results are

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 26

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
lag 24, the T = 1.75. With significant values at
lag 12 and lag 24, the data can be categorized
|     |     |     |     |     |     |     | into  seasonal  |     | data  with  | a   | period  | of  12.  |
| --- | --- | --- | --- | --- | --- | --- | --------------- | --- | ----------- | --- | ------- | -------- |
Therefore, for the data to be stationary in the
season, it is essential to differences with lag 12.

Figure 5. Time series Plot Display Multiple for all products
The next stage is the stationarity process for the
variance by using the Box-Cox transformation.
| Table  5  | shows  | the  | results  | of  | the  Box-cox  |     |     |     |     |     |     |     |
| --------- | ------ | ---- | -------- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- |
transformation on each product. It is obtained
| that  each  | product  |     | needs  | to  | do  Box-cox  |     |     |     |     |     |     |     |
| ----------- | -------- | --- | ------ | --- | ------------ | --- | --- | --- | --- | --- | --- | --- |

transformation three times to reach a rounded
Figure 7. ACF Plot After First Apple Product Differences
| value  | =  1.  | Different  |     | values  | occur  | in  |     |     |     |     |     |     |
| ------ | ------ | ---------- | --- | ------- | ------ | --- | --- | --- | --- | --- | --- | --- |
transformation  2nd.  However,  at  stage  Figure  8  is  the  display  after  making  its
| transformation,  |     | the  | 3rd  | round  | value  | of  all  |     |     |     |     |     |     |
| ---------------- | --- | ---- | ---- | ------ | ------ | -------- | --- | --- | --- | --- | --- | --- |
differences with a lag of 12. Based on the ACF
products can get 1.00. So, it can be defined that  plot in Figure 8, it is stationary both in variance
the data demand for all products has reached  and average. The data is stationary  because
stationary in variants.   there is no pattern dying down or significant lag
value at any given time.
Table 5. Box-cox Transformation Results for All Products
|            |     |        |     |        |        |     | Other products besides Apple have the  |     |     |           |       |           |
| ---------- | --- | ------ | --- | ------ | ------ | --- | -------------------------------------- | --- | --- | --------- | ----- | --------- |
| Item Name  |     | Box-1  |     | Box-2  | Box-3  |     |                                        |     |     |           |       |           |
|            |     |        |     |        |        |     | same  appearance                       |     | as  | the  ACF  | plot  | and  the  |
| APPLE      |     | 0.00   |     | 1.69   | 1.00   |     |                                        |     |     |           |       |           |
same PACF. This is because the data obtained
| GUAVA  |     | 0.00  |     | 1.67  | 1.00  |     |     |     |     |     |     |     |
| ------ | --- | ----- | --- | ----- | ----- | --- | --- | --- | --- | --- | --- | --- |
MANGO  0.00  1.68  1.00  has a similar trend on each product demand
ORANGE  0.00  1.78  1.00  data. So, this can produce the best SARIMA
| PINEAPPLE  |     | 0.00  |     | 1.72  | 1.00  |     |     |     |     |     |     |     |
| ---------- | --- | ----- | --- | ----- | ----- | --- | --- | --- | --- | --- | --- | --- |
model, which each data demand product can
| SOURSOP     |     | 0.00  |     | 1.61  | 1.00  |     |                 |               |             |              |     |           |
| ----------- | --- | ----- | --- | ----- | ----- | --- | --------------- | ------------- | ----------- | ------------ | --- | --------- |
|             |     |       |     |       |       |     | later  use      | on  applying  |             | the  method  |     | Seasonal  |
| STRAWBERRY  |     | 0.00  |     | 1.44  | 1.00  |     |                 |               |             |              |     |           |
|             |     |       |     |       |       |     | Autoregressive  |               | Integrated  | Moving       |     | Average   |
| TANGERINE   |     | 0.00  |     | 1.66  | 1.00  |     |                 |               |             |              |     |           |
| LEMON       |     | 0.00  |     | 1.66  | 1.00  |     |                 |               |             |              |     |           |
(SARIMA).
| LIME  |     | 0.00  |     | 1.67  | 1.00  |     |     |     |     |     |     |     |
| ----- | --- | ----- | --- | ----- | ----- | --- | --- | --- | --- | --- | --- | --- |

| At  the      | level        | of  differences,  |      | creating               |       | data    |     |     |     |     |     |     |
| ------------ | ------------ | ----------------- | ---- | ---------------------- | ----- | ------- | --- | --- | --- | --- | --- | --- |
| derivatives  | time         | series            | as   | much                   | as    | times.  |     |     |     |     |     |     |
| Figure       | 6  displays  |                   | the  | plot  Autocorrelation  |       |         |     |     |     |     |     |     |
Function (ACF), which shows that the𝑑 data is
still not stationary in the average because the
data is still visibly dying down.

Figure 8. ACF Plot After Differences lag 12 Apple Products
B. SARIMA (Estimation)
In the process of estimating the SARIMA
|     |     |     |     |     |     |     | model,      | parameter  | values  |                | are      | determined  |
| --- | --- | --- | --- | --- | --- | --- | ----------- | ---------- | ------- | -------------- | -------- | ----------- |
|     |     |     |     |     |     |     |             |            | .  The  | determination  |          | of  these   |
|     |     |     |     |     |     |     | parameters  | is 𝑆based  |         | on  the        | display  | of  the     |

|     |     |     |     |     |     |     | (A𝑝u,t𝑑o,c𝑞o)r(r𝑃el,a𝐷ti,o𝑄n)  |     | Function  | (ACF)  | and  | Partial  |
| --- | --- | --- | --- | --- | --- | --- | ------------------------------ | --- | --------- | ------ | ---- | -------- |
Figure 6. Display of ACF demand for Apple products
Autocorrelation Function (PACF) plots which are
Figure 7 shows that in lag 12, the significant  stationary  in  variance,  average  and  seasonal
value is relatively high, namely T = 2.64, and in

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 27

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
effects.  Figure  9  displays  the  ACF  data  plot  C. SARIMA (Diagnosa)
demand for stationary Apple products.  At the diagnosis level, there is a diagnosis
|     |     |     |     |     |     |     | of  white  | noise  | and  | normal  | distribution  |     | to  |
| --- | --- | --- | --- | --- | --- | --- | ---------- | ------ | ---- | ------- | ------------- | --- | --- |
determine the nature of the model white noise.
|     |     |     |     |     |     |     | Table  | 6  is  | the  | result  | Box–Pierce  |     | model  |
| --- | --- | --- | --- | --- | --- | --- | ------ | ------ | ---- | ------- | ----------- | --- | ------ |
 to perform a white noise test.
|     |     |     |     |     |     |     | The P-value 1fo2r all lags >  |          |                     |           |  (0,05) in the table.  |        |        |
| --- | --- | --- | --- | --- | --- | --- | ----------------------------- | -------- | ------------------- | --------- | ---------------------- | ------ | ------ |
|     |     |     |     |     |     |     | T(1h,1er,1e)fo(1re,1, ,1)it   |          | can                 | be  said  | that                   | the    | model  |
|     |     |     |     |     |     |     |                               |          |   accepted, 𝛼which  |           |                        | means  | the    |
|     |     |     |     |     |     |     | model                         | meets12  | the                 | residue   | process                | of     | White  |
(N1o,1is,1e). ( 1,1,1)

|                                                          |     |     |     |     |     |     | Table 6. Box – Pierce Model Results  |     |     |     |                      |     |     |
| -------------------------------------------------------- | --- | --- | --- | --- | --- | --- | ------------------------------------ | --- | --- | --- | -------------------- | --- | --- |
|                                                          |     |     |     |     |     |     |                                      |     |     |     |                      |     |     |
| Figure 9. Display of the ACF data demand plot for Apple  |     |     |     |     |     |     |                                      |     |     |     |                      |     | 12  |
|                                                          |     |     |     |     |     |     | Lag                                  |     | 12  | 24  | (1,316,1 )(1,1,1)48  |     |     |
products
|     |     |     |     |     |     |     | Chi-Square  |     | 10.66  | 27.45  | 42.75  |     | 49.48  |
| --- | --- | --- | --- | --- | --- | --- | ----------- | --- | ------ | ------ | ------ | --- | ------ |
Figure 10 displays the PACF data plot demand  DF  8  20  32  44
|     |     |     |     |     |     |     | P-Value  |     | 0.221  | 0.123  | 0.097  |     | 0.264  |
| --- | --- | --- | --- | --- | --- | --- | -------- | --- | ------ | ------ | ------ | --- | ------ |
for stationary Apple products. According to [18],

| the  | estimation  | of  | the  SARIMA  |     | parameter  |     |        |        |              |      |            |     |        |
| ---- | ----------- | --- | ------------ | --- | ---------- | --- | ------ | ------ | ------------ | ---- | ---------- | --- | ------ |
|      |             |     |              |     |            |     | Table  | 7  is  | the  result  | Box  | –  Pierce  |     | model  |
(p,d,q)(P,D,Q) can be identified from the ACF
 to perform a white noise test. P-
and PACF plots. The ACF plot indicates the q  Value  at  la1g2  12,24,  and  36  <    (0,05).
and Q values in the SARIMA model, and the
|     |     |     |     |     |     |     | (T0h,1er,1e)fo(1re,1, ,1)it  |     | can  | be  said  | that  | the  | model  |
| --- | --- | --- | --- | --- | --- | --- | ---------------------------- | --- | ---- | --------- | ----- | ---- | ------ |
PACF plot indicates the p and P values in the
 not accepted means t𝛼he model
SARIMA model. Based on Figure 9 and Figure
does not mee1t2 the residue process White Noise.
10, it is shown that there are cuts off after lag 2.
( 0,1,1)(1,1,1)
Thus, it is suggested that the possible values of
|         |       |       |            |             |     |      | Table 7. Box – Pierce Model Results  |     |     |     |     |     |     |
| ------- | ----- | ----- | ---------- | ----------- | --- | ---- | ------------------------------------ | --- | --- | --- | --- | --- | --- |
| q  are  | q=0,  | q=1,  | and  q=2.  | Meanwhile,  |     | the  |                                      |     |     |     |     |     |     |
|         |       |       |            |             |     |      |                                      |     |     |     |     |     | 12  |
possible p are p=0, p=1, and p=2. According to  Lag  12  24  (0,316,1 )(1,1,1)48
[26],  if  the  data  at  lag  12  (seasonal  lag)  is  Chi-Square  17.17  39.42  54.82  60.33
significant in the ACF and PACF plots and other  DF  9  21  33  45
|                                                |     |     |     |     |     |     | P-Value  |     | 0.046  | 0.009  | 0.010  |     | 0.063  |
| ---------------------------------------------- | --- | --- | --- | --- | --- | --- | -------- | --- | ------ | ------ | ------ | --- | ------ |
| seasonal lags (lags 24, 36, etc.) die down to  |     |     |     |     |     |     |          |     |        |        |        |     |        |
zero, then it is recommended to value P=1 and  Table  8  is  the  result  Box  –  Pierce  model
Q=1. Then, the values for d and D show the
 to perform a white noise test.
difference values. Based on the results of this
|     |     |     |     |     |     |     | The P-Value 1f2or all lags >  |     |     |     |  (0,05). Therefore, it  |     |     |
| --- | --- | --- | --- | --- | --- | --- | ----------------------------- | --- | --- | --- | ----------------------- | --- | --- |
study, it was shown that the values of d = 1 and  (c0a,n1 ,0b)(e1 ,1s,a1i)d  that  the  model
| D = 1 were due to differences twice in  |     |     |     |     |     | non- |     |     |     |     |     |     |     |
| --------------------------------------- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- |
accepted, which means th𝛼e model meets th1e2
| seasonal                                       | and  | seasonal       | differences.  |        | However,  |        |                                  |     |     |     |                |     |     |
| ---------------------------------------------- | ---- | -------------- | ------------- | ------ | --------- | ------ | -------------------------------- | --- | --- | --- | -------------- | --- | --- |
|                                                |      |                |               |        |           |        | residue process of White Noise.  |     |     |     | (0,1,0)(1,1,1) |     |     |
| according to [27], based on parameter testing  |      |                |               |        |           |        |                                  |     |     |     |                |     |     |
| that                                           | has  | been  carried  | out           | using  | the       | final  |                                  |     |     |     |                |     |     |

estimates of parameters, the models that meet
|        |                |      |                  |     |      |         | Table 8. Box – Pierce Model Results  |     |        |        |                      |     |        |
| ------ | -------------- | ---- | ---------------- | --- | ---- | ------- | ------------------------------------ | --- | ------ | ------ | -------------------- | --- | ------ |
| the    | P-Value        | <    | (0,05)  include  |     | the  | SARIMA  |                                      |     |        |        |                      |     | 12     |
| model  |                |      | ,                |     |      | ,  and  | Lag                                  |     | 12     | 24     | (0,316,0 )(1,1,1)48  |     |        |
|        |                | . 𝛼  |                  |     |      |         | Chi-Square                           |     | 14.94  | 25.18  | 42.70                |     | 50.45  |
|        |                |      | 12               |     | 12   |         |                                      |     |        |        |                      |     |        |
|        | (1,1,1)(1,1,1) |      | (0,1,1)(1,1,1)   |     |      |         | DF                                   |     | 10     | 22     | 34                   |     | 46     |
12
|     |     |     |     |     |     |     | P-Value  |     | 0.134  | 0.288  | 0.146  |     | 0.302  |
| --- | --- | --- | --- | --- | --- | --- | -------- | --- | ------ | ------ | ------ | --- | ------ |
(0,1,0)(1,1,1)

Based on the white noise process that has been
done, two models are obtained that fulfill the
residual White Noise process. The model will be
|     |     |     |     |     |     |     | determined      |       | by  comparing  |              | the  residual  |          | white    |
| --- | --- | --- | --- | --- | --- | --- | --------------- | ----- | -------------- | ------------ | -------------- | -------- | -------- |
|     |     |     |     |     |     |     | noise  results  |       | with           | the  normal  | distribution.  |          | All      |
|     |     |     |     |     |     |     | models          | meet  | the  normal    |              | distribution   | because  |          |
|     |     |     |     |     |     |     | the  overall    |       | value          | of  p–value  | >              |          | (0,05).  |
However, by paying attention to the graph, it can
be seen in Figure 11 that the SARIM𝛼A model
 is the best model because the
|     |     |     |     |     |     |     | data is around12 the red line.  |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | ------------------------------- | --- | --- | --- | --- | --- | --- |
Figure 10. Display of the PACF plot on-demand data
( 1,1,1)(1,1,1)
Apple products

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 28

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
MAPE value produced by the two models has
|     |     |     |     |     |     | the  same  | value,  both  | models  | are  | tested  | for  |
| --- | --- | --- | --- | --- | --- | ---------- | ------------- | ------- | ---- | ------- | ---- |
MAPE with the SARIMA model that has been
determined. Based on Figures 12 and 13, it can
|     |     |     |     |     |     | be  seen       | that  the  | MAD  | value  in  | the  additive  |          |
| --- | --- | --- | --- | --- | --- | -------------- | ---------- | ---- | ---------- | -------------- | -------- |
|     |     |     |     |     |     | decomposition  | model      | is   | smaller    | than           | in  the  |
multiplicative decomposition model. Therefore,
|     |     |     |     |     |     | the  additive decomposition model is  |     |     |     | the best  |     |
| --- | --- | --- | --- | --- | --- | ------------------------------------- | --- | --- | --- | --------- | --- |
model for the decomposition method.

Figure 11. Display of Normal Distribution

| Until  the  | SARIMA             | model        |                                     |                 |     |     |     |     |     |     |     |
| ----------- | ------------------ | ------------ | ----------------------------------- | --------------- | --- | --- | --- | --- | --- | --- | --- |
| selected    | as  the            | best  model  | in                                  | the  SARIM1A2   |     |     |     |     |     |     |     |
| method      | for  forecasting.  |              | That  is( 1b,1e,c1a)(u1s,e1 ,1t)he  |                 |     |     |     |     |     |     |     |
| model  has  | fulfilled          | the          | stages                              | of  diagnosis,  |     |     |     |     |     |     |     |
| namely      | showing            | the          | SARIMA                              | model           |     |     |     |     |     |     |     |
 characteristic white noise.
12
| (D1., 1D,1e)c(o1m,1p,1o)sition  |     |     |     |     |     |     |     |     |     |     |     |
| ------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Figure 13. Display of additive decomposition
| In       | the  process  | of        | the    | decomposition  |     |     |     |     |     |     |     |
| -------- | ------------- | --------- | ------ | -------------- | --- | --- | --- | --- | --- | --- | --- |
| method,  | there         | are  two  | types  | of  model      |     |     |     |     |     |     |     |
E. Sliding Window
decomposition which will later be compared with
After determining the best model in the
| the  SARIMA  | method:  | method  |     | decomposition  |     |     |     |     |     |     |     |
| ------------ | -------- | ------- | --- | -------------- | --- | --- | --- | --- | --- | --- | --- |
multiplicative  and  decomposition  additive.  SARIMA  method,  namely  the
|     |     |     |     |     |     | SARIMA |     |   model,  |     | and  | in  the  |
| --- | --- | --- | --- | --- | --- | ------ | --- | --------- | --- | ---- | -------- |
Figure 12 is a graphical description produced by
|     |     |     |     |     |     | decomposition  | metho12d,  |     | namely  | the  additive  |     |
| --- | --- | --- | --- | --- | --- | -------------- | ---------- | --- | ------- | -------------- | --- |
the method decomposition multiplicative. There
are  three  graphs:  actual,  fits,  and  graphics  decompo(s1i,t1io,1n) (1m,1o,1d)el,  the  sliding  window
trend. The blue color shows the basic graph, the  implementation was carried out on both models.
In the sliding window process, the data used as
red color indicates the chart fits, and the green
color shows the graph trend. The measurement  training  data  is  data  from  January  2014  to
results include MAPE with a value of 4, MAD  December 2018. Many possible sizes can be
used in choosing the window size, but due to
with a value of 1170, and MSD with a value of
|     |     |     |     |     |     | feasibility  | considerations,  |     | we  | select  | the  |
| --- | --- | --- | --- | --- | --- | ------------ | ---------------- | --- | --- | ------- | ---- |
1893145.
|     |     |     |     |     |     | candidate values for the time window through  |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --------------------------------------------- | --- | --- | --- | --- | --- |
trial and error. The values tested ranged from 40
to 60. Based on the results of the experiments,
we showed the three selected values for the
time windows that represented the results of the
|     |     |     |     |     |     | experiments    | on  both  | SARIMA   |         | and  additive  |        |
| --- | --- | --- | --- | --- | --- | -------------- | --------- | -------- | ------- | -------------- | ------ |
|     |     |     |     |     |     | decomposition  | methods.  |          | Table   | 9  shows       | the    |
|     |     |     |     |     |     | forecasting    | value     | of  the  | SARIMA  |                | model  |
(1,1,1)(1,1,1)12 in 2019.

Table 9. Forecasting results with SARIMA in 2019

|     |     |     |     |     |     | Year  | Month  W - 49  |     | W - 50  | W - 56  |     |
| --- | --- | --- | --- | --- | --- | ----- | -------------- | --- | ------- | ------- | --- |
|     |     |     |     |     |     | 2019  | Jan  27,257    |     | 27,242  | 26,834  |     |
|     |     |     |     |     |     | 2019  | Feb  27,577    |     | 27,753  | 27,636  |     |

|     |     |     |     |     |     | 2019  | Mar  25,891  |     | 26,088  | 26,359  |     |
| --- | --- | --- | --- | --- | --- | ----- | ------------ | --- | ------- | ------- | --- |
Figure 12. Display of multiplicative decomposition
|     |     |     |     |     |     | 2019  | Apr  26,012  |     | 26,194  | 27,305  |     |
| --- | --- | --- | --- | --- | --- | ----- | ------------ | --- | ------- | ------- | --- |
Figure 13 is a graphical description produced by  2019  May  26,440  26,631  28,450
|              |                |     |     |            |      | 2019  | Jun  26,366  |     | 26,598  | 29,379  |     |
| ------------ | -------------- | --- | --- | ---------- | ---- | ----- | ------------ | --- | ------- | ------- | --- |
| the  method  | decomposition  |     |     | additive.  | The  |       |              |     |         |         |     |
|              |                |     |     |            |      | 2019  | Jul  29,998  |     | 30,226  | 30,981  |     |
measurement results include MAPE with a value  2019  Aug  30,891  31,033  31,332
of 4, MAD with a value of 1168, and MSD with a  2019  Sep  29,103  29,234  29,634
|            |           |          |       |         |      | 2019  | Oct  29,302  |     | 29,421  | 29,734  |     |
| ---------- | --------- | -------- | ----- | ------- | ---- | ----- | ------------ | --- | ------- | ------- | --- |
| value  of  | 1890063.  | If  the  | MAPE  | values  | are  |       |              |     |         |         |     |
|            |           |          |       |         |      | 2019  | Nov  27,600  |     | 27,705  | 27,786  |     |
known to have the same value, then the two
|     |     |     |     |     |     | 2019  | Des  26,964  |     | 26,799  | 27,123  |     |
| --- | --- | --- | --- | --- | --- | ----- | ------------ | --- | ------- | ------- | --- |
decomposition models will be tested directly by

MAPE with the SARIMA model. Because the

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 29

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
|              |     |          |            |      |        |           | 2019  | Feb  | 0.11  |     | 0.11  | 0.08  |
| ------------ | --- | -------- | ---------- | ---- | ------ | --------- | ----- | ---- | ----- | --- | ----- | ----- |
| Meanwhile,   |     | table    | 10  shows  | the  | value  | of  the   |       |      |       |     |       |       |
|              |     |          |            |      |        |           | 2019  | Mar  | 0.07  |     | 0.07  | 0.05  |
| forecasting  |     | results  | from       |      | the    | additive  |       |      |       |     |       |       |
|              |     |          |            |      |        |           | 2019  | Apr  | 0.02  |     | 0.02  | 0.02  |
decomposition model in 2019.
|     |     |     |     |     |     |     | 2019  | May  | 0.10  |     | 0.11  | 0.10  |
| --- | --- | --- | --- | --- | --- | --- | ----- | ---- | ----- | --- | ----- | ----- |

|     |     |     |     |     |     |     | 2019  | Jun  | 0.05  |     | 0.06  | 0.04  |
| --- | --- | --- | --- | --- | --- | --- | ----- | ---- | ----- | --- | ----- | ----- |
Table 10. Forecasting results with decomposition in 2019  2019  Jul  0.16  0.16  0.15
|       |     |        |         |         |         |     | 2019  | Aug  | 0.11  |     | 0.11  | 0.10  |
| ----- | --- | ------ | ------- | ------- | ------- | --- | ----- | ---- | ----- | --- | ----- | ----- |
|       |     |        |         |         |         |     | 2019  | Sep  | 0.05  |     | 0.06  | 0.05  |
| Year  |     | Month  | W - 49  | W - 50  | W - 56  |     |       |      |       |     |       |       |
|       |     |        |         |         |         |     | 2019  | Oct  | 0.06  |     | 0.06  | 0.07  |
| 2019  |     | Jan    | 28,235  | 28,131  | 28,031  |     |       |      |       |     |       |       |
2019  Feb  30,773  30,773  29,917  2019  Nov  0.05  0.04  0.00
2019  Mar  29,518  29,519  28,986  2019  Des  0.04  0.04  0.03
| 2019  |     | Apr  | 29,007  | 29,083  | 29,008  |     |     | Sum  | 0.84  |     | 0.85  | 0.70  |
| ----- | --- | ---- | ------- | ------- | ------- | --- | --- | ---- | ----- | --- | ----- | ----- |
2019  May  29,545  29,607  29,373  MAPE (%)  7.02  7.07  5.82
| 2019  |     | Jun  | 30,243  | 30,269  | 29,815  |     |     |     |     |     |     |     |
| ----- | --- | ---- | ------- | ------- | ------- | --- | --- | --- | --- | --- | --- | --- |
2019  Jul  33,157  33,160  32,788  Therefore, the SARIMA model   is
| 2019  |     | Aug  | 33,169  | 33,255  | 32,965  |     |     |     |     |     |     |     |
| ----- | --- | ---- | ------- | ------- | ------- | --- | --- | --- | --- | --- | --- | --- |
the best model for forecasting data demand1 2for
| 2019  |     | Sep  | 31,232  | 31,326  | 31,292  |     |     |     |     |     |     |     |
| ----- | --- | ---- | ------- | ------- | ------- | --- | --- | --- | --- | --- | --- | --- |
2019  Oct  31,041  31,157  31,309  each product of the company C(V1., 1A,1B)C(1D,1. ,T1h)is is
2019  Nov  27,259  27,383  28,500  due to the MAPE value in the SARIMA model
2019  Des  27,999  28,080  28,409    windowing  size  56  is  the

|     |     |     |     |     |     |     | smallest  |     | valu12e  of  | 3.91%  | compared  | to  the  |
| --- | --- | --- | --- | --- | --- | --- | --------- | --- | ------------ | ------ | --------- | -------- |
F. MAPE Test  (a1d,d1i,t1iv)e(1 ,1w,1in)dowing  size  56  decomposition
|     | In  | the  MAPE  | test,  | calculations  |     | are  | model of 5.82%.  |     |     |     |     |     |
| --- | --- | ---------- | ------ | ------------- | --- | ---- | ---------------- | --- | --- | --- | --- | --- |
performed using data train and data testing 9:1
to determine the value of MAPE. The following  G. Recommendation
Based on the research results above, it is
| is  | the  | calculation  | result  | of  the  | MAPE  | test  |     |     |     |     |     |     |
| --- | ---- | ------------ | ------- | -------- | ----- | ----- | --- | --- | --- | --- | --- | --- |
determined that the model that can be used with
| between  |     | the  | SARIMA  | and  | decomposition  |     |     |     |     |     |     |     |
| -------- | --- | ---- | ------- | ---- | -------------- | --- | --- | --- | --- | --- | --- | --- |
methods.  Table  11  shows  the  results  of  the  the lowest level of MAPE value is 3.91% in the
ratio of 9:1 train testing, namely the SARIMA
| percentage  |     | of MAPE in the  |     | SARIMA method  |     |     |        |     |     |     |                |         |
| ----------- | --- | --------------- | --- | -------------- | --- | --- | ------ | --- | --- | --- | -------------- | ------- |
|             |     |                 |     |                |     |     | model  |     |     |     | with  sliding  | window  |
with the implementation of a sliding window. It
can be seen in the table that the MAPE value of  technique using windo12wing size 56. This model
|      |         |     |        |     |     |         | forecasts( 1,t1h,e1 )(r1e,c1o,1m)mended  |     |     |     | value  | of  safety  |
| ---- | ------- | --- | ------ | --- | --- | ------- | ---------------------------------------- | --- | --- | --- | ------ | ----------- |
| the  | SARIMA  |     | model  |     |     |   with  |                                          |     |     |     |        |             |
stock, minimum and maximum stock based on
windowing size 56 has the smallest MAP12E value
data demand at the company CV. ABCD. Figure
| of 3.91%.  |     |     |     | (1,1,1)(1,1,1) |     |     |     |     |     |     |     |     |
| ---------- | --- | --- | --- | -------------- | --- | --- | --- | --- | --- | --- | --- | --- |
14 is a graphical display of some products. The
|     | Meanwhile,  |     | table  | 12  | shows  | the  |     |     |     |     |     |     |
| --- | ----------- | --- | ------ | --- | ------ | ---- | --- | --- | --- | --- | --- | --- |
products in the picture include the color of apple
| percentage  |     | results  | of  MAPE  |     | in  the  | additive  |     |     |     |     |     |     |
| ----------- | --- | -------- | --------- | --- | -------- | --------- | --- | --- | --- | --- | --- | --- |
blue, the color of guava orange, the color of
| decomposition  |     |     | method  | by  implementing  |     | a   |     |     |     |     |     |     |
| -------------- | --- | --- | ------- | ----------------- | --- | --- | --- | --- | --- | --- | --- | --- |
sliding window. It can be seen in the table that  mango gray, the color of the orange is yellow,
and the color of pineapple green. The actual
| the  | value  | of  | MAPE  model  |     | decomposition  |     |       |          |        |              |        |             |
| ---- | ------ | --- | ------------ | --- | -------------- | --- | ----- | -------- | ------ | ------------ | ------ | ----------- |
|      |        |     |              |     |                |     | data  | in  the  | graph  | is  darker,  | while  | the  yield  |
additive with window size 56 has the smallest
| value of 5.82%.  |     |     |     |     |     |     | values forecasting has a more faded color.  |     |     |     |     |     |
| ---------------- | --- | --- | --- | --- | --- | --- | ------------------------------------------- | --- | --- | --- | --- | --- |

Table 11. MAPE Test Results of the SARIMA method with
Sliding Window

| Year  | Month     |      | W-49  | W-50  |     | W-56  |     |     |     |     |     |     |
| ----- | --------- | ---- | ----- | ----- | --- | ----- | --- | --- | --- | --- | --- | --- |
| 2019  |           | Jan  | 0.03  | 0.03  |     | 0.04  |     |     |     |     |     |     |
| 2019  |           | Feb  | 0.00  | 0.00  |     | 0.00  |     |     |     |     |     |     |
| 2019  |           | Mar  | 0.06  | 0.05  |     | 0.04  |     |     |     |     |     |     |
| 2019  |           | Apr  | 0.09  | 0.08  |     | 0.04  |     |     |     |     |     |     |
| 2019  |           | May  | 0.01  | 0.00  |     | 0.06  |     |     |     |     |     |     |
| 2019  |           | Jun  | 0.08  | 0.07  |     | 0.02  |     |     |     |     |     |     |
| 2019  |           | Jul  | 0.05  | 0.06  |     | 0.09  |     |     |     |     |     |     |
| 2019  |           | Aug  | 0.04  | 0.04  |     | 0.05  |     |     |     |     |     |     |
| 2019  |           | Sep  | 0.02  | 0.01  |     | 0.00  |     |     |     |     |     |     |
| 2019  |           | Oct  | 0.00  | 0.00  |     | 0.01  |     |     |     |     |     |     |
| 2019  |           | Nov  | 0.04  | 0.03  |     | 0.03  |     |     |     |     |     |     |
| 2019  |           | Des  | 0.08  | 0.09  |     | 0.07  |     |     |     |     |     |     |
|       | Sum       |      | 0.50  | 0.48  |     | 0.47  |     |     |     |     |     |     |
|       | MAPE (%)  |      | 4.14  | 3.97  |     | 3.91  |     |     |     |     |     |     |

Table 12. MAPE Test Results Additive Decomposition
method with Sliding Window

| Year  |     | Month  | W-49  | W-50  |     | W-56  |     |     |     |     |     |     |
| ----- | --- | ------ | ----- | ----- | --- | ----- | --- | --- | --- | --- | --- | --- |
| 2019  |     | Jan    | 0.01  | 0.00  |     | 0.00  |     |     |     |     |     |     |

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 30

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
CONCLUSION
The best model for the comparison of the
|     |     |     |     |     | SARIMA     |     | and    | decomposition  |       | methods    |     | is  the    |
| --- | --- | --- | --- | --- | ---------- | --- | ------ | -------------- | ----- | ---------- | --- | ---------- |
|     |     |     |     |     | SARIMA     |     | model  |                |       |            |     | with  a    |
|     |     |     |     |     | windowing  |     | size   | of  56         | with  | a  MA12PE  |     | value  of  |
3.91%. The MAPE va(lu1e,1 ,i1s) <(11,01%,1), so the model
can produce excellent forecasts. Based on the
|     |     |     |     |     | graph,  | when  |        | forecasting  |     | is  done  |           | with  the  |
| --- | --- | --- | --- | --- | ------- | ----- | ------ | ------------ | --- | --------- | --------- | ---------- |
|     |     |     |     |     | SARIMA  |       | model  |              |     |           | ,  there  | is  a      |
meeting between actual data an1d2 forecast data.
Therefore, the bes(t1 m,1o,1d)e(1l ,f1o,1r )forecasting each
type of fruit in CV. ABCD is the SARIMA model
|     |     |     |     |     |     |     |     |   with  | a  windowing  |     | size  | of  56.  |
| --- | --- | --- | --- | --- | --- | --- | --- | ------- | ------------- | --- | ----- | -------- |
Recommenda12tion values in 2023 and 2024 for
e(1a,c1h,1 )f(ru1i,t1 ,c1a)n be used as a reference for the
|     |     |     |     |     | company's  |     | CV.  | ABCD  |     | to  meet  |     | customer  |
| --- | --- | --- | --- | --- | ---------- | --- | ---- | ----- | --- | --------- | --- | --------- |
demand and avoid stock shortages.
Based on the research, further analysis
can also be suggested to use this method to
forecast seasonal time series data other than
|     |     |     |     |     | comparing  |     | the  | SARIMA  |     | and  | decomposition  |     |
| --- | --- | --- | --- | --- | ---------- | --- | ---- | ------- | --- | ---- | -------------- | --- |

|     |     |     |     |     | methods.  |     | Different  |     | ways  | include  |     | double  |
| --- | --- | --- | --- | --- | --------- | --- | ---------- | --- | ----- | -------- | --- | ------- |
Figure 14. Graph of comparison of actual data and forecast
|     |     |     |     |     | exponential  |     | smoothing,  |     | winter's  |     | method,  | and  |
| --- | --- | --- | --- | --- | ------------ | --- | ----------- | --- | --------- | --- | -------- | ---- |
results

others. In addition, it is also recommended to
In the picture above, the red box shows the
|     |     |     |     |     | use  | techniques  |     | of  | sliding  |     | windows  | with  |
| --- | --- | --- | --- | --- | ---- | ----------- | --- | --- | -------- | --- | -------- | ----- |
meeting between the actual data and the results  windowing size and utilize different models in
forecasting which has been done. The meeting
|     |     |     |     |     | application  |     | sliding  | windows.  |     | This  | is  | done  to  |
| --- | --- | --- | --- | --- | ------------ | --- | -------- | --------- | --- | ----- | --- | --------- |
between actual data and results forecasting is
|        |          |             |                 |     | know  | the  | effect  | of  | sliding  | windows  |     | on  other  |
| ------ | -------- | ----------- | --------------- | --- | ----- | ---- | ------- | --- | -------- | -------- | --- | ---------- |
| close  | enough.  | Therefore,  | the  following  |     |       |      |         |     |          |          |     |            |
methods.
| forecasting results in 2023 and 2024 can be a  |     |     |     |     |     |     |     |     |     |     |     |     |
| ---------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
reference for recommending safety, minimum,
REFERENCES
and maximum stock for companies CV. ABCD.
|     |     |     |     |     | [1]  | G.  | Merkuryeva,  |     | A.  | Valberga,  |     | and  A.  |
| --- | --- | --- | --- | --- | ---- | --- | ------------ | --- | --- | ---------- | --- | -------- |
Likewise,  the  chart  movements  show  similar  Smirnov,  “Demand  forecasting  in
movements for other types of products. Table
|     |     |     |     |     |     | pharmaceutical  |     |     | supply  | chains:  |     | A  case  |
| --- | --- | --- | --- | --- | --- | --------------- | --- | --- | ------- | -------- | --- | -------- |
13 shows the recommendations for each kind of
|     |     |     |     |     |     | study,”  |     | in  Procedia  |     | Computer  |     | Science,  |
| --- | --- | --- | --- | --- | --- | -------- | --- | ------------- | --- | --------- | --- | --------- |
fruit for the company's CV. ABCD. In the table,  Elsevier  B.V.,  2019,  pp.  3–10.  doi:
the  recommendation  data  provided  include  10.1016/j.procs.2019.01.100.
| minimum  | stock  | (Min),  safety  | stock  (SS),  | and  |      |     |        |     |                |     |     |         |
| -------- | ------ | --------------- | ------------- | ---- | ---- | --- | ------ | --- | -------------- | --- | --- | ------- |
|          |        |                 |               |      | [2]  | D.  | Yuni,  |     | “Perbandingan  |     |     | Metode  |
maximum stock (Max) for 2023 and 2024.
|     |     |     |     |     |     | Exponential    |     |     | Smoothing  |     | dan         | Metode  |
| --- | --- | --- | --- | --- | --- | -------------- | --- | --- | ---------- | --- | ----------- | ------- |
|     |     |     |     |     |     | Decomposition  |     |     | Untuk      |     | Meramalkan  |         |
Table 13. Display of recommendation results for each fruit
|     |     |     |     |     |     | Persediaan  |     | Beras  |     | (Studi  | Kasus  | Divre  |
| --- | --- | --- | --- | --- | --- | ----------- | --- | ------ | --- | ------- | ------ | ------ |

Bulog Lhokseumawe ),” Jurnal Visioner
2023
& Strategis, vol. 10, no. 1, 2021.
| -  Apple  | Mango  | Pineapple  | Strawberry  | Lemon  |     |     |     |     |     |     |     |     |
| --------- | ------ | ---------- | ----------- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
Min  26,684  23,870  43,027  3,970  11,236  [3]  B.  G.  Prianda  and  E.  Widodo,
SS  28,371  25,378  45,746  4,221  11,947  “PERBANDINGAN  METODE
| Max  29,709  | 26,575  | 47,904   | 4,420      | 12,510  |     |           |     |     |        |      |          |     |
| ------------ | ------- | -------- | ---------- | ------- | --- | --------- | --- | --- | ------ | ---- | -------- | --- |
|              |         |          |            |         |     | SEASONAL  |     |     | ARIMA  | DAN  | EXTREME  |     |
| -  Guava     | Orange  | Soursop  | Tangerine  | Lime    |     |           |     |     |        |      |          |     |
Min  24,931  87,890  1,817  5,555  12,263  LEARNING  MACHINE  PADA
SS  26,507  93,446  1,932  5,906  13,038  PERAMALAN  JUMLAH  WISATAWAN
Max  27,758  97,853  2,023  6,185  13,653  MANCANEGARA  KE  BALI,”
|           |        | 2024       |             |        |     | BAREKENG:  |     |     | Jurnal  | Ilmu  | Matematika  |     |
| --------- | ------ | ---------- | ----------- | ------ | --- | ---------- | --- | --- | ------- | ----- | ----------- | --- |
| -  Apple  | Mango  | Pineapple  | Strawberry  | Lemon  |     |            |     |     |         |       |             |     |
dan Terapan, vol. 15, no. 4, pp. 639–
| Min  26,738  | 23,918  | 43,113  | 3,978  | 11,259  |     |       |     |       |     |        |     |       |
| ------------ | ------- | ------- | ------ | ------- | --- | ----- | --- | ----- | --- | ------ | --- | ----- |
|              |         |         |        |         |     | 650,  |     | Dec.  |     | 2021,  |     | doi:  |
| SS  30,661   | 27,427  | 49,439  | 4,562  | 12,911  |     |       |     |       |     |        |     |       |
Max  33,895  30,319  54,652  5,043  14,272  10.30598/barekengvol15iss4pp639-650.
| -  Guava     | Orange  | Soursop  | Tangerine  | Lime    |      |     |          |               |     |     |             |     |
| ------------ | ------- | -------- | ---------- | ------- | ---- | --- | -------- | ------------- | --- | --- | ----------- | --- |
|              |         |          |            |         | [4]  | L.  | Parviz,  | “Comparative  |     |     | Evaluation  | of  |
| Min  24,981  | 88,067  | 1,820    | 5,566      | 12,287  |      |     |          |               |     |     |             |     |
Hybrid SARIMA and Machine Learning
| SS  28,647  | 100,988  | 2,087  | 6,383  | 14,090  |     |     |     |     |     |     |     |     |
| ----------- | -------- | ------ | ------ | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
Techniques Based on Time Varying and
| Max  31,668  | 111,638  | 2,308  | 7,056  | 15,576  |     |                 |     |     |     |                |     |       |
| ------------ | -------- | ------ | ------ | ------- | --- | --------------- | --- | --- | --- | -------------- | --- | ----- |
|              |          |        |        |         |     | Decomposition   |     |     | of  | Precipitation  |     | Time  |
|              |          |        |        |         |     | Series,” 2020.  |     |     |     |                |     |       |

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 31

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
[5] G. Idfi, A. Yulistyorini, T. Rahayuningsih, and sarimax models,” Energies (Basel),
V. A. K. Dewi, and E. Setyawan, “The vol. 14, no. 19, Oct. 2021, doi:
forecasting model of discharge at 10.3390/en14196021.
Brantas sub-basin using autoregressive [14] L. Martínez-Acosta, J. P. Medrano-
integrated moving average (ARIMA) and Barboza, Á. López-Ramos, J. F. R.
decomposition methods,” in IOP López, and Á. A. López-Lambraño,
Conference Series: Earth and “SARIMA approach to generating
Environmental Science, IOP Publishing synthetic monthly rainfall in the Sinú river
Ltd, Sep. 2021. doi: 10.1088/1755- watershed in Colombia,” Atmosphere
1315/847/1/012029. (Basel), vol. 11, no. 6, Jun. 2020, doi:
[6] Ni Kadek Ary Indah Suryani, Oka 10.3390/atmos11060602.
Sudana, and Ayu Wirdiani, “Forecasting [15] A. Syarif, “Forecasting the Development
Pneumonia Toddler Mortality Using of Islamic Bank in Indonesia: Adopting
Comparative Model ARIMA and ARIMA Model,” JTAM (Jurnal Teori dan
Multilayer Perceptron,” Jurnal RESTI Aplikasi Matematika), vol. 4, no. 2, p.
(Rekayasa Sistem dan Teknologi 190, Oct. 2020, doi:
Informasi), vol. 6, no. 4, pp. 528–537, 10.31764/jtam.v4i2.2790.
Aug. 2022, doi: 10.29207/resti.v6i4.4106. [16] L. Louisa, R. Fauzi, and E. Setiawan
[7] I. A. Lubis and P. Korespondensi, Nugraha, “Forecasting of Retirement
“USULAN PERENCANAAN SAFETY Insurance Filled via Internet by ARIMA
STOCK & FORECASTING DEMAND Models,” 2022.
DENGAN METODE TIME SERIES [17] T. I. Aulia and A. Atiqi Rohmawati,
PRODUKSI KERAN AIR DI PT KAYU “Prediksi Nilai Ekstrem Jumlah Kasus
PERKASA RAYA.” [Online]. Available: Harian Positif COVID-19 di Provinsi
www.bps.go.id, Jawa Timur dengan Model Vector
[8] E. Fitriastutik and M. Anityasari, Autoregressive Moving Average
“Forecasting Timbulan Sampah Kota (VARMA).” [Online]. Available:
Surabaya Menggunakan Time Series https://kawalcovid19.id/.
Analysis,” Jurnal Teknik ITS, vol. 9, no. [18] T. M. Wanjuki, A. Wagala, and D. K.
2, Feb. 2021, doi: Muriithi, “Evaluating the Predictive Ability
10.12962/j23373539.v9i2.56557. of Seasonal Autoregressive Integrated
[9] K. M. U. B. Konarasinghe, “Forecasting Moving Average (SARIMA) Models using
Foreign Guest Nights in Hill Country of Food and Beverages Price Index in
Sri Lanka,” Review of Integrative Kenya,” European Journal of
Business and Economics Research, vol. Mathematics and Statistics, vol. 3, no. 2,
7, p. 41, 2018, [Online]. Available: pp. 28–38, Apr. 2022, doi:
https://www.researchgate.net/publication/ 10.24018/ejmath.2022.3.2.100.
342503004 [19] D. Wati, “PERAMALAN JUMLAH
[10] A. Rizki, G. Baskoro, and I. Mariza, PENUMPANG KEBERANGKATAN BUS
“Supply and Demand Analysis by using DI TERMINAL PURABAYA
Comparison of Forecasting Method in MENGGUNAKAN METODE SARIMA
Motorcycles Tires Manufacturer,” (SEASONAL AUTOREGRESSIVE
Conference on Management and INTEGRATED MOVING AVERAGE),”
Engineering in Industry (CMEI), 2021. Surabaya, 2020.
[11] P. Kromkowski, S. Li, W. Zhao, B. [20] S. A. M. Tayib, S. R. M. Nor, and S. M.
Abraham, A. Osborne, and D. E. Brown, Norrulashikin, “Forecasting on the crude
“Evaluating Statistical Models for palm oil production in Malaysia using
Network Traffic Anomaly Detection,” SARIMA Model,” in Journal of Physics:
2019. Conference Series, IOP Publishing Ltd,
[12] H. Dong, X. Guo, H. Reichgelt, and R. Aug. 2021. doi: 10.1088/1742-
Hu, “Predictive power of ARIMA models 6596/1988/1/012106.
in forecasting equity returns: a sliding [21] R. A. Permana and D. Ikasari, “UJI
window method,” Journal of Asset NORMALITAS DATA MENGGUNAKAN
Management, vol. 21, no. 6, pp. 549– METODE EMPIRICAL DISTRIBUTION
566, Oct. 2020, doi: 10.1057/s41260- FUNCTION DENGAN
020-00184-z. MEMANFAATKAN MATLAB DAN
[13] P. Manigandan et al., “Forecasting MINITAB 19,” 2023.
natural gas production and consumption [22] W. G. S. Konarasinghe, “Comparison of
in united states-evidence from sarima Forecasting ability of Sama Circular
Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 32

ISSN 2089-8673 (Print) | ISSN 2548-4265 (Online)
Volume 13, Issue 1, March 2024
|     | Model,        | ARIMA  | and               | Decomposition  |             |
| --- | ------------- | ------ | ----------------- | -------------- | ----------- |
|     | Techniques,”  |        | 2020,  [Online].  |                | Available:  |
www.imathm.edu.lk/publications
| [23]  | R.  E.  | Wahyuni,  | B.  | Provinsi,  | and  J.  |
| ----- | ------- | --------- | --- | ---------- | -------- |
Tengah, “OPTIMASI PREDIKSI INFLASI
|     | DENGAN    | NEURAL      | NETWORK    |     | PADA    |
| --- | --------- | ----------- | ---------- | --- | ------- |
|     | TAHAP     | WINDOWING:  |            |     | ADAKAH  |
|     | PENGARUH  |             | PERBEDAAN  |     | WINDOW  |
SIZE?,” 2021.
| [24]  | Dwi  Kartini, Friska Abadi, and Triando  |      |           |              |         |
| ----- | ---------------------------------------- | ---- | --------- | ------------ | ------- |
|       | Hamonangan                               |      | Saragih,  | “Prediksi    | Tinggi  |
|       | Permukaan                                | Air  | Waduk     | Menggunakan  |         |
Artificial Neural Network Berbasis Sliding
|     | Window,”  | Jurnal  | RESTI  |     | (Rekayasa  |
| --- | --------- | ------- | ------ | --- | ---------- |
Sistem dan Teknologi Informasi), vol. 5,
|     | no.  1,  | pp.  | 39–44,  | Feb.  | 2021,  doi:  |
| --- | -------- | ---- | ------- | ----- | ------------ |
10.29207/resti.v5i1.2602.
[25]  N. Putu, R. Apriyanti, K. Gede, D. Putra,
|     | I.  Made,    | and         | S.  Putra,  |          | “Peramalan  |
| --- | ------------ | ----------- | ----------- | -------- | ----------- |
|     | Jumlah       | Kecelakaan  |             | Lalu     | Lintas      |
|     | Menggunakan  |             | Metode      | Support  | Vector      |
Regression,” 2020.
[26]  A. Otu, O. George A., O. Jude, M. Hope
Ifeyinwa, and I. Andrew I., “Application of
|     | Sarima       | Models     | in  | Modelling  | and      |
| --- | ------------ | ---------- | --- | ---------- | -------- |
|     | Forecasting  | Nigeria’s  |     | Inflation  | Rates,”  |
Am J Appl Math Stat, vol. 2, no. 1, pp.
16–28, Jan. 2014, doi: 10.12691/ajams-
2-1-4.
| [27]  | A.  A.           | Sidora  | and                    | L.  | Handayani,  |
| ----- | ---------------- | ------- | ---------------------- | --- | ----------- |
|       | Autoregressive   |         | Integrated             |     | Moving      |
|       | Average (Arima)  |         | Modelling to Forecast  |     |             |
Rainfall In Palu, vol. 1, no. 1. 2016.

Jurnal Nasional Pendidikan Teknik Informatika : JANAPATI | 33