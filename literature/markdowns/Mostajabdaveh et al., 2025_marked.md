---
conversion_metadata:
  converted_at: "2026-11-23T16:58:51Z"
  converter_tool: "markitdown"
  converter_version: "0.1.8"
  source_pdf: "Mostajabdaveh et al., 2025.pdf"
  source_pdf_sha256: "2c1bd8bb0c0a18bd7de527430abe300c1768b40625e601eb78e955a185657b17"
  page_count: 62
  markdown_char_count: 362766
---

<!-- PAGE-AWARE EXTRACTION (via pdfminer.six) -->

<!-- PAGE 1 -->

A Branch-and-Price Algorithm for Fast and Equitable Last-Mile

Relief Aid Distribution

Mahdi Mostajabdaveh1, F. Sibel Salman ∗2, and Walter J. Gutjahr3

1Department of Mathematics and Industrial Engineering, Polytechnique Montr´eal, 2500 Chem., Montreal,

H3T 1J4, Canada
2College of Engineering, Ko¸c University, Sarıyer, 34450, Istanbul, Turkey
3Department of Statistics and Operations Research, University of Vienna, Universit¨atsring 1, 1010,

Vienna, Austria

December 24, 2025

5
2
0
2

c
e
D
2
2

]
I

A
.
s
c
[

1
v
2
8
8
9
1
.
2
1
5
2
:
v
i
X
r
a

∗

Corresponding Author.

E-mail address: ssalman@ku.edu.tr Phone: +90 505 401 9602

1

---

<!-- PAGE 2 -->

Abstract

The distribution of relief supplies to shelters is a critical aspect of post-disaster humanitar-

ian logistics. In major disasters, prepositioned supplies often fall short of meeting all demands.

We address the problem of planning vehicle routes from a distribution center to shelters while

allocating limited relief supplies. To balance eﬃciency and equity, we formulate a bi-objective

problem: minimizing a Gini-index-based measure of inequity in unsatisﬁed demand for fair

distribution and minimizing total travel time for timely delivery. We propose a Mixed Integer

Programming (MIP) model and use the ϵ-constraint method to handle the bi-objective nature.

By deriving mathematical properties of the optimal solution, we introduce valid inequalities

and design an algorithm for optimal delivery allocations given feasible vehicle routes. A branch-

and-price (B&P) algorithm is developed to solve the problem eﬃciently. Computational tests

on realistic datasets from a past earthquake in Van, Turkey, and predicted data for Istanbul’s

Kartal region show that the B&P algorithm signiﬁcantly outperforms commercial MIP solvers.

Our bi-objective approach reduces aid distribution inequity by 34% without compromising ef-

ﬁciency. Results indicate that when time constraints are very loose or tight, lexicographic

optimization prioritizing demand coverage over fairness is eﬀective. For moderately restrictive

time constraints, a balanced approach is essential to avoid inequitable outcomes.

Keywords: Humanitarian logistics, Equitable aid distribution, Multi-objective, Branch-and-Price

1

Introduction

After a disaster, aﬀected individuals urgently need core relief items such as drinking wa-

ter, food, quilts, blankets, sleeping sacks, jackets, tents, lighting equipment, medical goods, and

other essential non-food items (UNHCR, 2024). These items are typically provided at tempo-

rary shelters where disaster-impacted individuals ﬁnd refuge after the catastrophic event. In the

devastating Maras earthquakes that struck Turkey in February 2023, the impact was profound,

resulting in over 54,000 fatalities, more than 100,000 individuals injured, and an additional 2.5

million people in need of shelter across Southeastern Turkey and Northwestern Syria. During

the initial response phase, emergency tents were distributed to those aﬀected, eventually leading

to the establishment of tent cities spanning 11 provinces in Southeastern and Eastern Turkey.

Over time, the aﬀected population transitioned to temporary housing solutions by establishing

container cities with better infrastructure and services. By May 2023, over 400 tent cities and

numerous container settlements with a collective capacity of approximately 100,000 containers

were accommodating nearly one million displaced individuals.

In large-scale disasters like the Maras earthquakes, logistical challenges are immense due to

limited resources and compromised accessibility during the initial stages of the crisis. Given the

impossibility of addressing the needs of all aﬀected individuals simultaneously and the complexity

2

---

<!-- PAGE 3 -->

of the operations, developing strategies and solutions for equitable and eﬃcient distribution of

aid is vital. Governmental and non-governmental organizations typically store inventory in one or

more depots and assign a set of shelters to each depot as part of their disaster preparedness plan.

These depots are strategically located based on geographic coverage, accessibility, risk assessment,

and proximity to vulnerable populations to ensure eﬃcient and swift disaster response. During the

early phase of disaster response, only locally prepositioned supplies are available for distribution.

In large-scale disasters like the Maras earthquakes,

logistical challenges arise from limited

resources and restricted accessibility during the crisis’s initial stages. Addressing all aﬀected indi-

viduals simultaneously is impossible, making strategies for equitable and eﬃcient aid distribution

crucial. Governmental and non-governmental organizations typically store inventory in depots

and assign shelters to each as part of disaster preparedness. These depots are strategically po-

sitioned based on geographic coverage, accessibility, risk assessment, and proximity to vulnerable

populations to enable swift and eﬃcient responses.

In the early disaster phase, only locally prepo-

sitioned supplies are available for distribution. The scarce supplies should be delivered swiftly to

alleviate the suﬀering (Hu et al., 2019).

The distribution of commodities to the shelters is based on the needs, information about the

state of the road network, and the available number of vehicles together with their capacities,

drivers, and volunteers gathered during an early assessment. This raises the question of how

to eﬃciently allocate and distribute the relief goods to the shelters.

If demands at all shelters

could be fulﬁlled or the delivery amount to each shelter is determined at ﬁrst, then the distribution

decisions would constitute a classical vehicle routing problem (VRP). However, optimizing the

relief amounts to be delivered to the shelters and the routes of the vehicles simulatenously may

provide a better solution. This is the problem we address in our study.

In the early hours of the disaster, supply is scarce and not all demand can be satisﬁed. For

instance, in the immediate aftermath of the Maras earthquakes in 2023, provinces such as Hatay

and Adıyaman were left with a large amount of unsatisﬁed demand, whereas other provinces,

such as Maras and Gaziantep, were more advantageous. In situations where part of the needs

of beneﬁciaries must remain unfulﬁlled, “eﬀectiveness” or “eﬃciency” cannot be the only goal;

equity becomes an essential consideration.

Equitable relief distribution remains an open research area in operations research and human-

itarian operations. This paper develops and solves a bi-objective optimization model as the basis

for a decision support tool to help aid agencies design eﬀective and equitable distribution plans.

The model addresses distributing supplies from a single depot by dispatching available vehicles to

shelters. It involves (i) determining the delivery amount to each shelter to partially or fully meet

3

---

<!-- PAGE 4 -->

its demand and (ii) planning vehicle routes while accounting for road damages and accessibility.

Figure 1 illustrates the structure of a solution by a small example.

Vehicle Capacity : 500

PrePositioned aid supply : 1400

Total shelters demand : 2150

300 / 450

Delivery / Demand

50 / 100

200 / 300

200 / 200

100 / 100

240 / 480

120 / 240

50 / 100

40 / 80

100 / 100

Figure 1: Example of three vehicle routes (shown with diﬀerent line types) delivering to shelters from
a single depot. Numbers above each shelter show delivered amounts and corresponding demands, with
demand satisfaction varying: 100% for the two rightmost shelters, but only 50% for the leftmost.

Within a bi-objective framework for determining Pareto-optimal solutions, we consider two

largely conﬂicting objectives. The ﬁrst objective aims to maximize the eﬃciency of the operation

by minimizing the overall transportation time of the vehicles. In addition, we also impose a time

limit for the completion of each individual vehicle route to achieve a service guarantee. The second

objective evaluates both the total (or average) unsatisﬁed demand and the degree of inequity in

its distribution among the aﬀected population.

Evaluation measures for allocation of beneﬁts to the individuals of a population have been

proposed under the name of Social Welfare Functions (SWFs) (see Karsu and Morton (2015),

Adler (2019), Chen and Hooker (2021)). In this paper, we apply a special SWF, deﬁned as a

weighted sum of two components: (i) average unsatisﬁed demand per victim and (ii) Gini’s mean

absolute diﬀerence of the values of unsatisﬁed demand across all victims. Gini’s mean absolute
diﬀerence builds on the well-known Gini index1, arguably the most prominent inequity measure

in the economic literature. For studies that use Gini index-related measures in operation research,

please refer to Section 2.2.

The problem presented in this study extends the classical Capacitated Vehicle Routing Prob-

lem (CVRP) by determining the delivery amounts at each location, while considering service level

constraints and optimizing for two objectives. Although our focus is on humanitarian logistics

applications, it is worth mentioning that CVRP extensions addressing both eﬃciency and equity

are also relevant in commercial logistics as exempliﬁed by Toth and Vigo (2014). Vidal et al.

1The Gini index is a measure of inequality within a distribution. A Gini index of 0 represents perfect equality,

while a Gini index of 1 corresponds to maximal inequality.

4

---

<!-- PAGE 5 -->

(2020) highlighted the desirability of incorporating appropriate equity measures to capture ser-

vice equity in vehicle routing problems. Matl et al. (2017) reviewed and analyzed equity measures

in vehicle routing models, proposing the Gini index as a promising measure for capturing inequity

in VRPs.

To our knowledge, no prior research has tackled a bi-objective problem that integrates explicit

routing, delivery amount decisions, and equity considerations. More importantly, our proposed

problem and algorithm oﬀer practical value, helping humanitarian operations managers allocate

scarce resources more eﬀectively and equitably. By optimizing post-disaster resource distribution,

we aim to ensure equitable access to essential supplies and support community recovery. Our

study contributes to the VRP and humanitarian logistics literature as follows: 1) We incorporate

a social welfare function based on the Gini index to balance eﬀectiveness and equity in relief

distribution. 2) We propose a bi-objective VRP-based MIP formulation, using the ϵ-constraint

method to address eﬃciency and equity trade-oﬀs. 3) We derive mathematical properties of

optimal deliveries. Based on these properties, we introduce two novel valid inequalities to tighten

the LP relaxation of the model, signiﬁcantly accelerating our column generation approach. 4) We

develop an eﬃcient solution approach to address computational challenges of a Gini-index-based

objective, including a column generation method and a GRASP heuristic for the pricing problem.

5) We design a Branch-and-Price (B&P) algorithm, enhanced with a heuristic to generate an

initial set of columns leading to a feasible solution. 6) Our computational study uses datasets

from Istanbul’s Kartal district and Turkey’s Van province, oﬀering insights into the trade-oﬀs

between objectives and the price of fairness in real-world scenarios.

The rest of the article is organized as follows. Section 2 discusses related works. The formal

problem deﬁnition, a mathematical model, the social welfare objective function, as well as prop-

erties of the optimal solution are presented in Section 3. In Section 4, we introduce our exact

solution method. Section 5 is devoted to our computational experiments. Finally, we conclude

our work and discuss future research directions in Section 6.

2 Literature review

2.1 Relief aid distribution

In recent years, numerous articles focused on the challenges associated with last-mile disaster

relief, with regard to various aspects such as relief aid distribution (Lin et al. (2011), Penna et al.

(2018), Bruni et al. (2018), Sheu (2014)), medical/technical crew routing and team deployment

(Talarico et al. (2015), Duque et al. (2016), Chen and Miller-Hooks (2012)), road restoration

post-disaster networks (Duque et al. (2016), Akbari et al. (2021), Ajam et al. (2022)) or victim

evacuation from aﬀected areas (Zhu et al. (2019), Molina et al. (2018)). A considerable portion of

5

---

<!-- PAGE 6 -->

these papers develops models with multiple objectives to account for the diverse evaluation criteria

used in humanitarian operations. Works such as Lin et al. (2011), Chang et al. (2014), Wang et al.

(2014), Huang et al. (2015), Molina et al. (2018), Ferrer et al. (2018), cf. also the survey Gutjahr

and Nolz (2016), exemplify this approach. For multi-objective vehicle routing in a more general

context, we refer to Jozefowiez et al. (2008); Zajac and Huber (2021). For comprehensive insights

into mathematical models for the humanitarian supply chain and emergency logistics management,
we recommend reviewing works such as Kundu et al. (2022), Habib et al. (2016), ¨Ozdamar and

Ertem (2015) or Anaya-Arenas et al. (2014).

An early paper by Balcik et al. (2008) addressed relief supply allocation and vehicle routing,

proposing a two-phase approach to minimize logistics and penalty costs for unmet or delayed de-

mands. Their algorithm ﬁrst determines delivery schedules, followed by inventory allocation. Nolz

et al. (2011) focused on post-disaster drinking water distribution, aiming to reduce operational

risk, water access travel time, and total vehicle travel time. Chang et al. (2014) implemented

a multi-objective genetic algorithm for relief distribution during Taiwan’s Chi-Chi earthquake.

Huang et al. (2015) studied aid distribution and allocation, emphasizing life-saving utility, fair-

ness, and delay costs. Moreno et al. (2018) optimized distribution center locations and ﬂeet

sizing under uncertainty with a two-stage stochastic model to reduce logistics costs and human

suﬀering. Vehicle routing is a crucial aspect of last-mile delivery, and for articles focusing on the

vehicle routing problem in humanitarian operations, readers can refer to the review by Anuar

et al. (2021).

While many studies concentrate on the eﬀective and eﬃcient distribution of relief aid in post-

disaster settings, none of the mentioned studies address the equity of distributed aids. This work

stands out from previous eﬀorts by considering both the eﬃciency and equity of distributions.

2.2 Equity in humanitarian logistics

The humanitarian logistics literature increasingly addresses equity (fairness) in post-disaster

logistics, particularly concerning emergency response times. Holgu´ın-Veras et al. (2013) intro-

duced deprivation cost to quantify human suﬀering in these contexts. However, Gutjahr and

Fischer (2018) highlighted that solely minimizing total deprivation costs, although initially ex-

pected to promote equitable solutions, was still insuﬃcient to ensure equity. To address this, they

proposed a measure based on Gini’s mean absolute diﬀerence in deprivation costs, an aggregation

function (Kostreva et al. (2004)) that balances eﬀectiveness and equity. Their case study on the

2015 Nepal earthquake demonstrated signiﬁcant equity gains with minimal eﬀectiveness losses.

Similarly, Alem et al. (2022) used the Gini coeﬃcient to optimize the equity-eﬀectiveness trade-oﬀ

in location-allocation problems, introducing valid inequalities and a clustering-based Lorenz curve

6

---

<!-- PAGE 7 -->

construction to streamline constraints and variables. Their model was tested on data from ﬂood

and landslide disasters in Rio de Janeiro state, Brazil.

In recent years, the Gini index and Gini’s mean absolute diﬀerence have been utilized to in-

corporate fairness considerations in various problems such as relief aid distribution in disaster

response (Gutjahr and Fischer (2018), Park and Berenguer (2020)), humanitarian food distribu-

tion (Eisenhandler and Tzur (2019a), Eisenhandler and Tzur (2019b)), shelter location in disaster

preparedness (Mostajabdaveh et al. (2019), Gutjahr (2021)), and equitable vaccine distribution
to control an epidemic (Enayati and ¨Ozaltın (2020), Gutjahr (2023)). For a recent and compre-

hensive examination of equity measures in Operations Research studies, including Gini-related

measures, readers are referred to Chen and Hooker (2021).

Several papers investigated humanitarian logistics problems using other approaches for en-

suring equity, such as the maxmin function (Rawlsian approach). Campbell et al. (2008) were

among the ﬁrst to apply equity concepts to disaster relief supply distribution, introducing an

equity-related objective deﬁned as minimizing maximum arrival time to demand points. They

employed local search heuristics to obtain signiﬁcantly diﬀerent solutions compared to conven-

tional objectives. Some articles use models representing uncertainty, see, for example, Noyan

et al. (2015), Noyan and Kahvecio˘glu (2018), Sabouhi et al. (2018), Fianu and Davis (2018),

Cheng et al. (2021), and Li et al. (2024). Other works examine the relief item distribution prob-

lem in a multi-period setting; see Yu et al. (2018), Huang and Raﬁei (2019), C¸ ankaya et al. (2019),
and Ekici and ¨Ozener (2020). We refer the reader to the review by D¨onmez et al. (2022) for fair-

ness in humanitarian logistics operations. Our work diﬀers from the studies mentioned above by

speciﬁcally addressing the problem of aid distribution, and by using a Gini-index-related metric.

In order to locate our paper within the existing literature, we can use the classiﬁcation in

the recent survey by Vidal et al. (2020). Therein, regarding models with equity objectives, three

types of papers are distinguished: papers dealing with (i) workload balance, (ii) service equity,

or (iii) collaborative planning. Our current work addresses the second of these types, service

equity. In this category, Vidal et al. (2020) indicate only two publications, namely Balcik et al.

(2010) and Huang et al. (2012).

The survey by Balcik et al. (2010) is close to our work as

it focuses on equity considerations in vehicle routing. The Gini index, the main metric concept

of the current paper, is already mentioned. Moreover, the authors already refer to supplies as

equity determinants, as opposed to arrival times or similar measures which prevail in the most

other articles on equitable routing. However, no publication dealing with equitable supply by a

Gini-based approach is referred to in the survey.

Huang et al. (2012) studied equitable aid distribution, but deﬁned equity in terms of standard

7

---

<!-- PAGE 8 -->

deviation and of maximum pairwise diﬀerence between individual service levels, where the service

level is determined for each aid recipient from delivery speed and delivery amount. More recently,

Soghrati Ghasbeh et al. (2022) focused on maximizing equity and minimizing response time in

post-disaster relief aid distribution, where equity is addressed by minimizing a weighted sum of

unmet demand for non-emergency commodities. Both Huang et al. (2012) and Soghrati Ghasbeh

et al. (2022) use equity concepts that are diﬀerent from our approach as they do not rely on the

Gini index.

Eisenhandler and Tzur (2019a) introduced the humanitarian pickup and distribution problem

for food donation logistics, addressing site selection, routing, and allocation under capacity and

working-hour constraints. The objective function combines total delivered units with a Gini-based

equity measure. A heuristic method was tested on data from food banks in Israel and Houston,

Texas. Eisenhandler and Tzur (2019b) extended this work with a segment-based formulation and

a new heuristic to handle complex scenarios, including multi-vehicle cases and time windows. Our

relief distribution problem shares similarities with these studies but diﬀers in its use of a more

general equity measure, its application context, structure, and solution method. Speciﬁcally, we

address multi-vehicle cases with a bi-objective formulation for equity and travel time, assuming all

demand points require service. Importantly, we compute exact solutions, tackling the challenge

noted in Eisenhandler and Tzur (2019b), where the authors state that solving their model by an

approach using column generation and branch-and-price would be a complex task.

Avishan et al. (2023) address the problem of routing relief logistics teams after a major disaster.

Their model decides on the service time of teams at each location and considers the equity of the

service time received by aﬀected sites. Equity is indirectly managed through a utility function,

where utility decreases each time unit when the service time exceeds a site’s critical need. The

study utilizes adjustable robust optimization to address the uncertainty in the travel times of

relief teams. To solve the problem eﬃciently, a heuristic approach is proposed. There are notable

diﬀerences with our model. We address the frequent case where relief supplies fall short of demand.

Contrary to the approach based on service time, our study explicitly calculates the amount of

relief supplies delivered to each location. Additionally, we directly consider equity. Furthermore,

instead of relying on heuristics, we employ an eﬃcient exact algorithm to solve the problem.

In summary, the literature on relief aid distribution that combines vehicle routing decisions

with decisions on deliveries while considering equity remains relatively limited. Here, we intro-

duce a novel bi-objective optimization model for determining a distribution plan that dictates

vehicle routes and delivery quantities to shelters. This model aims to minimize two objectives: (i)

total traveling time and (ii) inequity of relief supply distribution. Notably, none of the previously

8

---

<!-- PAGE 9 -->

mentioned studies have presented an exact solution method that eﬃciently addresses problems

of similar structure for real-world application sizes. Our problem focuses on the post-disaster re-

sponse stage, necessitating swift identiﬁcation of solutions. We believe that our developed eﬃcient

branch-and-price method for equitable relief item routing constitutes a signiﬁcant contribution in

terms of both practical utility and methodological advancement. Table 1 surveys related publi-

cations in comparison to our work.

Study

Multi-
Objective

Equity
Measure

Routing
Aspects

Campbell et al. (2008)

Huang et al. (2012)

No

No

Huang et al. (2015)

Moreno et al. (2018)

Eisenhandler
and Tzur (2019a)

Eisenhandler
and Tzur (2019b)

Ghasbeh et al. (2022)

Avishan et al. (2023)

Ours

Yes,
Max lifesaving utility,
Min delay cost,
Min variance
of demand ﬁll rates

Yes,
Min deprivation
costs,
Min logistics costs

Yes,
Max food allocation,
Max equity of food
distribution

Yes,
Max food
allocation,
Max equity of
food distribution

Yes,
Min unmet demand,
Min response time

Yes,
Min unmet demand,
Min max service
time diﬀerence

Yes,
Min total travel time,
Min inequity
of relief supply
distribution

Decision
on
Delivery
Quantities

No

Method

Local search
with insertion/
improvement

Yes

CPLEX / GRASP

Convex quadratic
network ﬂow,
VI algorithm

Two-stage
stochastic model,
heuristics

Large
neighborhood
search

Yes

Yes

Yes

Matheuristic

Yes

No

Yes

ALNS and
local search

Robust
optimization,
Heuristic

Branch-
and-Price

VRP/TSP
with
vehicle capacity

Vehicle-to-route
assignment

MinMax
Arrival Time

Min
Service level
diﬀerences

Demand
ﬁll rate
variance

Network ﬂow

Yes

Deprivation
costs

Vehicle-to-node
assignment

Gini-related
measure

Gini-related
measure

Weighted
unmet
demand

Utility of
service
time

Gini-related
measure

Single vehicle
Pickup and
delivery,
Vehicle capacity

Pickup and
delivery,
Vehicle capacity,
Time windows

Location-
routing

Pickup and
delivery,
Time windows

VRP with
vehicle capacity
and
travel time limit

Table 1: Summary of objectives, equity measures, routing decisions, and methodologies in relief
aid distribution studies considering equity

3 Problem deﬁnition and mathematical models

For the response phase after a disaster, we investigate the problem of planning vehicle routes

between a depot and shelter locations while simultaneously assigning relief supplies to the shelters.

A depot is a distribution center where relief items are pre-positioned in preparation for a disaster.

Shelters are assumed to receive supplies from a single depot, as it is conventional in practice for

9

---

<!-- PAGE 10 -->

a shelter to be assigned to a single distribution center.

The problem is deﬁned on a directed graph G = (V, A). The node set V = {0, ..., n, n + 1}

contains the depot that is represented by both node 0 and node n + 1, and n shelters. We denote

the set of all shelters as Vc = V \ {0, n + 1}. The set A is deﬁned as {(i, j) | i, j ∈ V, i ̸= j, i ̸=

n + 1, j ̸= 0}. To each edge (i, j), a travel time ti,j is assigned, which is calculated as the time for

traversing the shortest path between i and j in the post-disaster road network. We assume that

the necessary information on the road network, such as information on time required for road

restoration and traﬃc condition, has already been collected during an initial assessment phase
and has been taken into account in the computation of the numbers ti,j.2 Travel times are not

necessarily symmetric, so ti,j needs not be equal to tj,i.

Note that by the assumption above, the given road network graph has been extended to an

(almost) complete graph G. While traversing edge (i, j) of G, i.e., while traveling from node i to

node j, a route may physically pass through other nodes that lie on the shortest path between i

and j. This does not imply that the shelters located at these intermediate nodes are visited. For

example, suppose the physical network consists of three nodes, a depot and two shelters indexed 1

and 2, that lie on one and the same straight road in the indicated order. Then a vehicle may start

at the depot, visit shelter 1, visit shelter 2, and return then to the depot while passing through

node 1 once again. In the graph G, where the depot is indexed as node 0 or node 3, this second

passage does not count as a visit to shelter 1, since in G, the backward trip only corresponds

to a traversal of edge (2,3), but neither of (2,1) nor of (1,3). We would also like to note that

the triangle inequality might not hold in the original road network, but it holds in the complete

graph G by deﬁnition of ti,j, since if ti,j would be larger than ti,k + tk,j, then the path deﬁning

ti,j would not be a shortest path.

Each shelter i requires an amount of relief supply, di, which is calculated by an assessment of

the number of victims who need relief items at shelter location i. We are concerned with a single

commodity, or equivalently, a package combining several commodities with ﬁxed proportions that

are composed according to the common needs of victims. We assume that only the prepositioned

relief supply at the depot, C, is available for distribution among victims. Furthermore, we consider

the (frequent) situation where the prepositioned supply C is less than the total demand of shelters:

C < Pi∈Vc di, which is the challenging case from the viewpoint of equity.

A ﬂeet of m homogeneous vehicles, each with a capacity of Q, is based at the depot. Each

2It is worth mentioning that in practice, the values of the travel times ti,j can be time-dependent in the aftermath
of a disaster. For example, some damaged roads may be repaired, which reduces the values of tij (see, e.g., Moreno
et al. (2019), Moreno et al. (2020)). In the present work, we consider a small time horizon, such that changes of
travel times do not play a relevant role, but future work should address the situation of longer time horizons where
the assumption of constant travel times has to be relaxed.

10

---

<!-- PAGE 11 -->

vehicle performs only one route that starts from the depot and visits some of the shelters on the

post-disaster network. The total duration of each route has to be less than Ψ. Each shelter is

allowed to be visited only once for the purpose of delivering goods; however, it can act as an

intermediate node on a route. We do not allow split delivery, i.e., the demand of a shelter is

(partially or completely) covered by at most one vehicle.

We address two objectives for the problem, time eﬃciency and unsatisﬁed demand. To rep-

resent time eﬃciency, we minimize the total relief response time, which is the sum of all vehicles’

traveling times. As for the second objective, we combine the average unsatisﬁed demand per vic-

tim with an equity measure: Gini’s mean absolute diﬀerence of unsatisﬁed demand ratios between

individuals. A detailed explanation of this measure can be found in Section 3.2. Table 2 presents

the notation for the problem’s parameters.

In the following sections, we introduce a compact

formulation of the problem.

Table 2: Parameters

Parameter Deﬁnition

Q
di
D
ti,j
C
Ψ
m

Vehicle capacity
Demand for relief supplies at shelter node i
Total demand, D = Pi di
Time it takes to travel between nodes i and j
Total amount of available relief supply
Maximum delivery time (time when the last supply has to be delivered)
Number of vehicles

3.1 Mathematical model

To formulate our problem, we ﬁrst follow the vehicle ﬂow formulation for the VRP with

maximum travel time duration. This formulation is easy to understand, implement, and adapt to

additional assumptions. We refer to this formulation as the VF model in this work. The decision

variables are as deﬁned in Table 3.

Table 3: Decision Variables

Notation Description

Variable type Domain

xi,j
vi
ui
wi

1, if the vehicle directly travels from node i to node j
The amount of relief supply to node i
The amount of delivered vehicle load when reaching node i
The time that the vehicle visits node i, u0 = 0

binary
non-negative
non-negative
non-negative

∀i, j ∈ V
∀i ∈ Vc
∀i ∈ Vc
∀i ∈ V

objective 1: min z1 = X
(i,j)∈A

ti,jxi,j

objective 2: min z2 = D · I(v)

11

(1)

(2)

---

<!-- PAGE 12 -->

s.t. X

xi,j = 1,

∀i ∈ Vc,

j∈V \{0}

X
j∈V \{n+1}

xj,i = 1,

i ∈ Vc,

x0,j ≤ m,

X
j∈V \{0}

X
i∈V \{n+1}

xi,n+1 ≤ m,

vi ≤ di,

∀i ∈ Vc,

vi ≤ C,

X
i∈Vc

wj ≥ wi + ti,j − (1 − xi,j)M,

∀i, j ∈ V,

wj ≤ Ψ,

∀j ∈ Vc

uj ≥ ui + vi − (1 − xi,j)M,

∀i, j ∈ Vc,

uj ≤ Q,

∀j ∈ Vc

xi,j ∈ {0, 1},

∀(i, j) ∈ A,

vi, ui, wi ≥ 0

∀i ∈ Vc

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

(13)

The model starts with the two objective functions of our bi-objective problem, where ob-

jective 1 represents total traveling time, while objective 2 is the objective function expressing

inequity of demand coverage. The inequity measure I = I(v) will be deﬁned and explained in

Section 3.2. Constraints (3) ensure that each shelter will be visited once. Constraints (4) impose

ensure that a vehicle leaves a shelter exactly once. Constraints (5) and (6) make sure that not

more than m vehicles are in use. Constraints (7) and (8) guarantee that the delivered amount to

a shelter does not exceed the shelter’s demand, and that the sum of the delivered amounts is less

or equal to the total available relief supply at the depot, respectively. Constraints (9) calculate

the visiting time of each shelter i, represented by variable ui. Constraints (10) make sure that all

shelters are visited before time Ψ given that vehicles start at time 0. Constraints (11) calculate

the vehicle load at the time of visiting shelter i, and Constraints (12) guarantee that the vehicle

load does not exceed the vehicle capacity. Finally, Constraints (13) deﬁne the variables’ domains.

3.2 Representation of inequity

Unsatisﬁed demand in at least one shelter is an inevitable consequence of the situation con-

sidered in this paper, that of insuﬃcient overall supply. A straightforward approach (called

“utilitarian” in the literature) would simply minimize the total amount of unsatisﬁed demand.

However, it is well-known that this approach often leads to very unbalanced distributions of the

12

---

<!-- PAGE 13 -->

relief commodities, privileging parts of the population and grossly discriminating against other

parts. Thus, in a situation of scarce resources, balancing the amount of relief supply delivered

to shelter locations in a fair way plays a crucial role for achieving an allocation of supply that is

ethically tenable and well-accepted by the population. Therefore, we do not restrict our second,

coverage-related objective function to an evaluation of total coverage, but complement it by a

second term: an equity measure expressing the degree to which the unsatisﬁed demand in the

diﬀerent shelters is fairly distributed. The well-known Gini index seems to be the most popular

equity measure in the economic literature, so we have decided to build on this index.

In this way, we get two components for our second objective function: (i) an eﬀectiveness

term, representing the total (or, equivalently, average) unsatisﬁed demand and (ii) an inequity

term, quantiﬁed by means of the Gini index concept, which judges the extent of inequity of the

unsatisﬁed demand values across the population. The two terms are aggregated in the form of a

weighted sum. This produces a social welfare function belonging to a class called inequity-averse

aggregation functions (IAAFs) in Karsu and Morton (2015). For previous applications of the

same measure, see Gutjahr and Fischer (2018), Mostajabdaveh et al. (2019) or Gutjahr (2023).

Concerning a motivation of the way how our IAAF is constructed, we restrict us here to the

remark that a weighted sum is obviously the most natural approach to combine the two basic

terms. This approach has a long tradition in the literature: readers interested in an axiomatic

justiﬁcation of the chosen IAAF are referred to Porath and Gilboa (1994) and Argyris et al.

(2022). Moreover, the weighted sum formula can also be derived from game-theoretic models, as

shown in Schmidt and Wichardt (2019).

In a minimization problem concerning N individual persons, indexed ν = 1, . . . , N , let c(ν)

represent the cost or any alternative form of disutility encountered by individual ν.
In this
study, c(ν) quantiﬁes the unsatisﬁed demand (detailed further below). We deﬁne our IAAF as
N
ν=1 c(ν), and ∆ represents
I = µ + λ · ∆, where µ denotes the average cost, calculated as µ = 1
|c(ν) − c(ℓ)|, to measure the dispersion

Gini’s mean absolute diﬀerence, deﬁned as ∆ = 1
N 2

N P

N
P
ν=1

N
P
ℓ=1

of individual costs. It is well-known that ∆ = 2µG, where G denotes the Gini index. To use Gini’s

mean absolute diﬀerence ∆ instead of the Gini index G as the second term has the advantages

that ∆ can be linearized, and that ∆ is expressed in the same units as µ, such that the weight

factor λ is a dimension-less constant.

For 0 ≤ λ ≤ 1/2, the measure I is guaranteed to be monotonous in the individual costs c(ν)

(this is Axiom 4 in Porath and Gilboa (1994)), which excludes implausible solutions where the

value of I could be improved by increasing the costs of one or several individuals while keeping

the costs of the other individuals unchanged. In our computational results, we choose λ = 1/2.

13

---

<!-- PAGE 14 -->

In our study, we assume that the demand of each beneﬁciary is one unit, that is, di represents

the number of beneﬁciaries at shelter i. We deﬁne the unsatisﬁed demand of an individual ν at
shelter i as c(ν) = 1 − vi/di, assuming equal distribution within each shelter. In particular, c(ν) is

identical for all individuals ν at shelter i and can therefore be written as ci (i ∈ Vc). Note that

this term is always non-negative since the delivery amount vi to shelter i is less or equal to the
demand di. Moreover, the total demand D = Pi di is identical to the number N of beneﬁciaries.

The quantities µ and ∆ can be immediately calculated as follows.

µ =

1
D X
i∈Vc

di ci =

di · (1 − vi/di) =

1
D X
i∈Vc

(di − vi) = 1 −

1
D X
i∈Vc

vi,

(14)

∆ =

1
D2 X
i∈Vc

X
j∈Vc

didj |ci − cj| =

didj |vj/dj − vi/di| =

X
j∈Vc

1
D2 X
i∈Vc

X
j∈Vc

|divj − djvi|. (15)

1
D X
i∈Vc
1
D2 X
i∈Vc

Please note that our inequity measure does not refer to inequity in demand satisfaction ratios
between shelters, but between individuals.3 We multiply I by the constant D and adopt the

resulting expression as the inequity objective function in our problem.

D · I = X
i∈Vc

(di − vi) +

λ
D X
i∈Vc

X
j∈Vc

|divj − djvi|.

(16)

To linearize the non-linear term in the objective function, we introduce 2·|Vc|2 new continuous

variables alongside two sets of corresponding constraints. Speciﬁcally, we deﬁne auxiliary variables
i,j and τ −
τ +
i, j ∈ Vc. These variables allow us to express the objective function (16) as follows:

i,j = max{0, −(divj − djvi)} for every pair of

i,j = max{0, (divj − djvi)} and τ −

i,j, where τ +

(di − vi) +

X
i∈Vc

λ
D X
i∈Vc

X
j∈Vc

where

(τ +

i,j + τ −

i,j),

i,j = divj − djvi,

i,j − τ −
τ +
i,j, τ −
τ +

i,j ≥ 0,

∀i, j ∈ Vc,

∀i, j ∈ Vc.

(17)

(18)

Note that in view of constraint (17) and the fact that both τ +

i,j have positive coeﬃcients
in our minimization objective, at most one of these variables will assume a positive value in the

i,j and τ −

optimal solution.

3This is not the same: Imagine the situation where there are three shelters with 10, 100 and 1000 individuals,
respectively. Consider variant A where shelters 2 and 3 have a demand satisfaction ratio of vi/di = 0.5 while
shelter 1 has only a ratio of v1/d1 = 0.4, and compare it to variant B where shelters 1 and 2 have a demand
satisfaction ratio of 0.5 while shelter 3 has only 0.4. Then the inequity between the three demand satisfaction
ratios of the shelters is the same in both variants, but one would probably prefer variant A where the number of
individuals getting a share deviating from 50 % is much smaller than in variant B. Our formula (15) is able to
represent this preference since it weighs the absolute diﬀerence between the shelter-related ratios vi/di and vj/dj
by didj, the number of pairs of individuals aﬀected by the diﬀerence.

14

---

<!-- PAGE 15 -->

3.3 Characteristics of the optimal solution

A feasible solution X to our problem consists of two components: (i) a set of m vehicle routes

K that meet the maximum route length constraint, and (ii) a speciﬁcation of delivery quantities vi

to the shelter locations that meet the vehicle capacity constraint and the limitation imposed by

the amount of prepositioned relief items. Our ﬁrst objective function (total traveling time) is

already determined by the ﬁrst component, while the second objective function (the IAAF of

the uncovered demand) is exclusively determined by the second component. In this section, we

assume the vehicle routes in solution X are ﬁxed, resulting in a constant total travel time. Our

focus is on optimizing delivery quantities vi according to the second objective function (16). The

set of all nodes that are visited by route k will be denoted by Vk (k ∈ K). Then we have the

problem

min D · I = X
i∈Vc

(di − vi) +

λ
D X
i∈Vc

X
j∈Vc

|divj − djvi|

vi ≤ Q ∀k ∈ K

vi ≤ C

X
i∈Vk

X
i∈Vc

0 ≤ vi ≤ di ∀i ∈ Vc

(19)

(20)

(21)

(22)

For each route k ∈ K, set Dk = Pi∈Vk

di and introduce variables ξk = Pi∈Vk

vi.

The proofs of the following results can be found in the Online Supplement.

Lemma 1. There is an optimal solution v = (vi) of (19) – (22) for which within each set Vk, the
vi are distributed demand-proportional, i.e. as vi = ξk · di
Dk

(i ∈ Vk, k ∈ K).

By Lemma 1, when looking for optimal solutions, we can restrict ourselves to solutions in

which deliveries vi within each Vk are given by vi = ξk · di
Dk
(19) – (22) yields the following optimization problem in the non-negative variables ξk:

(i ∈ Vk, k ∈ K).

Insertion into

min
ξ

ψ(ξ) = D I = D − X
k

ξk +

λ
D X
k∈K

X
ℓ∈K

|Dℓξk − Dkξℓ|.

s.t. 0 ≤ ξk ≤ min(Q, Dk) ∀k, X
k∈K

ξk ≤ C.

(23)

(24)

The following two propositions will allow a solution of (23) – (24) by simple arithmetic calcu-

lations:

Proposition 1. If Dk

D ≤ Q

C for all k ∈ K, then the optimal solution of (23) – (24) is given by

ξk =

C
D

· Dk

(k ∈ K),

(25)

which constitutes perfect equity.

15

---

<!-- PAGE 16 -->

Proposition 2. If Dk

D > Q

C for some k ∈ K, then in an optimal solution ξ = (ξ1, . . . , ξm) of

(23) – (24), it holds that ξk = Q.

Note that taken together, Propositions 1 and 2 cover all possible cases. Therefore, we can

apply them alternatively in a step-by-step manner, starting with a feasible solution for ﬁxed xi,j

variables, going through the sets Vk, and computing the optimal values for the vi variables. This

is detailed in the Algorithm 1 presented in the following.

Algorithm 1 Optimal delivery quantities’ calculation procedure

Input: Feasible solution X
Output: The optimal vi given the ﬁxed xi,j
Set ¯K = K, K f ixed = ∅
while ¯K ̸= ∅ do
K vio = ∅
Set D′ = Pk∈ ¯K Dk
Set C ′ = min{C − Pk∈Kf ixed Pi∈Vk
for k ∈ ¯K do

vi, D′}

if Dk/D′ > Q/C ′ then
K vio = K vio ∪ {k}

end if
end for
if K vio == ∅ then
vi = (C ′/D′) · di,
¯K = ∅

else

∀i ∈ Vk, ∀k ∈ ¯K

vi = (Q/Dk) · di,
¯K = ¯K \ K vio
K f ixed = K f ixed ∪ K vio

∀i ∈ Vk, ∀k ∈ K vio

end if
end while

The algorithm determines the set Kvio of that k ∈ K to which Prop. 2 is applicable, and

sets the total delivery to the corresponding sets of nodes equal to Q. If there should not be such

a k, then Prop. 1 can be applied; otherwise, the instance can be reduced by removing the sets
corresponding to the k ∈ Kvio, reducing D and C correspondingly, and repeating the search.

Corollary 1. For a given vehicle route k, in the optimal solution of (23) – (24), only one of the

two equations ξk = Q or C

D Dk ≤ ξk ≤ Dk is valid for the total delivery amount ξk.

We enhance the solution method by leveraging the above results. Corollary 1 is utilized to

generate valid inequalities to enhance the lower bound provided by the Dantzing-Wolfe decom-

position. Algorithm 1 calculates the optimal supply distribution in our heuristics approaches.

With the result of Lemma 1, we enforce demand-proportional deliveries in the set partitioning

formulation of the problem, leading to a reduction in the number of columns.

16

---

<!-- PAGE 17 -->

4 Exact solution method

The model presented in Section 3.1 can be solved using a MIP solver. However, the computa-

tion times for this approach are prohibitive for medium and large instances commonly encountered

in practice. To address this, we introduce a Branch-and-Price (B&P) solution method. Our so-

lution approach incorporates several problem-speciﬁc components and improvements to tackle

the unique challenges of equitable relief supply distribution. First, in Section 4.2, we introduce

route-deliveries as columns within the column generation framework, enabling the simultaneous

optimization of vehicle routes and delivery quantities. Unlike most VRP literature, our pricing

problem cannot be reduced to a resource-constrained shortest path problem due to the speciﬁc

characteristics of our model, including the linearization constraints of the Gini absolute diﬀerence

objective, the total travel time constraint imposed by the ϵ-constraint method, and the delivery

quantity decisions. To overcome this, in Section 4.3.1, we develop a novel MIP model for the

pricing problem and design a customized GRASP algorithm (detailed in the Online Supplement)

for eﬃcient optimization.

Additionally, in Section 4.3.1, we propose two valid inequalities to accelerate the solution of the

pricing problem, derived from optimal solution properties presented in two propositions discussed

in Section 3.3. Finally, in Section 4.3.2, we develop an initial column generation heuristic based on

a Tabu Search algorithm, tailored to respect branching decisions at each node of the branch-and-

bound tree. This heuristic leverages our optimal delivery quantity allocation algorithm (Algorithm

1) to generate high-quality solutions within reasonable computational time, ensuring the exclusion

or inclusion of speciﬁc edges as required.

4.1 Multi-objective approach

To determine the set of Pareto-optimal solutions, we use the ϵ-constraint method, which

transforms the bi-objective problem into a series of single-objective problems by introducing

an additional constraint. Speciﬁcally, we adopt the augmented ϵ-constraint method proposed

by Mavrotas and Florios (2013), which enhances the main objective function by subtracting the

normalized slack variable of the added constraint. The augmented ϵ-constraint method transforms

the problem to

min{f1(x) − γ ·

s
θ

: f2(x) + s = ϵ, x ∈ X }

(26)

where γ is a small machine precision constant, θ = f max

2 − f min

2

is the range of f2(x) values, and

s ≥ 0 is a nonnegative slack.

To adopt this approach, we choose our inequity measure as the main objective function and

use the total traveling time objective for the ϵ-constraint, i.e., we interchange the two objective

17

---

<!-- PAGE 18 -->

functions in Subsection 3.1, such that now f1 = z2 and f2 = z1. The reason for the interchange

is that it is computationally easier to handle the more complicated fairness-related objective

function under formally simple constraints than, vice versa, a formally simple objective function

under more complicated constraints. Note that this has only computational relevance and does

not have any impact on the mutual rank of the two objective functions.

The optimal (i.e., minimal) value of the problem considering only the total travelling time

2

. To save runtime, we combine the augmented ϵ-constraint method with the

objective yields f min
adaptive ϵ-constraint approach: We start with the computation of the minimal solution x∗
problem with f1 as the objective function and set f max
front, we then iteratively decrease the value of ϵ from f max

1 of the
1). To ﬁnd the Pareto
. At each iteration, we solve

and ϵ equal to f2(x∗

2

2

to f min
2

the model (26) with a ﬁxed bound ϵ to obtain the optimal solution ˆx1, and set then ϵ equal to

f2(ˆx1) − δ, where δ is a small step size, ensuring in this way that the previous solution is excluded.

In the remainder of this section, we focus on solving a single instance of the problem with a

ﬁxed ϵ. In Section 5.4, we vary ϵ to determine a set of Pareto-optimal solutions and approximate

the Pareto front.

4.2 Route-delivery based formulation

A route-delivery is deﬁned as a sequence of nodes visited by a vehicle, respecting the route

length constraint, together with delivery quantities to the visited nodes that do not exceed the

demands and respect the vehicle capacity. Let R be the set of all feasible route-deliveries starting

from the depot. For a given route-delivery r ∈ R, the binary indicator variable yr is set to 1 if
route-delivery r belongs to the overall solution, qr

i ∀i ∈ Vc denotes the delivery amount to node i
by route-delivery r, and indicator parameter air is set to 1 if node i is visited by route-delivery r.
Note that if air = 0 then qr
i will be zero. The total length of the vehicle route in the route-delivery
r is denoted by tr. We deﬁne Nr to be the set of nodes that are visited in a route-delivery r.

Using these deﬁnitions, we can present an RDB formulation of the problem.

(di − X
r∈R

min X
i∈Vc
ij − τ −

s.t. τ +

qr
i yr) +

λ
D X
i∈Vc

X
j∈Vc

(τ +

ij + τ −

ij ) − γ

ϵ − Pr∈R tryr
θ

ij = (di · X
r∈R

qr
j yr) − (dj · X
r∈R

qr
i yr)

∀i, j ∈ Vc

tryr ≤ ϵ

airyr = 1,

∀i ∈ Vc,

yr ≤ m

X
r∈R

X
r∈R

X
r∈R

18

(27)

(28)

(29)

(30)

(31)

---

<!-- PAGE 19 -->

qr
i yr ≤ C

X
X
r∈R
i∈Nr
ij , τ −
τ +

ij ≥ 0,

∀i, j ∈ Vc

yr ∈ {0, 1},

∀r ∈ R

(32)

(33)

(34)

The objective function (27) is composed of two parts: the ﬁrst part is the equity measure of the

delivery amount, and the second part is derived from the total traveling time objective, our other

objective, which is incorporated here to deﬁne the slack variable s of the augmented ϵ-constraint

method (Mavrotas and Florios, 2013). Constraints (28) are designed to linearize the absolute

value term in the objective function. The total traveling time is restricted by ϵ in constraint (29).

Each node should be visited only once, which is ensured by Equation (30). Constraints (31) and

(32) limit the number of vehicles and the relief item supply, respectively.

4.3 Column generation

To solve the linear relaxation of the previous formulation, we use Column Generation (CG),

an iterative method that starts with a subset of route-deliveries and dynamically adds new route-

deliveries until optimality. Each CG iteration solves the Restricted Master Problem (RMP) for a
limited set of route-deliveries ¯R, corresponding to the linear relaxation of the RDB formulation
(27)–(34) with R replaced by ¯R ⊂ R. CG identiﬁes new route-deliveries from R \ ¯R by solving a
pricing problem, adding deliveries with negative reduced cost to ¯R and re-optimizing the RMP.

This process repeats until no negative reduced-cost deliveries remain, with the ﬁnal RMP solution

providing a lower bound for the model (27)–(34).

4.3.1 Pricing subproblem

The pricing problem identiﬁes a single vehicle route starting from the depot, visiting some

nodes, and delivering certain amounts of the relief item to each visited node while adhering to

maximum route length and vehicle capacity constraints. Its objective minimizes the reduced cost

of the variables yr. The full mathematical model is provided in the Online Supplement.

By Lemma 1, the optimal solution of the original problem has demand-proportional deliveries

for each route. Enforcing this property in the pricing problem does not compromise the complete-

ness of the CG approach, while signiﬁcantly reducing the number of columns and improving CG

convergence. To enforce demand-proportionality, we add the following valid inequality:

qidj ≤ qjdi + didj(1 − aj),

∀i ∈ Vc, j ∈ Vc, i ̸= j

where ai indicates whether node i is visited, and qi is the delivery amount to node i.

Based on Corollary 1, we can also add valid inequalities to constrain total deliveries:

(C/D) X
i∈Vc

diai ≤ X
i∈Vc

qi + Cz

19

(35)

(36)

---

<!-- PAGE 20 -->

(C/D) X
i∈Vc

diai ≤ Q + Cz

qi ≥ Qz

X
i∈Vc

(37)

(38)

where z is a binary variable.

We solve the pricing problem using Gurobi 9.5, which eﬃciently handles large instances within

reasonable time limits. However, since the pricing problem is the most time-intensive part of

B&P algorithms (Pecin et al., 2017; Costa et al., 2019), we accelerate the process using a GRASP

heuristic. GRASP constructs initial solutions using a greedy randomized approach and reﬁnes

them with a local search (Resende and Ribeiro, 2010). Details of the GRASP heuristic are

provided in the Online Supplement.

In each CG iteration, we ﬁrst run GRASP to generate route-deliveries with negative reduced

costs. If GRASP fails, we solve the pricing problem using Gurobi. To accelerate the CG process

while managing the size of the column set, we add a maximum of 10 columns using GRASP and

2 columns when employing Gurobi. We utilize Gurobi’s ’PoolSolutions’ parameter to obtain two

solutions with negative reduced costs. We only terminate the CG when the optimal solution of

the pricing model solved by Gurobi is non-negative.

4.3.2 Generating initial columns

To enhance the eﬃciency of our algorithm, we populate set ¯R with feasible and high-quality

initial columns, as this signiﬁcantly improves the performance of CG (Feillet, 2010). To achieve

this, we ﬁrst construct initial routes using a parallel Clarke and Wright savings heuristic (CW)

and then reﬁne these routes with a Tabu Search (TS) algorithm.

In our Tabu Search, we use a Relocate move, which removes a node from one route and inserts

it into the best possible position in another route. To restrict the number of possible moves and

to accelerate the TS, we employ heuristic pruning (Toth and Vigo (2003)).
Initially, for each
node, we deﬁne the set of nnear nearest neighbors and only insert a node before or after one

of its neighbors.

In every iteration, we randomly select a subset of η nodes, using a uniform

probability distribution, and evaluate all candidate moves. A move with the best ﬁtness value

will be accepted if it is not prohibited. We also use the Aspiration Criterion (Glover (1990)),

meaning that we do accept a prohibited move if it improves the best solution found so far.

The accepted move is then considered prohibited and will be kept in the tabu list for a certain

number of iterations, randomly selected between ωmin and ωmax. The algorithm continues until
the number of consecutive iterations without improvement exceeds itNO. To evaluate the ﬁtness

of a new solution, we ﬁrst decide on the delivery quantities to each node using Algorithm 1. Next,

we calculate the ﬁrst two terms of the objective (27) and add penalty costs for the violation of

20

---

<!-- PAGE 21 -->

constraints on maximum route length and the number of available vehicles to obtain the ﬁtness

value.

Algorithm 2, which uses Algorithm 1 as a subprocedure, presents the steps of our TS heuristic.

In the description of Algorithm 2, we denote the best solution (e.g., a solution with the smallest
ﬁtness value) found so far by sBS, and the best feasible solution by sBF S. We deﬁne sIN as the
incumbent solution and S CA as the set of candidate solutions for the next incumbent solution; this
set consists of neighbor solutions of sIN generated by the Relocate move. A move (i, k) is deﬁned

by the node i that is relocated from its current route to the best position in the destination route

k. Please refer to the Online Supplement for detailed information on our Tabu Search algorithm.

4.4 Branch and Price

We propose a branch-and-price (B&P) algorithm, which is essentially a branch-and-bound

algorithm where the lower bound computation in the nodes is performed by solving linear relax-

ations of the RDB formulation using CG. If CG provides a fractional solution, a branching step

is carried out by dividing the feasible set of integer solutions in a way where the two resulting

subsets exclude the fractional solution. Each of these new problems will be solved by CG. The

algorithm continues to branch on nodes with fractional solutions until the lower bound and the

upper bound coincide. In three cases we do not explore a node further: (i) if the solution produced

by CG is integer, which provides an upper bound on the problem,(ii) if the problem assigned to

the considered node is infeasible, (iii) if the lower bound provided by CG is larger or equal to

the currently best found upper bound. Figure 2 illustrate the general framework of our B&P

algorithm.

Use model
(27)-(34) as
the intial
problem at
the root
node

Is there any 
active node?

Yes

Select next
active node

Initial Column generation
- Tabu Search

Initial 
columns

No

Stop:
Incumbent solution
is optimal

Updated
reduced costs

Master Problem

Add new columns

Pricing Problem

GRASP

MIP/
Gurobi

Yes

Stop CG

Found 
Route-deliveries 
with NRC?

No

)

G
C

(
n
o
i
t
a
r
e
n
e
G
n
m
u
o
C

l

Feasible 
solution

Update UB

If all nodes at a tree level
are explored, update LB

Yes

Can we prune 
the node?

No

Branch

Figure 2: A ﬂowchart representing the main components of our branch-and-price algorithm and
their interactions.

Given that the common branching on arc variables in arc-based formulations, like our VF

model, does not eﬃciently yield integer solutions quickly (Dayarian et al., 2015), we opt to branch

21

---

<!-- PAGE 22 -->

on edges instead, as recommended by Desaulniers et al. (2015). One of the advantages of this

branching scheme is that it does not require changing the RMP and can be imposed only by

updating the pricing problem and the column set.

We calculate the values xi,j in an optimal solution of the RMP by xi,j = Pr yrbr

i,j where br
i,j
is the binary parameter indicating whether route-delivery r uses arc (i, j) or not. To accelerate

the branching variable selection, we use a simple heuristic rule by branching on the variable that

has the closest value to 0.5. Our computational results show the eﬀectiveness of this approach.

Branching creates two new nodes; one with the implicit constraints xi,j = 0 and xj,i = 0,

which we call the left node, and one with implicit constraint xi,j = 1 or xj,i = 1, which we refer

to as the right node. In the left successor node, we remove the columns whose routes traverse arc
(i, j) or (j, i) from ¯R. Both (i, j) and (j, i) are removed from the graph G and the subproblem is
updated accordingly. In the right successor node, we eliminate all route-deliveries from ¯R that visit

node i (node j) but do not directly go to the node j (node i), respectively. To avoid generating

routes that do not visit i and j consecutively during CG, we add the following constraints to the
subproblem. Let us deﬁne ¯E as the set of edges that should be visited.

xi,j = aj,

∀i, j ∈ ¯E, i = 0,

xi,j + xj,i = ai,

∀i, j ∈ ¯E, i, j ̸= 0,

ai = aj ∀i, j ∈ ¯E, i, j ̸= 0.

(39)

(40)

(41)

To ensure at least one feasible solution for RMP, we run the TS to ﬁnd some feasible solutions

prior to solving RMP at each node of the B&P tree. We regard a node in B&P tree as infeasible

if its corresponding graph becomes disconnected as a result of the omission of edges, or if the
subproblem cannot ﬁnd a feasible route-delivery. Infeasibility also arises when edges in ¯E form a

cycle that does not contain the depot. To update the upper bound more frequently, we solve the

route-delivery based formulation (27)-(34) at every χ nodes of the search tree with the current set

of columns using Gurobi. Here, χ is deﬁned as a parameter of our B&P approach which controls

the frequency of which we solve the route-delivery based model.

5 Computational results

We perform a computational evaluation of the proposed exact solution method using two data

sets from the literature. The ﬁrst data set, adopted from Noyan et al. (2015), is related to the

2011 Van province earthquake, encompassing 60 instances. The second data set, drawn from Kılcı

et al. (2015) and Mostajabdaveh et al. (2019), is based on real data from Istanbul’s Kartal district
and comprises 40 instances. Both datasets are available at GitHub4.

4https://github.com/mahdims/ReliefAid_Distribution

22

---

<!-- PAGE 23 -->

Computational experiments were performed on a workstation equipped with an i7-9700k Intel

processor and 16 GB RAM, running the Ubuntu 20.04.4 operating system. All mathematical

models, including the pricing problem and the VF model, are solved using the Gurobi 9.5 solver.

In practical scenarios, our approach addresses problems that arise in the immediate aftermath of

a disaster, when time is of the essence. As such, computational solution methods must provide

solutions within a reasonable timeframe. To accommodate this constraint, we limit the execution

time for both the B&P algorithm and the Gurobi application of the VF model to 2 hours for

all instances. This is a reasonable time limit as the alternative manual approach would take

signiﬁcantly more time, at least several hours, as it requires solving the combined problem of

determining vehicle routes and delivery amounts to shelters.

For the single-objective minimization problem, we deﬁne the percentage gap between the best-

known solution value (UB) and the best lower bound (LB) as Gap = ((U B−LB)/U B)·100. When

solving the problem with both the VF model and B&P, we employ a relative gap drop below 0.01%

as an additional termination criterion. Based on our preliminary tests, we set the parameter χ

equal to 2 to achieve a balance between execution time and B&P algorithm convergence.

To determine the RMP objective function, we need to ﬁnd the value θ for each considered

instance. This parameter represents the diﬀerence between the minimum and maximum of f2, i.e.,

the total traveling time of the vehicles. To save runtime in the context of bi-objective optimization,

we replace the computation of minimal and maximal total traveling time for the original problem

by solving the corresponding linear relaxations of these two problems with CG. This still yields a

valid θ. We use these θ values in experiments with both the VF model and the B&P method so

we can directly compare the objective values of the solutions yielded by these methods.

5.1 Van earthquake case study

Turkey has experienced several severe earthquakes over the past few decades. One of the

most destructive earthquakes struck eastern Turkey in Van province on October 23, 2011. The

death toll rose to 600 people, while 4,100 individuals were injured. The 7.2 magnitude earthquake

and its aftershocks left approximately 60,000 people homeless. One month after the event, about

120,000 people continued to receive warm food daily from the Van Food Assistance Center (Mehdi

and Nazmazar (2013)). Fig. 3 shows the map of Van province, including the locations of demand

nodes and junction points, as well as the depot. For more details about this case and how we

prepared data for our analysis, refer to the Online Supplement.

Next, we present and analyze the computational results for the 60 instances derived from the

Van province data set. We categorize the instances into four types based on vehicle capacity and

maximum route length constraints. Type A instances have abundant vehicle capacity and regular

23

---

<!-- PAGE 24 -->

maximum route length. Type T and V T instances feature regular maximum route lengths, with

tight and very tight vehicle capacities, respectively. Type V T L instances exhibit both very tight

vehicle capacity and maximum route length constraints. In these experiments, we set the value

of ϵ to 0.85 m · Ψ, recalling that Ψ represents the maximum tour length and m is the number of

available vehicles.

Table 4 summarizes computational results for the Van earthquake case study, comparing

the VF model solved with Gurobi to our B&P algorithm across various instance types, with

metrics averaged by instance type. The Gap% column shows the optimality gap, and Time lists

computational time in seconds for both methods. For the B&P algorithm, we include # Nodes

(nodes explored), Avg. Columns (average columns per node), and the total columns generated

by the MIP and GRASP methods for the pricing problem, labeled as # Columns MIP and #

Columns GRASP. The LB-Gap% column indicates the percentage gap between lower bounds from

Gurobi and B&P, with positive values showing B&P achieved a superior bound. The detailed

computational results are reported in the Online Supplement.

As evident from Table 4, the B&P algorithm consistently ﬁnds a better or equal lower bound

than the MIP solver across all instances. On average, the B&P algorithm provides a 1.347%,

1.185%, and 1.427% better lower bound for instances with 15, 30, and 60 nodes, respectively.

Although the MIP solver may converge to the optimal solution faster than the B&P algorithm

in “easy” instances (i.e., instances of types A and T), the B&P algorithm outperforms the MIP

solver in all challenging instances (i.e., instances of types VT and VTL) in terms of execution

time and optimality gap.

Table 4: Summary of computational results from the Van earthquake case study

Instance
type

Model

Gap% Time Gap% Time

B&P

#
Nodes

Avg.
Columns

Van15 A
Van15 T
Van15 VT
Van15 VTL
Van30 A
Van30 T
Van30 VT
Van30 VTL
Van60 A
Van60 T
Van60 VT
Van60 VTL
Average

0.000
0.005
2.699
2.691
0.000
0.004
2.395
2.394
0.000
0.018
1.733
4.292
1.352

0.6
0.5
7200.4
7200.1
2.1
3.4
7201.0
7201.0
27.7
3691.7
7202.1
7201.6
3911.0

0.001
0.000
0.007
0.006
0.004
0.004
0.011
0.011
0.008
0.005
0.014
0.011
0.007

13.7
14.3
54.9
109.3
388.4
305.3
6273.6
6064.8
3403.8
1195.3
7229.9
3709.5
2396.9

1
1
4
7
1
1
15
18
8
1
3
10
6

84
102
310
245
178
285
912
455
529
573
4107
841
718

#
Columns
MIP
42
44
136
222
71
82
430
276
233
111
8
19
139

#
Columns
GRASP
39
56
274
325
102
198
1524
1003
424
454
4470
1327
849

LB-Gap%

0.000
0.001
2.698
2.690
0.000
0.001
2.369
2.371
0.000
0.001
1.639
4.066
1.320

Solving instances of types VT and VTL proves to be highly challenging, with the MIP solver

24

---

<!-- PAGE 25 -->

unable to converge to the optimal solution within the 2-hour time limit for any of these instances.

In contrast, the B&P algorithm ﬁnds high-quality solutions for all these instances, with an average

gap of only 0.01%. For all 60 tested instances, our proposed algorithm either provides an optimal

solution and veriﬁes its optimality or ﬁnds a very high-quality solution with an average gap of

0.007% within the speciﬁed time limit.

From our computational results, it is evident that as the problem becomes more restrictive,

regardless of its size, the optimality gap reported by the MIP-solver drastically increases.

In

contrast, the optimality gap for the B&P algorithm remains relatively stable. Remarkably, despite

the B&P algorithm’s shorter runtime, its relative gap is consistently smaller than the one reported

by the model, particularly for challenging instances.

In summary, our computational results on the Van data set suggest that the B&P algorithm

is distinctly more eﬃcient than solving the VF model by a MIP-solver. It can provide the optimal

solution or a very high-quality solution in a reasonable time. Therefore, the proposed B&P

algorithm is reliable to be utilized for decision making in post-disaster situations when both time

and solution quality are of the utmost importance.

Figure 3: Map of Van province: the demand nodes are represented by red dots, the road junction points
by green triangles, and the depot by a blue star.

5.2

Istanbul-Kartal real data

In this section, we test our approach on the data of the Kartal district of Istanbul provided by

Kılcı et al. (2015), which were also used in Mostajabdaveh et al. (2019) for a location-allocation

problem rather than a routing problem. As illustrated in Fig. 4, we adopt the twelve shelter

locations proposed by Mostajabdaveh et al. (2019) and select a depot location based on the

25

---

<!-- PAGE 26 -->

actual location of a relief supply distribution center in the region. We assume that m = 3 identical

vehicles are available for distributing relief supplies among the shelter locations. Additionally, we

have ﬁxed the value of ϵ to 0.85m · Ψ. For more information about the data preparation process,

please refer to the Online Supplement.

Figure 4: Map of Istanbul’s Kartal district highlighting selected shelter locations (marked in green) and
the central relief aid distribution center (marked in yellow).

Table 5 summarizes our computational results for the Kartal case study, comparing the perfor-

mance of the VF model solved with Gurobi and our B&P algorithm across various instance types.

The meaning of the columns is the same as in Table 4. We report the detailed computational

results in the Online Supplement.

Table 5: Summary of computational results for the Kartal case study

Instance
type

Model

Gap% Time Gap% Time

B&P

#
Nodes

Avg.
Columns

Kartal A
Kartal T
Kartal VT
Kartal VTL
Average

0.000
5.148
3.834
5.179
3.540

0.2
7200.0
7200.0
7200.0
5400.1

0.004
0.003
0.005
0.007
0.005

250.6
931.6
915.8
783.0
720.3

68
308
341
70
197

90
291
230
140
188

#
Columns
MIP
661
2310
2116
790
1469

#
Columns
GRASP
496
2128
1958
512
1274

LB-Gap%

-0.003
5.566
4.055
5.563
3.795

In these instances, the average optimality gap obtained by the B&P algorithm turned out

to be only about 1/775 of the average gap reported by the VF model solver, which is especially

signiﬁcant in view of the much shorter runtime of B&P (only 11/100), compared to the model

solver. Remarkably, the B&P algorithm reaches the desired optimality gap in all 40 instances

except one. Contrary to that, the model solver acts unpredictably, obtaining gaps of largely

varying size, and only converges to the desired gap in type A instances. This conﬁrms the

superiority of the B&P approach again.

26

---

<!-- PAGE 27 -->

5.3 Contributions of the algorithmic components

Our B&P algorithm beneﬁts from several enhancements, including an initial column generation

heuristic, GRASP heuristics for the pricing problem, and valid inequalities for the mathematical

pricing model. To evaluate the impact of these components on the performance of our B&P

algorithm, we conducted a comprehensive analysis by introducing three distinct variations: (i)

B&P without GRASP, (ii) B&P without valid inequalities, and (iii) B&P without initial route

enhancements via Tabu Search. For this experiment, we utilized challenging instances from the

Van earthquake dataset. Our ﬁndings indicate that the inclusion of Tabu Search for initial column

enhancement is essential for achieving superior algorithm performance, as omitting it results in a

54.4% increase in runtime and gaps that are 59 times larger. Similarly, excluding valid inequalities

in the pricing model leads to a 9.3% longer runtime and a 12.5% increase in the average gap. In

contrast, while the GRASP algorithm improves eﬃciency for small and medium-sized instances, its

eﬀectiveness diminishes for larger problem instances. For a detailed exposition of our methodology,

experimental setup, and an in-depth discussion of the results, we invite readers to consult the

online supplement accompanying this paper.

5.4 Pareto front approximation

In this section, we aim to provide non-dominated Pareto solutions by changing the value of

ϵ between f max
total traveling time as the objective. Similarly, f max

. We obtain f min

and f min

2

2

2

2

by solving the problem with minimization of the

is equal to the total traveling time of the

optimal solution of the single objective problem with IAAF as the objective. To approximate
the Pareto front, we solve a series of problem instances with varying ϵ values, starting from f max
. At each step t, ϵt denotes the current ϵ value, and f t
and decrementing ϵ until reaching f min
2

2

2

represents the second objective value of the optimal solution. Based on the augmented ϵ-constraint

method (Mavrotas and Florios, 2013) and our preliminary tests, we set the step size for decreasing
ϵ to 1. We also apply the bypass mechanism from Mavrotas and Florios (2013), updating ϵt as
min{ϵt−1 − 1, f t−1

2 − 1} to skip some ϵ values.

We select 20 instances with diﬀerent characteristics from both case studies, including at least

one instance from each instance type and size. We use the B&P algorithm or the MIP Solver

to ﬁnd the non-dominated solutions, selecting the approach that could ﬁnd the optimal solution
faster based on our experiments in the previous sections5. We restrict the runtime for each

instance of the auxiliary problem (i.e., the problem for a ﬁxed ϵ value) to 600 seconds. Based on

5Note that, in practice, the precise selection of an approach is not possible without conducting some prior
experiments. We recommend conducting preliminary tests with both algorithms on a ﬁxed ϵ value and selecting
the algorithm that converges faster. However, we generally suggest using the MIP Solver for smaller instances and
B&P for larger ones.

27

---

<!-- PAGE 28 -->

our preliminary experiments—presented in the Online Supplement—this time limit is suﬃcient

for our solver to ﬁnd solutions that are very close to optimal. Table 6 presents the results of these

experiments. The ﬁrst column lists the names of the instances. The subsequent columns report

the selected solver, total number of instances solved, number of non-dominated solutions found,
total runtime, f max

, respectively.

and f min

2

2

Table 6: Pareto solutions

Instance

Solver

# Solved # Non-dominated Time

MIP-Solver
Van15 A1
MIP-Solver
Van15 T3
MIP-Solver
Van15 T5
Van15 VT5
B&P
B&P
Van15 VTL1
Van30 A5
MIP-Solver
MIP-Solver
Van30 T1
MIP-Solver
Van30 T2
B&P
Van30 VT5
B&P
Van30 VTL3
MIP-Solver
Van60 A2
Van60 T2
B&P
B&P
Van60 T5
B&P
Van60 VT1
B&P
Van60 VTL1
MIP-Solver
Kartal A2
B&P
Kartal T3
B&P
Kartal T6
Kartal VT7
B&P
Kartal VTL5 B&P

8
12
8
16
8
12
24
12
26
29
5
35
25
91
107
7
12
10
8
10

4
6
6
7
6
6
15
8
23
27
2
28
18
53
61
5
11
9
6
9

1.3
5.3
2.2
458.5
1218.5
361.0
829.9
385.3
8557.2
7274.0
124.8
18527.8
13023.6
44807.7
53109.5
1.5
289.3
1957.7
231.5
147.8

f max
2

41888
43766
39872
44615
30708
95335
83740
91901
88200
71425
158612
179760
142704
166134
138648
46794
42577
38032
34268
20406

f min
2

21692
21692
21694
21696
21696
32440
32524
32628
32524
32628
47336
47349
47349
47189
47189
16341
17664
17236
17664
16698

Although our step size to decrease ϵ was one, the total number of solved instances stayed rel-

atively small, even for large instances. On average, 69% of the solved problem instances resulted

in a non-dominated solution. In Figure 5, we approximate the Pareto fronts of four instances

Van15 VTL1, Van30 VT5, Van60 T2 and Kartal VTL5 by connecting the non-dominated solu-

tions. The ﬁgures show the conﬂicting nature of the two objectives.

5.5 Price of Fairness

In this section, we analyze the consequences of decision-making processes that exclusively

emphasize either fairness or eﬃciency and compare them to the use of the IAAF objective. The

focus will be mainly on cases where the total traveling time is not restrictive. Three objectives

will be investigated: (i) minimization of total unsatisﬁed demand: min Dµ = min Pi∈Vc(di − vi),
with solution MinUnD; (ii) minimization of Gini’s mean absolute diﬀerence multiplied by D:
min D∆ = min 1

D Pi∈Vc Pj∈Vc |divj − djvi|, with solution MinGini; and (iii) minimization of the
IAAF objective multiplied by D: min DI = min D(µ + λ∆), with solution MinIAAF. In addition

to Gini’s mean absolute diﬀerence, we look at the Gini index G = ∆/(2µ). The parameter λ is

28

---

<!-- PAGE 29 -->

(a) Van15 VTL1 instance

(b) Van30 VT5 instance

(c) Van60 T2 instance

(d) Kartal VTL5 instance

Figure 5: Pareto front of four selected instances

chosen as λ = 1/2 (see Section 3).

We deﬁne the price of fairness (PoF) as the percentage increase in total unsatisﬁed demand

caused by some “fair” solution (such as MinGini or MinIAAF), compared to perfect eﬃciency as

achieved using the objective UnD, denoting total unsatisﬁed demand:

PoF(MinGini) = (UnD(MinGini)/UnD(MinUnD) − 1) · 100

for MinGini, and analogously for MinIAAF. Fig. 6 presents the average price of fairness for each

instance type when employing the solutions MinGini and MinIAAF, respectively. It turns out

that the MinGini objective produces solutions with perfect equity (i.e., the Gini index equals zero)

for all problem instances, and these perfectly equitable solutions exhibit an average 50% increase

in total unsatisﬁed demand compared to the solutions with perfect eﬃciency. On the other hand,

solutions obtained by using the IAAF objective turn out to be able to achieve perfect eﬃciency,

resulting in a zero price of fairness. Still, they are not able to reduce the Gini index to zero, such

that the MinGini solutions are superior to them in terms of fairness. Nevertheless, the MinIAAF

solutions are equally eﬃcient as those achieved by the MinUnD objective while simultaneously

29

---

<!-- PAGE 30 -->

decreasing the Gini index by 33.68% relative to the UnD objective on average.

Figure 6: Evaluating percentage increases in Unsatisﬁed Demand for MinGini and MinIAAF
objectives relative to the perfect eﬃciency (MinUnD Objective)

In summary, for scenarios without tight travel time constraints and with a moderate inequity-

aversion parameter λ, we found that IAAF optimization produces lexicographically optimal solu-

tions across all real-world test instances, prioritizing total demand coverage (primary objective)

over minimizing Gini’s mean absolute diﬀerence (secondary objective), resulting in a PoF of zero.

However, this is no longer the case when tighter total travel time limits are imposed; in this

scenario, an essential trade-oﬀ between eﬃciency and fairness emerges.

The following table shows the PoF for the Kartal A2 test instance, varying according to ten

values of the upper bound (UTTT) on total travel time:

UTTT 42635 21593 20560 20262 19661 19284 18775 17781 17702 17269

PoF (%)

0

0

0

0

10.66

4.46

14.50

0

0

0

We can see that for intermediate bounds on the total traveling time, a nonzero price of fairness

has to be taken into account. Of course, the range of scenarios where the price of fairness is

larger than zero depends on the inequity aversion parameter λ: as λ increases, indicating a higher

ambition for fairness, the resulting PoF from the optimization model also grows.

It can be observed that prioritizing eﬃciency over fairness is advisable only when time con-

straints are either abundant or excessively restrictive. For practitioners, this suggests that in such

conditions, lexicographic optimization with demand coverage as the more important criterion and

distributional fairness as the second criterion may yield preferable plans —similar to those gener-

ated by our approach. However, if time constraints are moderately restrictive, this approach may

prove insuﬃcient. In such cases, a balanced consideration of coverage and fairness is essential to

prevent signiﬁcantly unfair plans.

30

---

<!-- PAGE 31 -->

6 Conclusion

We proposed a bi-objective optimization problem and an eﬃcient algorithm for its exact

solution to plan the allocation and distribution of scarce relief supplies via a ﬂeet of vehicles

to a set of shelters, originating from a single depot, in disaster response.

Unlike previous

studies, we optimized both an objective function measuring eﬀectiveness and another accounting

for fair supply allocation. To assess fairness, we utilized the widely recognized Gini coeﬃcient.

We focused on the early post-disaster stage, where insuﬃcient supply at the depot makes full

coverage unattainable within the speciﬁed time frame, necessitating the allocation of delivery

amounts to each shelter.

We minimized both the total travel time of vehicles and an inequity-averse aggregation function

(IAAF), which combines total unsatisﬁed demand with Gini’s absolute diﬀerences in unsatisﬁed

demand. We established conditions for achieving perfect equity and derived key characteristics

of the optimal solution with regard to the IAAF. Leveraging these insights, we proposed an al-

gorithm that computes the optimal delivery amounts for given feasible vehicle routes using only

simple arithmetic operators. Since a straightforward application of standard MIP solvers proved

ineﬃcient for tackling even the single-objective subproblems, we developed a branch-and-price

(B&P) algorithm capable of handling real-world instance sizes. Our B&P method integrates sev-

eral problem-speciﬁc enhancements, including route-deliveries as columns, a customized GRASP

algorithm for the pricing problem, valid inequalities for the pricing problem, and an initial column

generation heuristic based on the Tabu Search algorithm.

Our computational tests on realistic data from a past earthquake in Van, Turkey, and predicted

data for the Kartal region of Istanbul, where a major earthquake is expected, demonstrate the su-

perior performance of the B&P algorithm compared to commercial MIP solvers. Our bi-objective

method can reduce the inequity of aid distribution by 34% without compromising eﬃciency. The

results suggest that in cases where time constraints are either very loose or extremely tight, lexi-

cographic optimization with demand coverage as the more important criterion and distributional

fairness as the second criterion may yield good plans. However, if time constraints are moderately

restrictive, a balanced approach is necessary to prevent inequitable outcomes.

Our problem setting currently restricts each demand point to a single-vehicle service, omit-

ting potential eﬃciency gains from split deliveries, which could also enhance supply reliability

through visit redundancy. Extending the problem to incorporate split deliveries is a promising

avenue for future research. Additionally, exploring alternative frameworks for inequity aversion

in optimization, such as the one presented in Chen and Hooker (2022), would be valuable. Fi-

nally, alternative mathematical formulations of the problem could be explored. We conducted

31

---

<!-- PAGE 32 -->

preliminary experiments with alternative models based on the two-commodity ﬂow formulation

by Baldacci et al. (2004) and the multi-commodity formulation by Letchford and Salazar-Gonz´alez

(2015). However, MIP solvers demonstrated better convergence with the model presented in this

study. A deeper analysis would be worthwhile in future research.

Acknowledgements. While working on most parts of the study, the ﬁrst author was a Ph.D.

candidate at the College of Engineering, Ko¸c University, Istanbul, Turkey.

References
Adler, M. D. (2019). Measuring social welfare: An introduction. Oxford University Press, USA.
Ajam, M., Akbari, V., and Salman, F. S. (2022). Routing multiple work teams to minimize latency in
post-disaster road network restoration. European Journal of Operational Research, 300(1):237–254.
Akbari, V., Shiri, D., and Salman, F. S. (2021). An online optimization approach to post-disaster road

restoration. Transportation research part B: methodological, 150:1–25.

Alem, D., Caunhye, A. M., and Moreno, A. (2022). Revisiting gini for equitable humanitarian logistics.

Socio-Economic Planning Sciences, 82:101312.

Anaya-Arenas, A. M., Renaud, J., and Ruiz, A. (2014). Relief distribution networks: a systematic review.

Annals of Operations Research, 223(1):53–79.

Anuar, W. K., Lee, L. S., Pickl, S., and Seow, H.-V. (2021). Vehicle routing optimisation in humanitarian

operations: A survey on modelling and optimisation approaches. Applied Sciences, 11(2):667.

Argyris, N., ¨Ozlem Karsu, and Yavuz, M. (2022). Fair resource allocation: Using welfare-based dominance

constraints. European Journal of Operational Research, 297(2):560–578.

Avishan, F., Elyasi, M., Yanıko˘glu, ˙I., Ekici, A., and ¨Ozener, O. ¨O. (2023). Humanitarian relief distribution

problem: An adjustable robust optimization approach. Transportation Science.

Balcik, B., Beamon, B. M., and Smilowitz, K. (2008). Last mile distribution in humanitarian relief. Journal

of Intelligent Transportation Systems, 12(2):51–63.

Balcik, B., Iravani, S. M., and Smilowitz, K. (2010). A review of equity in nonproﬁt and public sector: a

vehicle routing perspective. Wiley Encyclopedia of Operations Research and Management Science.

Baldacci, R., Hadjiconstantinou, E., and Mingozzi, A. (2004). An exact algorithm for the capacitated
vehicle routing problem based on a two-commodity network ﬂow formulation. Operations Research,
52(5):723–738.

Bruni, M., Beraldi, P., and Khodaparasti, S. (2018). A fast heuristic for routing in post-disaster humani-

tarian relief logistics. Transportation Research Procedia, 30:304–313.

Campbell, A. M., Vandenbussche, D., and Hermann, W. (2008). Routing for relief eﬀorts. Transportation

Science, 42(2):127–145.

C¸ ankaya, E., Ekici, A., and ¨Ozener, O. ¨O. (2019). Humanitarian relief supplies distribution: An application

of inventory routing problem. Annals of Operations Research, 283(1):119–141.

Chang, F.-S., Wu, J.-S., Lee, C.-N., and Shen, H.-C. (2014). Greedy-search-based multi-objective genetic

algorithm for emergency logistics scheduling. Expert Systems with Applications, 41(6):2947–2956.

Chen, L. and Miller-Hooks, E. (2012). Optimal team deployment in urban search and rescue. Transportation

Research Part B: Methodological, 46(8):984–999.

Chen, V. X. and Hooker, J. N. (2021). A guide to formulating equity and fairness in an optimization model.

technical report, Carnegie Mellon University.

Chen, V. X. and Hooker, J. N. (2022). Combining leximax fairness and eﬃciency in a mathematical

programming model. European Journal of Operational Research, 299(1):235–248.

Cheng, J., Feng, X., and Bai, X. (2021). Modeling equitable and eﬀective distribution problem in human-
itarian relief logistics by robust goal programming. Computers & Industrial Engineering, 155:107183.
Costa, L., Contardo, C., and Desaulniers, G. (2019). Exact branch-price-and-cut algorithms for vehicle

routing. Transportation Science, 53(4):946–985.

32

---

<!-- PAGE 33 -->

Dayarian, I., Crainic, T. G., Gendreau, M., and Rei, W. (2015). A column generation approach for a
multi-attribute vehicle routing problem. European Journal of Operational Research, 241(3):888–906.
Desaulniers, G., Rakke, J. G., and Coelho, L. C. (2015). A branch-price-and-cut algorithm for the inventory-

routing problem. Transportation Science, 50(3):1060–1076.

D¨onmez, Z., Ayyıldız, M., Uslu, B., Karsu, O., and Y Kara, B. (2022). Fairness in humanitarian logistics:

State of the art and future directions. ssrn.

Duque, P. A. M., Dolinskaya, I. S., and S¨orensen, K. (2016). Network repair crew scheduling and routing
for emergency relief distribution problem. European Journal of Operational Research, 248(1):272–285.
Eisenhandler, O. and Tzur, M. (2019a). The humanitarian pickup and distribution problem. Operations

Research, 67(1):10–32.

Eisenhandler, O. and Tzur, M. (2019b). A segment-based formulation and a matheuristic for the humani-

tarian pickup and distribution problem. Transportation Science, 53(5):1389–1408.

Ekici, A. and ¨Ozener, O. ¨O. (2020). Inventory routing for the last mile delivery of humanitarian relief

supplies. OR Spectrum, pages 1–40.

Enayati, S. and ¨Ozaltın, O. Y. (2020). Optimal inﬂuenza vaccine distribution with equity. European

Journal of Operational Research, 283(2):714–725.

Feillet, D. (2010). A tutorial on column generation and branch-and-price for vehicle routing problems. 4or,

8(4):407–424.

Ferrer, J. M., Mart´ın-Campo, F. J., Ortu˜no, M. T., Pedraza-Mart´ınez, A. J., Tirado, G., and Vitoriano,
B. (2018). Multi-criteria optimization for last mile distribution of disaster relief aid: Test cases and
applications. European Journal of Operational Research, 269(2):501–515.

Fianu, S. and Davis, L. B. (2018). A markov decision process model for equitable distribution of supplies

under uncertainty. European Journal of Operational Research, 264(3):1101–1115.

Glover, F. (1990). Tabu search: A tutorial. Interfaces, 20(4):74–94.
Gutjahr, W. J. (2021).

Inequity-averse stochastic decision processes. European Journal of Operational

Research, 288(1):258–270.

Gutjahr, W. J. (2023). Fair and eﬃcient vaccine allocation: A generalized gini index approach. Production

and Operations Management.

Gutjahr, W. J. and Fischer, S. (2018). Equity and deprivation costs in humanitarian logistics. European

Journal of Operational Research, 270(1):185–197.

Gutjahr, W. J. and Nolz, P. C. (2016). Multicriteria optimization in humanitarian aid. European Journal

of Operational Research, 252(2):351–366.

Habib, M. S., Lee, Y. H., and Memon, M. S. (2016). Mathematical models in humanitarian supply chain

management: A systematic literature review. Mathematical Problems in Engineering, 2016.

Holgu´ın-Veras, J., P´erez, N., Jaller, M., Van Wassenhove, L. N., and Aros-Vera, F. (2013). On the
appropriate objective function for post-disaster humanitarian logistics models. Journal of Operations
Management, 31(5):262–280.

Hu, S., Han, C., Dong, Z. S., and Meng, L. (2019). A multi-stage stochastic programming model for relief
distribution considering the state of road network. Transportation Research Part B: Methodological,
123:64–87.

Huang, K., Jiang, Y., Yuan, Y., and Zhao, L. (2015). Modeling multiple humanitarian objectives in emer-
gency response to large-scale disasters. Transportation Research Part E: Logistics and Transportation
Review, 75:1–17.

Huang, K. and Raﬁei, R. (2019). Equitable last mile distribution in emergency response. Computers &

Industrial Engineering, 127:887–900.

Huang, M., Smilowitz, K., and Balcik, B. (2012). Models for relief routing: Equity, eﬃciency and eﬃcacy.

Transportation Research Part E: Logistics and Transportation Review, 48(1):2–18.

Jozefowiez, N., Semet, F., and Talbi, E.-G. (2008). Multi-objective vehicle routing problems. European

journal of operational research, 189(2):293–309.

Karsu, ¨O. and Morton, A. (2015). Inequity averse optimization in operational research. European Journal

of Operational Research, 245(2):343–359.

Kılcı, F., Kara, B. Y., and Bozkaya, B. (2015). Locating temporary shelter areas after an earthquake: A

33

---

<!-- PAGE 34 -->

case for turkey. European Journal of Operational Research, 243(1):323–332.

Kostreva, M. M., Ogryczak, W., and Wierzbicki, A. (2004). Equitable aggregations and multiple criteria

analysis. European Journal of Operational Research, 158(2):362–377.

Kundu, T., Sheu, J.-B., and Kuo, H.-T. (2022). Emergency logistics management—review and propositions
for future research. Transportation Research Part E: Logistics and Transportation Review, 164:102789.
Letchford, A. N. and Salazar-Gonz´alez, J.-J. (2015). Stronger multi-commodity ﬂow formulations of the

capacitated vehicle routing problem. European Journal of Operational Research, 244(3):730–738.

Li, H., Delage, E., Zhu, N., Pinedo, M., and Ma, S. (2024). Distributional robustness and inequity
mitigation in disaster preparedness of humanitarian operations. Manufacturing & Service Operations
Management, 26(1):197–214.

Lin, Y.-H., Batta, R., Rogerson, P. A., Blatt, A., and Flanigan, M. (2011). A logistics model for emergency
supply of critical items in the aftermath of a disaster. Socio-Economic Planning Sciences, 45(4):132–145.
Matl, P., Hartl, R. F., and Vidal, T. (2017). Workload equity in vehicle routing problems: A survey and

analysis. Transportation Science, 52(2):239–260.

Mavrotas, G. and Florios, K. (2013). An improved version of the augmented ε-constraint method (aug-
mecon2) for ﬁnding the exact pareto set in multi-objective integer programming problems. Applied
Mathematics and Computation, 219(18):9652–9669.

Mehdi, Z. and Nazmazar, B. (2013). Van, turkey earthquake of 23 october 2011, mw 7.2; an overview on

disaster management. Iranian Journal of Public Health, 42(2):134.

Molina, J., L´opez-S´anchez, A., Hern´andez-D´ıaz, A. G., and Mart´ınez-Salazar, I. (2018). A multi-start al-
gorithm with intelligent neighborhood selection for solving multi-objective humanitarian vehicle routing
problems. Journal of Heuristics, 24(2):111–133.

Moreno, A., Alem, D., Ferreira, D., and Clark, A. (2018). An eﬀective two-stage stochastic multi-trip
location-transportation model with social concerns in relief supply chains. European Journal of Opera-
tional Research, 269(3):1050–1071.

Moreno, A., Alem, D., Gendreau, M., and Munari, P. (2020). The heterogeneous multicrew scheduling and

routing problem in road restoration. Transportation Research Part B: Methodological, 141:24–58.

Moreno, A., Munari, P., and Alem, D. (2019). A branch-and-benders-cut algorithm for the crew scheduling
and routing problem in road restoration. European Journal of Operational Research, 275(1):16–34.
Mostajabdaveh, M., Gutjahr, W. J., and Salman, F. S. (2019). Inequity-averse shelter location for disaster

preparedness. IISE Transactions, 51(8):809–829.

Nolz, P. C., Semet, F., and Doerner, K. F. (2011). Risk approaches for delivering disaster relief supplies.

OR spectrum, 33(3):543–569.

Noyan, N., Balcik, B., and Atakan, S. (2015). A stochastic optimization model for designing last mile relief

networks. Transportation Science, 50(3):1092–1113.

Noyan, N. and Kahvecio˘glu, G. (2018). Stochastic last mile relief network design with resource reallocation.

OR Spectrum, 40(1):187–231.

¨Ozdamar, L. and Ertem, M. A. (2015). Models, solutions and enabling technologies in humanitarian

logistics. European Journal of Operational Research, 244(1):55–65.

Park, C. H. and Berenguer, G. (2020). Supply constrained location-distribution in not-for-proﬁt settings.

Production and Operations Management, 29(11):2461–2483.

Pecin, D., Pessoa, A., Poggi, M., and Uchoa, E. (2017). Improved branch-cut-and-price for capacitated

vehicle routing. Mathematical Programming Computation, 9(1):61–100.

Penna, P. H. V., Santos, A. C., and Prins, C. (2018). Vehicle routing problems for last mile distribution

after major disaster. Journal of the Operational Research Society, 69(8):1254–1268.

Porath, E. B. and Gilboa, I. (1994). Linear measures, the gini index, and the income-equality trade-oﬀ.

Journal of Economic Theory, 64(2):443–467.

Resende, M. G. and Ribeiro, C. C. (2010). Greedy randomized adaptive search procedures: Advances,

hybridizations, and applications. In Handbook of metaheuristics, pages 283–319. Springer.

Sabouhi, F., Tavakoli, Z. S., Bozorgi-Amiri, A., and Sheu, J.-B. (2018). A robust possibilistic programming
multi-objective model for locating transfer points and shelters in disaster relief. Transportmetrica A:
Transport Science, pages 1–28.

34

---

<!-- PAGE 35 -->

Schmidt, U. and Wichardt, P. C. (2019). Inequity aversion, welfare measurement and the gini index. Social

Choice and Welfare, 52:585–588.

Sheu, J.-B. (2014). Post-disaster relief–service centralized logistics distribution with survivor resilience

maximization. Transportation Research Part B: Methodological, 68:288–314.

Soghrati Ghasbeh, S., Pourmohammadzia, N., and Rabbani, M. (2022). Equitable post-disaster relief
distribution: a robust multi-objective multi-stage optimization approach. Journal of Humanitarian
Logistics and Supply Chain Management, 12(4):618–651.

Talarico, L., Meisel, F., and S¨orensen, K. (2015). Ambulance routing for disaster response with patient

groups. Computers & Operations Research, 56:120–133.

Toth, P. and Vigo, D. (2003). The granular tabu search and its application to the vehicle-routing problem.

Informs Journal on Computing, 15(4):333–346.

Toth, P. and Vigo, D. (2014). Vehicle routing: problems, methods, and applications. SIAM.
UNHCR (2024). Unhcr core relief items emergency handbook, in-kind non-food item distribution. Technical

report.

Vidal, T., Laporte, G., and Matl, P. (2020). A concise guide to existing and emerging vehicle routing

problem variants. European Journal of Operational Research, 286(2):401–416.

Wang, H., Du, L., and Ma, S. (2014). Multi-objective open location-routing model with split delivery
for optimized relief distribution in post-earthquake. Transportation Research Part E: Logistics and
Transportation Review, 69:160–179.

Yu, L., Zhang, C., Yang, H., and Miao, L. (2018). Novel methods for resource allocation in humanitarian

logistics considering human suﬀering. Computers & Industrial Engineering, 119:1–20.

Zajac, S. and Huber, S. (2021). Objectives and methods in multi-objective routing problems: a survey and

classiﬁcation scheme. European Journal of Operational Research, 290(1):1–25.

Zhu, L., Gong, Y., Xu, Y., and Gu, J. (2019). Emergency relief routing models for injured victims

considering equity and priority. Annals of Operations Research, 283(1):1573–1606.

35

---

<!-- PAGE 36 -->

Algorithm 2 Tabu search algorithm

Input: Algorithm parameters, Initial solution s.
Output: A set of feasible solutions, S F
sBS, sIN ← s
it ← 0
S F = ∅
while it ≤ itN O do

Create set V S which contains η nodes randomly selected from Vc.
for i in V S do

Determine set V near(i) as the set of nnear nearest nodes to node i
Deﬁne K near(i) as the set of routes visit at least one node in V near(i)
for route k in K near(i) do

′

Creating neighbor solution s
Insert node i in the best position in route k
Calculate delivery quantities for the updated routes using Algorithm 1
Calculate F (s
if move (i,k) is not in Tabu list then

)

′

) < F (sBS) or (s

′

is feasible and F (s

′

) < F (sBF S)) then

′

Add s
else if F (s
Add s

′

to S CA set
′

to S CA set

end if
end for

end for
smin ← the solution with minimum ﬁtness in S CA
if F (smin) < F (sBS) then

sBS ← smin

end if
sF
min ← the feasible solution with minimum ﬁtness in S CA
if F (sF

min) < F (sBF S) then

sBF S ← sF
S F = S F ∪ {sBF S}

min

end if
if F (smin) ≤ F (sIN ) then

sIN ← smin
it = 0
Generate ω(i,k) randomly between ωmin and ωmax
Keep the move (i, k) for ω(i,k) in Tabu List.

else

it = it + 1

end while

end if
Remove the moves that stayed more than ω(i,k) iterations in Tabu List.

36

---

<!-- PAGE 37 -->

Online Supplement

A B&P Algorithm for Fast and Equitable Last-Mile Relief Aid

Distribution

1 Proof of Lemma 1

Suppose v = (vi)i∈Vc is an optimal solution, and consider an arbitrary k0 ∈ K. We will show
that after changing the values vi for all i ∈ Vk0 to demand-proportional values v∗
i with the same
v∗
sum
i = ξk0, the solution remains feasible, and the objective function value does not
increase, i.e., v∗ is optimal again. As one can apply this consideration consecutively to all k0 ∈ K,
it will prove the assertion of the Lemma.

i∈Vk0

P

Without loss of generality, assume k0 = 1. Deﬁne

v∗
i = ξ1 ·

di
D1

(i ∈ V1),

v∗
i = vi (i ∈ Vk, k ̸= 1).

First, the feasibility of v∗ = (v∗

i ) has to be shown. The feasibility of v = (vi) implies

and hence

as well as

and

0 ≤ ξk ≤ Dk (k ∈ K),

ξk ≤ Q (k ∈ K),

ξk ≤ C,

Xk∈K

v∗
i ≥ 0 (i ∈ V1),

v∗
i ≤ D1 ·

di
D1

= di (i ∈ V1),

v∗
i = ξ1 ·

D1
D1

= ξ1 ≤ Q

Xi∈V1

v∗
i = ξ1 +

vi = ξ1 +

ξk =

ξk ≤ C.

Xi∈Vc

Xi∈Vc\V1

Xk̸=1

Xk∈K

1

---

<!-- PAGE 38 -->

Therefore v∗ is feasible. Now consider the objective function. The ﬁrst term of

(di − vi) +

λ
D

Xi∈Vc

Xi∈Vc Xj∈Vc

|divj − djvi|

is identical for v and v∗, since

It remains to show that

vi =

ξk =

v∗
i .

Xi∈Vc

Xk∈K

Xi∈Vc

|di vj − dj vi| ≥

|di v∗

j − dj v∗
i |.

(1.1)

Xi∈Vc Xj∈Vc

Xi∈Vc Xj∈Vc

Set ¯V1 = Vc \ V1, decompose the l.h.s. of (1.1) into three terms A1 + A2 + A3 with

A1 =

|di vj − dj vi|, A2 = 2 ·

|di vj − dj vi|, A3 =

|di vj − dj vi|,

Xi∈V1 Xj∈V1

Xi∈V1 Xj∈ ¯V1

Xi∈ ¯V1 Xj∈ ¯V1

and decompose the r.h.s. of (1.1) into analogously deﬁned terms A∗
i for i ∈ ¯V1, it is obvious that A3 = A∗
(i ∈ Vc). Because of vi = v∗

3. Furthermore,

1 + A∗

2 + A∗

3, replacing vi by v∗
i

A∗

1 =

Xi∈V1 Xj∈V1

|di · ξ1 ·

dj
D1

− dj · ξ1 ·

di
D1

| = 0,

so A1 ≥ A∗

1. It remains to show that A2 ≥ A∗

2, i.e., that

|di vj − dj vi| ≥

|di vj − dj v∗
i |

Xi∈V1 Xj∈ ¯V1

Xi∈V1 Xj∈ ¯V1

(note that v∗

j = vj for j ∈ ¯V1). It suﬃces to show that for each ﬁxed j ∈ ¯V1, the inequality

|di vj − dj vi| ≥

|di vj − dj v∗
i |

Xi∈V1

Xi∈V1

(1.2)

(1.3)

holds. Division of (1.3) by dj and setting δi,j = di · vj
dj
representation

transforms (1.3) into the equivalent

For all i ∈ V1,

|δi,j − vi| ≥

|δi,j − v∗
i |.

Xi∈V1

Xi∈V1

v∗
i
δi,j

= ξ1

di
D1

·

dj
di vj

= ξ1

dj
D1 vj

= ξ1/

δs,j,

Xs∈V1

2

(1.4)

---

<!-- PAGE 39 -->

an expression which is actually independent of i. Substituting for v∗

i by means of the last equation,

we get

=

|δi,j − v∗

i | =

δi,j − δi,j ·

Xi∈V1

1 −

ξ1

s∈V1

P

(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)





δs,j (cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

Xi∈V1 (cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
δi,j


Xi∈V1

ξ1

s∈V1

δs,j (cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
=

=

P
δi,j − ξ1(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

Xi∈V1

(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

=

Xi∈V1

δi,j

1 −

(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
(δi,j − vi)

Xi∈V1

(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

ξ1

s∈V1

P

δs,j (cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

≤

|δi,j − vi|.

Xi∈V1

(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)
(cid:12)

Thus (1.4) is shown, and the proof is complete.

2 Proof of Proposition 1

For each k, by the assumption Dk/D ≤ Q/C, solution ξ = (ξk) given by

ξk =

C
D

· Dk

(k ∈ K)

satisﬁes ξk = C · (Dk/D) ≤ Q, and because of C ≤ D, also ξk ≤ Dk holds. Moreover,

k∈K ξk =

C ≤ C. Together this shows that ξ is feasible w.r.t. the constraint

P

0 ≤ ξk ≤ min(Q, Dk) ∀k,

ξk ≤ C.

Xk∈K

Furthermore, ξ clearly minimizes the part D −

k ξk of the objective function

D −

ξk +

Xk

λ
D

P

Xk∈K Xℓ∈K

|Dℓξk − Dkξℓ|

(2.1)

and the second part λ
D
is minimal as well. This completes the proof.

k∈K

P

P

ℓ∈K |Dℓξk − Dkξℓ| of this objective function becomes zero, which

3 Proof of Proposition 2

Without loss of generality, suppose that the condition Dk

C is satisﬁed for k = 1, i.e.,
C . Let ξ be an optimal solution of (22) - (23), presented in the main text. Assume that

D > Q
D1
the statement of the proposition is false, i.e., ξ1 < Q. We show that a contradiction follows.

D > Q

First of all, it is shown that ξ1 < C: Suppose ξ1 = C. Then, since

k∈K ξk ≤ C, it
follows that ξk = 0 for all k > 1, so we are dealing with the solution ξ = (C, 0, . . . , 0). Deﬁne
ξ′ = (ϵ, C − ϵ, 0, . . . , 0). For suﬃciently small ϵ > 0, solution ξ′ is feasible again, and it is better

P

3

---

<!-- PAGE 40 -->

than solution ξ: With ¯D =

ℓ>2 Dℓ,

ψ(ξ′) = D − C +

P

2λ
D

·

(

|D1(C − ϵ) − D2ϵ| +

|Dℓ ϵ| +

|Dℓ(C − ϵ)|

Xℓ>2

Xℓ>2

)

= D − C +

2λ
D

[(D1 + ¯D)C − (D1 + D2)ϵ],

which is strictly decreasing with growing ϵ, so ψ(ξ′) < ψ(ξ) in contradiction to the optimality of

ξ. This shows ξ1 < C. Distinguish now two cases:

Case (i):

k∈K ξk < C (total delivery amount is less than the total supply). Set ξ′ =
(ξ1 + ϵ, ξ2, ξ3, . . . , ξm). Because of ξ1 < C, this is a feasible solution, provided that ϵ > 0 is

P

suﬃciently small, and that ξ1 is not already identical to the upper bound min(Q, D1). However,

the latter can be excluded: because of ξ1 < Q by assumption, ξ1 = min(Q, D1) could only

be the case if min(Q, D1) = D1 and hence D1 ≤ Q. By D1/D > Q/C, however, we have
D1 > (D/C) Q ≥ Q. So ξ′ is feasible for small ϵ.

We use the following general property (expressed in costs rather than beneﬁts) of the Gini-

based social welfare function I adopted in this paper: Suppose that I is applied to the costs ci of
individuals i ∈ I = {1, . . . , N }, and consider two cost vectors c = (c1, . . . , cN ) and c′ = (c′
N )
i0. Then I[c′] is strictly smaller (i.e., better) than I[c].
with ci = c′

i (i ̸= i0) and ci0 < c′

1, . . . , c′

measure I can be represented in the form I[c] =

Note that strict monotonicity is asserted here, which requires a justiﬁcation. As an OWA,
N
i=1 qi c(i), where c(1) ≤ c(2) ≤ . . . ≤ c(N ) is the
sequence of cost values ci sorted in non-descending order, and the weights q1 ≤ q2 ≤ . . . ≤ qN are

P

non-descending constants speciﬁc to the OWA function. For our generalized Gini measure,

qi =

2
N 2

N
2

(cid:26)

+ λ(2i − N − 1)

(i = 1, . . . , N )

(cid:27)

(see the Online Supplement to Mostajabdaveh et al. (2019)). It is easy to see that if qi > 0 for

all i, then the claimed strict monotonicity property holds. Now, for 0 ≤ λ ≤ 1/2,

q1 =

1
N

− 2λ ·

N − 1
N 2 =

1
N

(1 − 2λ +

2λ
N

) ≥

2λ
N 2 > 0,

and hence also qi > 0 for all i.

Applied to beneﬁts vi instead of costs ci = di − vi, the above result says that if the beneﬁt

of some individual is increased, leaving the beneﬁts of the other individuals unchanged, then the

evaluation by I is strictly improved (i.e., decreased). Successive application to each individual in
V1 immediately yields ψ(ξ′) < ψ(ξ), in contradiction to the optimality of ξ.

Case (ii):

k∈K ξk = C (total delivery amount is equal to the total supply). Since ξ1 < C,

P

4

---

<!-- PAGE 41 -->

there must be some k ∈ K \ {1} for which ξk > 0. We choose that k ∈ K \ {1} for which

ξk/Dk is maximal; in other words, we look for the “best oﬀ” area Vk for which the delivered

supply per individual is at a maximum. Without loss of generality, assume that the route with
maximal delivery-to-demand ratio is k = 2. Set ξ′ = (ξ1 +ϵ, ξ2 −ϵ, ξ3, ξ4, . . . , ξm). For ϵ suﬃciently
small, it is ensured that the solution ξ′ is feasible; this would only be wrong if we would have

ξ1 = min(Q, D1), such that ξ1 could not be increased anymore. However, ξ1 = min(Q, D1) can
be excluded as in case (i) above. So, again, ξ′ is feasible for small ϵ.

Observe now that ξ1/D1 < ξ2/D2: Suppose this would not be true. Then from ξ1/D1 ≥ ξ2/D2,

even ξ1/D1 ≥ ξk/Dk for all k would follow. However, because of D1/D > Q/C, this would entail

and therefore

ξk
Dk

≤

ξ1
D1

<

Q
D1

<

C
D

∀k ∈ K,

ξk <

C
D

Dk ∀k ∈ K,

ξk <

Xk∈K

C
D

· D = C,

in contradiction to the assumption of case (ii).

Now, we apply the Pigou-Dalton Principle of Transfers (PDPT) (Moulin (2004)). It states

that for a proper inequity-averse evaluation function, a transfer of a suﬃciently small amount

e > 0 from a richer individual to a poorer individual results in a strict improvement of the

inequity-averse evaluation function (cf. Weymark (2003), Fleurbaey et al. (2006)). Because of

ξ2/D2 > ξ1/D1, the individuals in V2 are richer than those in V1. The generalized Gini function

used by us satisﬁes the PDPT. Therefore, the transfer of the quantity ϵ from V2 to V1 improves
the objective function, i.e., ψ(ξ′) < ψ(ξ), so ξ cannot be optimal in case (ii) either. This completes

the proof.

4 Proof of Corollary 1
D ≥ Q
According to Prop. 2, if Dk
C then ξk = Q and C
C , according to Algorithm A.1, ξk will be equal to C

D′ calculated during the algorithm is larger than C

D < Q
Dk
value of C′

D Dk ≤ ξk ≤ Dk does not hold. In case
D Dk or C′
D′ Dk. We can observe that any
D . This shows the assertion.

5 Multi-objective approach

We use the augmented ϵ-constraint method by Mavrotas and Florios (2013), which augments

the main objective function by subtracting the normalized slack variable of the added constraint.

The augmented ϵ-constraint method transforms the problem to

min{f1(x) − γ ·

s
θ

: f2(x) + s = ϵ, x ∈ X }

(5.1)

5

---

<!-- PAGE 42 -->

where γ is a small machine precision constant, θ = f max

2 − f min

2

is the range of f2(x) values, and

s ≥ 0 is a nonnegative slack.

To adopt this approach, we choose our inequity measure as the main objective function and

use the total traveling time objective for the ϵ-constraint, i.e., we interchange the two objective

functions in the main text, Subsection 3.1, such that now f1 = z2 and f2 = z1. The reason for the

interchange is that it is computationally easier to handle the more complicated fairness-related

objective function under formally simple constraints than, vice versa, a formally simple objective

function under more complicated constraints. Note that this has only computational relevance

and does not have any impact on the mutual rank of the two objective functions.

The optimal (i.e., minimal) value of the problem considering only the total travelling time

2

. To save runtime, we combine the augmented ϵ-constraint method with the

objective yields f min
adaptive ϵ-constraint approach: We start with the computation of the minimal solution x∗
problem with f1 as the objective function and set f max
front, we then iteratively decrease the value of ϵ from f max

1 of the
1). To ﬁnd the Pareto
. At each iteration, we solve

and ϵ equal to f2(x∗

2

2

to f min
2

the model (5.1) with a ﬁxed bound ϵ to obtain the optimal solution ˆx1, and set then ϵ equal to

f2(ˆx1) − δ, where δ is a small step size, ensuring in this way that the previous solution is excluded.

6 Mathematical model of the pricing problem

Let us deﬁne the dual variables π1

i , π4 and π5 corresponding to the constraints (28),
(29), (30), (31) and (32) in the main paper, respectively. The reduced cost for variable yr can be

i,j, π2, π3

calculated as follows:

cr = −

Xi∈Vc Xj∈Vc

(djqr

i − diqr

j )π1

i,j − trπ2 −

airπ3

i − π4 −

(π5 + 1)qr

i +

Xi∈Vc

Xi∈V

γ
θ

tr.

The following variables describe a solution to the pricing problem: The binary variable xi,j

attains the value one if and only if edge (i, j) is used by the vehicle. The binary variable ai

indicates whether demand point i is visited by the vehicle or not, and qi is the amount of delivery

6

---

<!-- PAGE 43 -->

to the node i. The mathematical formulation of the subproblem is presented below.

(¯π2 −

γ
θ

X(i,j)∈A

)ti,jxi,j −

¯π3
i ai − ¯π4 −

(¯π5 + 1)qi

(6.1)

Xi∈Vc

Xi∈Vc

min −

¯π1
i,j(djqi − diqj) −

Xi∈Vc Xj∈Vc

s.t.

ti,jxi,j ≤ Ψ

X(i,j)∈A

x0,i = 1

Xi∈Vc

Xi∈Vc

Xj∈Vc

Xj∈Vc

xi,n+1 = 1

xi,j −

xj,i = 0,

∀i ∈ Vc

Xj∈Vc

xi,j = ai

∀i ∈ Vc

xi,j ≤

ai,

∀S ⊂ Vc, ∀k ∈ S

Xi∈S,j∈S
qi ≤ diai,

Xi∈S,i̸=k
∀i ∈ Vc

qi ≤ Q

Xi∈Vc
xi,j ∈ {0, 1},

∀i, j ∈ Vc

ai ∈ {0, 1},

∀i ∈ Vc

qi ≥ 0,

∀i ∈ Vc

(6.2)

(6.3)

(6.4)

(6.5)

(6.6)

(6.7)

(6.8)

(6.9)

(6.10)

Objective function (6.1) is the reduced cost of a route-delivery (column) in RMP. Note that
i , ¯π4 and ¯π5 are constant values given by the dual solution of the RMP. Constraint (6.2)
i,j, ¯π2, ¯π3
¯π1
ensures that the route length does not exceed the speciﬁed maximum route length. Constraints

(6.4) and (6.3) make sure that the route starts at the depot and ends at the depot. The balance

between incoming and outgoing ﬂow for each shelter is ensured by Eq. (6.5). Constraint (6.6)

speciﬁes the relation between ai and xi,j variables such that if node i is not visited in the route,

then all variables xi,j, (j ∈ Vc) should be zero. Subtour elimination is enforced by inequality (6.7)

which is adopted from Feillet et al. (2005) for the TSP with proﬁt problem. The delivery amount

to node i is limited by its demand di, which is guaranteed by constraint (6.8). Constraint (6.9)

restricts the total delivery amounts in a route by the vehicle capacity.

7

Impact of total traveling time on equity

We select the solution of only minimizing the total traveling time as the reference solution.

For each non-dominated solution, we calculate the percentage of total traveling time increase

7

---

<!-- PAGE 44 -->

and IAAF decrease compared to the instance’s reference solution. To draw a general insight, we

combine all data points obtained from instances of the same type, which produces the four plots

presented in Fig 7.1. Points below the continuous line show the non-dominated solutions where

the percentage of increase in total traveling time is smaller than the percentage of improvement

in IAAF.

(a) Instances of type A

(b) Instances of type T

(c) Instances of type VT

(d) Instances of type VTL

Figure 7.1: Improvement of IAAF by increasing the total traveling time

In type A instances, IAAF is signiﬁcantly improved by a slight increase in total traveling time.

This does not hold in instances of type T but many points are below the straight line. On the

contrary, for instances of types VT and VTL, most of the points are above the straight line (see

Fig. 7.1c and Fig. 7.1d), which means that a larger amount of the total traveling time should

be sacriﬁced. Finally, as the instances become more restricted regarding vehicle capacity and

maximum route length, the improvement in IAAF becomes smaller and harder to achieve.

8

---

<!-- PAGE 45 -->

8 GRASP heuristic for the pricing problem

A solution to the pricing problem, and thus also the output of our GRASP algorithm, consists

of two parts, a single vehicle route that visits a subset of nodes, and a vector of delivery quantities

to the visited nodes. The constructive phase of our GRASP adaptation starts with sorting the

nodes according to a score and selecting one node randomly from a truncated list RCL of nodes.

Then a route that only visits the chosen node is created.

To create the node selection measure, we use a proxy on the contribution of nodes on the pricing

problem objective function (B.1). Since we cannot decide on the qi variables before knowing which

nodes are selected, we consider the objective value change for a unit increase in delivery quantity

qi in our node score measure. Following this approach, we set qi = 1, ∀i ∈ Vc and try to separate

the pricing problem objective (B.1) for every node i. Note that the second term in the objective

cannot be written for each node separately, thus we ignore it in our heuristic measure. The node

scores are calculated as follows: σ(i) = −
∀i ∈ Vc. The
j∈Vc
list RCL is created such that RCL= {i | σ(i) ≤ α · σmin}, where α is a parameter that controls the
size of the list, and σmin is the minimum node score. The heuristic selects one node from RCL

P

i − (¯π5 + 1),

ij − ¯π1
¯π1
ji

dj − ¯π3

(cid:16)

(cid:17)

uniformly at random. Each possible insertion of a node is evaluated according to the reduced cost

of the route-delivery (see below). The node will be inserted to the best position for which the

insertion does not violate the vehicle route length constraint. To calculate the reduced cost of any

insertion, we obtain the delivery amounts by using Algorithm 3.3. The heuristic updates the RCL

list by removing the previously selected nodes and repeating the above steps. This is continued

until none of the remaining nodes can be inserted feasibly into the route, or all of them have a

non-negative value. As a result, we obtain an incumbent solution which will be improved in the

second phase. Algorithm 3.1 shows the detailed steps of the constructive phase of our GRASP

heuristic.

9

---

<!-- PAGE 46 -->

Algorithm 3.1 GRASP to solve pricing problem: Constructive phase

Input: Vc, Ψ, Dual variables, σ(i).
Output: One route-delivery
Create an empty route, ¯r ← [0, n + 1].
while any(σ(i) < 0, ∀i ∈ I un) and I un ̸= ∅ do

RCL = {i ∈ I un|σ(i) ≤ α × σmin}.
Select ¯i randomly from RCL.
CL = {}
for p in [all possible insertion positions of ¯r] do
Build route r′ by inserting ¯i into ¯r at p.
if length r′ is less than or equal to Ψ then

Calculate delivery amounts for nodes served by r′ with Algorithm 3.3.
Calculate the reduced cost of the r′, RC(r′), and store in CL.

end if

end for
if CL ̸= ∅ then

Find the route-delivery in CL with minimum reduced cost, r′′.
if RC(r′′) ≤ RC(r) then
Replace ¯r with r′′.

end if

end if
Remove ¯i from I un

end while
Return route delivery ¯r

In the second phase, we improve the incumbent solution by a Local Search procedure based on
neighborhoods deﬁned by two types of moves: Let us denote by I un the set of nodes that are not
visited by the current route. The ﬁrst move, Exchange, exchanges one node from I un with one node
from the current vehicle route. The other move, Insertion, inserts one node from I un to the best

possible position in the current route, given that the insertion is feasible regarding the maximum

route length constraint. At each iteration, our heuristic explores all possible Exchange moves

and accepts the one with the maximum improvement. With the updated incumbent solution,

the heuristic evaluates all possible Insertion moves, accepts the best one, and moves on to the

next iteration. We terminate the procedure when no further improvement can be found anymore.

During the algorithm, we store every solution with a negative reduced cost and use these solutions

as new columns in the column generation. The pseudocode of the improvement phase of our

GRASP heuristic is presented by Algorithm 3.2.

10

---

<!-- PAGE 47 -->

Algorithm 3.2 GRASP to solve pricing problem: Improvement phase

Input: Vc, Ψ, Dual variables, An initial route-delivery ¯r.
Output: A set of route-deliveries with negative reduced cost ¯R.
Deﬁne I(¯r) as the set of nodes (except depot) visited by ¯r.
while Improvements are found in previous iteration do

I un = Vc \ I(¯r), CL = {}.
for i ∈ I un do

for j ∈ I(¯r) do

end if

end for

Build r′ by replacing i with j in ¯r.
if length r′ is less than or equal to Ψ then

Calculate the reduced cost of r′, RC(r′), and store in CL if RC(r′) ≤ 0.

end for
if CL ̸= ∅ then
¯R = ¯R S CL.
Replace ¯r with the route-delivery with minimum reduced cost in CL.

end if
I un = Vc \ I(¯r), CL = {}.
for i ∈ I un do

for p in [all possible insertion positions of ¯r] do
Build route r′ by inserting ¯i into ¯r at p.
if length r′ is less than or equal to Ψ then

Calculate the reduced cost of r′ RC(r′), and store in CL if RC(r′) ≤ 0.

end if

end for

end for
if CL ̸= ∅ then
¯R = ¯R S CL.
Replace ¯r with the route-delivery with minimum reduced cost in CL.

end if
end while
Return ¯R.

To evaluate a considered move during the GRASP heuristic, we decide ﬁrst on the delivery

quantities to each node visited by the route, which creates a route-delivery. Then we calculate

the reduced cost associated with a move using the pricing problem objective function. We use

a simple algorithm to calculate delivery amounts. The algorithm presented in Algorithm 3.3 is

guaranteed to ﬁnd the optimal delivery amounts in the pricing problem for a given route so that

only the routing part is solved heuristically. Let us assume the vehicle route ¯r is given, and V¯r is

the set of nodes that this route serves. Optimality of the deliveries with respect to the objective

function (B.1) is seen as follows:

11

---

<!-- PAGE 48 -->

For a given route ¯r that visits the nodes in V¯r, the pricing problem reduces to

min −

i,j(djqi − diqj) − (¯π5 + 1)
¯π1

qi

Xi∈V¯r

Xi∈Vc Xj∈Vc
dj
qi,
di

qj =

∀i ∈ Vc, j ∈ Vc

C
D

C
D

di ≤

qi + Cz

Xi∈V¯r

Xi∈V¯r
di ≤ Q + Cz

Xi∈V¯r

qi ≥ Qz

Xi∈V¯r

qi ≤ Q

Xi∈V¯r
0 ≤ qi ≤ di,

∀i ∈ V¯r

qi = 0,

∀i ∈ Vc \ V¯r

(8.1)

(8.2)

(8.3)

(8.4)

(8.5)

(8.6)

(8.7)

(8.8)

The objective function can be rewritten as

−

¯π1
i,jdjqi +

i,jdiqj − (¯π5 + 1)
¯π1

qi.

Xi∈V¯r Xj∈Vc

Xi∈Vc Xj∈V¯r

Xi∈V¯r

We denote κi as the coeﬃcient of variable qˆi in the above objective which for a speciﬁc ˆi ∈ V¯r

computes as

κˆi = −

¯π1
ˆi,jdj +

i,ˆidi − (¯π5 + 1) = −(¯π5 + 1) −
¯π1

Xj∈Vc

Xi∈Vc

Xj∈Vc

(¯π1

ˆi,j − ¯π1

j,ˆi)dj,

(8.9)

Using equation (8.2) we can transform the problem (8.1)-(8.8) by substituting qj, j ∈ V¯r \ {ˆi}
with qˆidj/dˆi. This turns the above optimization problem into a continuous optimization problem
with one bounded variable. Variable qˆi has its optimal value on its lower or upper bound. Thus,
we can solve the problem to optimality by the greedy algorithm presented in Algorithm 3.3.

12

---

<!-- PAGE 49 -->

Algorithm 3.3 Algorithm to obtain the delivery amounts

Input: A route-delivery ¯r, di, κi (computed by (8.9)), C, Q.
Output: Route-delivery ¯r with new delivery amounts qi, ∀i ∈ V¯r.
D¯r = Pi∈V¯r di.
ˆi = argmin{di|i ∈ V¯r}.
if D¯r

D ≥ Q
then
C
qˆi = dˆiQ/D¯r.

else

Calculate the coeﬃcient of qˆi in the objective function, ˆc = Pi∈V¯r κidi/dˆi.
if ˆc < 0 then

qˆi = min{dˆi, dˆiQ/D¯r}.

else

qˆi = dˆiC/D.

end if

end if
for other nodes i in V¯r \ {ˆi} do

qi = qˆidi/dˆi

end for
Return route-delivery ¯r with new delivery amounts qi.

9 Tabu Search algorithm to create initial columns

The parallel variant of the CW algorithm starts with vehicle routes containing only the depot

and one customer. Routes are merged to larger routes in a step-by-step manner. At each step, the

cost savings of merging all pairs of routes are calculated, and a feasible merger with the highest

savings is implemented. The algorithm is repeated until none of the remaining mergers is feasible.

A merger is considered feasible only if the length of the resulting route is less than Ψ. We adapt

the CW heuristic to create solutions with load-balanced routes. We abandon the vehicle capacity

constraint and assume that route feasibility only depends on maximum route length. We adapted

the CW algorithm to our problem by an extension of the saving cost computation:

instead of

considering only the changes in route lengths, we also take the eﬀect of joining two routes on

Gini’s mean absolute diﬀerence into account. For the sake of brevity, we omit the details.

We continue merging routes until we can not ﬁnd any feasible merger, even if the saving has a

negative value. Thus, the CW heuristic tries to minimize the number of vehicles. The CW heuris-

tic always ensures the feasibility of the routes regarding the maximum length Ψ, but the number of

created routes may by larger than m, or the total traveling time may exceed ϵ. As the next step, we

apply the Lin-Kernighan heuristic (see Lin and Kernighan (1973)), one of the most eﬀective heuris-

tics to solve the TSP, to each route in order to reduce the route length. We use a recent implemen-

tation of the algorithm, LKH-2.0.9, accessible at http://webhotel4.ruc.dk/ keld/research/LKH/.

To create route-deliveries from the set of routes, we employ Algorithm A.1 to ﬁnd the optimal

delivery quantities.

Next, we develop a Tabu Search (TS) heuristic to improve the solution quality while retaining

the solution feasibility. For many years, TS has remained among the most popular algorithms

to solve VRPs, due to its eﬃciency, ﬂexibility, and simplicity. Please refer to Osman (1993),

Gendreau et al. (1994) and Toth and Vigo (2003) for successful TS designs. Tabu search is

13

---

<!-- PAGE 50 -->

an iterative algorithm that starts with an initial solution s and tries to ﬁnd a better solution by

moving to a neighbor solution in each iteration. The implemented moves are considered forbidden

for a number of iterations to avoid returning to previous solutions.

We use the neighborhood deﬁnition that is generated by a Relocate move, which removes a

node from a route and inserts it to the best possible position in another route. To restrict the

number of possible moves and to accelerate the TS, we use heuristic punning (Toth and Vigo
(2003)). First, for each node, we deﬁne the set of nnear nearest neighbors and only insert a node

before or after one of its neighbors. In every iteration, we randomly select a subset of η nodes,

using a uniform probability distribution, and evaluate all candidate moves. A move with the best

ﬁtness value will be accepted if it is not prohibited. We also use the Aspiration Criterion (Glover

(1990)), meaning that we do accept a prohibited move if it improves the best solution found so

far. The accepted move is then considered prohibited and will be kept in the tabu list for a certain

number of iterations, randomly selected between ωmin and ωmax. The algorithm continues until
the number of consecutive iterations without improvement exceeds itN O.

To evaluate the ﬁtness of a new solution s′, ﬁrst, we decide on the delivery quantities to each
node using Algorithm A.1. Denote by r a route-delivery in set RD(s′), where the latter is the set
of all route-deliveries belonging to solution s′. Then we calculate the ﬁtness F (s′) of solution s′

as follows:

F (s′) = D · I(s′) +

γ
θ

max(0,

tr − ϵ)

Xr∈RD(s′)

+ νM LR

max(0, tr − Ψ) + νN V max(0, |RD(s′)| − m)

(9.1)

Xr∈RD(s′)

The ﬁrst two terms of the above ﬁtness function are calculated according to the SP formu-

lation’s objective function. The third and forth terms act as a penalty cost for a violation of

the constraints on maximum route length and the number of available vehicles, respectively. The
parameters νM LR and νN V are the penalty coeﬃcients for these violations. These parameters

have to be tuned before using the algorithm. Since the primary aim of our TS heuristic is to ﬁnd
a set of feasible solutions, we use large values for νM LR and νN V .

Algorithm 4.1, which uses Algorithm A.1 as a subprocedure, presents the steps of our TS

heuristic. In the description of Algorithm 4.1, we denote the best solution (e.g., a solution with
the smallest ﬁtness value) found so far by sBS, and the best feasible solution by sBF S. We deﬁne
sIN as the incumbent solution and S CA as the set of candidate solutions for the next incumbent
solution; this set consists of neighbor solutions of sIN generated by the Relocate move. A move

(i, k) is deﬁned by the node i that is relocated from its current route to the best position in the

14

---

<!-- PAGE 51 -->

Table 9.1: Parameters for the Tabu Search heuristic

Parameter

Description

η
nnear

[ωmin, ωmax]

itN O
νM LR

νN V

Number of nodes selected for relocation in each iteration
Number of nodes considered near to a node
Bounds on the number of iterations
for which a move is prohibited

Maximum number of consecutive iterations

without improvement before termination

Coeﬃcient of maximum route length violation in ﬁtness function

Coeﬃcient of maximum number of vehicles violation in ﬁtness function

Value
⌈ n
5 ⌉
⌈ n
3 ⌉
[2, 6]

20

10 max

(i,j)∈A

10 max

(i,j)∈A

ti,j

ti,j

destination route k, and by the index k of the destination route. Algorithm 4.1 presents the

pseudocode of our Tabu Search algorithm.

Algorithm 4.1 Tabu search algorithm
Input: Algorithm parameters, Initial solution s.
Output: A set of feasible solutions, SF
sBS , sIN ← s
it ← 0
SF = ∅
while it ≤ itN O do

Create set V S which contains η nodes randomly selected from Vc.
for i in V S do

Determine set V near(i) as the set of nnear nearest nodes to node i
Deﬁne Knear(i) as the set of routes visit at least one node in V near(i)
for route k in Knear(i) do

Creating neighbor solution s′
Insert node i in the best position in route k
Calculate delivery quantities for the updated routes using Algorithm ??
Calculate F (s′)
if move (i,k) is not in Tabu list then

else if F (s′) < F (sBS ) or (s′ is feasible and F (s′) < F (sBF S )) then

Add s′ to SCA set

Add s′ to SCA set

end if

end for

end for
smin ← the solution with minimum ﬁtness in SCA
if F (smin) < F (sBS ) then

sBS ← smin

end if
sF
min ← the feasible solution with minimum ﬁtness in SCA
if F (sF

min) < F (sBF S ) then

sBF S ← sF
SF = SF ∪ {sBF S }

min

end if
if F (smin) ≤ F (sIN ) then

sIN ← smin
it = 0
Generate ω(i,k) randomly between ωmin and ωmax
Keep the move (i, k) for ω(i,k) in Tabu List.

else

it = it + 1

end while

end if
Remove the moves that stayed more than ω(i,k) iterations in Tabu List.

For each feasible solution in S F , we run the LKH heuristic on each vehicle route separately

as a post-optimization step. Table 9.1 lists the parameters of the algorithm together with their

values as used in the experimental part.

15

---

<!-- PAGE 52 -->

10 Van earthquake data preparation

As our ﬁrst case study, we build on real-world data from the 2011 Van earthquake, made

available to us by Noyan et al. (2015). We suitably adapted the data to our problem formulation in

order to obtain test instances. There are 94 settlements that have been aﬀected by the earthquake;

one local distribution center was responsible for distributing the relief items immediately after

the disaster. Noyan et al. (2015) studied a problem of deciding on the location of the relief aid

distribution points (PODs) in a limited number of districts, on their capacity, on the allocation

of supply to these distribution centers from the LDC, and on the assignment of demand points

to PODs as a preparedness measure.

In our study, we focus on relief aid distribution in the post-disaster phase where the demands

and the (possibly damaged) state of the road network are known. Therefore, instead of construct-

ing diﬀerent scenarios, we generate instances with diﬀerent characteristics and solve our relief

routing problem for each instance separately. To generate demands, we exactly follow the ap-

proach of Noyan et al. (2015). However, to generate realistic post-disaster distances between road

network nodes, taking possible damages into account, we apply the network sampling algorithm

described in Y¨ucel et al. (2018), which has also been used in Mostajabdaveh et al. (2019) (see

below). The network has 94 demand points which can also act as intermediate points for the

routes, and one LDC, the depot where all prepositioned supply is stored. The vehicles start and

end their routes at the depot. In addition to the 94 demand points, we added 14 road junction

points and built graph G = (V, E), where V is the set of all nodes (junctions, demand points

and LDC) and E is the set of edges that connect nodes. We assume that there is a direct edge

between every two nodes that have a distance less than 3 kilometres. The traveling times on the

edges were calculated by the ArcGIS Pro 2.3.3 software.

To consider post disaster road damage when generating distances, we use the link failure

dependency model presented in Y¨ucel et al. (2018). We partition the set of edges into three sets

Ed, Ea, and Es, according to the damage intensity category of their endpoints. The edges that

have one or two endpoints with damage intensity destructive are placed in set Ed. From the

remaining edges, those having one or two endpoints with intensity damaging are assigned to set

Ea. Set Es contains the edges that do not belong to either of the two other sets. Each edge

e ∈ E has a survival probability of pe, which is the probability that the edge remains intact after

the disaster. For each of our sample instances, we assign the initial pe values to the edges in the

sets Ed, Ea and Es by uniformly selecting a random value from the interval [0.7, 0.8], [0.8, 0.9]

and [0.9, 1], respectively. The link failure dependency model determines which edges are going to

fail and which will remain functional in the post-disaster network, introducing local correlations

16

---

<!-- PAGE 53 -->

between the failure events. We use this information to calculate the shortest paths between the

demand nodes and the depot in the damaged post-disaster network.

In order to reduce the size of the problem, Noyan et al. (2015) clustered the demand nodes and

created new networks with 15, 30, 60 nodes. The demand within each cluster is aggregated and

assigned to a selected node inside the cluster, cluster centriod, which represents the cluster. Relief

distribution in Noyan et al. (2015) was only considered in the form of distribution of the supply

from the depot to selected PODs. However, here we consider the case where the supply has to be

transported directly from the depot to the demand points. It is suﬃcient for practice to solve the

problem only on the 15-, 30- and 60-node-networks instead of the original 94-node-network since

the beneﬁciaries can reach the cluster centroids easily. We set the number of vehicles equal to 3,

5 and 9 for instances with 15, 30 and 60 shelters, respectively. To calculate the distances between

two nodes in the reduced networks, we ﬁrst generate the distances in the original network with

94 nodes according to the procedure described above. Then we only keep the edges that their

endpoints are the clusters’ centroids.

In total, we generate 60 random instances, 20 for each of the problem sizes. We divide

the number of nodes by the number of vehicles and multiply it by the average traveling time
between any two nodes to obtain the maximum route length Ψ, such that Ψ = ζ 1⌈n/m⌉ · ¯t where
¯t =

ti,j/n(n − 1) and ζ 1 is a coeﬃcient that controls maximum route length.

n

n

j=1
P

i=1
For instances where we aim at generating a regular maximum route length, we set ζ 1 = 2,
P
while for instances with very tight maximum route length, we set ζ 1 = 1. We assume that the
total available supply at the depot is equal to 70 % of the total demand, i.e., C = ζ 2
i di with
ζ 2 = 0.7. The capacity of a vehicle is calculated as Q = ζ 3 C
m where for a tight, but not very
tight capacity, we select ζ 3 = 0.5, while for a very tight capacity, we set ζ 3 = 0.2. The purpose of

P

picking comparably tight capacities is to observe the performance of the algorithm under stress,

considering that generous vehicle capacities make the problem computationally easy. However,

for the sake of completeness, we generate a few instances with abundant vehicle capacity, where
ζ 3 = 1.2. Finally, the value ϵ is ﬁxed to 0.85m · Ψ.

11 Detailed results of Van data set

Tables 11.1, 11.2 and 11.3 report the computational results obtained by executing both the

MIP-solver for the VF model and the B&P algorithm on these instances. The ﬁrst column in

each of these tables shows the instance name. The ﬁrst number in instances names indicates

the number of shelters that are to be visited by the vehicles. The second number indicates the

instance identiﬁer within each group of instances. The letters after “ ” in the instance name

indicate the instance type. The next column presents the computational time for θ values using

17

---

<!-- PAGE 54 -->

the column generation approach, as described in Section 5. The next four columns in Table 11.1

present the results obtained by solving the VF model with the MIP-solver. The ﬁrst two columns,

UB and LB, report the best feasible solution value and the lower bound found until termination,

respectively. The column Time shows the execution time (in seconds) of the MIP solver. The

percentage gap between the lower bound and the upper bound (i.e., the optimality gap) is reported

in the column Gap. The next four columns under B&P provide analogous information to the four

columns for Model, but now refer to our B&P algorithm. For the B&P algorithm, we also report

the number of branch-and-bound tree nodes explored before termination under # Nodes, the

average number of columns in the column set at each node under Avg. Columns, and the total

number of columns with negative reduced cost generated by MIP and GRASP when solving the

pricing problem. Finally, the last column, LB-Gap, represents the percentage gap between the

lower bound reported by the model solver and that of the B&P algorithm. Note that a positive

value for LB-Gap indicates that the B&P algorithm was able to ﬁnd a better lower bound than

the MIP solver.

18

---

<!-- PAGE 55 -->

1
9

Instance

Time
to θ

Van15 A1
Van15 A2
Van15 A3
Van15 A4
Van15 A5
Van15 T1
Van15 T2
Van15 T3
Van15 T4
Van15 T5
Van15 VT1
Van15 VT2
Van15 VT3
Van15 VT4
Van15 VT5
Van15 VTL1
Van15 VTL2
Van15 VTL3
Van15 VTL4
Van15 VTL5
Average

Instance

Van30 A1
Van30 A2
Van30 A3
Van30 A4
Van30 A5
Van30 T1
Van30 T2
Van30 T3
Van30 T4
Van30 T5
Van30 VT1
Van30 VT2
Van30 VT3
Van30 VT4
Van30 VT5
Van30 VTL1
Van30 VTL2
Van30 VTL3
Van30 VTL4
Van30 VTL5
Average

17.8
15.1
17.7
16.0
16.9
13.3
21.1
17.0
17.1
15.1
19.5
18.3
19.6
14.0
14.3
23.9
14.3
11.0
38.3
59.8
20.0

Time
to θ

423.0
818.2
526.1
409.7
230.5
411.3
251.6
311.8
274.0
546.2
872.4
594.4
486.6
574.5
169.6
319.4
478.0
519.2
478.6
391.6
454.3

Table 11.1: Van earthquake case study results on the 15 node-network with 3 vehicles

UB
111016.0
112810.6
101100.7
102262.4
101806.8
142638.7
143815.7
139494.3
140654.7
140200.7
157263.6
169210.6
155805.1
159072.6
163207.4
152773.2
168460.0
159873.3
162461.3
160383.7

Model

LB
111015.3
112809.7
101100.0
102261.9
101805.9
142631.3
143809.5
139487.4
140646.7
140192.4
152717.0
165388.9
151188.6
155027.0
159160.9
148468.4
164469.6
155736.2
158327.8
155922.3

Gap% Time
0.000
0.000
0.000
0.000
0.000
0.005
0.004
0.005
0.006
0.006
2.977
2.311
3.053
2.610
2.542
2.899
2.426
2.656
2.611
2.861
1.349

0.7
0.5
0.3
0.7
0.9
1.7
0.3
0.3
0.2
0.2
7200.1
7200.1
7200.1
7200.8
7200.8
7200.1
7200.1
7200.1
7200.1
7200.1
3600.4

B&P

UB
111015.8
112812.1
101100.4
102264.7
101808.5
142633.2
143810.4
139490.4
140649.1
140194.8
157274.8
169221.8
155808.5
159082.3
163216.2
152785.2
168472.8
159883.6
162464.0
160388.5

LB
111015.7
112809.8
101100.4
102262.3
101806.1
142633.1
143810.4
139489.1
140649.1
140194.8
157261.9
169208.1
155805.0
159071.0
163204.9
152773.2
168459.1
159873.0
162460.7
160380.9

Gap% Time
14.0
0.000
13.7
0.002
13.9
0.000
13.2
0.002
13.7
0.002
13.7
0.000
16.9
0.000
12.3
0.001
15.2
0.000
13.5
0.000
47.9
0.008
73.0
0.008
47.3
0.002
66.9
0.007
39.6
0.007
134.1
0.008
32.4
0.008
126.3
0.007
112.0
0.002
141.9
0.005
48.1
0.003

#
Nodes
1
1
1
1
1
1
1
1
1
1
3
5
3
5
5
5
11
15
3
3
3

Avg.

Columns MIP GRASP
44
41
42
41
41
46
48
48
33
43
125
168
108
161
118
149
272
470
110
109
111

77
93
89
79
80
99
93
107
106
107
294
332
282
291
349
259
193
252
257
263
185

30
49
44
35
36
50
42
56
70
61
238
308
269
254
301
299
419
436
254
216
173

Table 11.2: Van earthquake case study results on the 30 node-network with 5 vehicles

Model

B&P

UB

LB

Gap% Time

UB

LB

Gap% Time

130565.3
134712.9
134699.4
132003.8
135583.7
145083.0
156988.1
155593.5
148049.9
159615.6
170444.3
166735.1
157852.6
165529.6
165752.5
160276.4
158186.7
169682.4
165363.0
168168.6

130564.5
134712.1
134698.9
132003.1
135582.9
145077.0
156979.9
155592.0
148043.4
159609.4
166837.1
163137.0
153696.6
161425.1
161929.7
156403.4
154002.8
166147.2
161384.4
164576.7

0.000
0.000
0.000
0.000
0.000
0.004
0.005
0.001
0.004
0.004
2.162
2.206
2.704
2.543
2.361
2.476
2.717
2.128
2.465
2.182
1.349

1.3
1.2
3.4
0.8
3.9
2.1
2.6
7.6
2.3
2.2
7201.1
7201.0
7201.3
7201.0
7200.9
7200.4
7200.9
7201.3
7200.9
7201.2
3600.4

130569.0
134717.8
134705.1
132010.0
135588.9
145086.1
156989.8
155598.6
148050.9
159617.2
170451.7
166720.7
157796.7
165538.8
165689.2
160264.0
158203.3
169681.2
165355.8
168079.1

130564.9
134712.4
134699.2
132003.4
135583.2
145080.3
156983.8
155592.9
148044.9
159610.8
170432.4
166702.9
157773.9
165521.4
165673.6
160251.0
158179.8
169666.0
165335.9
168059.7

0.003
0.004
0.004
0.005
0.004
0.004
0.004
0.004
0.004
0.004
0.011
0.011
0.014
0.011
0.009
0.008
0.015
0.009
0.012
0.012
0.003

341.0
596.7
402.2
406.3
195.8
344.6
231.2
287.2
255.5
408.2
7223.7
7217.1
7205.1
7219.5
2162.8
6751.0
7210.6
1880.3
7209.8
7212.2
48.1

#
Nodes
1
1
1
1
1
1
1
1
1
1
11
15
19
17
15
23
19
5
17
25
9

Avg.

Columns MIP GRASP
87
93
93
82
1
75
94
63
91
87
407
456
398
466
421
436
352
19
215
359
215

206
187
193
200
103
272
299
322
281
250
1133
826
895
804
903
344
404
458
467
600
457

114
89
95
113
97
192
200
254
185
158
1470
1455
1368
1803
1523
1110
921
650
1230
1104
707

LB-Gap%

0.000
0.000
0.000
0.000
0.000
0.001
0.001
0.001
0.002
0.002
2.976
2.309
3.053
2.609
2.541
2.899
2.426
2.656
2.610
2.859
1.347

LB-Gap%

0.000
0.000
0.000
0.000
0.000
0.002
0.002
0.001
0.001
0.001
2.155
2.186
2.653
2.538
2.312
2.460
2.712
2.118
2.449
2.116
1.185

---

<!-- PAGE 56 -->

Table 11.3: Van earthquake case study results on the 60 node-network with 9 vehicles

Instance

Van60 A1
Van60 A2
Van60 A3
Van60 A4
Van60 A5
Van60 T1
Van60 T2
Van60 T3
Van60 T4
Van60 T5
Van60 VT1
Van60 VT2
Van60 VT3
Van60 VT4
Van60 VT5
Van60 VTL1
Van60 VTL2
Van60 VTL3
Van60 VTL4
Van60 VTL5
Average

Time
to θ

222.7
481.4
1026.3
955.8
354.9
1297.6
1475.6
1166.2
1355.2
1581.0
2521.4
1573.5
3014.7
3299.7
3081.7
84.5
825.9
128.3
1900.3
239.0
1329.3

Model

B&P

UB

LB

Gap% Time

UB

LB

Gap% Time

145093.6
146713.6
144145.9
145964.1
141773.5
161777.2
163284.9
153801.8
150207.4
163182.1
166162.4
173435.8
171395.8
164363.2
169090.9
171590.5
176006.9
173486.7
164269.1
161385.5

145092.3
146712.1
144144.6
145962.9
141772.2
161775.4
163216.0
153800.9
150143.1
163180.3
163186.4
170810.3
168632.3
161348.3
166109.3
164652.0
168925.1
166606.7
157480.2
154271.8

0.000
0.000
0.000
0.000
0.000
0.001
0.042
0.001
0.043
0.001
1.824
1.537
1.639
1.869
1.795
4.214
4.192
4.129
4.311
4.611
1.510

20.7
32.0
53.1
13.1
19.8
496.1
7201.2
780.0
7201.6
2779.5
7201.6
7202.3
7202.6
7202.3
7201.6
7201.2
7202.7
7201.8
7201.4
7201.1
4530.8

145105.6
146726.0
144158.9
145977.3
141778.9
161783.8
163225.5
153810.3
150150.3
163190.1
166040.5
173379.0
171253.0
164219.5
168899.4
171307.4
175768.4
173249.9
163609.4
161078.0

145093.1
146712.7
144145.3
145963.5
141772.2
161777.2
163217.6
153801.6
150143.5
163182.1
166015.1
173358.7
171233.7
164191.1
168878.3
171291.7
175745.9
173238.4
163585.6
161063.9

0.009
0.009
0.009
0.009
0.005
0.004
0.005
0.006
0.005
0.005
0.015
0.012
0.011
0.017
0.012
0.009
0.013
0.007
0.015
0.009
0.009

1979.1
3280.6
3107.0
5008.0
3644.6
1225.6
1063.0
1089.4
1176.8
1421.8
7205.4
7308.6
7208.7
7206.6
7220.1
766.3
7265.2
1294.3
7282.3
1939.5
3884.6

#
Nodes
9
9
3
7
11
1
1
1
1
1
3
5
3
3
3
11
11
11
5
11
6

Avg.
Columns
577
558
578
450
483
541
527
615
603
580
4414
2176
4572
4887
4484
799
919
871
852
765
1512

MIP GRASP

LB-Gap%

225
244
206
235
254
72
117
117
108
139
6
10
12
4
10
18
22
29
12
16
88

452
463
388
395
421
460
401
489
486
432
4399
4060
4551
4874
4465
1268
1297
1766
1026
1279
1669

-0.007
-0.001
0.000
-0.004
-0.003
-0.005
-0.001
-0.002
-0.003
-0.001
0.240
2.112
4.535
12.765
3.511
10.334
6.600
6.670
8.093
0.803
8.201

2
0

---

<!-- PAGE 57 -->

12 Kartal case study data preparation

To make the Kartal case study data compatible with our problem formulation, we adopted

the solution of an instance with 2000 scenarios, presented in Mostajabdaveh et al. (2019), to

determine shelter locations. Twelve locations were selected for shelter establishment. The depot

location was selected based on the real location of a relief supply distribution center in the region.

We generated 40 instances with diﬀerent parameter values. For each instance, we randomly

selected one scenario of post-disaster demands and of post-disaster distances. We assumed that

all individuals assigned to a shelter will reside at that shelter after the disaster. Therefore, the

demand occurring in a shelter was supposed to be equal to the sum of the demands in the assigned

population nodes. Furthermore, we assumed without loss of generality that each individual needs

one unit of the relief supply. We supposed that m = 3 identical vehicles are available to distribute

the relief supply among the shelter locations.

at the depot was set equal to C = ζ 2

We calculated Ψ by an approach analogous to the one in Section 10. The total available supply
i di, where ζ 2 = 0.85. The vehicle capacity was calculated
by the same procedure as used in Section 10 for the Van instances. Finally, the value for ϵ was

P

ﬁxed to 0.85m × Ψ.

13 Detailed results on Kartal data set

Table 13.1 reports the computational results provided by both solving the VF model and B&P

algorithm on the Kartal instances. The meaning of the columns is the same as in Table 11.1.

21

---

<!-- PAGE 58 -->

Instance

Time
to θ

Kartal A1
Kartal A2
Kartal A3
Kartal A4
Kartal A5
Kartal A6
Kartal A7
Kartal A8
Kartal A9
Kartal A10
Kartal T1
Kartal T2
Kartal T3
Kartal T4
Kartal T5
Kartal T6
Kartal T7
Kartal T8
Kartal T9
Kartal T10
Kartal VT1
Kartal VT2
Kartal VT3
Kartal VT4
Kartal VT5
Kartal VT6
Kartal VT7
Kartal VT8
Kartal VT9
Kartal VT10
Kartal VTL1
Kartal VTL2
Kartal VTL3
Kartal VTL4
Kartal VTL5
Kartal VTL6
Kartal VTL7
Kartal VTL8
Kartal VTL9
Kartal VTL10
Average

2.0
3.3
2.8
1.9
5.4
2.6
2.1
5.0
2.9
3.8
18.1
38.4
16.0
2.6
68.3
1.7
48.6
31.5
38.3
22.8
3.4
3.3
8.5
64.0
4.7
2.9
53.3
27.7
1.5
52.5
29.3
5.1
4.3
4.2
13.9
3.3
5.1
6.1
18.3
25.2
16.4

Table 13.1: Kartal case study results with 13 nodes and 3 vehicles

Model

B&P

UB

LB

Gap%

Time

UB

LB

Gap% Time

14031.3
33521.2
24921.9
14107.9
27867.6
11272.9
37870.2
21379.2
21457.9
41481.2
52538.2
94017.4
57949.4
71345.4
32889.2
97702.3
69758.8
52495.8
47349.3
67350.6
32690.5
58758.2
108071.6
81271.1
117299.7
36238.1
104849.4
83575.2
102261.9
86892.1
55568.7
55870.0
57308.1
45769.0
27559.5
97726.1
46543.1
53445.4
42008.0
74876.3

14031.2
33521.0
24921.9
14107.9
27867.4
11272.9
37870.2
21379.2
21457.9
41481.2
52412.4
92072.9
55433.9
63263.1
31772.6
88543.0
65439.8
49213.4
43804.1
66814.0
30210.6
54544.3
103984.4
79932.0
112925.2
35791.2
102241.7
83075.1
94445.4
84750.2
51807.9
54534.8
54867.7
41953.5
26799.9
94801.9
43833.9
47922.1
41110.8
72688.0

0.001
0.001
0.000
0.000
0.001
0.000
0.000
0.000
0.000
0.000
0.240
2.068
4.341
11.328
3.395
9.375
6.191
6.253
7.487
0.797
7.586
7.172
3.782
1.648
3.729
1.233
2.487
0.598
7.644
2.465
6.768
2.390
4.258
8.336
2.756
2.992
5.821
10.334
2.136
2.923
3.540

0.1
0.8
0.2
0.2
0.2
0.1
0.1
0.1
0.1
0.1
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
7200.0
5400.1

14031.3
33521.8
24922.9
14107.9
27867.6
11273.3
37870.2
21379.2
21457.9
41483.3
52538.2
94017.4
57949.5
71345.4
32889.2
97702.3
69758.8
52495.8
47349.3
67350.6
32690.5
58759.3
108071.6
81271.1
117301.4
36231.3
104851.0
83576.3
102261.9
86892.3
55568.7
55870.0
57309.0
45768.4
27559.5
97726.5
46542.5
53442.9
42008.0
74871.8

14030.2
33520.7
24921.8
14107.3
27866.6
11272.4
37869.8
21378.7
21457.4
41480.8
52538.2
94017.4
57947.7
71338.6
32888.0
97693.0
69758.8
52495.8
47349.2
67350.6
32688.0
58754.3
108064.1
81271.1
117298.3
36228.8
104849.4
83572.1
102250.2
86892.1
55563.5
55865.6
57305.1
45764.6
27559.3
97717.3
46540.7
53437.8
42007.0
74871.8

0.008
0.003
0.004
0.004
0.004
0.008
0.001
0.002
0.003
0.006
0.000
0.000
0.003
0.009
0.004
0.009
0.000
0.000
0.000
0.000
0.008
0.008
0.007
0.000
0.003
0.007
0.001
0.005
0.011
0.000
0.009
0.008
0.007
0.008
0.001
0.009
0.004
0.009
0.002
0.000
0.005

42.1
257.2
707.8
193.0
81.2
164.3
254.4
347.6
243.1
214.9
29.8
40.6
25.0
2177.7
84.3
6773.6
60.2
39.8
49.0
36.3
513.9
912.2
13.3
85.5
230.1
38.9
71.5
28.0
7204.8
60.0
515.1
40.8
258.7
1343.4
16.6
217.8
822.2
419.2
19.3
38.9
720.3

#
Nodes
17
49
199
81
11
57
89
63
75
37
1
1
1
651
1
2425
1
1
1
1
135
195
1
1
33
11
1
1
3029
1
143
5
37
281
1
57
117
55
1
1
197

Avg.
Columns
142
79
39
58
154
39
82
78
99
132
209
428
172
61
280
54
842
302
259
300
87
73
140
332
122
161
506
232
60
585
114
147
158
91
136
86
81
117
180
286
188

MIP

GRASP

LB-Gap%

384
449
936
879
315
423
879
830
941
572
69
129
54
6521
59
15915
161
61
51
75
1415
1866
67
99
486
154
121
42
16708
200
1719
69
540
3120
35
412
1115
791
45
56
1469

166
522
1050
682
108
245
705
605
545
337
137
296
115
4987
218
14183
678
238
205
222
836
1316
70
230
308
247
382
187
15622
382
912
105
309
1703
98
576
654
409
132
227
1274

-0.007
-0.001
0.000
-0.004
-0.003
-0.005
-0.001
-0.002
-0.003
-0.001
0.240
2.112
4.535
12.765
3.511
10.334
6.600
6.670
8.093
0.803
8.201
7.718
3.923
1.675
3.873
1.223
2.551
0.598
8.264
2.527
10.882
2.440
4.442
9.084
2.834
3.075
6.175
11.510
2.180
3.004
3.795

2
2

---

<!-- PAGE 59 -->

14 Algorithm components analysis

In this section, we evaluate the impact of various components on our B&P algorithm. The

objective of this analysis is to determine the eﬀects of the enhancements we developed and added

to the traditional B&P algorithm. Speciﬁcally, we aim to identify which component has played a

pivotal role in the success of our method. For this analysis, we introduced three distinct variations

of our B&P algorithm. The ﬁrst variation is the B&P W/O valid inequalities, where we removed

valid inequalities (37) - (40) from the pricing mathematical model. The second variation is the

B&P W/O GRASP, where we rely solely on the MIP of the pricing problem to ﬁnd columns with

negative reduced costs. The third variation is the B&P W/O initial routes, where we depend only

on our version of the CW heuristic to generate initial columns and omit the Tabu search that was

used to enhance these initial columns.

To conduct the analysis, we utilized our Van earthquake dataset, speciﬁcally using all instances

of types T, VT, and VTL, with 15, 30, and 60 nodes. This selection was made because these

instances represent the most challenging scenarios within the dataset. The time limit is set to

two hours for each experiment. Tables 14.1 and 14.2 aggregate the average performance metrics

across instances of identical type. The evaluated metrics include the optimality gap, the number

of nodes explored within the branch-and-bound tree, the average number of columns at each node,

and the total computation time. The Full Version refers to our B&P algorithm with all of its

components, as described in Section 4.

Table 14.1: Experiment results for the Full Version and B&P W/O GRASP

Instance Type Gap # Node

Full Version
Avg.
columns

B&P W/O GRASP

Time

Gap # Node

Avg.
columns

Van15 T
Van15 VT
Van15 VTL
Van30 T
Van30 VT
Van30 VTL
Van60 T
Van60 TL
Van60 VTL
Average

0.000
0.007
0.006
0.004
0.011
0.011
0.005
0.014
0.011
0.008

1
4
7
1
15
18
1
3
10
7

102
310
245
285
912
455
573
4107
841
870

14.3
54.9
109.3
305.3
6273.6
6064.8
1195.3
7229.9
3709.5
2773.0

0.000
0.008
0.006
0.005
0.013
0.017
0.005
0.008
0.006
0.008

1
5
9
1
16
18
1
3
1
6

63
155
124
170
250
206
479
231
126
200

Time

18.2
535.0
251.7
1271.2
7308.3
7247.2
3044.5
3384.1
1703.9
2751.5

For Table 14.2, its evident that the removing valid inequalities from pricing model leds to

a signiﬁcant increase in the number of B&B nodes. This increase in node exploration has, in

turn, resulted in a 9.3% longer runtime for the algorithm. Observing the outcomes for the ‘B&P

W/O initial routes’ variant, there is a noticeable increase in both the optimality gap and runtime

23

---

<!-- PAGE 60 -->

Table 14.2: Experiment results for the B&P W/O valid inequalities and B&P W/O initial routes

B&P W/O valid inequalities

B&P W/O initial routes

Instance Type Gap # Node

Avg.
columns

Time

Gap # Node

Avg.
columns

Van15 T
Van15 VT
Van15 VTL
Van30 T
Van30 VT
Van30 VTL
Van60 T
Van60 TL
Van60 VTL
Average

0.003
0.009
0.010
0.005
0.011
0.010
0.005
0.016
0.013
0.009

1
8
48
1
52
57
1
3
11
20

102
235
119
271
419
374
578
4465
1308
875

16.5
92.3
196.9
495.7
7179.6
3163.3
1693.7
7233.0
7211.5
3031.4

0.000
0.006
0.005
0.004
0.226
0.473
0.875
1.268
1.401
0.473

1
10
18
10
15
22
13
3
9
11

131
335
250
244
801
448
586
3426
1354
842

Time

31.3
290.3
496.6
2460.5
7287.5
6372.5
7120.6
7248.8
7240.9
4283.2

relative to the B&P Full version. This indicates that dedicating eﬀort to identifying a strong

initial solution signiﬁcantly aids the convergence of the B&P algorithm.

The B&P version without GRASP exhibited a decrease in the number of generated columns,

aligning with expectations since GRASP is capable of generating up to 10 columns with neg-

ative reduced costs during each column generation iteration. As evident in the Table 14.1, for

smaller instances, employing GRASP has resulted in accelerated convergence. However, for larger

instances of types Van60 TL and Van60 VTL, GRASP does not seem to be very eﬀective in iden-

tifying beneﬁcial new columns.

In summary, our ﬁndings lead us to conclude that the implementation of Tabu Search for

enhancing the initial columns, coupled with the incorporation of valid inequalities in the pricing

model, signiﬁcantly contributes to the superior performance of our B&P algorithm. Furthermore,

employing the GRASP algorithm for column generation has proved to be an eﬀective strategy for

small and medium-sized instances.

15 Evaluation of solution quality with a limited runtime

This section presents an evaluation of the solutions generated by our B&P algorithm within a

restricted runtime of 600 seconds. For this experiment, we selected 15 instances from the Van and

Kartal datasets, speciﬁcally choosing those with original termination times exceeding 600 seconds

to allow for the algorithm’s premature termination.

Table 15.1 provides the results for each instance. Our ﬁndings indicate an average optimality

gap of 0.023% with a 600-second runtime, demonstrating that the algorithm eﬀectively reaches

high-quality solutions early in the search process. This observation suggests that the B&P algo-

rithm allocates most of its computation time to proving optimality, a behavior commonly observed

in branch-and-bound methods.

24

---

<!-- PAGE 61 -->

Table 15.1: Experiment results for B&P with 600 seconds time limit

Instance

UB

LB

Gap% Time # Nodes

Avg.
columns

Van30 VT1
Van30 VT2
Van30 VTL1
Van30 VTL2
Van60 VT1
Van60 VT2
Van60 VTL1
Van60 VTL2
Kartal A3
Kartal T4
Kartal T6
Kartal VT2
Kartal VT9
Kartal VTL4
Kartal VTL7

Average

170471
166738
160298
158229
166054
173390
171346
175799
24929.5
71350.5
97709.5
58759.3
102273
45774.7
46544.9

170434
166703
160251
158180
166031
173371
171292
175748
24921.3
71335.2
97681.4
58753.2
102239
45763.9
46540

0.021
0.021
0.029
0.031
0.014
0.010
0.032
0.029
0.033
0.021
0.029
0.010
0.033
0.024
0.011

0.023

611.0
603.3
638.3
629.9
623.7
639.1
624.7
619.2
609.3
604.2
604.8
603.8
603.4
605.4
604.8

3
3
3
3
1
3
3
3
105
135
181
177
161
71
117

684
853
586
541
616
661
678
523
55
84
78
82
87
111
81

16 Price of perfect eﬃciency

We also investigated the price of perfect eﬃciency of a solution considered “eﬃcient” (such as

MinUnD or MinIAAF), expressed simply by the Gini index of the unsatisﬁed demand values across

individuals. In our test instances, perfect eﬃciency was associated with Gini indices ranging up

to 0.56, with an average value of 0.19. Fig. 16.1 presents the average Gini index values for each

problem instance type, comparing solutions obtained by using the objectives UnD and IAAF.

Figure 16.1: Comparing Gini index achieved by models with MinUnD and MinIAAF objectives

25

---

<!-- PAGE 62 -->

References
Feillet, D., Dejax, P., and Gendreau, M. (2005). Traveling salesman problems with proﬁts. Transportation

Science, 39(2):188–205.

Fleurbaey, M. et al. (2006). Social welfare, priority to the worst-oﬀ and the dimensions of individual

well-being. Inequality and Economic Integration, London: Routledge.

Gendreau, M., Hertz, A., and Laporte, G. (1994). A tabu search heuristic for the vehicle routing problem.

Management Science, 40(10):1276–1290.

Glover, F. (1990). Tabu search: A tutorial. Interfaces, 20(4):74–94.

Lin, S. and Kernighan, B. W. (1973). An eﬀective heuristic algorithm for the traveling-salesman problem.

Operations Research, 21(2):498–516.

Mavrotas, G. and Florios, K. (2013). An improved version of the augmented ε-constraint method (aug-
mecon2) for ﬁnding the exact pareto set in multi-objective integer programming problems. Applied
Mathematics and Computation, 219(18):9652–9669.

Mostajabdaveh, M., Gutjahr, W. J., and Salman, F. S. (2019). Inequity-averse shelter location for disaster

preparedness. IISE Transactions, 51(8):809–829.

Moulin, H. (2004). Fair division and collective welfare. MIT press.

Noyan, N., Balcik, B., and Atakan, S. (2015). A stochastic optimization model for designing last mile relief

networks. Transportation Science, 50(3):1092–1113.

Osman, I. H. (1993). Metastrategy simulated annealing and tabu search algorithms for the vehicle routing

problem. Annals of Operations Research, 41(4):421–451.

Toth, P. and Vigo, D. (2003). The granular tabu search and its application to the vehicle-routing problem.

Informs Journal on Computing, 15(4):333–346.

Weymark, J. A. (2003). Generalized gini indices of equality of opportunity. The Journal of Economic

Inequality, 1(1):5–24.

Y¨ucel, E., Salman, F. S., and Arsik, I. (2018).

Improving post-disaster road network accessibility by

strengthening links against failures. European Journal of Operational Research, 269(2):406–422.

26

<!-- MARKITDOWN CONVERSION -->

<!-- The following is the full MarkItDown conversion for formatting fidelity. -->

A Branch-and-Price Algorithm for Fast and Equitable Last-Mile
|     |     | Relief | Aid Distribution |     |     |
| --- | --- | ------ | ---------------- | --- | --- |
Mahdi Mostajabdaveh1, F. Sibel Salman ∗2, and Walter J. Gutjahr3
1Department
5202 ceD 22  ]IA.sc[  1v28891.2152:viXra of Mathematics and Industrial Engineering, Polytechnique Montr´eal, 2500 Chem., Montreal,
H3T 1J4, Canada
2College
|     | of Engineering, | Koc¸ | University, | Sarıyer, 34450, | Istanbul, Turkey |
| --- | --------------- | ---- | ----------- | --------------- | ---------------- |
3Department
of Statistics and Operations Research, University of Vienna, Universit¨atsring 1, 1010,
Vienna, Austria
|     |     |     | December | 24, 2025 |     |
| --- | --- | --- | -------- | -------- | --- |
∗
| Corresponding   | Author.           |        |             |      |     |
| --------------- | ----------------- | ------ | ----------- | ---- | --- |
| E-mail address: | ssalman@ku.edu.tr | Phone: | +90 505 401 | 9602 |     |
1

Abstract
Thedistributionofreliefsuppliestosheltersisacriticalaspectofpost-disasterhumanitar-
ianlogistics. Inmajordisasters,prepositionedsuppliesoftenfallshortofmeetingalldemands.
We address the problem of planning vehicle routes from a distribution center to shelters while
allocating limited relief supplies. To balance efficiency and equity, we formulate a bi-objective
problem: minimizing a Gini-index-based measure of inequity in unsatisfied demand for fair
distribution and minimizing total travel time for timely delivery. We propose a Mixed Integer
Programming(MIP)modelandusetheϵ-constraintmethodtohandlethebi-objectivenature.
By deriving mathematical properties of the optimal solution, we introduce valid inequalities
anddesignanalgorithmforoptimaldeliveryallocationsgivenfeasiblevehicleroutes. Abranch-
and-price (B&P) algorithm is developed to solve the problem efficiently. Computational tests
on realistic datasets from a past earthquake in Van, Turkey, and predicted data for Istanbul’s
KartalregionshowthattheB&PalgorithmsignificantlyoutperformscommercialMIPsolvers.
Our bi-objective approach reduces aid distribution inequity by 34% without compromising ef-
ficiency. Results indicate that when time constraints are very loose or tight, lexicographic
optimizationprioritizingdemandcoverageoverfairnessiseffective. Formoderatelyrestrictive
time constraints, a balanced approach is essential to avoid inequitable outcomes.
Keywords: Humanitarian logistics, Equitable aid distribution, Multi-objective, Branch-and-Price
1 Introduction
After a disaster, affected individuals urgently need core relief items such as drinking wa-
ter, food, quilts, blankets, sleeping sacks, jackets, tents, lighting equipment, medical goods, and
other essential non-food items (UNHCR, 2024). These items are typically provided at tempo-
rary shelters where disaster-impacted individuals find refuge after the catastrophic event. In the
devastating Maras earthquakes that struck Turkey in February 2023, the impact was profound,
resulting in over 54,000 fatalities, more than 100,000 individuals injured, and an additional 2.5
million people in need of shelter across Southeastern Turkey and Northwestern Syria. During
the initial response phase, emergency tents were distributed to those affected, eventually leading
to the establishment of tent cities spanning 11 provinces in Southeastern and Eastern Turkey.
Over time, the affected population transitioned to temporary housing solutions by establishing
container cities with better infrastructure and services. By May 2023, over 400 tent cities and
numerous container settlements with a collective capacity of approximately 100,000 containers
were accommodating nearly one million displaced individuals.
In large-scale disasters like the Maras earthquakes, logistical challenges are immense due to
limited resources and compromised accessibility during the initial stages of the crisis. Given the
impossibility of addressing the needs of all affected individuals simultaneously and the complexity
2

of the operations, developing strategies and solutions for equitable and efficient distribution of
aid is vital. Governmental and non-governmental organizations typically store inventory in one or
more depots and assign a set of shelters to each depot as part of their disaster preparedness plan.
Thesedepotsarestrategicallylocatedbasedongeographiccoverage, accessibility, riskassessment,
andproximitytovulnerablepopulationstoensureefficientandswiftdisasterresponse. Duringthe
early phase of disaster response, only locally prepositioned supplies are available for distribution.
In large-scale disasters like the Maras earthquakes, logistical challenges arise from limited
resources and restricted accessibility during the crisis’s initial stages. Addressing all affected indi-
viduals simultaneously is impossible, making strategies for equitable and efficient aid distribution
crucial. Governmental and non-governmental organizations typically store inventory in depots
and assign shelters to each as part of disaster preparedness. These depots are strategically po-
sitioned based on geographic coverage, accessibility, risk assessment, and proximity to vulnerable
populationstoenableswiftandefficientresponses. Intheearlydisasterphase,onlylocallyprepo-
sitioned supplies are available for distribution. The scarce supplies should be delivered swiftly to
alleviate the suffering (Hu et al., 2019).
The distribution of commodities to the shelters is based on the needs, information about the
state of the road network, and the available number of vehicles together with their capacities,
drivers, and volunteers gathered during an early assessment. This raises the question of how
to efficiently allocate and distribute the relief goods to the shelters. If demands at all shelters
couldbefulfilledorthedeliveryamounttoeachshelterisdeterminedatfirst,thenthedistribution
decisions would constitute a classical vehicle routing problem (VRP). However, optimizing the
relief amounts to be delivered to the shelters and the routes of the vehicles simulatenously may
provide a better solution. This is the problem we address in our study.
In the early hours of the disaster, supply is scarce and not all demand can be satisfied. For
instance, in the immediate aftermath of the Maras earthquakes in 2023, provinces such as Hatay
and Adıyaman were left with a large amount of unsatisfied demand, whereas other provinces,
such as Maras and Gaziantep, were more advantageous. In situations where part of the needs
of beneficiaries must remain unfulfilled, “effectiveness” or “efficiency” cannot be the only goal;
equity becomes an essential consideration.
Equitable relief distribution remains an open research area in operations research and human-
itarian operations. This paper develops and solves a bi-objective optimization model as the basis
for a decision support tool to help aid agencies design effective and equitable distribution plans.
The model addresses distributing supplies from a single depot by dispatching available vehicles to
shelters. It involves (i) determining the delivery amount to each shelter to partially or fully meet
3

its demand and (ii) planning vehicle routes while accounting for road damages and accessibility.
Figure 1 illustrates the structure of a solution by a small example.
Vehicle Capacity : 500
PrePositioned aid supply : 1400 Delivery / Demand
Total shelters demand : 2150 300 / 450
200 / 300
50 / 100
200 / 200
100 / 100
240 / 480
120 / 240
40 / 80
50 / 100 100 / 100
Figure 1: Example of three vehicle routes (shown with different line types) delivering to shelters from
a single depot. Numbers above each shelter show delivered amounts and corresponding demands, with
demand satisfaction varying: 100% for the two rightmost shelters, but only 50% for the leftmost.
Within a bi-objective framework for determining Pareto-optimal solutions, we consider two
largely conflicting objectives. The first objective aims to maximize the efficiency of the operation
by minimizing the overall transportation time of the vehicles. In addition, we also impose a time
limitforthecompletionofeachindividualvehicleroutetoachieveaserviceguarantee. Thesecond
objective evaluates both the total (or average) unsatisfied demand and the degree of inequity in
its distribution among the affected population.
Evaluation measures for allocation of benefits to the individuals of a population have been
proposed under the name of Social Welfare Functions (SWFs) (see Karsu and Morton (2015),
Adler (2019), Chen and Hooker (2021)). In this paper, we apply a special SWF, defined as a
weighted sum of two components: (i) average unsatisfied demand per victim and (ii) Gini’s mean
absolute difference of the values of unsatisfied demand across all victims. Gini’s mean absolute
difference builds on the well-known Gini index1, arguably the most prominent inequity measure
intheeconomicliterature. ForstudiesthatuseGiniindex-relatedmeasuresinoperationresearch,
please refer to Section 2.2.
The problem presented in this study extends the classical Capacitated Vehicle Routing Prob-
lem (CVRP) by determining the delivery amounts at each location, while considering service level
constraints and optimizing for two objectives. Although our focus is on humanitarian logistics
applications, it is worth mentioning that CVRP extensions addressing both efficiency and equity
are also relevant in commercial logistics as exemplified by Toth and Vigo (2014). Vidal et al.
1The Gini index is a measure of inequality within a distribution. A Gini index of 0 represents perfect equality,
while a Gini index of 1 corresponds to maximal inequality.
4

(2020) highlighted the desirability of incorporating appropriate equity measures to capture ser-
vice equity in vehicle routing problems. Matl et al. (2017) reviewed and analyzed equity measures
in vehicle routing models, proposing the Gini index as a promising measure for capturing inequity
in VRPs.
To our knowledge, no prior research has tackled a bi-objective problem that integrates explicit
routing, delivery amount decisions, and equity considerations. More importantly, our proposed
problem and algorithm offer practical value, helping humanitarian operations managers allocate
scarce resources more effectively and equitably. By optimizing post-disaster resource distribution,
we aim to ensure equitable access to essential supplies and support community recovery. Our
study contributes to the VRP and humanitarian logistics literature as follows: 1) We incorporate
a social welfare function based on the Gini index to balance effectiveness and equity in relief
distribution. 2) We propose a bi-objective VRP-based MIP formulation, using the ϵ-constraint
method to address efficiency and equity trade-offs. 3) We derive mathematical properties of
optimal deliveries. Based on these properties, we introduce two novel valid inequalities to tighten
the LP relaxation of the model, significantly accelerating our column generation approach. 4) We
develop an efficient solution approach to address computational challenges of a Gini-index-based
objective, including a column generation method and a GRASP heuristic for the pricing problem.
5) We design a Branch-and-Price (B&P) algorithm, enhanced with a heuristic to generate an
initial set of columns leading to a feasible solution. 6) Our computational study uses datasets
from Istanbul’s Kartal district and Turkey’s Van province, offering insights into the trade-offs
between objectives and the price of fairness in real-world scenarios.
The rest of the article is organized as follows. Section 2 discusses related works. The formal
problem definition, a mathematical model, the social welfare objective function, as well as prop-
erties of the optimal solution are presented in Section 3. In Section 4, we introduce our exact
solution method. Section 5 is devoted to our computational experiments. Finally, we conclude
our work and discuss future research directions in Section 6.
2 Literature review
2.1 Relief aid distribution
In recent years, numerous articles focused on the challenges associated with last-mile disaster
relief, with regard to various aspects such as relief aid distribution (Lin et al. (2011), Penna et al.
(2018), Bruni et al. (2018), Sheu (2014)), medical/technical crew routing and team deployment
(Talarico et al. (2015), Duque et al. (2016), Chen and Miller-Hooks (2012)), road restoration
post-disaster networks (Duque et al. (2016), Akbari et al. (2021), Ajam et al. (2022)) or victim
evacuation from affected areas (Zhu et al. (2019), Molina et al. (2018)). A considerable portion of
5

thesepapersdevelopsmodelswithmultipleobjectivestoaccountforthediverseevaluationcriteria
usedinhumanitarianoperations. WorkssuchasLinetal.(2011), Changetal.(2014), Wangetal.
(2014), Huang et al. (2015), Molina et al. (2018), Ferrer et al. (2018), cf. also the survey Gutjahr
and Nolz (2016), exemplify this approach. For multi-objective vehicle routing in a more general
context, we refer to Jozefowiez et al. (2008); Zajac and Huber (2021). For comprehensive insights
intomathematicalmodelsforthehumanitariansupplychainandemergencylogisticsmanagement,
we recommend reviewing works such as Kundu et al. (2022), Habib et al. (2016), O¨zdamar and
Ertem (2015) or Anaya-Arenas et al. (2014).
An early paper by Balcik et al. (2008) addressed relief supply allocation and vehicle routing,
proposing a two-phase approach to minimize logistics and penalty costs for unmet or delayed de-
mands. Theiralgorithmfirstdeterminesdeliveryschedules,followedbyinventoryallocation. Nolz
et al. (2011) focused on post-disaster drinking water distribution, aiming to reduce operational
risk, water access travel time, and total vehicle travel time. Chang et al. (2014) implemented
a multi-objective genetic algorithm for relief distribution during Taiwan’s Chi-Chi earthquake.
Huang et al. (2015) studied aid distribution and allocation, emphasizing life-saving utility, fair-
ness, and delay costs. Moreno et al. (2018) optimized distribution center locations and fleet
sizing under uncertainty with a two-stage stochastic model to reduce logistics costs and human
suffering. Vehicle routing is a crucial aspect of last-mile delivery, and for articles focusing on the
vehicle routing problem in humanitarian operations, readers can refer to the review by Anuar
et al. (2021).
While many studies concentrate on the effective and efficient distribution of relief aid in post-
disaster settings, none of the mentioned studies address the equity of distributed aids. This work
stands out from previous efforts by considering both the efficiency and equity of distributions.
2.2 Equity in humanitarian logistics
The humanitarian logistics literature increasingly addresses equity (fairness) in post-disaster
logistics, particularly concerning emergency response times. Holgu´ın-Veras et al. (2013) intro-
duced deprivation cost to quantify human suffering in these contexts. However, Gutjahr and
Fischer (2018) highlighted that solely minimizing total deprivation costs, although initially ex-
pected to promote equitable solutions, was still insufficient to ensure equity. To address this, they
proposed a measure based on Gini’s mean absolute difference in deprivation costs, an aggregation
function (Kostreva et al. (2004)) that balances effectiveness and equity. Their case study on the
2015 Nepal earthquake demonstrated significant equity gains with minimal effectiveness losses.
Similarly, Alemetal.(2022)usedtheGinicoefficienttooptimizetheequity-effectivenesstrade-off
inlocation-allocationproblems, introducingvalidinequalitiesandaclustering-basedLorenzcurve
6

construction to streamline constraints and variables. Their model was tested on data from flood
and landslide disasters in Rio de Janeiro state, Brazil.
In recent years, the Gini index and Gini’s mean absolute difference have been utilized to in-
corporate fairness considerations in various problems such as relief aid distribution in disaster
response (Gutjahr and Fischer (2018), Park and Berenguer (2020)), humanitarian food distribu-
tion(EisenhandlerandTzur(2019a), EisenhandlerandTzur(2019b)), shelterlocationindisaster
preparedness (Mostajabdaveh et al. (2019), Gutjahr (2021)), and equitable vaccine distribution
to control an epidemic (Enayati and O¨zaltın (2020), Gutjahr (2023)). For a recent and compre-
hensive examination of equity measures in Operations Research studies, including Gini-related
measures, readers are referred to Chen and Hooker (2021).
Several papers investigated humanitarian logistics problems using other approaches for en-
suring equity, such as the maxmin function (Rawlsian approach). Campbell et al. (2008) were
among the first to apply equity concepts to disaster relief supply distribution, introducing an
equity-related objective defined as minimizing maximum arrival time to demand points. They
employed local search heuristics to obtain significantly different solutions compared to conven-
tional objectives. Some articles use models representing uncertainty, see, for example, Noyan
et al. (2015), Noyan and Kahvecio˘glu (2018), Sabouhi et al. (2018), Fianu and Davis (2018),
Cheng et al. (2021), and Li et al. (2024). Other works examine the relief item distribution prob-
leminamulti-periodsetting; seeYuetal.(2018), HuangandRafiei(2019), C¸ankayaetal.(2019),
and Ekici and O¨zener (2020). We refer the reader to the review by D¨onmez et al. (2022) for fair-
ness in humanitarian logistics operations. Our work differs from the studies mentioned above by
specifically addressing the problem of aid distribution, and by using a Gini-index-related metric.
In order to locate our paper within the existing literature, we can use the classification in
the recent survey by Vidal et al. (2020). Therein, regarding models with equity objectives, three
types of papers are distinguished: papers dealing with (i) workload balance, (ii) service equity,
or (iii) collaborative planning. Our current work addresses the second of these types, service
equity. In this category, Vidal et al. (2020) indicate only two publications, namely Balcik et al.
(2010) and Huang et al. (2012). The survey by Balcik et al. (2010) is close to our work as
it focuses on equity considerations in vehicle routing. The Gini index, the main metric concept
of the current paper, is already mentioned. Moreover, the authors already refer to supplies as
equity determinants, as opposed to arrival times or similar measures which prevail in the most
other articles on equitable routing. However, no publication dealing with equitable supply by a
Gini-based approach is referred to in the survey.
Huang et al. (2012) studied equitable aid distribution, but defined equity in terms of standard
7

deviation and of maximum pairwise difference between individual service levels, where the service
level is determined for each aid recipient from delivery speed and delivery amount. More recently,
Soghrati Ghasbeh et al. (2022) focused on maximizing equity and minimizing response time in
post-disaster relief aid distribution, where equity is addressed by minimizing a weighted sum of
unmet demand for non-emergency commodities. Both Huang et al. (2012) and Soghrati Ghasbeh
et al. (2022) use equity concepts that are different from our approach as they do not rely on the
Gini index.
Eisenhandler and Tzur (2019a) introduced the humanitarian pickup and distribution problem
for food donation logistics, addressing site selection, routing, and allocation under capacity and
working-hourconstraints. TheobjectivefunctioncombinestotaldeliveredunitswithaGini-based
equity measure. A heuristic method was tested on data from food banks in Israel and Houston,
Texas. Eisenhandler and Tzur (2019b) extended this work with a segment-based formulation and
anewheuristictohandlecomplexscenarios, including multi-vehiclecasesand timewindows. Our
relief distribution problem shares similarities with these studies but differs in its use of a more
general equity measure, its application context, structure, and solution method. Specifically, we
addressmulti-vehiclecaseswithabi-objectiveformulationforequityandtraveltime,assumingall
demand points require service. Importantly, we compute exact solutions, tackling the challenge
noted in Eisenhandler and Tzur (2019b), where the authors state that solving their model by an
approach using column generation and branch-and-price would be a complex task.
Avishanetal.(2023)addresstheproblemofroutingrelieflogisticsteamsafteramajordisaster.
Their model decides on the service time of teams at each location and considers the equity of the
service time received by affected sites. Equity is indirectly managed through a utility function,
where utility decreases each time unit when the service time exceeds a site’s critical need. The
study utilizes adjustable robust optimization to address the uncertainty in the travel times of
relief teams. To solve the problem efficiently, a heuristic approach is proposed. There are notable
differenceswithourmodel. Weaddressthefrequentcasewherereliefsuppliesfallshortofdemand.
Contrary to the approach based on service time, our study explicitly calculates the amount of
relief supplies delivered to each location. Additionally, we directly consider equity. Furthermore,
instead of relying on heuristics, we employ an efficient exact algorithm to solve the problem.
In summary, the literature on relief aid distribution that combines vehicle routing decisions
with decisions on deliveries while considering equity remains relatively limited. Here, we intro-
duce a novel bi-objective optimization model for determining a distribution plan that dictates
vehicle routes and delivery quantities to shelters. This model aims to minimize two objectives: (i)
total traveling time and (ii) inequity of relief supply distribution. Notably, none of the previously
8

mentioned studies have presented an exact solution method that efficiently addresses problems
of similar structure for real-world application sizes. Our problem focuses on the post-disaster re-
sponsestage,necessitatingswiftidentificationofsolutions. Webelievethatourdevelopedefficient
branch-and-price method for equitable relief item routing constitutes a significant contribution in
terms of both practical utility and methodological advancement. Table 1 surveys related publi-
| cations | in comparison |     | to our work. |     |     |     |     |     |     |
| ------- | ------------- | --- | ------------ | --- | --- | --- | --- | --- | --- |
Decision
|     |       |     | Multi-    |     | Equity  | Routing |     | on       |        |
| --- | ----- | --- | --------- | --- | ------- | ------- | --- | -------- | ------ |
|     | Study |     |           |     |         |         |     |          | Method |
|     |       |     | Objective |     | Measure | Aspects |     | Delivery |        |
Quantities
|     |     |     |     |     |     | VRP/TSP |     |     | Localsearch |
| --- | --- | --- | --- | --- | --- | ------- | --- | --- | ----------- |
MinMax
| Campbelletal. | (2008) |     | No  |     |             |                 | with | No  | withinsertion/ |
| ------------- | ------ | --- | --- | --- | ----------- | --------------- | ---- | --- | -------------- |
|               |        |     |     |     | ArrivalTime | vehiclecapacity |      |     | improvement    |
Min
Vehicle-to-route
| Huangetal. | (2012) |     | No  |     | Servicelevel |            |     | Yes | CPLEX/GRASP |
| ---------- | ------ | --- | --- | --- | ------------ | ---------- | --- | --- | ----------- |
|            |        |     |     |     | differences  | assignment |     |     |             |
Yes,
|     |     |     | Maxlifesavingutility, |     | Demand |     |     |     | Convexquadratic |
| --- | --- | --- | --------------------- | --- | ------ | --- | --- | --- | --------------- |
Huangetal. (2015) Mindelaycost, fillrate Networkflow Yes networkflow,
|     |     |     | Minvariance |     | variance |     |     |     | VIalgorithm |
| --- | --- | --- | ----------- | --- | -------- | --- | --- | --- | ----------- |
ofdemandfillrates
Yes,
Two-stage
|             |        |     | Mindeprivation |     | Deprivation | Vehicle-to-node |     |     | stochasticmodel, |
| ----------- | ------ | --- | -------------- | --- | ----------- | --------------- | --- | --- | ---------------- |
| Morenoetal. | (2018) |     | costs,         |     | costs       | assignment      |     | Yes |                  |
heuristics
Minlogisticscosts
|                |     |     | Yes,               |     |              | Singlevehicle   |     |     | Large        |
| -------------- | --- | --- | ------------------ | --- | ------------ | --------------- | --- | --- | ------------ |
| Eisenhandler   |     |     | Maxfoodallocation, |     | Gini-related | Pickupand       |     |     |              |
|                |     |     |                    |     |              |                 |     | Yes | neighborhood |
| andTzur(2019a) |     |     | Maxequityoffood    |     | measure      | delivery,       |     |     |              |
|                |     |     | distribution       |     |              | Vehiclecapacity |     |     | search       |
Yes,
Pickupand
| Eisenhandler   |     |     | Maxfood     |     | Gini-related | delivery,        |     |     |              |
| -------------- | --- | --- | ----------- | --- | ------------ | ---------------- | --- | --- | ------------ |
|                |     |     | allocation, |     |              |                  |     | Yes | Matheuristic |
| andTzur(2019b) |     |     |             |     | measure      | Vehiclecapacity, |     |     |              |
Maxequityof
|     |     |     | fooddistribution |     |          | Timewindows |     |     |         |
| --- | --- | --- | ---------------- | --- | -------- | ----------- | --- | --- | ------- |
|     |     |     | Yes,             |     | Weighted |             |     |     |         |
|     |     |     |                  |     |          | Location-   |     |     | ALNSand |
Ghasbehetal. (2022) Minunmetdemand, unmet routing Yes localsearch
|     |     |     | Minresponsetime |     | demand |     |     |     |     |
| --- | --- | --- | --------------- | --- | ------ | --- | --- | --- | --- |
Yes,
|     |     |     |     |     | Utilityof | Pickupand |     |     | Robust |
| --- | --- | --- | --- | --- | --------- | --------- | --- | --- | ------ |
Avishanetal. (2023) Minunmetdemand, service delivery, No optimization,
Minmaxservice
|     |     |     |     |     | time | Timewindows |     |     | Heuristic |
| --- | --- | --- | --- | --- | ---- | ----------- | --- | --- | --------- |
timedifference
Yes,
VRPwith
Mintotaltraveltime,
|     |      |     |             |     | Gini-related | vehiclecapacity |     |     | Branch-   |
| --- | ---- | --- | ----------- | --- | ------------ | --------------- | --- | --- | --------- |
|     | Ours |     | Mininequity |     | measure      |                 | and | Yes | and-Price |
ofreliefsupply
traveltimelimit
distribution
Table 1: Summary of objectives, equity measures, routing decisions, and methodologies in relief
|     |         |            | aid | distribution | studies      | considering | equity |     |     |
| --- | ------- | ---------- | --- | ------------ | ------------ | ----------- | ------ | --- | --- |
| 3   | Problem | definition |     | and          | mathematical |             | models |     |     |
For the response phase after a disaster, we investigate the problem of planning vehicle routes
betweenadepotandshelterlocationswhilesimultaneouslyassigningreliefsuppliestotheshelters.
A depot is a distribution center where relief items are pre-positioned in preparation for a disaster.
Shelters are assumed to receive supplies from a single depot, as it is conventional in practice for
9

a shelter to be assigned to a single distribution center.
The problem is defined on a directed graph G = (V,A). The node set V = {0,...,n,n+1}
contains the depot that is represented by both node 0 and node n+1, and n shelters. We denote
the set of all shelters as V = V \{0,n+1}. The set A is defined as {(i,j)|i,j ∈ V, i ̸= j, i ̸=
c
n+1, j ̸= 0}. To each edge (i,j), a travel time t is assigned, which is calculated as the time for
i,j
traversing the shortest path between i and j in the post-disaster road network. We assume that
the necessary information on the road network, such as information on time required for road
restoration and traffic condition, has already been collected during an initial assessment phase
and has been taken into account in the computation of the numbers t .2 Travel times are not
i,j
necessarily symmetric, so t needs not be equal to t .
i,j j,i
Note that by the assumption above, the given road network graph has been extended to an
(almost) complete graph G. While traversing edge (i,j) of G, i.e., while traveling from node i to
node j, a route may physically pass through other nodes that lie on the shortest path between i
and j. This does not imply that the shelters located at these intermediate nodes are visited. For
example, suppose the physical network consists of three nodes, a depot and two shelters indexed 1
and 2, that lie on one and the same straight road in the indicated order. Then a vehicle may start
at the depot, visit shelter 1, visit shelter 2, and return then to the depot while passing through
node 1 once again. In the graph G, where the depot is indexed as node 0 or node 3, this second
passage does not count as a visit to shelter 1, since in G, the backward trip only corresponds
to a traversal of edge (2,3), but neither of (2,1) nor of (1,3). We would also like to note that
the triangle inequality might not hold in the original road network, but it holds in the complete
graph G by definition of t , since if t would be larger than t +t , then the path defining
i,j i,j i,k k,j
t would not be a shortest path.
i,j
Each shelter i requires an amount of relief supply, d , which is calculated by an assessment of
i
the number of victims who need relief items at shelter location i. We are concerned with a single
commodity, or equivalently, a package combining several commodities with fixed proportions that
are composed according to the common needs of victims. We assume that only the prepositioned
reliefsupplyatthedepot,C,isavailablefordistributionamongvictims. Furthermore,weconsider
the(frequent)situationwheretheprepositionedsupplyC islessthanthetotaldemandofshelters:
C < d , which is the challenging case from the viewpoint of equity.
Pi∈Vc i
A fleet of m homogeneous vehicles, each with a capacity of Q, is based at the depot. Each
2Itisworthmentioningthatinpractice,thevaluesofthetraveltimesti,j canbetime-dependentintheaftermath
ofadisaster. Forexample,somedamagedroadsmayberepaired,whichreducesthevaluesoftij (see,e.g.,Moreno
et al. (2019), Moreno et al. (2020)). In the present work, we consider a small time horizon, such that changes of
traveltimesdonotplayarelevantrole,butfutureworkshouldaddressthesituationoflongertimehorizonswhere
the assumption of constant travel times has to be relaxed.
10

vehicle performs only one route that starts from the depot and visits some of the shelters on the
post-disaster network. The total duration of each route has to be less than Ψ. Each shelter is
allowed to be visited only once for the purpose of delivering goods; however, it can act as an
intermediate node on a route. We do not allow split delivery, i.e., the demand of a shelter is
| (partially | or completely) |     | covered |     | by at | most | one vehicle. |     |     |     |     |
| ---------- | -------------- | --- | ------- | --- | ----- | ---- | ------------ | --- | --- | --- | --- |
We address two objectives for the problem, time efficiency and unsatisfied demand. To rep-
resent time efficiency, we minimize the total relief response time, which is the sum of all vehicles’
traveling times. As for the second objective, we combine the average unsatisfied demand per vic-
timwithanequitymeasure: Gini’smeanabsolutedifferenceofunsatisfieddemandratiosbetween
individuals. A detailed explanation of this measure can be found in Section 3.2. Table 2 presents
the notation for the problem’s parameters. In the following sections, we introduce a compact
| formulation | of        | the problem. |            |          |        |          |                 |     |     |     |     |
| ----------- | --------- | ------------ | ---------- | -------- | ------ | -------- | --------------- | --- | --- | --- | --- |
|             |           |              |            |          |        | Table 2: | Parameters      |     |     |     |     |
|             | Parameter |              | Definition |          |        |          |                 |     |     |     |     |
|             | Q         |              | Vehicle    | capacity |        |          |                 |     |     |     |     |
|             | d         |              | Demand     | for      | relief | supplies | at shelter node | i   |     |     |     |
i
|     | D   |     | Total demand, |     | D = | d   |     |     |     |     |     |
| --- | --- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- |
Pi i
|     | t i,j |     | Time it      | takes | to travel    | between | nodes         | i and j |     |     |     |
| --- | ----- | --- | ------------ | ----- | ------------ | ------- | ------------- | ------- | --- | --- | --- |
|     | C     |     | Total amount |       | of available |         | relief supply |         |     |     |     |
Ψ Maximum delivery time (time when the last supply has to be delivered)
|     | m            |     | Number | of vehicles |     |     |     |     |     |     |     |
| --- | ------------ | --- | ------ | ----------- | --- | --- | --- | --- | --- | --- | --- |
| 3.1 | Mathematical |     | model  |             |     |     |     |     |     |     |     |
To formulate our problem, we first follow the vehicle flow formulation for the VRP with
maximum travel time duration. This formulation is easy to understand, implement, and adapt to
additional assumptions. We refer to this formulation as the VF model in this work. The decision
| variables | are as      | defined | in Table |     | 3.    |             |           |     |               |        |     |
| --------- | ----------- | ------- | -------- | --- | ----- | ----------- | --------- | --- | ------------- | ------ | --- |
|           |             |         |          |     | Table | 3: Decision | Variables |     |               |        |     |
| Notation  | Description |         |          |     |       |             |           |     | Variable type | Domain |     |
x i,j 1, if the vehicle directly travels from node i to node j binary ∀i,j ∈V
| v   | The | amount | of  | relief | supply | to node | i   |     | non-negative | ∀i∈V |     |
| --- | --- | ------ | --- | ------ | ------ | ------- | --- | --- | ------------ | ---- | --- |
| i   |     |        |     |        |        |         |     |     |              |      | c   |
u i The amount of delivered vehicle load when reaching node i non-negative ∀i∈V c
w The time that the vehicle visits node i, u0 =0 non-negative ∀i∈V
i
|     |     | objective |     | 1: minz |     | = X | t x     |     |     |     | (1) |
| --- | --- | --------- | --- | ------- | --- | --- | ------- | --- | --- | --- | --- |
|     |     |           |     |         | 1   |     | i,j i,j |     |     |     |     |
(i,j)∈A
|     |     | objective |     | 2: minz |     | = D·I(v) |     |     |     |     | (2) |
| --- | --- | --------- | --- | ------- | --- | -------- | --- | --- | --- | --- | --- |
2
11

| s.t. |     | x   | = 1, | ∀i ∈ V , |     |     | (3) |
| ---- | --- | --- | ---- | -------- | --- | --- | --- |
|      | X   | i,j |      | c        |     |     |     |
j∈V\{0}
|     |     |     | x = 1, | i ∈ V | ,   |     | (4) |
| --- | --- | --- | ------ | ----- | --- | --- | --- |
|     | X   |     | j,i    |       | c   |     |     |
j∈V\{n+1}
|     | X   | x   | ≤ m, |     |     |     | (5) |
| --- | --- | --- | ---- | --- | --- | --- | --- |
0,j
j∈V\{0}
|     | X   |     | x i,n+1 ≤ | m,  |     |     | (6) |
| --- | --- | --- | --------- | --- | --- | --- | --- |
i∈V\{n+1}
|     | v ≤ | d ,    | ∀i ∈ | V , |     |     | (7) |
| --- | --- | ------ | ---- | --- | --- | --- | --- |
|     | i   | i      |      | c   |     |     |     |
|     | Xv  | i ≤ C, |      |     |     |     | (8) |
i∈Vc
|     | w ≥   | w +t     | −(1−x  | )M,    | ∀i,j | ∈ V,  | (9)  |
| --- | ----- | -------- | ------ | ------ | ---- | ----- | ---- |
|     | j     | i        | i,j    | i,j    |      |       |      |
|     | w j ≤ | Ψ,       | ∀j ∈   | V c    |      |       | (10) |
|     | u ≥   | u +v     | −(1−x  | )M,    | ∀i,j | ∈ V , | (11) |
|     | j     | i        | i      | i,j    |      | c     |      |
|     | u ≤   | Q,       | ∀j ∈   | V      |      |       | (12) |
|     | j     |          |        | c      |      |       |      |
|     | x i,j | ∈ {0,1}, | ∀(i,j) | ∈ A,   |      |       |      |
|     | v ,u  | ,w ≥     | 0      | ∀i ∈ V |      |       | (13) |
|     | i     | i i      |        | c      |      |       |      |
The model starts with the two objective functions of our bi-objective problem, where ob-
jective 1 represents total traveling time, while objective 2 is the objective function expressing
inequity of demand coverage. The inequity measure I = I(v) will be defined and explained in
Section 3.2. Constraints (3) ensure that each shelter will be visited once. Constraints (4) impose
ensure that a vehicle leaves a shelter exactly once. Constraints (5) and (6) make sure that not
more than m vehicles are in use. Constraints (7) and (8) guarantee that the delivered amount to
a shelter does not exceed the shelter’s demand, and that the sum of the delivered amounts is less
or equal to the total available relief supply at the depot, respectively. Constraints (9) calculate
the visiting time of each shelter i, represented by variable u . Constraints (10) make sure that all
i
shelters are visited before time Ψ given that vehicles start at time 0. Constraints (11) calculate
the vehicle load at the time of visiting shelter i, and Constraints (12) guarantee that the vehicle
load does not exceed the vehicle capacity. Finally, Constraints (13) define the variables’ domains.
3.2 Representation of inequity
Unsatisfied demand in at least one shelter is an inevitable consequence of the situation con-
sidered in this paper, that of insufficient overall supply. A straightforward approach (called
“utilitarian” in the literature) would simply minimize the total amount of unsatisfied demand.
However, it is well-known that this approach often leads to very unbalanced distributions of the
12

relief commodities, privileging parts of the population and grossly discriminating against other
parts. Thus, in a situation of scarce resources, balancing the amount of relief supply delivered
to shelter locations in a fair way plays a crucial role for achieving an allocation of supply that is
ethically tenable and well-accepted by the population. Therefore, we do not restrict our second,
coverage-related objective function to an evaluation of total coverage, but complement it by a
second term: an equity measure expressing the degree to which the unsatisfied demand in the
different shelters is fairly distributed. The well-known Gini index seems to be the most popular
equity measure in the economic literature, so we have decided to build on this index.
In this way, we get two components for our second objective function: (i) an effectiveness
term, representing the total (or, equivalently, average) unsatisfied demand and (ii) an inequity
term, quantified by means of the Gini index concept, which judges the extent of inequity of the
unsatisfied demand values across the population. The two terms are aggregated in the form of a
weighted sum. This produces a social welfare function belonging to a class called inequity-averse
aggregation functions (IAAFs) in Karsu and Morton (2015). For previous applications of the
same measure, see Gutjahr and Fischer (2018), Mostajabdaveh et al. (2019) or Gutjahr (2023).
Concerning a motivation of the way how our IAAF is constructed, we restrict us here to the
remark that a weighted sum is obviously the most natural approach to combine the two basic
terms. This approach has a long tradition in the literature: readers interested in an axiomatic
justification of the chosen IAAF are referred to Porath and Gilboa (1994) and Argyris et al.
(2022). Moreover, the weighted sum formula can also be derived from game-theoretic models, as
shown in Schmidt and Wichardt (2019).
In a minimization problem concerning N individual persons, indexed ν = 1,...,N, let c(ν)
represent the cost or any alternative form of disutility encountered by individual ν. In this
study, c(ν) quantifies the unsatisfied demand (detailed further below). We define our IAAF as
I = µ+λ·∆, where µ denotes the average cost, calculated as µ = 1 N c(ν), and ∆ represents
N Pν=1
N N
Gini’s mean absolute difference, defined as ∆ = 1 |c(ν)−c(ℓ)|, to measure the dispersion
N2 P P
ν=1ℓ=1
of individual costs. It is well-known that ∆ = 2µG, where G denotes the Gini index. To use Gini’s
mean absolute difference ∆ instead of the Gini index G as the second term has the advantages
that ∆ can be linearized, and that ∆ is expressed in the same units as µ, such that the weight
factor λ is a dimension-less constant.
For 0 ≤ λ ≤ 1/2, the measure I is guaranteed to be monotonous in the individual costs c(ν)
(this is Axiom 4 in Porath and Gilboa (1994)), which excludes implausible solutions where the
value of I could be improved by increasing the costs of one or several individuals while keeping
the costs of the other individuals unchanged. In our computational results, we choose λ = 1/2.
13

In our study, we assume that the demand of each beneficiary is one unit, that is, d represents
i
the number of beneficiaries at shelter i. We define the unsatisfied demand of an individual ν at
shelter i as c(ν) = 1−v /d , assuming equal distribution within each shelter. In particular, c(ν) is
i i
identical for all individuals ν at shelter i and can therefore be written as c (i ∈ V ). Note that
i c
this term is always non-negative since the delivery amount v to shelter i is less or equal to the
i
demand d . Moreover, the total demand D = d is identical to the number N of beneficiaries.
i Pi i
The quantities µ and ∆ can be immediately calculated as follows.
1 1 1 1
µ = Xd
i
c
i
= Xd
i
·(1−v
i
/d
i
) = X(d
i
−v
i
) = 1− Xv
i
, (14)
D D D D
i∈Vc i∈Vc i∈Vc i∈Vc
1 1 1
∆ = X X d i d j |c i −c j | = X X d i d j |v j /d j −v i /d i | = X X |d i v j −d j v i |. (15)
D2 D2 D2
i∈Vcj∈Vc i∈Vcj∈Vc i∈Vcj∈Vc
Please note that our inequity measure does not refer to inequity in demand satisfaction ratios
between shelters, but between individuals.3 We multiply I by the constant D and adopt the
resulting expression as the inequity objective function in our problem.
λ
D·I = X(d i −v i )+ X X |d i v j −d j v i |. (16)
D
i∈Vc i∈Vcj∈Vc
Tolinearizethenon-lineartermintheobjectivefunction, weintroduce2·|V |2 newcontinuous
c
variablesalongsidetwosetsofcorrespondingconstraints. Specifically,wedefineauxiliaryvariables
τ+ and τ−, where τ+ = max{0,(d v −d v )} and τ− = max{0,−(d v −d v )} for every pair of
i,j i,j i,j i j j i i,j i j j i
i,j ∈ V . These variables allow us to express the objective function (16) as follows:
c
λ
X(d i −v i )+ D X X(τ i + ,j +τ i − ,j ),
i∈Vc i∈Vcj∈Vc
where
τ+ −τ− = d v −d v , ∀i,j ∈ V , (17)
i,j i,j i j j i c
τ+,τ− ≥ 0, ∀i,j ∈ V . (18)
i,j i,j c
Notethatinviewofconstraint(17)andthefactthatbothτ+ andτ− havepositivecoefficients
i,j i,j
in our minimization objective, at most one of these variables will assume a positive value in the
optimal solution.
3This is not the same: Imagine the situation where there are three shelters with 10, 100 and 1000 individuals,
respectively. Consider variant A where shelters 2 and 3 have a demand satisfaction ratio of vi/di = 0.5 while
shelter 1 has only a ratio of v /d = 0.4, and compare it to variant B where shelters 1 and 2 have a demand
1 1
satisfaction ratio of 0.5 while shelter 3 has only 0.4. Then the inequity between the three demand satisfaction
ratios of the shelters is the same in both variants, but one would probably prefer variant A where the number of
individuals getting a share deviating from 50 % is much smaller than in variant B. Our formula (15) is able to
represent this preference since it weighs the absolute difference between the shelter-related ratios vi/di and vj/dj
by didj, the number of pairs of individuals affected by the difference.
14

| 3.3 Characteristics |     | of  | the | optimal | solution |     |     |     |     |     |
| ------------------- | --- | --- | --- | ------- | -------- | --- | --- | --- | --- | --- |
A feasible solution X to our problem consists of two components: (i) a set of m vehicle routes
K thatmeetthemaximumroutelengthconstraint,and(ii)aspecificationofdeliveryquantitiesv
i
to the shelter locations that meet the vehicle capacity constraint and the limitation imposed by
the amount of prepositioned relief items. Our first objective function (total traveling time) is
already determined by the first component, while the second objective function (the IAAF of
the uncovered demand) is exclusively determined by the second component. In this section, we
assume the vehicle routes in solution X are fixed, resulting in a constant total travel time. Our
focus is on optimizing delivery quantities v according to the second objective function (16). The
i
set of all nodes that are visited by route k will be denoted by V (k ∈ K). Then we have the
k
problem
λ
|     |     | min | D·I | = X(d | i −v | i )+ | X X | |d i v j | −d j v i | | (19) |
| --- | --- | --- | --- | ----- | ---- | ---- | --- | -------- | ---------- | ---- |
D
|     |     |     |     | i∈Vc |      | i∈Vcj∈Vc |     |     |     |      |
| --- | --- | --- | --- | ---- | ---- | -------- | --- | --- | --- | ---- |
|     |     |     | Xv  | ≤ Q  | ∀k ∈ | K        |     |     |     | (20) |
i
i∈Vk
|     |     |     | Xv  | i ≤ C |     |     |     |     |     | (21) |
| --- | --- | --- | --- | ----- | --- | --- | --- | --- | --- | ---- |
i∈Vc
|     |     |     | 0 ≤ v | ≤ d | ∀i ∈ | V   |     |     |     | (22) |
| --- | --- | --- | ----- | --- | ---- | --- | --- | --- | --- | ---- |
|     |     |     |       | i i |      | c   |     |     |     |      |
For each route k ∈ K, set D k = Pi∈Vk d i and introduce variables ξ k = Pi∈Vk v i .
The proofs of the following results can be found in the Online Supplement.
Lemma 1. There is an optimal solution v = (v ) of (19) – (22) for which within each set V , the
|     |     |     |     |     |     | i   |     |     |     | k   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
di
v i are distributed demand-proportional, i.e. as v i = ξ k · (i ∈ V k , k ∈ K).
Dk
By Lemma 1, when looking for optimal solutions, we can restrict ourselves to solutions in
di
which deliveries v i within each V k are given by v i = ξ k · (i ∈ V k , k ∈ K). Insertion into
Dk
(19) – (22) yields the following optimization problem in the non-negative variables ξ :
k
λ
|     | min | ψ(ξ) | = DI | = D−Xξ      |     | +     | X|D    | ξ   | −D ξ |. | (23) |
| --- | --- | ---- | ---- | ----------- | --- | ----- | ------ | --- | ------- | ---- |
|     |     |      |      |             |     | k     | X      | ℓ   | k k ℓ   |      |
|     | ξ   |      |      |             |     | D     |        |     |         |      |
|     |     |      |      |             | k   |       | k∈Kℓ∈K |     |         |      |
|     |     | s.t. | 0 ≤  | ξ ≤ min(Q,D |     | ) ∀k, | Xξ     | ≤   | C.      | (24) |
|     |     |      |      | k           |     | k     |        | k   |         |      |
k∈K
The following two propositions will allow a solution of (23) – (24) by simple arithmetic calcu-
lations:
Dk Q
Proposition 1. If ≤ for all k ∈ K, then the optimal solution of (23) – (24) is given by
D C
C
|     |     |     |     | ξ k = | ·D  | k (k ∈ | K), |     |     | (25) |
| --- | --- | --- | --- | ----- | --- | ------ | --- | --- | --- | ---- |
D
| which constitutes | perfect | equity. |     |     |     |     |     |     |     |     |
| ----------------- | ------- | ------- | --- | --- | --- | --- | --- | --- | --- | --- |
15

|     |     |     | Dk  | Q   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
Proposition 2. If > for some k ∈ K, then in an optimal solution ξ = (ξ ,...,ξ ) of
|      |         |          | D      | C      |     |     | 1 m |
| ---- | ------- | -------- | ------ | ------ | --- | --- | --- |
| (23) | – (24), | it holds | that ξ | k = Q. |     |     |     |
Note that taken together, Propositions 1 and 2 cover all possible cases. Therefore, we can
apply them alternatively in a step-by-step manner, starting with a feasible solution for fixed x
i,j
variables, going through the sets V k , and computing the optimal values for the v i variables. This
| is detailed |        | in the Algorithm  |          | 1 presented | in the following. |           |     |
| ----------- | ------ | ----------------- | -------- | ----------- | ----------------- | --------- | --- |
| Algorithm   |        | 1 Optimal         | delivery | quantities’ | calculation       | procedure |     |
| Input:      |        | Feasible solution | X        |             |                   |           |     |
| Output:     |        | The optimal       | v given  | the fixed   | x                 |           |     |
|             |        |                   | i        |             | i,j               |           |     |
| Set         | K¯ =K, | Kfixed            | =∅       |             |                   |           |     |
K¯
| while |        | ̸=∅ do  |     |     |       |     |     |
| ----- | ------ | ------- | --- | --- | ----- | --- | --- |
|       | Kvio   | =∅      |     |     |       |     |     |
|       | Set D′ | = D     |     |     |       |     |     |
|       |        | Pk∈K ¯  | k   |     |       |     |     |
|       | C′     |         |     |     | D′}   |     |     |
|       | Set    | =min{C− |     |     | v i , |     |     |
Pk∈KfixedPi∈Vk
|     | for k | ∈K¯ do    |      |     |     |     |     |
| --- | ----- | --------- | ---- | --- | --- | --- | --- |
|     |       | /D′ >Q/C′ |      |     |     |     |     |
|     | if    | D         | then |     |     |     |     |
k
Kvio =Kvio∪{k}
|     | end     | if         |          |       |     |     |     |
| --- | ------- | ---------- | -------- | ----- | --- | --- | --- |
|     | end     | for        |          |       |     |     |     |
|     | if Kvio | ==∅ then   |          |       |     |     |     |
|     |         | =(C′/D′)·d |          | ∈K¯   |     |     |     |
|     | v i     |            | i , ∀i∈V | k ,∀k |     |     |     |
|     | K¯      | =∅         |          |       |     |     |     |
else
|     | v      | =(Q/D )·d    | , ∀i∈V | ,∀k ∈Kvio |     |     |     |
| --- | ------ | ------------ | ------ | --------- | --- | --- | --- |
|     | i      | k            | i      | k         |     |     |     |
|     | K¯     | =K¯ \Kvio    |        |           |     |     |     |
|     | Kfixed | =Kfixed∪Kvio |        |           |     |     |     |
|     | end    | if           |        |           |     |     |     |
end while
The algorithm determines the set Kvio of that k ∈ K to which Prop. 2 is applicable, and
sets the total delivery to the corresponding sets of nodes equal to Q. If there should not be such
a k, then Prop. 1 can be applied; otherwise, the instance can be reduced by removing the sets
corresponding to the k ∈ Kvio, reducing D and C correspondingly, and repeating the search.
Corollary 1. For a given vehicle route k, in the optimal solution of (23) – (24), only one of the
two equations ξ = Q or CD ≤ ξ ≤ D is valid for the total delivery amount ξ .
|     |     | k   | D   | k k | k   |     | k   |
| --- | --- | --- | --- | --- | --- | --- | --- |
We enhance the solution method by leveraging the above results. Corollary 1 is utilized to
generate valid inequalities to enhance the lower bound provided by the Dantzing-Wolfe decom-
position. Algorithm 1 calculates the optimal supply distribution in our heuristics approaches.
With the result of Lemma 1, we enforce demand-proportional deliveries in the set partitioning
formulation of the problem, leading to a reduction in the number of columns.
16

4 Exact solution method
The model presented in Section 3.1 can be solved using a MIP solver. However, the computa-
tiontimesforthisapproachareprohibitiveformediumandlargeinstancescommonlyencountered
in practice. To address this, we introduce a Branch-and-Price (B&P) solution method. Our so-
lution approach incorporates several problem-specific components and improvements to tackle
the unique challenges of equitable relief supply distribution. First, in Section 4.2, we introduce
route-deliveries as columns within the column generation framework, enabling the simultaneous
optimization of vehicle routes and delivery quantities. Unlike most VRP literature, our pricing
problem cannot be reduced to a resource-constrained shortest path problem due to the specific
characteristics of our model, including the linearization constraints of the Gini absolute difference
objective, the total travel time constraint imposed by the ϵ-constraint method, and the delivery
quantity decisions. To overcome this, in Section 4.3.1, we develop a novel MIP model for the
pricing problem and design a customized GRASP algorithm (detailed in the Online Supplement)
for efficient optimization.
Additionally,inSection4.3.1,weproposetwovalidinequalitiestoacceleratethesolutionofthe
pricing problem, derived from optimal solution properties presented in two propositions discussed
inSection3.3. Finally, inSection4.3.2, wedevelopaninitialcolumngenerationheuristicbasedon
a Tabu Search algorithm, tailored to respect branching decisions at each node of the branch-and-
boundtree. Thisheuristicleveragesouroptimaldeliveryquantityallocationalgorithm(Algorithm
1)togeneratehigh-qualitysolutionswithinreasonablecomputationaltime,ensuringtheexclusion
or inclusion of specific edges as required.
4.1 Multi-objective approach
To determine the set of Pareto-optimal solutions, we use the ϵ-constraint method, which
transforms the bi-objective problem into a series of single-objective problems by introducing
an additional constraint. Specifically, we adopt the augmented ϵ-constraint method proposed
by Mavrotas and Florios (2013), which enhances the main objective function by subtracting the
normalizedslackvariableoftheaddedconstraint. Theaugmentedϵ-constraintmethodtransforms
the problem to
s
min{f (x)−γ · : f (x)+s = ϵ, x ∈ X} (26)
1 2
θ
where γ is a small machine precision constant, θ = fmax−fmin is the range of f (x) values, and
2 2 2
s ≥ 0 is a nonnegative slack.
To adopt this approach, we choose our inequity measure as the main objective function and
use the total traveling time objective for the ϵ-constraint, i.e., we interchange the two objective
17

functions in Subsection 3.1, such that now f = z and f = z . The reason for the interchange
|     |     |     |     |     | 1 2 | 2   | 1   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
is that it is computationally easier to handle the more complicated fairness-related objective
function under formally simple constraints than, vice versa, a formally simple objective function
under more complicated constraints. Note that this has only computational relevance and does
not have any impact on the mutual rank of the two objective functions.
The optimal (i.e., minimal) value of the problem considering only the total travelling time
objective yields fmin. To save runtime, we combine the augmented ϵ-constraint method with the
2
adaptive ϵ-constraint approach: We start with the computation of the minimal solution x∗ of the
1
|     |     |     |     |     | fmax |     |     | (x∗). |     |     |
| --- | --- | --- | --- | --- | ---- | --- | --- | ----- | --- | --- |
problem with f as the objective function and set and ϵ equal to f To find the Pareto
| 1   |     |     |     |     | 2   |      |       | 2 1 |     |     |
| --- | --- | --- | --- | --- | --- | ---- | ----- | --- | --- | --- |
|     |     |     |     |     |     | fmax | fmin. |     |     |     |
front, we then iteratively decrease the value of ϵ from to At each iteration, we solve
|     |     |     |     |     |     | 2   | 2   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
the model (26) with a fixed bound ϵ to obtain the optimal solution xˆ , and set then ϵ equal to
1
f (xˆ )−δ, where δ is a small step size, ensuring in this way that the previous solution is excluded.
2 1
In the remainder of this section, we focus on solving a single instance of the problem with a
fixed ϵ. In Section 5.4, we vary ϵ to determine a set of Pareto-optimal solutions and approximate
the Pareto front.
| 4.2 Route-delivery |     | based | formulation |     |     |     |     |     |     |     |
| ------------------ | --- | ----- | ----------- | --- | --- | --- | --- | --- | --- | --- |
A route-delivery is defined as a sequence of nodes visited by a vehicle, respecting the route
length constraint, together with delivery quantities to the visited nodes that do not exceed the
demands and respect the vehicle capacity. Let R be the set of all feasible route-deliveries starting
from the depot. For a given route-delivery r ∈ R, the binary indicator variable y is set to 1 if
r
qr∀i
route-delivery r belongs to the overall solution, ∈ V c denotes the delivery amount to node i
i
by route-delivery r, and indicator parameter a is set to 1 if node i is visited by route-delivery r.
ir
Notethatifa = 0thenqr willbezero. Thetotallengthofthevehiclerouteintheroute-delivery
| ir  |     | i   |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
tr.
r is denoted by We define N r to be the set of nodes that are visited in a route-delivery r.
Using these definitions, we can present an RDB formulation of the problem.
try
|      |      |     |          | λ        |     |            | ϵ−   |       | r   |      |
| ---- | ---- | --- | -------- | -------- | --- | ---------- | ---- | ----- | --- | ---- |
| min  | X(d  | −Xq | ry       | )+       | X(τ | + +τ − )−γ |      | Pr ∈R |     | (27) |
|      |      | i   | i        | r        | X   | i j i j    |      |       |     |      |
|      |      |     |          | D        |     |            |      | θ     |     |      |
|      | i∈Vc |     | r∈R      | i∈Vcj∈Vc |     |            |      |       |     |      |
|      | +    | −   |          | ry       |     | ry         |      |       |     |      |
| s.t. | τ    | −τ  | = (d ·Xq | )−(d     | ·Xq | )          | ∀i,j | ∈ V   |     | (28) |
|      | i j  | i j | i        | j r      | j   | i r        |      | c     |     |      |
|      |      |     | r∈R      |          | r∈R |            |      |       |     |      |
|      | Xtry |     | ≤ ϵ      |          |     |            |      |       |     | (29) |
r
r∈R
|     | Xa  | ir y | r = 1, | ∀i ∈ V c , |     |     |     |     |     | (30) |
| --- | --- | ---- | ------ | ---------- | --- | --- | --- | --- | --- | ---- |
r∈R
|     | Xy  | ≤   | m   |     |     |     |     |     |     | (31) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- |
r
r∈R
18

|     |     | q   | ry ≤ C |     |     |     | (32) |
| --- | --- | --- | ------ | --- | --- | --- | ---- |
|     |     | X X | i r    |     |     |     |      |
r∈Ri∈Nr
τ+, τ−
|     |     | ≥   | 0, ∀i,j ∈ V | c   |     |     | (33) |
| --- | --- | --- | ----------- | --- | --- | --- | ---- |
ij ij
|     |     | y ∈ {0,1}, | ∀r ∈ R |     |     |     | (34) |
| --- | --- | ---------- | ------ | --- | --- | --- | ---- |
r
Theobjectivefunction(27)iscomposedoftwoparts: thefirstpartistheequitymeasureofthe
delivery amount, and the second part is derived from the total traveling time objective, our other
objective, which is incorporated here to define the slack variable s of the augmented ϵ-constraint
method (Mavrotas and Florios, 2013). Constraints (28) are designed to linearize the absolute
value term in the objective function. The total traveling time is restricted by ϵ in constraint (29).
Each node should be visited only once, which is ensured by Equation (30). Constraints (31) and
(32) limit the number of vehicles and the relief item supply, respectively.
| 4.3 Column | generation |     |     |     |     |     |     |
| ---------- | ---------- | --- | --- | --- | --- | --- | --- |
To solve the linear relaxation of the previous formulation, we use Column Generation (CG),
an iterative method that starts with a subset of route-deliveries and dynamically adds new route-
deliveries until optimality. Each CG iteration solves the Restricted Master Problem (RMP) for a
limited set of route-deliveries R¯, corresponding to the linear relaxation of the RDB formulation
(27)–(34) with R replaced by R¯ ⊂ R. CG identifies new route-deliveries from R\R¯ by solving a
R¯
pricing problem, adding deliveries with negative reduced cost to and re-optimizing the RMP.
Thisprocessrepeatsuntilnonegativereduced-costdeliveriesremain, withthefinalRMPsolution
| providing | a lower bound      | for the | model (27)–(34). |     |     |     |     |
| --------- | ------------------ | ------- | ---------------- | --- | --- | --- | --- |
| 4.3.1     | Pricing subproblem |         |                  |     |     |     |     |
The pricing problem identifies a single vehicle route starting from the depot, visiting some
nodes, and delivering certain amounts of the relief item to each visited node while adhering to
maximum route length and vehicle capacity constraints. Its objective minimizes the reduced cost
of the variables y . The full mathematical model is provided in the Online Supplement.
r
By Lemma 1, the optimal solution of the original problem has demand-proportional deliveries
for each route. Enforcing this property in the pricing problem does not compromise the complete-
ness of the CG approach, while significantly reducing the number of columns and improving CG
convergence. To enforce demand-proportionality, we add the following valid inequality:
|     |     | q d ≤ | q d +d d (1−a | ),  | ∀i ∈ V ,j ∈ V | ,i ̸= j | (35) |
| --- | --- | ----- | ------------- | --- | ------------- | ------- | ---- |
|     |     | i j   | j i i j       | j   | c             | c       |      |
where a i indicates whether node i is visited, and q i is the delivery amount to node i.
Based on Corollary 1, we can also add valid inequalities to constrain total deliveries:
|     |     |     | (C/D)Xd | a ≤ Xq | +Cz |     | (36) |
| --- | --- | --- | ------- | ------ | --- | --- | ---- |
|     |     |     |         | i i    | i   |     |      |
|     |     |     | i∈Vc    | i∈Vc   |     |     |      |
19

(C/D)Xd
i
a
i
≤ Q+Cz (37)
i∈Vc
Xq
i
≥ Qz (38)
i∈Vc
where z is a binary variable.
WesolvethepricingproblemusingGurobi9.5, whichefficientlyhandleslargeinstanceswithin
reasonable time limits. However, since the pricing problem is the most time-intensive part of
B&P algorithms (Pecin et al., 2017; Costa et al., 2019), we accelerate the process using a GRASP
heuristic. GRASP constructs initial solutions using a greedy randomized approach and refines
them with a local search (Resende and Ribeiro, 2010). Details of the GRASP heuristic are
provided in the Online Supplement.
In each CG iteration, we first run GRASP to generate route-deliveries with negative reduced
costs. If GRASP fails, we solve the pricing problem using Gurobi. To accelerate the CG process
while managing the size of the column set, we add a maximum of 10 columns using GRASP and
2 columns when employing Gurobi. We utilize Gurobi’s ’PoolSolutions’ parameter to obtain two
solutions with negative reduced costs. We only terminate the CG when the optimal solution of
the pricing model solved by Gurobi is non-negative.
4.3.2 Generating initial columns
To enhance the efficiency of our algorithm, we populate set R¯ with feasible and high-quality
initial columns, as this significantly improves the performance of CG (Feillet, 2010). To achieve
this, we first construct initial routes using a parallel Clarke and Wright savings heuristic (CW)
and then refine these routes with a Tabu Search (TS) algorithm.
In our Tabu Search, we use a Relocate move, which removes a node from one route and inserts
it into the best possible position in another route. To restrict the number of possible moves and
to accelerate the TS, we employ heuristic pruning (Toth and Vigo (2003)). Initially, for each
node, we define the set of nnear nearest neighbors and only insert a node before or after one
of its neighbors. In every iteration, we randomly select a subset of η nodes, using a uniform
probability distribution, and evaluate all candidate moves. A move with the best fitness value
will be accepted if it is not prohibited. We also use the Aspiration Criterion (Glover (1990)),
meaning that we do accept a prohibited move if it improves the best solution found so far.
The accepted move is then considered prohibited and will be kept in the tabu list for a certain
number of iterations, randomly selected between ω and ω . The algorithm continues until
min max
the number of consecutive iterations without improvement exceeds itNO. To evaluate the fitness
of a new solution, we first decide on the delivery quantities to each node using Algorithm 1. Next,
we calculate the first two terms of the objective (27) and add penalty costs for the violation of
20

constraints on maximum route length and the number of available vehicles to obtain the fitness
value.
Algorithm2, whichusesAlgorithm1asasubprocedure, presentsthestepsofourTSheuristic.
In the description of Algorithm 2, we denote the best solution (e.g., a solution with the smallest
|     |     | sBS, |     |     | sBFS. | sIN |
| --- | --- | ---- | --- | --- | ----- | --- |
fitness value) found so far by and the best feasible solution by We define as the
incumbentsolutionandSCA
asthesetofcandidatesolutionsforthenextincumbentsolution; this
set consists of neighbor solutions of sIN generated by the Relocate move. A move (i,k) is defined
by the node i that is relocated from its current route to the best position in the destination route
k. Please refer to the Online Supplement for detailed information on our Tabu Search algorithm.
| 4.4 Branch | and Price |     |     |     |     |     |
| ---------- | --------- | --- | --- | --- | --- | --- |
We propose a branch-and-price (B&P) algorithm, which is essentially a branch-and-bound
algorithm where the lower bound computation in the nodes is performed by solving linear relax-
ations of the RDB formulation using CG. If CG provides a fractional solution, a branching step
is carried out by dividing the feasible set of integer solutions in a way where the two resulting
subsets exclude the fractional solution. Each of these new problems will be solved by CG. The
algorithm continues to branch on nodes with fractional solutions until the lower bound and the
upperboundcoincide. Inthreecaseswedonotexploreanodefurther: (i)ifthesolutionproduced
by CG is integer, which provides an upper bound on the problem,(ii) if the problem assigned to
the considered node is infeasible, (iii) if the lower bound provided by CG is larger or equal to
the currently best found upper bound. Figure 2 illustrate the general framework of our B&P
algorithm.
| Use model |     |     |     |     |     | Yes |
| --------- | --- | --- | --- | --- | --- | --- |
Feasible
(27)-(34) as
| the intial | Is there any  | Select next | Initial Column generation | solution |           |               |
| ---------- | ------------- | ----------- | ------------------------- | -------- | --------- | ------------- |
|            |               | Yes         |                           |          | Update UB | Can we prune  |
| problem at | active node?  | active node | - Tabu Search             |          |           | the node?     |
the root
| node  |     |     | Initial  |                              |     |     |
| ----- | --- | --- | -------- | ---------------------------- | --- | --- |
|       |     |     | columns  | If all nodes at a tree level |     | No  |
|       | No  |     |          | are explored, update LB      |     |     |
 )GC( noitareneG nmuloC
Updated
|     | Stop:              |               |                | Add new columns |         |        |
| --- | ------------------ | ------------- | -------------- | --------------- | ------- | ------ |
|     |                    | reduced costs | Master Problem |                 |         | Branch |
|     | Incumbent solution |               |                | Yes             |         |        |
|     | is optimal         |               |                |                 | Stop CG |        |
Pricing Problem
Found
|     |     | GRASP | MIP/ | Route-deliveries  | No  |     |
| --- | --- | ----- | ---- | ----------------- | --- | --- |
Gurobi
with NRC?
Figure 2: A flowchart representing the main components of our branch-and-price algorithm and
their interactions.
Given that the common branching on arc variables in arc-based formulations, like our VF
model, does not efficiently yieldintegersolutions quickly (Dayarianet al., 2015), weopt to branch
21

on edges instead, as recommended by Desaulniers et al. (2015). One of the advantages of this
branching scheme is that it does not require changing the RMP and can be imposed only by
| updating | the pricing problem | and the | column set. |     |     |     |
| -------- | ------------------- | ------- | ----------- | --- | --- | --- |
We calculate the values x in an optimal solution of the RMP by x = y br where br
|     |     | i,j |     |     | i,j Pr | r i,j i,j |
| --- | --- | --- | --- | --- | ------ | --------- |
is the binary parameter indicating whether route-delivery r uses arc (i,j) or not. To accelerate
the branching variable selection, we use a simple heuristic rule by branching on the variable that
has the closest value to 0.5. Our computational results show the effectiveness of this approach.
Branching creates two new nodes; one with the implicit constraints x = 0 and x = 0,
|     |     |     |     |     | i,j | j,i |
| --- | --- | --- | --- | --- | --- | --- |
which we call the left node, and one with implicit constraint x i,j = 1 or x j,i = 1, which we refer
to as the right node. In the left successor node, we remove the columns whose routes traverse arc
(i,j) or (j,i) from R¯. Both (i,j) and (j,i) are removed from the graph G and the subproblem is
Intherightsuccessornode,weeliminateallroute-deliveriesfromR¯
| updatedaccordingly. |     |     |     |     |     | thatvisit |
| ------------------- | --- | --- | --- | --- | --- | --------- |
node i (node j) but do not directly go to the node j (node i), respectively. To avoid generating
routes that do not visit i and j consecutively during CG, we add the following constraints to the
subproblem. Let us define E¯ as the set of edges that should be visited.
|     |     | x = a   | , ∀i,j ∈ E¯, | i = 0,          |     | (39) |
| --- | --- | ------- | ------------ | --------------- | --- | ---- |
|     |     | i,j j   |              |                 |     |      |
|     |     | x +x    | = a , ∀i,j   | ∈ E¯, i,j ̸= 0, |     | (40) |
|     |     | i,j j,i | i            |                 |     |      |
E¯,
|     |     | a i = a j | ∀i,j ∈ | i,j ̸= 0. |     | (41) |
| --- | --- | --------- | ------ | --------- | --- | ---- |
To ensure at least one feasible solution for RMP, we run the TS to find some feasible solutions
prior to solving RMP at each node of the B&P tree. We regard a node in B&P tree as infeasible
if its corresponding graph becomes disconnected as a result of the omission of edges, or if the
subproblem cannot find a feasible route-delivery. Infeasibility also arises when edges in E¯ form a
cycle that does not contain the depot. To update the upper bound more frequently, we solve the
route-delivery based formulation (27)-(34) at every χ nodes of the search tree with the current set
of columns using Gurobi. Here, χ is defined as a parameter of our B&P approach which controls
| the frequency   | of which | we solve the route-delivery |     | based model. |     |     |
| --------------- | -------- | --------------------------- | --- | ------------ | --- | --- |
| 5 Computational |          | results                     |     |              |     |     |
We perform a computational evaluation of the proposed exact solution method using two data
sets from the literature. The first data set, adopted from Noyan et al. (2015), is related to the
2011Vanprovinceearthquake, encompassing60instances. Theseconddataset, drawnfromKılcı
etal.(2015)andMostajabdavehetal.(2019), isbasedonrealdatafromIstanbul’sKartaldistrict
| and comprises | 40 instances. | Both datasets | are available | at GitHub4. |     |     |
| ------------- | ------------- | ------------- | ------------- | ----------- | --- | --- |
4https://github.com/mahdims/ReliefAid_Distribution
22

Computational experiments were performed on a workstation equipped with an i7-9700k Intel
processor and 16 GB RAM, running the Ubuntu 20.04.4 operating system. All mathematical
models, including the pricing problem and the VF model, are solved using the Gurobi 9.5 solver.
In practical scenarios, our approach addresses problems that arise in the immediate aftermath of
a disaster, when time is of the essence. As such, computational solution methods must provide
solutions within a reasonable timeframe. To accommodate this constraint, we limit the execution
time for both the B&P algorithm and the Gurobi application of the VF model to 2 hours for
all instances. This is a reasonable time limit as the alternative manual approach would take
significantly more time, at least several hours, as it requires solving the combined problem of
determining vehicle routes and delivery amounts to shelters.
Forthesingle-objectiveminimizationproblem, wedefinethepercentagegapbetweenthebest-
knownsolutionvalue(UB)andthebestlowerbound(LB)asGap = ((UB−LB)/UB)·100. When
solvingtheproblemwithboththeVFmodelandB&P,weemployarelativegapdropbelow0.01%
as an additional termination criterion. Based on our preliminary tests, we set the parameter χ
equal to 2 to achieve a balance between execution time and B&P algorithm convergence.
To determine the RMP objective function, we need to find the value θ for each considered
instance. Thisparameterrepresentsthedifferencebetweentheminimumandmaximumoff ,i.e.,
2
thetotaltravelingtimeofthevehicles. Tosaveruntimeinthecontextofbi-objectiveoptimization,
we replace the computation of minimal and maximal total traveling time for the original problem
by solving the corresponding linear relaxations of these two problems with CG. This still yields a
valid θ. We use these θ values in experiments with both the VF model and the B&P method so
we can directly compare the objective values of the solutions yielded by these methods.
5.1 Van earthquake case study
Turkey has experienced several severe earthquakes over the past few decades. One of the
most destructive earthquakes struck eastern Turkey in Van province on October 23, 2011. The
death toll rose to 600 people, while 4,100 individuals were injured. The 7.2 magnitude earthquake
and its aftershocks left approximately 60,000 people homeless. One month after the event, about
120,000peoplecontinuedtoreceivewarmfooddailyfromtheVanFoodAssistanceCenter(Mehdi
and Nazmazar (2013)). Fig. 3 shows the map of Van province, including the locations of demand
nodes and junction points, as well as the depot. For more details about this case and how we
prepared data for our analysis, refer to the Online Supplement.
Next, we present and analyze the computational results for the 60 instances derived from the
Van province data set. We categorize the instances into four types based on vehicle capacity and
maximum route length constraints. Type A instances have abundant vehicle capacity and regular
23

maximum route length. Type T and VT instances feature regular maximum route lengths, with
tight and very tight vehicle capacities, respectively. Type VTL instances exhibit both very tight
vehicle capacity and maximum route length constraints. In these experiments, we set the value
of ϵ to 0.85m·Ψ, recalling that Ψ represents the maximum tour length and m is the number of
| available vehicles. |     |     |     |     |     |     |     |
| ------------------- | --- | --- | --- | --- | --- | --- | --- |
Table 4 summarizes computational results for the Van earthquake case study, comparing
the VF model solved with Gurobi to our B&P algorithm across various instance types, with
metrics averaged by instance type. The Gap% column shows the optimality gap, and Time lists
computational time in seconds for both methods. For the B&P algorithm, we include # Nodes
(nodes explored), Avg. Columns (average columns per node), and the total columns generated
by the MIP and GRASP methods for the pricing problem, labeled as # Columns MIP and #
ColumnsGRASP.TheLB-Gap% columnindicatesthepercentagegapbetweenlowerboundsfrom
Gurobi and B&P, with positive values showing B&P achieved a superior bound. The detailed
| computational | results | are reported | in the Online | Supplement. |     |     |     |
| ------------- | ------- | ------------ | ------------- | ----------- | --- | --- | --- |
As evident from Table 4, the B&P algorithm consistently finds a better or equal lower bound
than the MIP solver across all instances. On average, the B&P algorithm provides a 1.347%,
1.185%, and 1.427% better lower bound for instances with 15, 30, and 60 nodes, respectively.
Although the MIP solver may converge to the optimal solution faster than the B&P algorithm
in “easy” instances (i.e., instances of types A and T), the B&P algorithm outperforms the MIP
solver in all challenging instances (i.e., instances of types VT and VTL) in terms of execution
| time and optimality | gap. |     |     |     |     |     |     |
| ------------------- | ---- | --- | --- | --- | --- | --- | --- |
Table 4: Summary of computational results from the Van earthquake case study
| Instance | Model |     |     | B&P |     |     |     |
| -------- | ----- | --- | --- | --- | --- | --- | --- |
LB-Gap%
| type |     |     |     |     | #   | #   |     |
| ---- | --- | --- | --- | --- | --- | --- | --- |
# Avg.
|     | Gap% | Time Gap% | Time |     | Columns | Columns |     |
| --- | ---- | --------- | ---- | --- | ------- | ------- | --- |
Nodes Columns
|           |       |              |        |        | MIP | GRASP |       |
| --------- | ----- | ------------ | ------ | ------ | --- | ----- | ----- |
| Van15 A   | 0.000 | 0.6 0.001    | 13.7   | 1 84   | 42  | 39    | 0.000 |
| Van15 T   | 0.005 | 0.5 0.000    | 14.3   | 1 102  | 44  | 56    | 0.001 |
| Van15 VT  | 2.699 | 7200.4 0.007 | 54.9   | 4 310  | 136 | 274   | 2.698 |
| Van15 VTL | 2.691 | 7200.1 0.006 | 109.3  | 7 245  | 222 | 325   | 2.690 |
| Van30 A   | 0.000 | 2.1 0.004    | 388.4  | 1 178  | 71  | 102   | 0.000 |
| Van30 T   | 0.004 | 3.4 0.004    | 305.3  | 1 285  | 82  | 198   | 0.001 |
| Van30 VT  | 2.395 | 7201.0 0.011 | 6273.6 | 15 912 | 430 | 1524  | 2.369 |
| Van30 VTL | 2.394 | 7201.0 0.011 | 6064.8 | 18 455 | 276 | 1003  | 2.371 |
| Van60 A   | 0.000 | 27.7 0.008   | 3403.8 | 8 529  | 233 | 424   | 0.000 |
| Van60 T   | 0.018 | 3691.7 0.005 | 1195.3 | 1 573  | 111 | 454   | 0.001 |
| Van60 VT  | 1.733 | 7202.1 0.014 | 7229.9 | 3 4107 | 8   | 4470  | 1.639 |
| Van60 VTL | 4.292 | 7201.6 0.011 | 3709.5 | 10 841 | 19  | 1327  | 4.066 |
| Average   | 1.352 | 3911.0 0.007 | 2396.9 | 6 718  | 139 | 849   | 1.320 |
Solving instances of types VT and VTL proves to be highly challenging, with the MIP solver
24

unable to converge to the optimal solution within the 2-hour time limit for any of these instances.
Incontrast,theB&Palgorithmfindshigh-qualitysolutionsforalltheseinstances,withanaverage
gap of only 0.01%. For all 60 tested instances, our proposed algorithm either provides an optimal
solution and verifies its optimality or finds a very high-quality solution with an average gap of
| 0.007% within | the specified | time limit. |     |     |
| ------------- | ------------- | ----------- | --- | --- |
From our computational results, it is evident that as the problem becomes more restrictive,
regardless of its size, the optimality gap reported by the MIP-solver drastically increases. In
contrast,theoptimalitygapfortheB&Palgorithmremainsrelativelystable. Remarkably,despite
theB&Palgorithm’sshorterruntime, itsrelativegapisconsistentlysmallerthantheonereported
| by the model, | particularly | for challenging | instances. |     |
| ------------- | ------------ | --------------- | ---------- | --- |
In summary, our computational results on the Van data set suggest that the B&P algorithm
is distinctly more efficient than solving the VF model by a MIP-solver. It can provide the optimal
solution or a very high-quality solution in a reasonable time. Therefore, the proposed B&P
algorithm is reliable to be utilized for decision making in post-disaster situations when both time
| and solution | quality | are of the utmost | importance. |     |
| ------------ | ------- | ----------------- | ----------- | --- |
Figure 3: Map of Van province: the demand nodes are represented by red dots, the road junction points
|                     |     | by green triangles, | and the depot | by a blue star. |
| ------------------- | --- | ------------------- | ------------- | --------------- |
| 5.2 Istanbul-Kartal |     | real data           |               |                 |
In this section, we test our approach on the data of the Kartal district of Istanbul provided by
Kılcı et al. (2015), which were also used in Mostajabdaveh et al. (2019) for a location-allocation
problem rather than a routing problem. As illustrated in Fig. 4, we adopt the twelve shelter
locations proposed by Mostajabdaveh et al. (2019) and select a depot location based on the
25

actuallocationofareliefsupplydistributioncenterintheregion. Weassumethatm = 3identical
vehicles are available for distributing relief supplies among the shelter locations. Additionally, we
have fixed the value of ϵ to 0.85m·Ψ. For more information about the data preparation process,
| please refer | to  | the Online | Supplement. |     |     |     |     |     |     |
| ------------ | --- | ---------- | ----------- | --- | --- | --- | --- | --- | --- |
Figure 4:
Map of Istanbul’s Kartal district highlighting selected shelter locations (marked in green) and
|     |     | the | central | relief aid distribution |     | center (marked | in yellow). |     |     |
| --- | --- | --- | ------- | ----------------------- | --- | -------------- | ----------- | --- | --- |
Table5summarizesourcomputationalresultsfortheKartalcasestudy, comparingtheperfor-
mance of the VF model solved with Gurobi and our B&P algorithm across various instance types.
The meaning of the columns is the same as in Table 4. We report the detailed computational
| results in | the Online | Supplement. |            |                  |         |     |                 |       |     |
| ---------- | ---------- | ----------- | ---------- | ---------------- | ------- | --- | --------------- | ----- | --- |
|            |            | Table       | 5: Summary | of computational | results | for | the Kartal case | study |     |
| Instance   |            | Model       |            |                  |         | B&P |                 |       |     |
LB-Gap%
| type |     |      |      |           |     |      | #       | #       |     |
| ---- | --- | ---- | ---- | --------- | --- | ---- | ------- | ------- | --- |
|      |     |      |      |           | #   | Avg. |         |         |     |
|      |     | Gap% | Time | Gap% Time |     |      | Columns | Columns |     |
Nodes Columns
|         |     |       |        |             |     |     | MIP  | GRASP |        |
| ------- | --- | ----- | ------ | ----------- | --- | --- | ---- | ----- | ------ |
| Kartal  | A   | 0.000 | 0.2    | 0.004 250.6 | 68  | 90  | 661  | 496   | -0.003 |
| Kartal  | T   | 5.148 | 7200.0 | 0.003 931.6 | 308 | 291 | 2310 | 2128  | 5.566  |
| Kartal  | VT  | 3.834 | 7200.0 | 0.005 915.8 | 341 | 230 | 2116 | 1958  | 4.055  |
| Kartal  | VTL | 5.179 | 7200.0 | 0.007 783.0 | 70  | 140 | 790  | 512   | 5.563  |
| Average |     | 3.540 | 5400.1 | 0.005 720.3 | 197 | 188 | 1469 | 1274  | 3.795  |
In these instances, the average optimality gap obtained by the B&P algorithm turned out
to be only about 1/775 of the average gap reported by the VF model solver, which is especially
significant in view of the much shorter runtime of B&P (only 11/100), compared to the model
solver. Remarkably, the B&P algorithm reaches the desired optimality gap in all 40 instances
except one. Contrary to that, the model solver acts unpredictably, obtaining gaps of largely
varying size, and only converges to the desired gap in type A instances. This confirms the
| superiority | of the | B&P | approach | again. |     |     |     |     |     |
| ----------- | ------ | --- | -------- | ------ | --- | --- | --- | --- | --- |
26

5.3 Contributions of the algorithmic components
OurB&Palgorithmbenefitsfromseveralenhancements,includinganinitialcolumngeneration
heuristic, GRASP heuristics for the pricing problem, and valid inequalities for the mathematical
pricing model. To evaluate the impact of these components on the performance of our B&P
algorithm, we conducted a comprehensive analysis by introducing three distinct variations: (i)
B&P without GRASP, (ii) B&P without valid inequalities, and (iii) B&P without initial route
enhancements via Tabu Search. For this experiment, we utilized challenging instances from the
Vanearthquakedataset. OurfindingsindicatethattheinclusionofTabuSearchforinitialcolumn
enhancement is essential for achieving superior algorithm performance, as omitting it results in a
54.4%increaseinruntimeandgapsthatare59timeslarger. Similarly,excludingvalidinequalities
in the pricing model leads to a 9.3% longer runtime and a 12.5% increase in the average gap. In
contrast,whiletheGRASPalgorithmimprovesefficiencyforsmallandmedium-sizedinstances,its
effectivenessdiminishesforlargerprobleminstances. Foradetailedexpositionofourmethodology,
experimental setup, and an in-depth discussion of the results, we invite readers to consult the
online supplement accompanying this paper.
5.4 Pareto front approximation
In this section, we aim to provide non-dominated Pareto solutions by changing the value of
ϵ between fmax and fmin. We obtain fmin by solving the problem with minimization of the
2 2 2
total traveling time as the objective. Similarly, fmax is equal to the total traveling time of the
2
optimal solution of the single objective problem with IAAF as the objective. To approximate
the Pareto front, we solve a series of problem instances with varying ϵ values, starting from fmax
2
and decrementing ϵ until reaching fmin. At each step t, ϵt denotes the current ϵ value, and ft
2 2
representsthesecondobjectivevalueoftheoptimalsolution. Basedontheaugmentedϵ-constraint
method(MavrotasandFlorios,2013)andourpreliminarytests, wesetthestepsizefordecreasing
ϵ to 1. We also apply the bypass mechanism from Mavrotas and Florios (2013), updating ϵt as
min{ϵt−1−1,ft−1−1} to skip some ϵ values.
2
We select 20 instances with different characteristics from both case studies, including at least
one instance from each instance type and size. We use the B&P algorithm or the MIP Solver
to find the non-dominated solutions, selecting the approach that could find the optimal solution
faster based on our experiments in the previous sections5. We restrict the runtime for each
instance of the auxiliary problem (i.e., the problem for a fixed ϵ value) to 600 seconds. Based on
5Note that, in practice, the precise selection of an approach is not possible without conducting some prior
experiments. We recommend conducting preliminary tests with both algorithms on a fixed ϵ value and selecting
thealgorithmthatconvergesfaster. However, wegenerallysuggest usingtheMIPSolverforsmallerinstancesand
B&P for larger ones.
27

our preliminary experiments—presented in the Online Supplement—this time limit is sufficient
for our solver to find solutions that are very close to optimal. Table 6 presents the results of these
experiments. The first column lists the names of the instances. The subsequent columns report
the selected solver, total number of instances solved, number of non-dominated solutions found,
|                | fmax     | fmin,             |          |                  |           |      |
| -------------- | -------- | ----------------- | -------- | ---------------- | --------- | ---- |
| total runtime, |          | and respectively. |          |                  |           |      |
|                | 2        | 2                 |          |                  |           |      |
|                |          |                   | Table 6: | Pareto solutions |           |      |
|                | Instance | Solver            | # Solved | # Non-dominated  | Time fmax | fmin |
2 2
|     | Van15 A1    | MIP-Solver | 8   | 4   | 1.3 41888      | 21692 |
| --- | ----------- | ---------- | --- | --- | -------------- | ----- |
|     | Van15 T3    | MIP-Solver | 12  | 6   | 5.3 43766      | 21692 |
|     | Van15 T5    | MIP-Solver | 8   | 6   | 2.2 39872      | 21694 |
|     | Van15 VT5   | B&P        | 16  | 7   | 458.5 44615    | 21696 |
|     | Van15 VTL1  | B&P        | 8   | 6   | 1218.5 30708   | 21696 |
|     | Van30 A5    | MIP-Solver | 12  | 6   | 361.0 95335    | 32440 |
|     | Van30 T1    | MIP-Solver | 24  | 15  | 829.9 83740    | 32524 |
|     | Van30 T2    | MIP-Solver | 12  | 8   | 385.3 91901    | 32628 |
|     | Van30 VT5   | B&P        | 26  | 23  | 8557.2 88200   | 32524 |
|     | Van30 VTL3  | B&P        | 29  | 27  | 7274.0 71425   | 32628 |
|     | Van60 A2    | MIP-Solver | 5   | 2   | 124.8 158612   | 47336 |
|     | Van60 T2    | B&P        | 35  | 28  | 18527.8 179760 | 47349 |
|     | Van60 T5    | B&P        | 25  | 18  | 13023.6 142704 | 47349 |
|     | Van60 VT1   | B&P        | 91  | 53  | 44807.7 166134 | 47189 |
|     | Van60 VTL1  | B&P        | 107 | 61  | 53109.5 138648 | 47189 |
|     | Kartal A2   | MIP-Solver | 7   | 5   | 1.5 46794      | 16341 |
|     | Kartal T3   | B&P        | 12  | 11  | 289.3 42577    | 17664 |
|     | Kartal T6   | B&P        | 10  | 9   | 1957.7 38032   | 17236 |
|     | Kartal VT7  | B&P        | 8   | 6   | 231.5 34268    | 17664 |
|     | Kartal VTL5 | B&P        | 10  | 9   | 147.8 20406    | 16698 |
Although our step size to decrease ϵ was one, the total number of solved instances stayed rel-
atively small, even for large instances. On average, 69% of the solved problem instances resulted
in a non-dominated solution. In Figure 5, we approximate the Pareto fronts of four instances
Van15 VTL1, Van30 VT5, Van60 T2 and Kartal VTL5 by connecting the non-dominated solu-
| tions. | The figures show  | the conflicting | nature | of the two objectives. |     |     |
| ------ | ----------------- | --------------- | ------ | ---------------------- | --- | --- |
| 5.5    | Price of Fairness |                 |        |                        |     |     |
In this section, we analyze the consequences of decision-making processes that exclusively
emphasize either fairness or efficiency and compare them to the use of the IAAF objective. The
focus will be mainly on cases where the total traveling time is not restrictive. Three objectives
will be investigated: (i) minimization of total unsatisfied demand: minDµ = min (d −v ),
Pi∈Vc i i
with solution MinUnD; (ii) minimization of Gini’s mean absolute difference multiplied by D:
1
minD∆ = min Pi∈Vc Pj∈Vc |d i v j −d j v i |, with solution MinGini; and (iii) minimization of the
D
IAAF objective multiplied by D: minDI = minD(µ+λ∆), with solution MinIAAF. In addition
to Gini’s mean absolute difference, we look at the Gini index G = ∆/(2µ). The parameter λ is
28

|           | (a) Van15    | VTL1 instance    |               | (b) Van30 VT5      | instance |
| --------- | ------------ | ---------------- | ------------- | ------------------ | -------- |
|           | (c) Van60    | T2 instance      |               | (d) Kartal VTL5    | instance |
|           |              | Figure 5: Pareto | front of four | selected instances |          |
| chosen as | λ = 1/2 (see | Section 3).      |               |                    |          |
We define the price of fairness (PoF) as the percentage increase in total unsatisfied demand
caused by some “fair” solution (such as MinGini or MinIAAF), compared to perfect efficiency as
| achieved | using the    | objective UnD, denoting            | total unsatisfied | demand: |     |
| -------- | ------------ | ---------------------------------- | ----------------- | ------- | --- |
|          | PoF(MinGini) | = (UnD(MinGini)/UnD(MinUnD)−1)·100 |                   |         |     |
for MinGini, and analogously for MinIAAF. Fig. 6 presents the average price of fairness for each
instance type when employing the solutions MinGini and MinIAAF, respectively. It turns out
thattheMinGiniobjectiveproducessolutionswithperfectequity(i.e.,theGiniindexequalszero)
for all problem instances, and these perfectly equitable solutions exhibit an average 50% increase
in total unsatisfied demand compared to the solutions with perfect efficiency. On the other hand,
solutions obtained by using the IAAF objective turn out to be able to achieve perfect efficiency,
resulting in a zero price of fairness. Still, they are not able to reduce the Gini index to zero, such
that the MinGini solutions are superior to them in terms of fairness. Nevertheless, the MinIAAF
solutions are equally efficient as those achieved by the MinUnD objective while simultaneously
29

decreasing the Gini index by 33.68% relative to the UnD objective on average.
 derapmoC dnameD deifsitasnU ni esaercnI egatnecreP
|     |                                                | 233.43 |     |     |     |     |     |     | MinGini - Unsatisfied Demand |     |     |     |
| --- | ---------------------------------------------- | ------ | --- | --- | --- | --- | --- | --- | ---------------------------- | --- | --- | --- |
|     | )ycneiciffE tcefreP,.i.e( evitcejbO DnUniM ot  |        |     |     |     |     |     |     | IAAF - Unsatisfied Demand    |     |     |     |
200
150
100.24
100
66.52
|     |     |     | 51.79 |     | 51.42 |     |     |     |     |     |     |     |
| --- | --- | --- | ----- | --- | ----- | --- | --- | --- | --- | --- | --- | --- |
50
|     |     |      |       |           |       |           | 41.18 |             |           | 36.69     | 35.66     |     |
| --- | --- | ---- | ----- | --------- | ----- | --------- | ----- | ----------- | --------- | --------- | --------- | --- |
|     |     |      | 16.28 | 16.28     | 15.05 | 16.28     |       | 16.28 16.28 |           | 15.81     | 15.81     |     |
|     |     | 0.00 | 0.00  | 0.00 0.00 | 0.00  | 0.00 0.00 | 0.00  | 0.00 0.00   | 0.00 0.00 | 0.00 0.00 | 0.00 0.00 |     |
0
|     |     | Kartal_A | Kartal_T Kartal_VT | Kartal_VTL Van15_A | Van15_T | Van15_VT Van15_VTL | Van30_A | Van30_T Van30_VT | Van30_VTL Van60_A | Van60_T | Van60_VT Van60_VTL |     |
| --- | --- | -------- | ------------------ | ------------------ | ------- | ------------------ | ------- | ---------------- | ----------------- | ------- | ------------------ | --- |
Figure 6: Evaluating percentage increases in Unsatisfied Demand for MinGini and MinIAAF
|     |     | objectives | relative |     | to the | perfect | efficiency |     | (MinUnD | Objective) |     |     |
| --- | --- | ---------- | -------- | --- | ------ | ------- | ---------- | --- | ------- | ---------- | --- | --- |
In summary, for scenarios without tight travel time constraints and with a moderate inequity-
aversion parameter λ, we found that IAAF optimization produces lexicographically optimal solu-
tions across all real-world test instances, prioritizing total demand coverage (primary objective)
over minimizing Gini’s mean absolute difference (secondary objective), resulting in a PoF of zero.
However, this is no longer the case when tighter total travel time limits are imposed; in this
scenario, an essential trade-off between efficiency and fairness emerges.
The following table shows the PoF for the Kartal A2 test instance, varying according to ten
| values of | the upper | bound | (UTTT) |     | on total | travel | time: |     |     |     |     |     |
| --------- | --------- | ----- | ------ | --- | -------- | ------ | ----- | --- | --- | --- | --- | --- |
UTTT 42635 21593 20560 20262 19661 19284 18775 17781 17702 17269
| PoF | (%) | 0   | 0   |     | 0   | 0   | 10.66 | 4.46 | 14.50 |     | 0 0 | 0   |
| --- | --- | --- | --- | --- | --- | --- | ----- | ---- | ----- | --- | --- | --- |
We can see that for intermediate bounds on the total traveling time, a nonzero price of fairness
has to be taken into account. Of course, the range of scenarios where the price of fairness is
larger than zero depends on the inequity aversion parameter λ: as λ increases, indicating a higher
ambition for fairness, the resulting PoF from the optimization model also grows.
It can be observed that prioritizing efficiency over fairness is advisable only when time con-
straints are either abundant or excessively restrictive. For practitioners, this suggests that in such
conditions, lexicographic optimization with demand coverage as the more important criterion and
distributional fairness as the second criterion may yield preferable plans —similar to those gener-
ated by our approach. However, if time constraints are moderately restrictive, this approach may
prove insufficient. In such cases, a balanced consideration of coverage and fairness is essential to
| prevent significantly |     | unfair | plans. |     |     |     |     |     |     |     |     |     |
| --------------------- | --- | ------ | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
30

6 Conclusion
We proposed a bi-objective optimization problem and an efficient algorithm for its exact
solution to plan the allocation and distribution of scarce relief supplies via a fleet of vehicles
to a set of shelters, originating from a single depot, in disaster response. Unlike previous
studies, we optimized both an objective function measuring effectiveness and another accounting
for fair supply allocation. To assess fairness, we utilized the widely recognized Gini coefficient.
We focused on the early post-disaster stage, where insufficient supply at the depot makes full
coverage unattainable within the specified time frame, necessitating the allocation of delivery
amounts to each shelter.
Weminimizedboththetotaltraveltimeofvehiclesandaninequity-averseaggregationfunction
(IAAF), which combines total unsatisfied demand with Gini’s absolute differences in unsatisfied
demand. We established conditions for achieving perfect equity and derived key characteristics
of the optimal solution with regard to the IAAF. Leveraging these insights, we proposed an al-
gorithm that computes the optimal delivery amounts for given feasible vehicle routes using only
simple arithmetic operators. Since a straightforward application of standard MIP solvers proved
inefficient for tackling even the single-objective subproblems, we developed a branch-and-price
(B&P) algorithm capable of handling real-world instance sizes. Our B&P method integrates sev-
eral problem-specific enhancements, including route-deliveries as columns, a customized GRASP
algorithmforthepricingproblem, validinequalitiesforthepricingproblem, andaninitialcolumn
generation heuristic based on the Tabu Search algorithm.
OurcomputationaltestsonrealisticdatafromapastearthquakeinVan,Turkey,andpredicted
data for the Kartal region of Istanbul, where a major earthquake is expected, demonstrate the su-
perior performance of the B&P algorithm compared to commercial MIP solvers. Our bi-objective
method can reduce the inequity of aid distribution by 34% without compromising efficiency. The
results suggest that in cases where time constraints are either very loose or extremely tight, lexi-
cographic optimization with demand coverage as the more important criterion and distributional
fairness as the second criterion may yield good plans. However, if time constraints are moderately
restrictive, a balanced approach is necessary to prevent inequitable outcomes.
Our problem setting currently restricts each demand point to a single-vehicle service, omit-
ting potential efficiency gains from split deliveries, which could also enhance supply reliability
through visit redundancy. Extending the problem to incorporate split deliveries is a promising
avenue for future research. Additionally, exploring alternative frameworks for inequity aversion
in optimization, such as the one presented in Chen and Hooker (2022), would be valuable. Fi-
nally, alternative mathematical formulations of the problem could be explored. We conducted
31

preliminary experiments with alternative models based on the two-commodity flow formulation
byBaldaccietal.(2004)andthemulti-commodityformulationbyLetchfordandSalazar-Gonza´lez
(2015). However, MIP solvers demonstrated better convergence with the model presented in this
| study. A | deeper analysis | would | be worthwhile |     | in future | research. |
| -------- | --------------- | ----- | ------------- | --- | --------- | --------- |
Acknowledgements. Whileworkingonmostpartsofthestudy, thefirstauthorwasaPh.D.
candidate at the College of Engineering, Koc¸ University, Istanbul, Turkey.
References
Adler, M. D. (2019). Measuring social welfare: An introduction. Oxford University Press, USA.
Ajam, M., Akbari, V., and Salman, F. S. (2022). Routing multiple work teams to minimize latency in
post-disaster road network restoration. European Journal of Operational Research, 300(1):237–254.
Akbari, V., Shiri, D., and Salman, F. S. (2021). An online optimization approach to post-disaster road
| restoration. | Transportation | research | part | B:  | methodological, | 150:1–25. |
| ------------ | -------------- | -------- | ---- | --- | --------------- | --------- |
Alem, D., Caunhye, A. M., and Moreno, A. (2022). Revisiting gini for equitable humanitarian logistics.
| Socio-Economic | Planning | Sciences, | 82:101312. |     |     |     |
| -------------- | -------- | --------- | ---------- | --- | --- | --- |
Anaya-Arenas, A. M., Renaud, J., and Ruiz, A. (2014). Relief distribution networks: a systematic review.
| Annals of | Operations Research, |     | 223(1):53–79. |     |     |     |
| --------- | -------------------- | --- | ------------- | --- | --- | --- |
Anuar, W. K., Lee, L. S., Pickl, S., and Seow, H.-V. (2021). Vehicle routing optimisation in humanitarian
operations: A survey on modelling and optimisation approaches. Applied Sciences, 11(2):667.
Argyris, N., O¨zlemKarsu, andYavuz, M.(2022). Fairresourceallocation: Usingwelfare-baseddominance
| constraints. | European Journal |     | of Operational |     | Research, | 297(2):560–578. |
| ------------ | ---------------- | --- | -------------- | --- | --------- | --------------- |
Avishan,F.,Elyasi,M.,Yanıkog˘lu,I˙.,Ekici,A.,andO¨zener,O.O¨.(2023).
Humanitarianreliefdistribution
problem: An adjustable robust optimization approach. Transportation Science.
Balcik,B.,Beamon,B.M.,andSmilowitz,K.(2008). Lastmiledistributioninhumanitarianrelief. Journal
| of Intelligent | Transportation | Systems, |     | 12(2):51–63. |     |     |
| -------------- | -------------- | -------- | --- | ------------ | --- | --- |
Balcik, B., Iravani, S. M., and Smilowitz, K. (2010). A review of equity in nonprofit and public sector: a
vehicle routing perspective. Wiley Encyclopedia of Operations Research and Management Science.
Baldacci, R., Hadjiconstantinou, E., and Mingozzi, A. (2004). An exact algorithm for the capacitated
vehicle routing problem based on a two-commodity network flow formulation. Operations Research,
52(5):723–738.
Bruni, M., Beraldi, P., and Khodaparasti, S. (2018). A fast heuristic for routing in post-disaster humani-
| tarian relief | logistics. Transportation |     |     | Research | Procedia, | 30:304–313. |
| ------------- | ------------------------- | --- | --- | -------- | --------- | ----------- |
Campbell, A. M., Vandenbussche, D., and Hermann, W. (2008). Routing for relief efforts. Transportation
| Science, | 42(2):127–145. |     |     |     |     |     |
| -------- | -------------- | --- | --- | --- | --- | --- |
C¸ankaya,E.,Ekici,A.,andO¨zener,O.O¨.(2019).
Humanitarianreliefsuppliesdistribution: Anapplication
of inventory routing problem. Annals of Operations Research, 283(1):119–141.
Chang, F.-S., Wu, J.-S., Lee, C.-N., and Shen, H.-C. (2014). Greedy-search-based multi-objective genetic
algorithm for emergency logistics scheduling. Expert Systems with Applications, 41(6):2947–2956.
Chen,L.andMiller-Hooks,E.(2012).Optimalteamdeploymentinurbansearchandrescue.Transportation
| Research | Part B: Methodological, |     | 46(8):984–999. |     |     |     |
| -------- | ----------------------- | --- | -------------- | --- | --- | --- |
Chen,V.X.andHooker,J.N.(2021). Aguidetoformulatingequityandfairnessinanoptimizationmodel.
| technical | report, Carnegie | Mellon | University. |     |     |     |
| --------- | ---------------- | ------ | ----------- | --- | --- | --- |
Chen, V. X. and Hooker, J. N. (2022). Combining leximax fairness and efficiency in a mathematical
programming model. European Journal of Operational Research, 299(1):235–248.
Cheng, J., Feng, X., and Bai, X. (2021). Modeling equitable and effective distribution problem in human-
itarian relief logistics by robust goal programming. Computers & Industrial Engineering, 155:107183.
Costa, L., Contardo, C., and Desaulniers, G. (2019). Exact branch-price-and-cut algorithms for vehicle
| routing. | Transportation | Science, | 53(4):946–985. |     |     |     |
| -------- | -------------- | -------- | -------------- | --- | --- | --- |
32

Dayarian, I., Crainic, T. G., Gendreau, M., and Rei, W. (2015). A column generation approach for a
multi-attribute vehicle routing problem. European Journal of Operational Research, 241(3):888–906.
Desaulniers,G.,Rakke,J.G.,andCoelho,L.C.(2015).Abranch-price-and-cutalgorithmfortheinventory-
| routing | problem. Transportation | Science, | 50(3):1060–1076. |
| ------- | ----------------------- | -------- | ---------------- |
D¨onmez, Z., Ayyıldız, M., Uslu, B., Karsu, O., and Y Kara, B. (2022). Fairness in humanitarian logistics:
| State of | the art and future | directions. | ssrn. |
| -------- | ------------------ | ----------- | ----- |
Duque, P. A. M., Dolinskaya, I. S., and So¨rensen, K. (2016). Network repair crew scheduling and routing
for emergency relief distribution problem. European Journal of Operational Research, 248(1):272–285.
Eisenhandler, O. and Tzur, M. (2019a). The humanitarian pickup and distribution problem. Operations
| Research, | 67(1):10–32. |     |     |
| --------- | ------------ | --- | --- |
Eisenhandler, O. and Tzur, M. (2019b). A segment-based formulation and a matheuristic for the humani-
tarian pickup and distribution problem. Transportation Science, 53(5):1389–1408.
Ekici, A. and O¨zener, O. O¨. (2020). Inventory routing for the last mile delivery of humanitarian relief
| supplies. | OR Spectrum, | pages 1–40. |     |
| --------- | ------------ | ----------- | --- |
Enayati, S. and O¨zaltın, O. Y. (2020). Optimal influenza vaccine distribution with equity. European
| Journal | of Operational | Research, 283(2):714–725. |     |
| ------- | -------------- | ------------------------- | --- |
Feillet,D.(2010). Atutorialoncolumngenerationandbranch-and-priceforvehicleroutingproblems. 4or,
8(4):407–424.
Ferrer, J. M., Mart´ın-Campo, F. J., Ortun˜o, M. T., Pedraza-Mart´ınez, A. J., Tirado, G., and Vitoriano,
B. (2018). Multi-criteria optimization for last mile distribution of disaster relief aid: Test cases and
| applications. | European | Journal of Operational | Research, 269(2):501–515. |
| ------------- | -------- | ---------------------- | ------------------------- |
Fianu, S. and Davis, L. B. (2018). A markov decision process model for equitable distribution of supplies
under uncertainty. European Journal of Operational Research, 264(3):1101–1115.
| Glover, F. | (1990). Tabu search: | A tutorial. | Interfaces, 20(4):74–94. |
| ---------- | -------------------- | ----------- | ------------------------ |
Gutjahr, W. J. (2021). Inequity-averse stochastic decision processes. European Journal of Operational
| Research, | 288(1):258–270. |     |     |
| --------- | --------------- | --- | --- |
Gutjahr, W.J.(2023). Fairandefficientvaccineallocation: Ageneralizedginiindexapproach. Production
| and Operations | Management. |     |     |
| -------------- | ----------- | --- | --- |
Gutjahr, W. J. and Fischer, S. (2018). Equity and deprivation costs in humanitarian logistics. European
| Journal | of Operational | Research, 270(1):185–197. |     |
| ------- | -------------- | ------------------------- | --- |
Gutjahr, W. J. and Nolz, P. C. (2016). Multicriteria optimization in humanitarian aid. European Journal
| of Operational | Research, | 252(2):351–366. |     |
| -------------- | --------- | --------------- | --- |
Habib, M. S., Lee, Y. H., and Memon, M. S. (2016). Mathematical models in humanitarian supply chain
management: A systematic literature review. Mathematical Problems in Engineering, 2016.
Holgu´ın-Veras, J., P´erez, N., Jaller, M., Van Wassenhove, L. N., and Aros-Vera, F. (2013). On the
appropriate objective function for post-disaster humanitarian logistics models. Journal of Operations
| Management, | 31(5):262–280. |     |     |
| ----------- | -------------- | --- | --- |
Hu, S., Han, C., Dong, Z. S., and Meng, L. (2019). A multi-stage stochastic programming model for relief
distribution considering the state of road network. Transportation Research Part B: Methodological,
123:64–87.
Huang, K., Jiang, Y., Yuan, Y., and Zhao, L. (2015). Modeling multiple humanitarian objectives in emer-
gency response to large-scale disasters. Transportation Research Part E: Logistics and Transportation
| Review, | 75:1–17. |     |     |
| ------- | -------- | --- | --- |
Huang, K. and Rafiei, R. (2019). Equitable last mile distribution in emergency response. Computers &
| Industrial | Engineering, | 127:887–900. |     |
| ---------- | ------------ | ------------ | --- |
Huang, M., Smilowitz, K., and Balcik, B. (2012). Models for relief routing: Equity, efficiency and efficacy.
Transportation Research Part E: Logistics and Transportation Review, 48(1):2–18.
Jozefowiez, N., Semet, F., and Talbi, E.-G. (2008). Multi-objective vehicle routing problems. European
| journal of | operational research, | 189(2):293–309. |     |
| ---------- | --------------------- | --------------- | --- |
O¨.
Karsu, and Morton, A. (2015). Inequity averse optimization in operational research. European Journal
| of Operational | Research, | 245(2):343–359. |     |
| -------------- | --------- | --------------- | --- |
Kılcı, F., Kara, B. Y., and Bozkaya, B. (2015). Locating temporary shelter areas after an earthquake: A
33

| case for | turkey. | European | Journal | of  | Operational | Research, | 243(1):323–332. |
| -------- | ------- | -------- | ------- | --- | ----------- | --------- | --------------- |
Kostreva, M. M., Ogryczak, W., and Wierzbicki, A. (2004). Equitable aggregations and multiple criteria
| analysis. | European | Journal | of  | Operational | Research, |     | 158(2):362–377. |
| --------- | -------- | ------- | --- | ----------- | --------- | --- | --------------- |
Kundu,T.,Sheu,J.-B.,andKuo,H.-T.(2022). Emergencylogisticsmanagement—reviewandpropositions
for future research. Transportation Research Part E: Logistics and Transportation Review, 164:102789.
Letchford, A. N. and Salazar-Gonz´alez, J.-J. (2015). Stronger multi-commodity flow formulations of the
capacitated vehicle routing problem. European Journal of Operational Research, 244(3):730–738.
Li, H., Delage, E., Zhu, N., Pinedo, M., and Ma, S. (2024). Distributional robustness and inequity
mitigation in disaster preparedness of humanitarian operations. Manufacturing & Service Operations
| Management, | 26(1):197–214. |     |     |     |     |     |     |
| ----------- | -------------- | --- | --- | --- | --- | --- | --- |
Lin,Y.-H.,Batta,R.,Rogerson,P.A.,Blatt,A.,andFlanigan,M.(2011). Alogisticsmodelforemergency
supplyofcriticalitemsintheaftermathofadisaster. Socio-EconomicPlanningSciences,45(4):132–145.
Matl, P., Hartl, R. F., and Vidal, T. (2017). Workload equity in vehicle routing problems: A survey and
| analysis. | Transportation |     | Science, | 52(2):239–260. |     |     |     |
| --------- | -------------- | --- | -------- | -------------- | --- | --- | --- |
Mavrotas, G. and Florios, K. (2013). An improved version of the augmented ε-constraint method (aug-
mecon2) for finding the exact pareto set in multi-objective integer programming problems. Applied
| Mathematics | and | Computation, |     | 219(18):9652–9669. |     |     |     |
| ----------- | --- | ------------ | --- | ------------------ | --- | --- | --- |
Mehdi, Z. and Nazmazar, B. (2013). Van, turkey earthquake of 23 october 2011, mw 7.2; an overview on
| disaster | management. | Iranian |     | Journal | of Public | Health, | 42(2):134. |
| -------- | ----------- | ------- | --- | ------- | --------- | ------- | ---------- |
Molina, J., Lo´pez-S´anchez, A., Herna´ndez-D´ıaz, A. G., and Mart´ınez-Salazar, I. (2018). A multi-start al-
gorithmwithintelligentneighborhoodselectionforsolvingmulti-objectivehumanitarianvehiclerouting
| problems. | Journal | of Heuristics, |     | 24(2):111–133. |     |     |     |
| --------- | ------- | -------------- | --- | -------------- | --- | --- | --- |
Moreno, A., Alem, D., Ferreira, D., and Clark, A. (2018). An effective two-stage stochastic multi-trip
location-transportation model with social concerns in relief supply chains. European Journal of Opera-
| tional Research, |     | 269(3):1050–1071. |     |     |     |     |     |
| ---------------- | --- | ----------------- | --- | --- | --- | --- | --- |
Moreno,A.,Alem,D.,Gendreau,M.,andMunari,P.(2020). Theheterogeneousmulticrewschedulingand
routing problem in road restoration. Transportation Research Part B: Methodological, 141:24–58.
Moreno,A.,Munari,P.,andAlem,D.(2019). Abranch-and-benders-cutalgorithmforthecrewscheduling
and routing problem in road restoration. European Journal of Operational Research, 275(1):16–34.
Mostajabdaveh, M., Gutjahr, W.J., andSalman, F.S.(2019). Inequity-averseshelterlocationfordisaster
| preparedness. |     | IISE Transactions, |     | 51(8):809–829. |     |     |     |
| ------------- | --- | ------------------ | --- | -------------- | --- | --- | --- |
Nolz, P. C., Semet, F., and Doerner, K. F. (2011). Risk approaches for delivering disaster relief supplies.
| OR spectrum, | 33(3):543–569. |     |     |     |     |     |     |
| ------------ | -------------- | --- | --- | --- | --- | --- | --- |
Noyan,N.,Balcik,B.,andAtakan,S.(2015). Astochasticoptimizationmodelfordesigninglastmilerelief
| networks. | Transportation |     | Science, | 50(3):1092–1113. |     |     |     |
| --------- | -------------- | --- | -------- | ---------------- | --- | --- | --- |
Noyan,N.andKahveciog˘lu,G.(2018). Stochasticlastmilereliefnetworkdesignwithresourcereallocation.
| OR Spectrum, |     | 40(1):187–231. |     |     |     |     |     |
| ------------ | --- | -------------- | --- | --- | --- | --- | --- |
O¨zdamar, L. and Ertem, M. A. (2015). Models, solutions and enabling technologies in humanitarian
| logistics. | European | Journal | of  | Operational | Research, |     | 244(1):55–65. |
| ---------- | -------- | ------- | --- | ----------- | --------- | --- | ------------- |
Park, C. H. and Berenguer, G. (2020). Supply constrained location-distribution in not-for-profit settings.
| Production | and | Operations | Management, |     | 29(11):2461–2483. |     |     |
| ---------- | --- | ---------- | ----------- | --- | ----------------- | --- | --- |
Pecin, D., Pessoa, A., Poggi, M., and Uchoa, E. (2017). Improved branch-cut-and-price for capacitated
| vehicle | routing. | Mathematical |     | Programming | Computation, |     | 9(1):61–100. |
| ------- | -------- | ------------ | --- | ----------- | ------------ | --- | ------------ |
Penna, P. H. V., Santos, A. C., and Prins, C. (2018). Vehicle routing problems for last mile distribution
after major disaster. Journal of the Operational Research Society, 69(8):1254–1268.
Porath, E. B. and Gilboa, I. (1994). Linear measures, the gini index, and the income-equality trade-off.
| Journal | of Economic | Theory, |     | 64(2):443–467. |     |     |     |
| ------- | ----------- | ------- | --- | -------------- | --- | --- | --- |
Resende, M. G. and Ribeiro, C. C. (2010). Greedy randomized adaptive search procedures: Advances,
hybridizations, and applications. In Handbook of metaheuristics, pages 283–319. Springer.
Sabouhi,F.,Tavakoli,Z.S.,Bozorgi-Amiri,A.,andSheu,J.-B.(2018). Arobustpossibilisticprogramming
multi-objective model for locating transfer points and shelters in disaster relief. Transportmetrica A:
| Transport | Science, | pages | 1–28. |     |     |     |     |
| --------- | -------- | ----- | ----- | --- | --- | --- | --- |
34

Schmidt,U.andWichardt,P.C.(2019). Inequityaversion,welfaremeasurementandtheginiindex. Social
| Choice and | Welfare, 52:585–588. |     |     |     |
| ---------- | -------------------- | --- | --- | --- |
Sheu, J.-B. (2014). Post-disaster relief–service centralized logistics distribution with survivor resilience
| maximization. | Transportation | Research | Part B: Methodological, | 68:288–314. |
| ------------- | -------------- | -------- | ----------------------- | ----------- |
Soghrati Ghasbeh, S., Pourmohammadzia, N., and Rabbani, M. (2022). Equitable post-disaster relief
distribution: a robust multi-objective multi-stage optimization approach. Journal of Humanitarian
| Logistics | and Supply Chain | Management, | 12(4):618–651. |     |
| --------- | ---------------- | ----------- | -------------- | --- |
Talarico, L., Meisel, F., and So¨rensen, K. (2015). Ambulance routing for disaster response with patient
| groups. Computers | & Operations | Research, | 56:120–133. |     |
| ----------------- | ------------ | --------- | ----------- | --- |
Toth, P.andVigo, D.(2003). Thegranulartabusearchanditsapplicationtothevehicle-routingproblem.
| Informs Journal | on Computing, | 15(4):333–346. |     |     |
| --------------- | ------------- | -------------- | --- | --- |
Toth, P. and Vigo, D. (2014). Vehicle routing: problems, methods, and applications. SIAM.
UNHCR(2024).Unhcrcorereliefitemsemergencyhandbook,in-kindnon-fooditemdistribution.Technical
report.
Vidal, T., Laporte, G., and Matl, P. (2020). A concise guide to existing and emerging vehicle routing
problem variants. European Journal of Operational Research, 286(2):401–416.
Wang, H., Du, L., and Ma, S. (2014). Multi-objective open location-routing model with split delivery
for optimized relief distribution in post-earthquake. Transportation Research Part E: Logistics and
| Transportation | Review, | 69:160–179. |     |     |
| -------------- | ------- | ----------- | --- | --- |
Yu, L., Zhang, C., Yang, H., and Miao, L. (2018). Novel methods for resource allocation in humanitarian
logistics considering human suffering. Computers & Industrial Engineering, 119:1–20.
Zajac,S.andHuber,S.(2021). Objectivesandmethodsinmulti-objectiveroutingproblems: asurveyand
classification scheme. European Journal of Operational Research, 290(1):1–25.
Zhu, L., Gong, Y., Xu, Y., and Gu, J. (2019). Emergency relief routing models for injured victims
considering equity and priority. Annals of Operations Research, 283(1):1573–1606.
35

Algorithm 2 Tabu search algorithm
Input: Algorithm parameters, Initial solution s.
Output: A set of feasible solutions, SF
sBS,sIN ←s
it←0
SF =∅
while it≤itNO do
Create set VS which contains η nodes randomly selected from Vc.
for i in VS do
Determine set Vnear(i) as the set of nnear nearest nodes to node i
Define Knear(i) as the set of routes visit at least one node in Vnear(i)
for route k in Knear(i) do
Creating neighbor solution s ′
Insert node i in the best position in route k
Calculate delivery quantities for the updated routes using Algorithm 1
′
Calculate F(s)
if move (i,k) is not in Tabu list then
Add s ′ to SCA set
else if F(s ′ )<F(sBS) or (s ′ is feasible and F(s ′ )<F(sBFS)) then
Add s ′ to SCA set
end if
end for
end for
smin ← the solution with minimum fitness in SCA
if F(smin)<F(sBS) then
sBS ←smin
end if
sF ← the feasible solution with minimum fitness in SCA
min
if F(sF )<F(sBFS) then
min
sBFS ←sF
min
SF =SF ∪{sBFS}
end if
if F(smin)≤F(sIN) then
sIN ←smin
it=0
Generate ω
(i,k)
randomly between ωmin and ωmax
Keep the move (i,k) for ω in Tabu List.
(i,k)
else
it=it+1
end if
Remove the moves that stayed more than ω iterations in Tabu List.
(i,k)
end while
36

|       |           |     |     |     | Online | Supplement |           |     |           |     |            |
| ----- | --------- | --- | --- | --- | ------ | ---------- | --------- | --- | --------- | --- | ---------- |
| A B&P | Algorithm |     |     | for | Fast   | and        | Equitable |     | Last-Mile |     | Relief Aid |
Distribution
| 1 Proof | of  | Lemma |     | 1   |     |     |     |     |     |     |     |
| ------- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Suppose v = (v ) is an optimal solution, and consider an arbitrary k ∈ K. We will show
|     |     | i i∈Vc |     |     |     |     |     |     |     |     | 0   |
| --- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
v∗
that after changing the values v for all i ∈ V to demand-proportional values with the same
|     |     |     |     | i   |     | k0  |     |     |     |     | i   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
sum v∗ = ξ , the solution remains feasible, and the objective function value does not
k0
| i∈Vk0 | i   |     |     |     |     |     |     |     |     |     |     |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
increase, i.e., v∗ is optimal again. As one can apply this consideration consecutively to all k ∈ K,
P 0
| it will prove | the  | assertion      | of  | the Lemma. |     |             |     |     |     |     |     |
| ------------- | ---- | -------------- | --- | ---------- | --- | ----------- | --- | --- | --- | --- | --- |
| Without       | loss | of generality, |     | assume     | k   | = 1. Define |     |     |     |     |     |
0
|     |     |     |      |     | d i |        |      |      |       |          |     |
| --- | --- | --- | ---- | --- | --- | ------ | ---- | ---- | ----- | -------- | --- |
|     |     |     | v∗ = | ξ · | (i  | ∈ V ), | v∗ = | v (i | ∈ V , | k ̸= 1). |     |
|     |     |     | i    | 1   |     | 1      | i    | i    | k     |          |     |
|     |     |     |      | D   | 1   |        |      |      |       |          |     |
v∗ (v∗)
First, the feasibility of = has to be shown. The feasibility of v = (v i ) implies
i
|     |     | 0   | ≤ ξ ≤ | D   | (k ∈ K), | ξ   | ≤ Q | (k ∈ K), |     | ξ ≤ C, |     |
| --- | --- | --- | ----- | --- | -------- | --- | --- | -------- | --- | ------ | --- |
|     |     |     | k     | k   |          | k   |     |          |     | k      |     |
k∈K
X
and hence
d
|     |     |     | v∗  |        |       | v∗   |       | i   |        |          |     |
| --- | --- | --- | --- | ------ | ----- | ---- | ----- | --- | ------ | -------- | --- |
|     |     |     |     | ≥ 0 (i | ∈ V 1 | ), ≤ | D 1 · | =   | d i (i | ∈ V 1 ), |     |
|     |     |     | i   |        |       | i    |       | D   |        |          |     |
1
as well as
D
|     |     |     |     |     | v∗  |       | 1   |       |     |     |     |
| --- | --- | --- | --- | --- | --- | ----- | --- | ----- | --- | --- | --- |
|     |     |     |     |     |     | = ξ 1 | · = | ξ 1 ≤ | Q   |     |     |
|     |     |     |     |     |     | i     | D   |       |     |     |     |
1
i ∈V1
X
and
v∗
|     |     |     |       | = ξ | +        | v = | ξ + | ξ    | =    | ξ ≤ C. |     |
| --- | --- | --- | ----- | --- | -------- | --- | --- | ---- | ---- | ------ | --- |
|     |     |     |       | i 1 |          | i   | 1   | k    |      | k      |     |
|     |     |     | i ∈Vc |     | i∈ Vc\V1 |     |     | k̸=1 | k ∈K |        |     |
|     |     |     | X     |     | X        |     |     | X    | X    |        |     |
1

Therefore v∗ is feasible. Now consider the objective function. The first term of
λ
(d −v )+ |d v −d v |
i i i j j i
D
i
X
∈Vc i
X
∈Vcj
X
∈Vc
is identical for v and v∗, since
v = ξ = v∗.
i k i
i
X
∈Vc k
X
∈K i
X
∈Vc
It remains to show that
|d v −d v | ≥ |d v∗−d v∗|. (1.1)
i j j i i j j i
i
X
∈Vcj
X
∈Vc i
X
∈Vcj
X
∈Vc
Set V¯ = V \V , decompose the l.h.s. of (1.1) into three terms A +A +A with
1 c 1 1 2 3
A = |d v −d v |, A = 2· |d v −d v |, A = |d v −d v |,
1 i j j i 2 i j j i 3 i j j i
i
X
∈V1j
X
∈V1 i
X
∈V1jX∈V¯
1
iX∈V¯ 1jX∈V¯
1
and decompose the r.h.s. of (1.1) into analogously defined terms A∗+A∗+A∗, replacing v by v∗
1 2 3 i i
(i ∈ V ). Because of v = v∗ for i ∈ V¯ , it is obvious that A = A∗. Furthermore,
c i i 1 3 3
d d
A∗ = |d ·ξ · j −d ·ξ · i | = 0,
1 i 1 D j 1 D
1 1
i
X
∈V1j
X
∈V1
so A ≥ A∗. It remains to show that A ≥ A∗, i.e., that
1 1 2 2
|d v −d v | ≥ |d v −d v∗| (1.2)
i j j i i j j i
i
X
∈V1jX∈V¯
1
i
X
∈V1jX∈V¯
1
(note that v∗ = v for j ∈ V¯ ). It suffices to show that for each fixed j ∈ V¯ , the inequality
j j 1 1
|d v −d v | ≥ |d v −d v∗| (1.3)
i j j i i j j i
i
X
∈V1 i
X
∈V1
holds. Division of (1.3) by d and setting δ = d ·
vj
transforms (1.3) into the equivalent
j i,j i dj
representation
|δ −v | ≥ |δ −v∗|. (1.4)
i,j i i,j i
i
X
∈V1 i
X
∈V1
For all i ∈ V ,
1
v∗ d d d
i = ξ i · j = ξ j = ξ / δ ,
1 1 1 s,j
δ D d v D v
i,j 1 i j 1 j
s
X
∈V1
2

anexpressionwhichisactuallyindependentofi. Substitutingforv∗ bymeansofthelastequation,
i
we get
ξ ξ
|δ −v∗| = δ −δ · 1 = δ 1− 1
i X ∈V1 i,j i i X ∈V1 (cid:12) (cid:12) i,j i,j s∈V1 δ s,j(cid:12) (cid:12) i X ∈V1 i,j (cid:12) (cid:12) s∈V1 δ s,j(cid:12) (cid:12)
(cid:12) (cid:12) (cid:12) (cid:12)
(cid:12) P (cid:12) (cid:12) P (cid:12)
(cid:12) (cid:12) (cid:12) (cid:12)
ξ
1
= 1− δ = δ −ξ = (δ −v ) ≤ |δ −v |.
i,j i,j 1 i,j i i,j i
(cid:12) (cid:12) s∈V1 δ s,j(cid:12) (cid:12)  i X ∈V1  (cid:12) (cid:12) (cid:12) i X ∈V1 (cid:12) (cid:12) (cid:12) (cid:12) (cid:12) (cid:12) i X ∈V1 (cid:12) (cid:12) (cid:12) i X ∈V1
(cid:12) (cid:12)
(cid:12) P (cid:12)   (cid:12) (cid:12) (cid:12) (cid:12)
Thus (1.4)(cid:12)is shown, and(cid:12)the proof is com(cid:12)plete. (cid:12) (cid:12) (cid:12)
(cid:12) (cid:12) (cid:12) (cid:12)
2 Proof of Proposition 1
For each k, by the assumption D /D ≤ Q/C, solution ξ = (ξ ) given by
k k
C
ξ = ·D (k ∈ K)
k k
D
satisfies ξ = C·(D /D) ≤ Q, and because of C ≤ D, also ξ ≤ D holds. Moreover, ξ =
k k k k k∈K k
C ≤ C. Together this shows that ξ is feasible w.r.t. the constraint
P
0 ≤ ξ ≤ min(Q,D ) ∀k, ξ ≤ C.
k k k
k∈K
X
Furthermore, ξ clearly minimizes the part D− ξ of the objective function
k k
P
λ
D− ξ + |D ξ −D ξ | (2.1)
k ℓ k k ℓ
D
k k∈Kℓ∈K
X X X
and the second part λ |D ξ −D ξ | of this objective function becomes zero, which
D k∈K ℓ∈K ℓ k k ℓ
is minimal as well. This completes the proof.
P P
3 Proof of Proposition 2
Without loss of generality, suppose that the condition Dk > Q is satisfied for k = 1, i.e.,
D C
D1 > Q. Let ξ be an optimal solution of (22) - (23), presented in the main text. Assume that
D C
the statement of the proposition is false, i.e., ξ < Q. We show that a contradiction follows.
1
First of all, it is shown that ξ < C: Suppose ξ = C. Then, since ξ ≤ C, it
1 1 k∈K k
follows that ξ = 0 for all k > 1, so we are dealing with the solution ξ = (C,0,...,0). Define
k P
ξ′ = (ϵ,C −ϵ,0,...,0). For sufficiently small ϵ > 0, solution ξ′ is feasible again, and it is better
3

D¯
| than | solution | ξ: With |     | =   | D , |     |     |     |     |     |     |     |     |
| ---- | -------- | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|      |          |         |     | ℓ>2 | ℓ   |     |     |     |     |     |     |     |     |
P
2λ
ψ(ξ′)
|     |     | =   | D−C | +   | · |D | 1 (C −ϵ)−D |     | 2 ϵ|+ | |D ℓ | ϵ|+ | |D ℓ (C −ϵ)| |     |     |
| --- | --- | --- | --- | --- | ---- | ---------- | --- | ----- | ---- | --- | ------------ | --- | --- |
D
|     |     |     |     |     | (   |     |     |     |     |       |     | )   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- |
|     |     |     |     |     |     |     |     | X   | ℓ>2 | X ℓ>2 |     |     |     |
2λ
+D¯)C
|     |     |     |     | = D−C | +   | [(D | 1   | −(D | 1 +D | 2 )ϵ], |     |     |     |
| --- | --- | --- | --- | ----- | --- | --- | --- | --- | ---- | ------ | --- | --- | --- |
D
which is strictly decreasing with growing ϵ, so ψ(ξ′) < ψ(ξ) in contradiction to the optimality of
| ξ.  | This shows | ξ < | C. Distinguish |     | now | two | cases: |     |     |     |     |     |     |
| --- | ---------- | --- | -------------- | --- | --- | --- | ------ | --- | --- | --- | --- | --- | --- |
1
Case (i): ξ < C (total delivery amount is less than the total supply). Set ξ′ =
k
k∈K
(ξ + ϵ,ξ ,ξ ,...,ξ ). Because of ξ < C, this is a feasible solution, provided that ϵ > 0 is
| 1   | 2   | 3 P | m   |     |     | 1   |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
sufficiently small, and that ξ is not already identical to the upper bound min(Q,D ). However,
|     |     |     |     | 1   |     |     |     |     |     |     |     | 1   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
the latter can be excluded: because of ξ < Q by assumption, ξ = min(Q,D ) could only
|     |     |     |     |     |     | 1   |     |     |     | 1   |     | 1   |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
be the case if min(Q,D ) = D and hence D ≤ Q. By D /D > Q/C, however, we have
|     |     |     |     | 1   | 1   |     | 1   |     |     | 1   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
ξ′
| D   | > (D/C)Q | ≥   | Q. So | is feasible |     | for small | ϵ.  |     |     |     |     |     |     |
| --- | -------- | --- | ----- | ----------- | --- | --------- | --- | --- | --- | --- | --- | --- | --- |
1
We use the following general property (expressed in costs rather than benefits) of the Gini-
based social welfare function I adopted in this paper: Suppose that I is applied to the costs c of
i
|     |     |     |     |     |     |     |     |     |     |     | )andc′ | (c′,...,c′ |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------ | ---------- | --- |
individualsi ∈ I = {1,...,N},andconsidertwocostvectorsc = (c 1 ,...,c N = )
|     |     |     |     |     |     |     |     |     |     |     |     |     | 1 N |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
with c = c′ (i ̸= i ) and c < c′ . Then I[c′] is strictly smaller (i.e., better) than I[c].
|     | i   | i   | 0   | i0  | i0  |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Note that strict monotonicity is asserted here, which requires a justification. As an OWA,
|     |     |     |     |     |     |     |     | N   | c(i), | c(1) | c(2) | c(N) |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- | ---- | ---- | ---- | --- |
measure I can be represented in the form I[c] = q i where ≤ ≤ ... ≤ is the
i=1
sequence of cost values c sorted in non-descending order, and the weights q ≤ q ≤ ... ≤ q are
|     |     |     |     | i   |     |     | P   |     |     |     | 1   | 2   | N   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
non-descending constants specific to the OWA function. For our generalized Gini measure,
|     |     |     |     | 2     | N        |         |     |          |               |     |     |     |     |
| --- | --- | --- | --- | ----- | -------- | ------- | --- | -------- | ------------- | --- | --- | --- | --- |
|     |     |     |     | q i = |          | +λ(2i−N | −1) |          | (i = 1,...,N) |     |     |     |     |
|     |     |     |     | N2    | 2        |         |     |          |               |     |     |     |     |
|     |     |     |     |       | (cid:26) |         |     | (cid:27) |               |     |     |     |     |
(see the Online Supplement to Mostajabdaveh et al. (2019)). It is easy to see that if q > 0 for
i
all i, then the claimed strict monotonicity property holds. Now, for 0 ≤ λ ≤ 1/2,
|     |       |          |       | 1      |     | N −1 | 1      |     | 2λ  | 2λ  |      |     |     |
| --- | ----- | -------- | ----- | ------ | --- | ---- | ------ | --- | --- | --- | ---- | --- | --- |
|     |       |          | q     | = −2λ· |     | =    | (1−2λ+ |     | )   | ≥   | > 0, |     |     |
|     |       |          | 1     | N      |     | N2   | N      |     | N   | N2  |      |     |     |
| and | hence | also q > | 0 for | all i. |     |      |        |     |     |     |      |     |     |
i
Applied to benefits v instead of costs c = d −v , the above result says that if the benefit
|     |     |     |     | i   |     | i   | i   | i   |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
of some individual is increased, leaving the benefits of the other individuals unchanged, then the
evaluation by I is strictly improved (i.e., decreased). Successive application to each individual in
V immediately yields ψ(ξ′) < ψ(ξ), in contradiction to the optimality of ξ.
1
Case (ii): ξ k = C (total delivery amount is equal to the total supply). Since ξ 1 < C,
k∈K
P
4

there must be some k ∈ K \ {1} for which ξ > 0. We choose that k ∈ K \ {1} for which
k
ξ k /D k is maximal; in other words, we look for the “best off” area V k for which the delivered
supply per individual is at a maximum. Without loss of generality, assume that the route with
Setξ′
maximaldelivery-to-demandratioisk = 2. = (ξ +ϵ,ξ −ϵ,ξ ,ξ ,...,ξ ). Forϵsufficiently
|     |     |     |     |     |     |     |     | 1   | 2   | 3   | 4 m |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
small, it is ensured that the solution ξ′ is feasible; this would only be wrong if we would have
ξ = min(Q,D ), such that ξ could not be increased anymore. However, ξ = min(Q,D ) can
| 1   |     | 1   |     |     | 1   |     |     |     |     |     | 1   |     | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
ξ′
| be  | excluded | as  | in case | (i) above. | So, | again, | is feasible |     | for small | ϵ.  |     |     |     |
| --- | -------- | --- | ------- | ---------- | --- | ------ | ----------- | --- | --------- | --- | --- | --- | --- |
Observenowthatξ /D < ξ /D : Supposethiswouldnotbetrue. Thenfromξ /D ≥ ξ /D ,
|     |     |     |     | 1 1 | 2   | 2   |     |     |     |     |     | 1 1 | 2 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
even ξ /D ≥ ξ /D for all k would follow. However, because of D /D > Q/C, this would entail
|     | 1   | 1   | k k |     |     |     |     |     |      | 1   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | --- |
|     |     |     |     |     | ξ   | ξ   | Q   | C   |      |     |     |     |     |
|     |     |     |     |     | k   | 1   |     |     |      |     |     |     |     |
|     |     |     |     |     |     | ≤ < | <   |     | ∀k ∈ | K,  |     |     |     |
|     |     |     |     |     | D   | D   | D   | D   |      |     |     |     |     |
|     |     |     |     |     | k   | 1   | 1   |     |      |     |     |     |     |
and therefore
|     |     |     |     |     | C   |      |     |     | C   |      |     |     |     |
| --- | --- | --- | --- | --- | --- | ---- | --- | --- | --- | ---- | --- | --- | --- |
|     |     |     |     | ξ < | D   | ∀k ∈ | K,  | ξ   | <   | ·D = | C,  |     |     |
|     |     |     |     | k   |     | k    |     | k   |     |      |     |     |     |
|     |     |     |     |     | D   |      |     |     | D   |      |     |     |     |
k∈K
X
| in  | contradiction |     | to the | assumption |     | of case (ii). |     |     |     |     |     |     |     |
| --- | ------------- | --- | ------ | ---------- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- |
Now, we apply the Pigou-Dalton Principle of Transfers (PDPT) (Moulin (2004)). It states
that for a proper inequity-averse evaluation function, a transfer of a sufficiently small amount
e > 0 from a richer individual to a poorer individual results in a strict improvement of the
inequity-averse evaluation function (cf. Weymark (2003), Fleurbaey et al. (2006)). Because of
ξ /D > ξ /D , the individuals in V are richer than those in V . The generalized Gini function
| 2   | 2   | 1 1 |     |     |     | 2   |     |     |     | 1   |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
used by us satisfies the PDPT. Therefore, the transfer of the quantity ϵ from V 2 to V 1 improves
theobjectivefunction, i.e.,ψ(ξ′) < ψ(ξ), soξ cannotbeoptimalincase(ii)either. Thiscompletes
the proof.
| 4   | Proof | of  | Corollary |     | 1   |     |     |     |     |     |     |     |     |
| --- | ----- | --- | --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|     |       |     |           | Dk  |     | Q   |     |     |     |     |     |     |     |
According to Prop. 2, if ≥ then ξ = Q and CD ≤ ξ ≤ D does not hold. In case
|     |     |     |     | D   |     | C k |     |     | D k | k   | k   |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dk  | Q,  |     |     |     |     |     |     |     | CD  | C′  |     |     |     |
< according to Algorithm A.1, ξ k will be equal to k or D′ D k . We can observe that any
| D   | C   |     |     |     |     |     |     |     | D   |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
C′
value of calculated during the algorithm is larger than C. This shows the assertion.
|     |                 | D′  |     |          |     |     |     |     | D   |     |     |     |     |
| --- | --------------- | --- | --- | -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5   | Multi-objective |     |     | approach |     |     |     |     |     |     |     |     |     |
We use the augmented ϵ-constraint method by Mavrotas and Florios (2013), which augments
the main objective function by subtracting the normalized slack variable of the added constraint.
| The | augmented |     | ϵ-constraint | method |     | transforms | the | problem | to  |     |     |     |     |
| --- | --------- | --- | ------------ | ------ | --- | ---------- | --- | ------- | --- | --- | --- | --- | --- |
s
|     |     |     |     | min{f | (x)−γ | ·   | : f (x)+s |     | = ϵ, | x ∈ X} |     |     | (5.1) |
| --- | --- | --- | --- | ----- | ----- | --- | --------- | --- | ---- | ------ | --- | --- | ----- |
|     |     |     |     |       | 1     |     | 2         |     |      |        |     |     |       |
θ
5

where γ is a small machine precision constant, θ = fmax−fmin is the range of f (x) values, and
|       |                  |        |     | 2   | 2   |     | 2   |
| ----- | ---------------- | ------ | --- | --- | --- | --- | --- |
| s ≥ 0 | is a nonnegative | slack. |     |     |     |     |     |
To adopt this approach, we choose our inequity measure as the main objective function and
use the total traveling time objective for the ϵ-constraint, i.e., we interchange the two objective
functions in the main text, Subsection 3.1, such that now f = z and f = z . The reason for the
|     |     |     |     |     | 1   | 2 2 | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- |
interchange is that it is computationally easier to handle the more complicated fairness-related
objective function under formally simple constraints than, vice versa, a formally simple objective
function under more complicated constraints. Note that this has only computational relevance
and does not have any impact on the mutual rank of the two objective functions.
The optimal (i.e., minimal) value of the problem considering only the total travelling time
objective yields fmin. To save runtime, we combine the augmented ϵ-constraint method with the
2
adaptive ϵ-constraint approach: We start with the computation of the minimal solution x∗ of the
1
|     |     |     |     | fmax |     | (x∗). |     |
| --- | --- | --- | --- | ---- | --- | ----- | --- |
problem with f as the objective function and set and ϵ equal to f To find the Pareto
|     | 1   |     |     | 2   |     | 2 1 |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
front, we then iteratively decrease the value of ϵ from fmax to fmin. At each iteration, we solve
|     |     |     |     |     | 2   | 2   |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
the model (5.1) with a fixed bound ϵ to obtain the optimal solution xˆ , and set then ϵ equal to
1
f (xˆ )−δ, where δ is a small step size, ensuring in this way that the previous solution is excluded.
2 1
| 6   | Mathematical | model | of the     | pricing | problem |     |     |
| --- | ------------ | ----- | ---------- | ------- | ------- | --- | --- |
|     |              |       | π1 π2, π3, | π4      | π5      |     |     |
Let us define the dual variables , and corresponding to the constraints (28),
i,j i
(29), (30), (31) and (32) in the main paper, respectively. The reduced cost for variable y can be
r
| calculated | as follows: |     |     |     |     |     |     |
| ---------- | ----------- | --- | --- | --- | --- | --- | --- |
γ
|     |        | qr qr)π1 | −trπ2− |       | π3−π4− | (π5+1)qr | tr. |
| --- | ------ | -------- | ------ | ----- | ------ | -------- | --- |
|     | c = −  | (d −d    |        |       | a      |          | +   |
|     | r      | j i i    | j i,j  |       | ir i   |          | i θ |
|     | i ∈Vcj | ∈Vc      |        | i ∈Vc |        | i∈V      |     |
|     | X      | X        |        | X     |        | X        |     |
The following variables describe a solution to the pricing problem: The binary variable x i,j
attains the value one if and only if edge (i,j) is used by the vehicle. The binary variable a
i
indicates whether demand point i is visited by the vehicle or not, and q is the amount of delivery
i
6

to the node i. The mathematical formulation of the subproblem is presented below.
γ
min − π¯1 (d q −d q )− (π¯2− )t x − π¯3a −π¯4− (π¯5+1)q (6.1)
|     |     |     | i,j | j i | i j |     |     |     | i,j i,j | i i |     | i   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ------- | --- | --- | --- |
θ
|     |      | i X ∈Vcj X ∈Vc |     |     |     | (i X ,j)∈A |     |     |     | i X ∈Vc | i X ∈Vc |       |
| --- | ---- | -------------- | --- | --- | --- | ---------- | --- | --- | --- | ------- | ------- | ----- |
|     | s.t. | t              | x   | ≤ Ψ |     |            |     |     |     |         |         | (6.2) |
|     |      | i,j            | i,j |     |     |            |     |     |     |         |         |       |
(i,j)∈A
X
|     |     | x   | = 1 |     |     |     |     |     |     |     |     | (6.3) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- |
0,i
i ∈Vc
X
|     |     | x   | =   | 1   |     |     |     |     |     |     |     | (6.4) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----- |
i,n+1
i ∈Vc
X
|     |       | x   | −     | x = | 0,  | ∀i ∈ | V   |     |     |     |     | (6.5) |
| --- | ----- | --- | ----- | --- | --- | ---- | --- | --- | --- | --- | --- | ----- |
|     |       | i,j |       | j,i |     |      | c   |     |     |     |     |       |
|     | j ∈Vc |     | j ∈Vc |     |     |      |     |     |     |     |     |       |
|     | X     |     | X     |     |     |      |     |     |     |     |     |       |
|     |       | x   | = a   | ∀i  | ∈ V |      |     |     |     |     |     | (6.6) |
|     |       | i,j | i     |     | c   |      |     |     |     |     |     |       |
j ∈Vc
X
|     |         | x     | ≤   |         | a , | ∀S  | ⊂ V ,∀k | ∈ S |     |     |     | (6.7) |
| --- | ------- | ----- | --- | ------- | --- | --- | ------- | --- | --- | --- | --- | ----- |
|     |         |       | i,j |         | i   |     | c       |     |     |     |     |       |
|     | i∈S,j∈S |       |     | i∈S,i≠ | k   |     |         |     |     |     |     |       |
|     |         | X     |     | X       |     |     |         |     |     |     |     |       |
|     | q       | ≤ d a | ,   | ∀i ∈    | V   |     |         |     |     |     |     | (6.8) |
|     | i       | i     | i   |         | c   |     |         |     |     |     |     |       |
|     |         | q i ≤ | Q   |         |     |     |         |     |     |     |     | (6.9) |
i ∈Vc
X
|     | x   | ∈ {0,1}, |      | ∀i,j   | ∈ V |     |     |     |     |     |     |        |
| --- | --- | -------- | ---- | ------ | --- | --- | --- | --- | --- | --- | --- | ------ |
|     | i,j |          |      |        | c   |     |     |     |     |     |     |        |
|     | a   | ∈ {0,1}, |      | ∀i ∈ V |     |     |     |     |     |     |     |        |
|     | i   |          |      |        | c   |     |     |     |     |     |     |        |
|     | q i | ≥ 0,     | ∀i ∈ | V c    |     |     |     |     |     |     |     | (6.10) |
Objective function (6.1) is the reduced cost of a route-delivery (column) in RMP. Note that
π¯1 , π¯2, π¯3, π¯4 and π¯5 are constant values given by the dual solution of the RMP. Constraint (6.2)
| i,j |     | i   |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
ensures that the route length does not exceed the specified maximum route length. Constraints
(6.4) and (6.3) make sure that the route starts at the depot and ends at the depot. The balance
between incoming and outgoing flow for each shelter is ensured by Eq. (6.5). Constraint (6.6)
specifies the relation between a i and x i,j variables such that if node i is not visited in the route,
then all variables x , (j ∈ V ) should be zero. Subtour elimination is enforced by inequality (6.7)
|     |     |     | i,j |     | c   |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
which is adopted from Feillet et al. (2005) for the TSP with profit problem. The delivery amount
to node i is limited by its demand d i , which is guaranteed by constraint (6.8). Constraint (6.9)
| restricts |        | the total | delivery |       | amounts   | in  | a route | by the | vehicle | capacity. |     |     |
| --------- | ------ | --------- | -------- | ----- | --------- | --- | ------- | ------ | ------- | --------- | --- | --- |
| 7         | Impact |           | of       | total | traveling |     | time    | on     | equity  |           |     |     |
We select the solution of only minimizing the total traveling time as the reference solution.
For each non-dominated solution, we calculate the percentage of total traveling time increase
7

and IAAF decrease compared to the instance’s reference solution. To draw a general insight, we
combine all data points obtained from instances of the same type, which produces the four plots
presented in Fig 7.1. Points below the continuous line show the non-dominated solutions where
the percentage of increase in total traveling time is smaller than the percentage of improvement
in IAAF.
(a) Instances of type A (b) Instances of type T
(c) Instances of type VT (d) Instances of type VTL
Figure 7.1: Improvement of IAAF by increasing the total traveling time
In typeA instances, IAAF is significantly improved bya slight increase intotal traveling time.
This does not hold in instances of type T but many points are below the straight line. On the
contrary, for instances of types VT and VTL, most of the points are above the straight line (see
Fig. 7.1c and Fig. 7.1d), which means that a larger amount of the total traveling time should
be sacrificed. Finally, as the instances become more restricted regarding vehicle capacity and
maximum route length, the improvement in IAAF becomes smaller and harder to achieve.
8

8 GRASP heuristic for the pricing problem
A solution to the pricing problem, and thus also the output of our GRASP algorithm, consists
of two parts, a single vehicle route that visits a subset of nodes, and a vector of delivery quantities
to the visited nodes. The constructive phase of our GRASP adaptation starts with sorting the
nodes according to a score and selecting one node randomly from a truncated list RCL of nodes.
Then a route that only visits the chosen node is created.
Tocreatethenodeselectionmeasure,weuseaproxyonthecontributionofnodesonthepricing
problemobjectivefunction(B.1). Sincewecannotdecideontheq variablesbeforeknowingwhich
i
nodes are selected, we consider the objective value change for a unit increase in delivery quantity
q in our node score measure. Following this approach, we set q = 1, ∀i ∈ V and try to separate
i i c
the pricing problem objective (B.1) for every node i. Note that the second term in the objective
cannot be written for each node separately, thus we ignore it in our heuristic measure. The node
scores are calculated as follows: σ(i) = − π¯1 −π¯1 d −π¯3 −(π¯5 +1), ∀i ∈ V . The
j∈Vc ij ji j i c
list RCL is created such that RCL= {i|σ(i) ≤ α·σ(cid:16)min}, wh(cid:17)ere α is a parameter that controls the
P
size of the list, and σmin is the minimum node score. The heuristic selects one node from RCL
uniformly at random. Each possible insertion of a node is evaluated according to the reduced cost
of the route-delivery (see below). The node will be inserted to the best position for which the
insertion does not violate the vehicle route length constraint. To calculate the reduced cost of any
insertion, we obtain the delivery amounts by using Algorithm 3.3. The heuristic updates the RCL
list by removing the previously selected nodes and repeating the above steps. This is continued
until none of the remaining nodes can be inserted feasibly into the route, or all of them have a
non-negative value. As a result, we obtain an incumbent solution which will be improved in the
second phase. Algorithm 3.1 shows the detailed steps of the constructive phase of our GRASP
heuristic.
9

Algorithm 3.1 GRASP to solve pricing problem: Constructive phase
Input: Vc,Ψ,Dualvariables,σ(i).
Output: Oneroute-delivery
Createanemptyroute,r¯←[0,n+1].
whileany(σ(i)<0,∀i∈Iun)andIun̸=∅do
RCL={i∈Iun|σ(i)≤α×σmin}.
Select¯irandomlyfromRCL.
CL={}
forpin[allpossibleinsertionpositionsofr¯]do
Buildrouter′ byinserting¯iintor¯atp.
if lengthr′ islessthanorequaltoΨthen
Calculatedeliveryamountsfornodesservedbyr′ withAlgorithm3.3.
Calculatethereducedcostofther′,RC(r′),andstoreinCL.
endif
endfor
if CL̸=∅then
Findtheroute-deliveryinCLwithminimumreducedcost,r′′.
if RC(r′′)≤RC(r)then
Replacer¯withr′′.
endif
endif
Remove¯ifromIun
endwhile
Returnroutedeliveryr¯
Inthesecondphase, weimprovetheincumbentsolutionbyaLocalSearchprocedurebasedon
neighborhoods defined by two types of moves: Let us denote by Iun the set of nodes that are not
visitedbythecurrentroute. Thefirstmove,Exchange,exchangesonenodefromIun withonenode
from the current vehicle route. The other move, Insertion, inserts one node from Iun to the best
possible position in the current route, given that the insertion is feasible regarding the maximum
route length constraint. At each iteration, our heuristic explores all possible Exchange moves
and accepts the one with the maximum improvement. With the updated incumbent solution,
the heuristic evaluates all possible Insertion moves, accepts the best one, and moves on to the
next iteration. We terminate the procedure when no further improvement can be found anymore.
Duringthealgorithm, westoreeverysolutionwithanegativereducedcostandusethesesolutions
as new columns in the column generation. The pseudocode of the improvement phase of our
GRASP heuristic is presented by Algorithm 3.2.
10

Algorithm 3.2 GRASP to solve pricing problem: Improvement phase
Input: Vc,Ψ,Dualvariables,Aninitialroute-deliveryr¯.
Output: Asetofroute-deliverieswithnegativereducedcostR¯.
DefineI(r¯)asthesetofnodes(exceptdepot)visitedbyr¯.
whileImprovementsarefoundinpreviousiterationdo
Iun=Vc\I(r¯),CL={}.
fori∈Iun do
forj∈I(r¯)do
Buildr′ byreplacingiwithj inr¯.
if lengthr′ islessthanorequaltoΨthen
Calculatethereducedcostofr′,RC(r′),andstoreinCLifRC(r′)≤0.
endif
endfor
endfor
if CL̸=∅then
R¯=R¯SCL.
Replacer¯withtheroute-deliverywithminimumreducedcostinCL.
endif
Iun=Vc\I(r¯),CL={}.
fori∈Iun do
forpin[allpossibleinsertionpositionsofr¯]do
Buildrouter′ byinserting¯iintor¯atp.
if lengthr′ islessthanorequaltoΨthen
Calculatethereducedcostofr′ RC(r′),andstoreinCLifRC(r′)≤0.
endif
endfor
endfor
if CL̸=∅then
R¯=R¯SCL.
Replacer¯withtheroute-deliverywithminimumreducedcostinCL.
endif
endwhile
ReturnR¯.
To evaluate a considered move during the GRASP heuristic, we decide first on the delivery
quantities to each node visited by the route, which creates a route-delivery. Then we calculate
the reduced cost associated with a move using the pricing problem objective function. We use
a simple algorithm to calculate delivery amounts. The algorithm presented in Algorithm 3.3 is
guaranteed to find the optimal delivery amounts in the pricing problem for a given route so that
only the routing part is solved heuristically. Let us assume the vehicle route r¯is given, and V is
r¯
the set of nodes that this route serves. Optimality of the deliveries with respect to the objective
function (B.1) is seen as follows:
11

For a given route r¯that visits the nodes in V , the pricing problem reduces to
r¯
|     |     |     | min | −        | π¯1   | (d q | −d q )−(π¯5+1) |          | q   | (8.1) |
| --- | --- | --- | --- | -------- | ----- | ---- | -------------- | -------- | --- | ----- |
|     |     |     |     |          | i,j   | j i  | i j            |          | i   |       |
|     |     |     |     | i X ∈Vcj | X ∈Vc |      |                | i X ∈Vr¯ |     |       |
d
|     |     |     |     | q = | j q , ∀i | ∈ V | ,j ∈ V |     |     | (8.2) |
| --- | --- | --- | --- | --- | -------- | --- | ------ | --- | --- | ----- |
|     |     |     |     | j   | i        | c   | c      |     |     |       |
d
i
C
|     |     |     |     |     | d ≤ | q +Cz |     |     |     | (8.3) |
| --- | --- | --- | --- | --- | --- | ----- | --- | --- | --- | ----- |
|     |     |     |     |     | i   | i     |     |     |     |       |
D
|     |     |     |     | i ∈Vr¯ | i ∈Vr¯ |     |     |     |     |     |
| --- | --- | --- | --- | ------ | ------ | --- | --- | --- | --- | --- |
|     |     |     |     | X      | X      |     |     |     |     |     |
C
|     |     |     |     |     | d ≤ Q+Cz |     |     |     |     | (8.4) |
| --- | --- | --- | --- | --- | -------- | --- | --- | --- | --- | ----- |
|     |     |     |     | D   | i        |     |     |     |     |       |
i ∈Vr¯
X
|     |     |     |     |     | q ≥ Qz |     |     |     |     | (8.5) |
| --- | --- | --- | --- | --- | ------ | --- | --- | --- | --- | ----- |
i
i ∈Vr¯
X
|     |     |     |     |     | q ≤ Q |     |     |     |     | (8.6) |
| --- | --- | --- | --- | --- | ----- | --- | --- | --- | --- | ----- |
i
i ∈Vr¯
X
|               |          |     |           | 0 ≤          | q ≤ d ,   | ∀i ∈ V |              |     |          | (8.7) |
| ------------- | -------- | --- | --------- | ------------ | --------- | ------ | ------------ | --- | -------- | ----- |
|               |          |     |           |              | i i       |        | r¯           |     |          |       |
|               |          |     |           | q =          | 0, ∀i ∈   | V \V   |              |     |          | (8.8) |
|               |          |     |           | i            |           | c      | r¯           |     |          |       |
| The objective | function |     | can       | be rewritten | as        |        |              |     |          |       |
|               |          |     |           | π¯1          |           |        | π¯1 −(π¯5+1) |     |          |       |
|               |          |     | −         |              | d j q i + |        | d i q j      |     | q i .    |       |
|               |          |     |           |              | i,j       |        | i,j          |     |          |       |
|               |          |     | i X ∈Vr¯j | X ∈Vc        | i X ∈Vcj  | X ∈Vr¯ |              |     | i X ∈Vr¯ |       |
We denote κ as the coefficient of variable q in the above objective which for a specificˆi ∈ V
|          |     | i   |     |     |     | ˆi  |     |     |     | r¯  |
| -------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| computes | as  |     |     |     |     |     |     |     |     |     |
κ = − π¯1 d + π¯1 d −(π¯5+1) = −(π¯5+1)− (π¯1 −π¯1 )d , (8.9)
|     | ˆi  |       | ˆi,j | j     | i,ˆi i |     |     |       | ˆi,j j,ˆi j |     |
| --- | --- | ----- | ---- | ----- | ------ | --- | --- | ----- | ----------- | --- |
|     |     | j ∈Vc |      | i ∈Vc |        |     |     | j ∈Vc |             |     |
|     |     | X     |      | X     |        |     |     | X     |             |     |
\{ˆi}
Using equation (8.2) we can transform the problem (8.1)-(8.8) by substituting q j , j ∈ V r¯
with q d /d . This turns the above optimization problem into a continuous optimization problem
| ˆi j | ˆi  |     |     |     |     |     |     |     |     |     |
| ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
with one bounded variable. Variable q has its optimal value on its lower or upper bound. Thus,
ˆi
we can solve the problem to optimality by the greedy algorithm presented in Algorithm 3.3.
12

| Algorithm                      | 3.3 Algorithm                                    | to obtain              | the delivery amounts |     |
| ------------------------------ | ------------------------------------------------ | ---------------------- | -------------------- | --- |
| Input: Aroute-deliveryr¯,di,κi |                                                  | (computedby(8.9)),C,Q. |                      |     |
| Output:                        | Route-deliveryr¯withnewdeliveryamountsqi,∀i∈Vr¯. |                        |                      |     |
| Dr¯=P                          | di.                                              |                        |                      |     |
i∈Vr¯
ˆi=argmin{di|i∈Vr¯}.
Q
| if Dr¯ ≥ | then   |     |     |     |
| -------- | ------ | --- | --- | --- |
| D        | C      |     |     |     |
| q =dˆi   | Q/Dr¯. |     |     |     |
els e ˆi
| Calculatethecoefficientofqˆi |     | intheobjectivefunction,cˆ=P |     | κidi/dˆi . |
| ---------------------------- | --- | --------------------------- | --- | ---------- |
i∈Vr¯
if cˆ<0then
| q =min{dˆi | ,dˆi Q/Dr¯}. |     |     |     |
| ---------- | ------------ | --- | --- | --- |
els e ˆi
| qˆii = | dˆi C/D. |     |     |     |
| ------ | -------- | --- | --- | --- |
| end f  |          |     |     |     |
endif
forothernodesiinVr¯\{ˆi}do
| qi = qˆi | di/dˆi |     |     |     |
| -------- | ------ | --- | --- | --- |
end f or
Returnroute-deliveryr¯withnewdeliveryamountsqi.
| 9 Tabu | Search | algorithm | to create | initial columns |
| ------ | ------ | --------- | --------- | --------------- |
The parallel variant of the CW algorithm starts with vehicle routes containing only the depot
andonecustomer. Routesaremergedtolargerroutesinastep-by-stepmanner. Ateachstep, the
cost savings of merging all pairs of routes are calculated, and a feasible merger with the highest
savings is implemented. The algorithm is repeated until none of the remaining mergers is feasible.
A merger is considered feasible only if the length of the resulting route is less than Ψ. We adapt
the CW heuristic to create solutions with load-balanced routes. We abandon the vehicle capacity
constraint and assume that route feasibility only depends on maximum route length. We adapted
the CW algorithm to our problem by an extension of the saving cost computation: instead of
considering only the changes in route lengths, we also take the effect of joining two routes on
Gini’s mean absolute difference into account. For the sake of brevity, we omit the details.
We continue merging routes until we can not find any feasible merger, even if the saving has a
negative value. Thus, the CW heuristic tries to minimize the number of vehicles. The CW heuris-
ticalwaysensuresthefeasibilityoftheroutesregardingthemaximumlengthΨ,butthenumberof
createdroutesmaybylargerthanm,orthetotaltravelingtimemayexceedϵ. Asthenextstep,we
applytheLin-Kernighanheuristic(seeLinandKernighan(1973)),oneofthemosteffectiveheuris-
ticstosolvetheTSP,toeachrouteinordertoreducetheroutelength. Weusearecentimplemen-
tation of the algorithm, LKH-2.0.9, accessible at http://webhotel4.ruc.dk/ keld/research/LKH/.
To create route-deliveries from the set of routes, we employ Algorithm A.1 to find the optimal
| delivery | quantities. |     |     |     |
| -------- | ----------- | --- | --- | --- |
Next, we develop a Tabu Search (TS) heuristic to improve the solution quality while retaining
the solution feasibility. For many years, TS has remained among the most popular algorithms
to solve VRPs, due to its efficiency, flexibility, and simplicity. Please refer to Osman (1993),
Gendreau et al. (1994) and Toth and Vigo (2003) for successful TS designs. Tabu search is
13

an iterative algorithm that starts with an initial solution s and tries to find a better solution by
movingtoaneighborsolutionineachiteration. Theimplementedmovesareconsideredforbidden
for a number of iterations to avoid returning to previous solutions.
We use the neighborhood definition that is generated by a Relocate move, which removes a
node from a route and inserts it to the best possible position in another route. To restrict the
number of possible moves and to accelerate the TS, we use heuristic punning (Toth and Vigo
(2003)). First, for each node, we define the set of nnear nearest neighbors and only insert a node
before or after one of its neighbors. In every iteration, we randomly select a subset of η nodes,
using a uniform probability distribution, and evaluate all candidate moves. A move with the best
fitness value will be accepted if it is not prohibited. We also use the Aspiration Criterion (Glover
(1990)), meaning that we do accept a prohibited move if it improves the best solution found so
far. Theacceptedmoveisthenconsideredprohibitedandwillbekeptinthetabulistforacertain
number of iterations, randomly selected between ω and ω . The algorithm continues until
min max
the number of consecutive iterations without improvement exceeds itNO.
To evaluate the fitness of a new solution s′, first, we decide on the delivery quantities to each
node using Algorithm A.1. Denote by r a route-delivery in set RD(s′), where the latter is the set
of all route-deliveries belonging to solution s′. Then we calculate the fitness F(s′) of solution s′
as follows:
γ
F(s′) = D·I(s′)+ max(0, tr −ϵ)
θ
r∈RD(s′)
X
+νMLR max(0,tr −Ψ)+νNV max(0,|RD(s′)|−m) (9.1)
r∈RD(s′)
X
The first two terms of the above fitness function are calculated according to the SP formu-
lation’s objective function. The third and forth terms act as a penalty cost for a violation of
the constraints on maximum route length and the number of available vehicles, respectively. The
parameters νMLR and νNV are the penalty coefficients for these violations. These parameters
have to be tuned before using the algorithm. Since the primary aim of our TS heuristic is to find
a set of feasible solutions, we use large values for νMLR and νNV.
Algorithm 4.1, which uses Algorithm A.1 as a subprocedure, presents the steps of our TS
heuristic. In the description of Algorithm 4.1, we denote the best solution (e.g., a solution with
the smallest fitness value) found so far by sBS, and the best feasible solution by sBFS. We define
sIN as the incumbent solution and SCA as the set of candidate solutions for the next incumbent
solution; this set consists of neighbor solutions of sIN generated by the Relocate move. A move
(i,k) is defined by the node i that is relocated from its current route to the best position in the
14

|     |     |           |     | Table                                             | 9.1: Parameters |     | for the Tabu | Search heuristic |       |
| --- | --- | --------- | --- | ------------------------------------------------- | --------------- | --- | ------------ | ---------------- | ----- |
|     |     | Parameter |     | Description                                       |                 |     |              |                  | Value |
|     |     | η         |     | Numberofnodesselectedforrelocationineachiteration |                 |     |              |                  | ⌈n⌉   |
⌈n5
|     |     | nnear |     | Numberofnodesconsideredneartoanode |     |     |     |     | ⌉   |
| --- | --- | ----- | --- | ---------------------------------- | --- | --- | --- | --- | --- |
3
Boundsonthenumberofiterations
|     |     | [ωmin,ωmax] |     |     |     |     |     |     | [2,6] |
| --- | --- | ----------- | --- | --- | --- | --- | --- | --- | ----- |
forwhichamoveisprohibited
Maximumnumberofconsecutiveiterations
|     |     | itNO |     |     |     |     |     |     | 20  |
| --- | --- | ---- | --- | --- | --- | --- | --- | --- | --- |
withoutimprovementbeforetermination
νMLR
|     |     |     |     | Coefficientofmaximumroutelengthviolationinfitnessfunction |     |     |     |     | 10 max ti,j |
| --- | --- | --- | --- | --------------------------------------------------------- | --- | --- | --- | --- | ----------- |
(i,j)∈A
νNV
|     |     |     |     | Coefficientofmaximumnumberofvehiclesviolationinfitnessfunction |     |     |     |     | 10 max ti,j |
| --- | --- | --- | --- | -------------------------------------------------------------- | --- | --- | --- | --- | ----------- |
(i,j)∈A
destination route k, and by the index k of the destination route. Algorithm 4.1 presents the
| pseudocode |     | of  | our Tabu | Search | algorithm. |     |     |     |     |
| ---------- | --- | --- | -------- | ------ | ---------- | --- | --- | --- | --- |
| Algorithm  |     | 4.1 | Tabu     | search | algorithm  |     |     |     |     |
Input: Algorithmparameters,Initialsolutions.
| Output: |     | Asetoffeasiblesolutions,SF |     |     |     |     |     |     |     |
| ------- | --- | -------------------------- | --- | --- | --- | --- | --- | --- | --- |
| sBS,sIN |     | ←s                         |     |     |     |     |     |     |     |
it←0
SF =∅
| whileit≤itNO |     |     | do  |     |     |     |     |     |     |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- |
CreatesetVS
|     |                                     |     | whichcontainsη |     | nodesrandomlyselectedfromVc. |                     |     |     |     |
| --- | ----------------------------------- | --- | -------------- | --- | ---------------------------- | ------------------- | --- | --- | --- |
|     | for iinVS                           | do  |                |     |                              |                     |     |     |     |
|     | DeterminesetVnear(i)asthesetofnnear |     |                |     |                              | nearestnodestonodei |     |     |     |
DefineKnear(i)asthesetofroutesvisitatleastonenodeinVnear(i)
|     | forroutek |          | inKnear(i)do |          |     |     |     |     |     |
| --- | --------- | -------- | ------------ | -------- | --- | --- | --- | --- | --- |
|     |           | Creating | neighbor     | solution | s′  |     |     |     |     |
Insertnodeiinthebestpositioninroutek
CalculatedeliveryquantitiesfortheupdatedroutesusingAlgorithm??
CalculateF(s′)
if move(i,k)isnotinTabulistthen
|     |     | Adds′                    | toSCA | set |                             |     |     |      |     |
| --- | --- | ------------------------ | ----- | --- | --------------------------- | --- | --- | ---- | --- |
|     |     | elseif F(s′)<F(sBS)or(s′ |       |     | isfeasibleandF(s′)<F(sBFS)) |     |     | then |     |
|     |     | Adds′                    | toSCA |     |                             |     |     |      |     |
set
endif
endfor
endfor
|     | smin | ←thesolutionwithminimumfitnessinSCA |     |     |     |     |     |     |     |
| --- | ---- | ----------------------------------- | --- | --- | --- | --- | --- | --- | --- |
if F(smin)<F(sBS)then
|     | sBS | ←smin |     |     |     |     |     |     |     |
| --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- |
endif
|     | sF  | ←thefeasiblesolutionwithminimumfitnessinSCA |     |     |     |     |     |     |     |
| --- | --- | ------------------------------------------- | --- | --- | --- | --- | --- | --- | --- |
min
|     | if F(sF | )<F(sBFS)then |     |     |     |     |     |     |     |
| --- | ------- | ------------- | --- | --- | --- | --- | --- | --- | --- |
min
|     | sBFS | ←sF |     |     |     |     |     |     |     |
| --- | ---- | --- | --- | --- | --- | --- | --- | --- | --- |
min
|     | SF  | =SF ∪{sBFS} |     |     |     |     |     |     |     |
| --- | --- | ----------- | --- | --- | --- | --- | --- | --- | --- |
endif
if F(smin)≤F(sIN)then
|     | sIN | ←smin |     |     |     |     |     |     |     |
| --- | --- | ----- | --- | --- | --- | --- | --- | --- | --- |
it=0
|     | Generateω            |     | (i,k) randomlybetweenωmin |       |             | andωmax |     |     |     |
| --- | -------------------- | --- | ------------------------- | ----- | ----------- | ------- | --- | --- | --- |
|     | Keepthemove(i,k)forω |     |                           | (i,k) | inTabuList. |         |     |     |     |
else
it=it+1
endif
|     | Removethemovesthatstayedmorethanω |     |     |     |     | (i,k) | iterationsinTabuList. |     |     |
| --- | --------------------------------- | --- | --- | --- | --- | ----- | --------------------- | --- | --- |
endwhile
For each feasible solution in SF, we run the LKH heuristic on each vehicle route separately
as a post-optimization step. Table 9.1 lists the parameters of the algorithm together with their
| values | as  | used | in the | experimental |     | part. |     |     |     |
| ------ | --- | ---- | ------ | ------------ | --- | ----- | --- | --- | --- |
15

10 Van earthquake data preparation
As our first case study, we build on real-world data from the 2011 Van earthquake, made
availabletousbyNoyanetal.(2015). Wesuitablyadaptedthedatatoourproblemformulationin
ordertoobtaintestinstances. Thereare94settlementsthathavebeenaffectedbytheearthquake;
one local distribution center was responsible for distributing the relief items immediately after
the disaster. Noyan et al. (2015) studied a problem of deciding on the location of the relief aid
distribution points (PODs) in a limited number of districts, on their capacity, on the allocation
of supply to these distribution centers from the LDC, and on the assignment of demand points
to PODs as a preparedness measure.
In our study, we focus on relief aid distribution in the post-disaster phase where the demands
and the (possibly damaged) state of the road network are known. Therefore, instead of construct-
ing different scenarios, we generate instances with different characteristics and solve our relief
routing problem for each instance separately. To generate demands, we exactly follow the ap-
proach of Noyan et al. (2015). However, to generate realistic post-disaster distances between road
network nodes, taking possible damages into account, we apply the network sampling algorithm
described in Yu¨cel et al. (2018), which has also been used in Mostajabdaveh et al. (2019) (see
below). The network has 94 demand points which can also act as intermediate points for the
routes, and one LDC, the depot where all prepositioned supply is stored. The vehicles start and
end their routes at the depot. In addition to the 94 demand points, we added 14 road junction
points and built graph G = (V,E), where V is the set of all nodes (junctions, demand points
and LDC) and E is the set of edges that connect nodes. We assume that there is a direct edge
between every two nodes that have a distance less than 3 kilometres. The traveling times on the
edges were calculated by the ArcGIS Pro 2.3.3 software.
To consider post disaster road damage when generating distances, we use the link failure
dependency model presented in Yu¨cel et al. (2018). We partition the set of edges into three sets
E , E , and E , according to the damage intensity category of their endpoints. The edges that
d a s
have one or two endpoints with damage intensity destructive are placed in set E . From the
d
remaining edges, those having one or two endpoints with intensity damaging are assigned to set
E . Set E contains the edges that do not belong to either of the two other sets. Each edge
a s
e ∈ E has a survival probability of p , which is the probability that the edge remains intact after
e
the disaster. For each of our sample instances, we assign the initial p values to the edges in the
e
sets E , E and E by uniformly selecting a random value from the interval [0.7,0.8], [0.8,0.9]
d a s
and [0.9,1], respectively. The link failure dependency model determines which edges are going to
fail and which will remain functional in the post-disaster network, introducing local correlations
16

between the failure events. We use this information to calculate the shortest paths between the
demand nodes and the depot in the damaged post-disaster network.
Inordertoreducethesizeoftheproblem, Noyanetal.(2015)clusteredthedemandnodesand
created new networks with 15, 30, 60 nodes. The demand within each cluster is aggregated and
assignedtoaselectednodeinsidethecluster, clustercentriod, whichrepresentsthecluster. Relief
distribution in Noyan et al. (2015) was only considered in the form of distribution of the supply
from the depot to selected PODs. However, here we consider the case where the supply has to be
transported directly from the depot to the demand points. It is sufficient for practice to solve the
problem only on the 15-, 30- and 60-node-networks instead of the original 94-node-network since
the beneficiaries can reach the cluster centroids easily. We set the number of vehicles equal to 3,
5 and 9 for instances with 15, 30 and 60 shelters, respectively. To calculate the distances between
two nodes in the reduced networks, we first generate the distances in the original network with
94 nodes according to the procedure described above. Then we only keep the edges that their
endpoints are the clusters’ centroids.
In total, we generate 60 random instances, 20 for each of the problem sizes. We divide
the number of nodes by the number of vehicles and multiply it by the average traveling time
between any two nodes to obtain the maximum route length Ψ, such that Ψ = ζ1⌈n/m⌉·t¯where
n n
t¯= t /n(n−1) and ζ1 is a coefficient that controls maximum route length.
i,j
i=1j=1
FPorPinstances where we aim at generating a regular maximum route length, we set ζ1 = 2,
while for instances with very tight maximum route length, we set ζ1 = 1. We assume that the
total available supply at the depot is equal to 70 % of the total demand, i.e., C = ζ2 d with
i i
ζ2 = 0.7. The capacity of a vehicle is calculated as Q = ζ3C where for a tight, but not very
m P
tight capacity, we select ζ3 = 0.5, while for a very tight capacity, we set ζ3 = 0.2. The purpose of
picking comparably tight capacities is to observe the performance of the algorithm under stress,
considering that generous vehicle capacities make the problem computationally easy. However,
for the sake of completeness, we generate a few instances with abundant vehicle capacity, where
ζ3 = 1.2. Finally, the value ϵ is fixed to 0.85m·Ψ.
11 Detailed results of Van data set
Tables 11.1, 11.2 and 11.3 report the computational results obtained by executing both the
MIP-solver for the VF model and the B&P algorithm on these instances. The first column in
each of these tables shows the instance name. The first number in instances names indicates
the number of shelters that are to be visited by the vehicles. The second number indicates the
instance identifier within each group of instances. The letters after “ ” in the instance name
indicate the instance type. The next column presents the computational time for θ values using
17

the column generation approach, as described in Section 5. The next four columns in Table 11.1
present the results obtained by solving the VF model with the MIP-solver. The first two columns,
UB and LB, report the best feasible solution value and the lower bound found until termination,
respectively. The column Time shows the execution time (in seconds) of the MIP solver. The
percentagegapbetweenthelowerboundandtheupperbound(i.e.,theoptimalitygap)isreported
in the column Gap. The next four columns under B&P provide analogous information to the four
columns for Model, but now refer to our B&P algorithm. For the B&P algorithm, we also report
the number of branch-and-bound tree nodes explored before termination under # Nodes, the
average number of columns in the column set at each node under Avg. Columns, and the total
number of columns with negative reduced cost generated by MIP and GRASP when solving the
pricing problem. Finally, the last column, LB-Gap, represents the percentage gap between the
lower bound reported by the model solver and that of the B&P algorithm. Note that a positive
value for LB-Gap indicates that the B&P algorithm was able to find a better lower bound than
the MIP solver.
18

|          | Table 11.1: | Van earthquake | case study | results on | the 15 node-network | with 3             | vehicles  |         |
| -------- | ----------- | -------------- | ---------- | ---------- | ------------------- | ------------------ | --------- | ------- |
|          | Time        | Model          |            |            |                     | B&P                |           |         |
| Instance |             |                |            |            |                     |                    |           | LB-Gap% |
|          | toθ         |                |            |            |                     | # Avg.             |           |         |
|          | UB          | LB Gap%        | Time       | UB LB      | Gap%                | Time Nodes Columns | MIP GRASP |         |
Van15 A1 17.8 111016.0 111015.3 0.000 0.7 111015.8 111015.7 0.000 14.0 1 77 44 30 0.000
Van15 A2 15.1 112810.6 112809.7 0.000 0.5 112812.1 112809.8 0.002 13.7 1 93 41 49 0.000
Van15 A3 17.7 101100.7 101100.0 0.000 0.3 101100.4 101100.4 0.000 13.9 1 89 42 44 0.000
Van15 A4 16.0 102262.4 102261.9 0.000 0.7 102264.7 102262.3 0.002 13.2 1 79 41 35 0.000
Van15 A5 16.9 101806.8 101805.9 0.000 0.9 101808.5 101806.1 0.002 13.7 1 80 41 36 0.000
Van15 T1 13.3 142638.7 142631.3 0.005 1.7 142633.2 142633.1 0.000 13.7 1 99 46 50 0.001
Van15 T2 21.1 143815.7 143809.5 0.004 0.3 143810.4 143810.4 0.000 16.9 1 93 48 42 0.001
Van15 T3 17.0 139494.3 139487.4 0.005 0.3 139490.4 139489.1 0.001 12.3 1 107 48 56 0.001
Van15 T4 17.1 140654.7 140646.7 0.006 0.2 140649.1 140649.1 0.000 15.2 1 106 33 70 0.002
Van15 T5 15.1 140200.7 140192.4 0.006 0.2 140194.8 140194.8 0.000 13.5 1 107 43 61 0.002
Van15 VT1 19.5 157263.6 152717.0 2.977 7200.1 157274.8 157261.9 0.008 47.9 3 294 125 238 2.976
Van15 VT2 18.3 169210.6 165388.9 2.311 7200.1 169221.8 169208.1 0.008 73.0 5 332 168 308 2.309
Van15 VT3 19.6 155805.1 151188.6 3.053 7200.1 155808.5 155805.0 0.002 47.3 3 282 108 269 3.053
Van15 VT4 14.0 159072.6 155027.0 2.610 7200.8 159082.3 159071.0 0.007 66.9 5 291 161 254 2.609
Van15 VT5 14.3 163207.4 159160.9 2.542 7200.8 163216.2 163204.9 0.007 39.6 5 349 118 301 2.541
Van15 VTL1 23.9 152773.2 148468.4 2.899 7200.1 152785.2 152773.2 0.008 134.1 5 259 149 299 2.899
Van15 VTL2 14.3 168460.0 164469.6 2.426 7200.1 168472.8 168459.1 0.008 32.4 11 193 272 419 2.426
Van15 VTL3 11.0 159873.3 155736.2 2.656 7200.1 159883.6 159873.0 0.007 126.3 15 252 470 436 2.656
Van15 VTL4 38.3 162461.3 158327.8 2.611 7200.1 162464.0 162460.7 0.002 112.0 3 257 110 254 2.610
Van15 VTL5 59.8 160383.7 155922.3 2.861 7200.1 160388.5 160380.9 0.005 141.9 3 263 109 216 2.859
| Average | 20.0 | 1.349 | 3600.4 |     | 0.003 | 48.1 3 185 | 111 173 | 1.347 |
| ------- | ---- | ----- | ------ | --- | ----- | ---------- | ------- | ----- |
19
|          | Table 11.2: | Van earthquake | case study | results on | the 30 node-network | with 5 | vehicles  |         |
| -------- | ----------- | -------------- | ---------- | ---------- | ------------------- | ------ | --------- | ------- |
| Instance | Time        | Model          |            |            |                     | B&P    |           |         |
|          | toθ         |                |            |            |                     | # Avg. |           | LB-Gap% |
|          | UB          | LB Gap%        | Time UB    | LB         | Gap%                | Time   | MIP GRASP |         |
Nodes Columns
Van30 A1 423.0 130565.3 130564.5 0.000 1.3 130569.0 130564.9 0.003 341.0 1 206 87 114 0.000
Van30 A2 818.2 134712.9 134712.1 0.000 1.2 134717.8 134712.4 0.004 596.7 1 187 93 89 0.000
Van30 A3 526.1 134699.4 134698.9 0.000 3.4 134705.1 134699.2 0.004 402.2 1 193 93 95 0.000
Van30 A4 409.7 132003.8 132003.1 0.000 0.8 132010.0 132003.4 0.005 406.3 1 200 82 113 0.000
Van30 A5 230.5 135583.7 135582.9 0.000 3.9 135588.9 135583.2 0.004 195.8 1 103 1 97 0.000
Van30 T1 411.3 145083.0 145077.0 0.004 2.1 145086.1 145080.3 0.004 344.6 1 272 75 192 0.002
Van30 T2 251.6 156988.1 156979.9 0.005 2.6 156989.8 156983.8 0.004 231.2 1 299 94 200 0.002
Van30 T3 311.8 155593.5 155592.0 0.001 7.6 155598.6 155592.9 0.004 287.2 1 322 63 254 0.001
Van30 T4 274.0 148049.9 148043.4 0.004 2.3 148050.9 148044.9 0.004 255.5 1 281 91 185 0.001
Van30 T5 546.2 159615.6 159609.4 0.004 2.2 159617.2 159610.8 0.004 408.2 1 250 87 158 0.001
Van30 VT1 872.4 170444.3 166837.1 2.162 7201.1 170451.7 170432.4 0.011 7223.7 11 1133 407 1470 2.155
Van30 VT2 594.4 166735.1 163137.0 2.206 7201.0 166720.7 166702.9 0.011 7217.1 15 826 456 1455 2.186
Van30 VT3 486.6 157852.6 153696.6 2.704 7201.3 157796.7 157773.9 0.014 7205.1 19 895 398 1368 2.653
Van30 VT4 574.5 165529.6 161425.1 2.543 7201.0 165538.8 165521.4 0.011 7219.5 17 804 466 1803 2.538
Van30 VT5 169.6 165752.5 161929.7 2.361 7200.9 165689.2 165673.6 0.009 2162.8 15 903 421 1523 2.312
Van30 VTL1 319.4 160276.4 156403.4 2.476 7200.4 160264.0 160251.0 0.008 6751.0 23 344 436 1110 2.460
Van30 VTL2 478.0 158186.7 154002.8 2.717 7200.9 158203.3 158179.8 0.015 7210.6 19 404 352 921 2.712
Van30 VTL3 519.2 169682.4 166147.2 2.128 7201.3 169681.2 169666.0 0.009 1880.3 5 458 19 650 2.118
Van30 VTL4 478.6 165363.0 161384.4 2.465 7200.9 165355.8 165335.9 0.012 7209.8 17 467 215 1230 2.449
Van30 VTL5 391.6 168168.6 164576.7 2.182 7201.2 168079.1 168059.7 0.012 7212.2 25 600 359 1104 2.116
| Average | 454.3 | 1.349 | 3600.4 |     | 0.003 | 48.1 9 457 | 215 707 | 1.185 |
| ------- | ----- | ----- | ------ | --- | ----- | ---------- | ------- | ----- |

Table 11.3: Van earthquake case study results on the 60 node-network with 9 vehicles
Time Model B&P
Instance LB-Gap%
toθ # Avg.
UB LB Gap% Time UB LB Gap% Time MIP GRASP
Nodes Columns
Van60 A1 222.7 145093.6 145092.3 0.000 20.7 145105.6 145093.1 0.009 1979.1 9 577 225 452 -0.007
Van60 A2 481.4 146713.6 146712.1 0.000 32.0 146726.0 146712.7 0.009 3280.6 9 558 244 463 -0.001
Van60 A3 1026.3 144145.9 144144.6 0.000 53.1 144158.9 144145.3 0.009 3107.0 3 578 206 388 0.000
Van60 A4 955.8 145964.1 145962.9 0.000 13.1 145977.3 145963.5 0.009 5008.0 7 450 235 395 -0.004
Van60 A5 354.9 141773.5 141772.2 0.000 19.8 141778.9 141772.2 0.005 3644.6 11 483 254 421 -0.003
Van60 T1 1297.6 161777.2 161775.4 0.001 496.1 161783.8 161777.2 0.004 1225.6 1 541 72 460 -0.005
Van60 T2 1475.6 163284.9 163216.0 0.042 7201.2 163225.5 163217.6 0.005 1063.0 1 527 117 401 -0.001
Van60 T3 1166.2 153801.8 153800.9 0.001 780.0 153810.3 153801.6 0.006 1089.4 1 615 117 489 -0.002
Van60 T4 1355.2 150207.4 150143.1 0.043 7201.6 150150.3 150143.5 0.005 1176.8 1 603 108 486 -0.003
Van60 T5 1581.0 163182.1 163180.3 0.001 2779.5 163190.1 163182.1 0.005 1421.8 1 580 139 432 -0.001
Van60 VT1 2521.4 166162.4 163186.4 1.824 7201.6 166040.5 166015.1 0.015 7205.4 3 4414 6 4399 0.240
Van60 VT2 1573.5 173435.8 170810.3 1.537 7202.3 173379.0 173358.7 0.012 7308.6 5 2176 10 4060 2.112
Van60 VT3 3014.7 171395.8 168632.3 1.639 7202.6 171253.0 171233.7 0.011 7208.7 3 4572 12 4551 4.535
Van60 VT4 3299.7 164363.2 161348.3 1.869 7202.3 164219.5 164191.1 0.017 7206.6 3 4887 4 4874 12.765
Van60 VT5 3081.7 169090.9 166109.3 1.795 7201.6 168899.4 168878.3 0.012 7220.1 3 4484 10 4465 3.511
Van60 VTL1 84.5 171590.5 164652.0 4.214 7201.2 171307.4 171291.7 0.009 766.3 11 799 18 1268 10.334
Van60 VTL2 825.9 176006.9 168925.1 4.192 7202.7 175768.4 175745.9 0.013 7265.2 11 919 22 1297 6.600
Van60 VTL3 128.3 173486.7 166606.7 4.129 7201.8 173249.9 173238.4 0.007 1294.3 11 871 29 1766 6.670
Van60 VTL4 1900.3 164269.1 157480.2 4.311 7201.4 163609.4 163585.6 0.015 7282.3 5 852 12 1026 8.093
Van60 VTL5 239.0 161385.5 154271.8 4.611 7201.1 161078.0 161063.9 0.009 1939.5 11 765 16 1279 0.803
Average 1329.3 1.510 4530.8 0.009 3884.6 6 1512 88 1669 8.201
20

12 Kartal case study data preparation
To make the Kartal case study data compatible with our problem formulation, we adopted
the solution of an instance with 2000 scenarios, presented in Mostajabdaveh et al. (2019), to
determine shelter locations. Twelve locations were selected for shelter establishment. The depot
location was selected based on the real location of a relief supply distribution center in the region.
We generated 40 instances with different parameter values. For each instance, we randomly
selected one scenario of post-disaster demands and of post-disaster distances. We assumed that
all individuals assigned to a shelter will reside at that shelter after the disaster. Therefore, the
demandoccurringinashelterwassupposedtobeequaltothesumofthedemandsintheassigned
population nodes. Furthermore, we assumed without loss of generality that each individual needs
one unit of the relief supply. We supposed that m = 3 identical vehicles are available to distribute
the relief supply among the shelter locations.
WecalculatedΨbyanapproachanalogoustotheoneinSection10. Thetotalavailablesupply
at the depot was set equal to C = ζ2 d , where ζ2 = 0.85. The vehicle capacity was calculated
i i
by the same procedure as used in Section 10 for the Van instances. Finally, the value for ϵ was
P
fixed to 0.85m×Ψ.
13 Detailed results on Kartal data set
Table13.1reportsthecomputationalresultsprovidedbybothsolvingtheVFmodelandB&P
algorithm on the Kartal instances. The meaning of the columns is the same as in Table 11.1.
21

Table 13.1: Kartal case study results with 13 nodes and 3 vehicles
Time Model B&P
Instance LB-Gap%
toθ # Avg.
UB LB Gap% Time UB LB Gap% Time MIP GRASP
Nodes Columns
Kartal A1 2.0 14031.3 14031.2 0.001 0.1 14031.3 14030.2 0.008 42.1 17 142 384 166 -0.007
Kartal A2 3.3 33521.2 33521.0 0.001 0.8 33521.8 33520.7 0.003 257.2 49 79 449 522 -0.001
Kartal A3 2.8 24921.9 24921.9 0.000 0.2 24922.9 24921.8 0.004 707.8 199 39 936 1050 0.000
Kartal A4 1.9 14107.9 14107.9 0.000 0.2 14107.9 14107.3 0.004 193.0 81 58 879 682 -0.004
Kartal A5 5.4 27867.6 27867.4 0.001 0.2 27867.6 27866.6 0.004 81.2 11 154 315 108 -0.003
Kartal A6 2.6 11272.9 11272.9 0.000 0.1 11273.3 11272.4 0.008 164.3 57 39 423 245 -0.005
Kartal A7 2.1 37870.2 37870.2 0.000 0.1 37870.2 37869.8 0.001 254.4 89 82 879 705 -0.001
Kartal A8 5.0 21379.2 21379.2 0.000 0.1 21379.2 21378.7 0.002 347.6 63 78 830 605 -0.002
Kartal A9 2.9 21457.9 21457.9 0.000 0.1 21457.9 21457.4 0.003 243.1 75 99 941 545 -0.003
Kartal A10 3.8 41481.2 41481.2 0.000 0.1 41483.3 41480.8 0.006 214.9 37 132 572 337 -0.001
Kartal T1 18.1 52538.2 52412.4 0.240 7200.0 52538.2 52538.2 0.000 29.8 1 209 69 137 0.240
Kartal T2 38.4 94017.4 92072.9 2.068 7200.0 94017.4 94017.4 0.000 40.6 1 428 129 296 2.112
Kartal T3 16.0 57949.4 55433.9 4.341 7200.0 57949.5 57947.7 0.003 25.0 1 172 54 115 4.535
Kartal T4 2.6 71345.4 63263.1 11.328 7200.0 71345.4 71338.6 0.009 2177.7 651 61 6521 4987 12.765
Kartal T5 68.3 32889.2 31772.6 3.395 7200.0 32889.2 32888.0 0.004 84.3 1 280 59 218 3.511
Kartal T6 1.7 97702.3 88543.0 9.375 7200.0 97702.3 97693.0 0.009 6773.6 2425 54 15915 14183 10.334
Kartal T7 48.6 69758.8 65439.8 6.191 7200.0 69758.8 69758.8 0.000 60.2 1 842 161 678 6.600
Kartal T8 31.5 52495.8 49213.4 6.253 7200.0 52495.8 52495.8 0.000 39.8 1 302 61 238 6.670
Kartal T9 38.3 47349.3 43804.1 7.487 7200.0 47349.3 47349.2 0.000 49.0 1 259 51 205 8.093
Kartal T10 22.8 67350.6 66814.0 0.797 7200.0 67350.6 67350.6 0.000 36.3 1 300 75 222 0.803
Kartal VT1 3.4 32690.5 30210.6 7.586 7200.0 32690.5 32688.0 0.008 513.9 135 87 1415 836 8.201
Kartal VT2 3.3 58758.2 54544.3 7.172 7200.0 58759.3 58754.3 0.008 912.2 195 73 1866 1316 7.718
Kartal VT3 8.5 108071.6 103984.4 3.782 7200.0 108071.6 108064.1 0.007 13.3 1 140 67 70 3.923
Kartal VT4 64.0 81271.1 79932.0 1.648 7200.0 81271.1 81271.1 0.000 85.5 1 332 99 230 1.675
Kartal VT5 4.7 117299.7 112925.2 3.729 7200.0 117301.4 117298.3 0.003 230.1 33 122 486 308 3.873
Kartal VT6 2.9 36238.1 35791.2 1.233 7200.0 36231.3 36228.8 0.007 38.9 11 161 154 247 1.223
Kartal VT7 53.3 104849.4 102241.7 2.487 7200.0 104851.0 104849.4 0.001 71.5 1 506 121 382 2.551
Kartal VT8 27.7 83575.2 83075.1 0.598 7200.0 83576.3 83572.1 0.005 28.0 1 232 42 187 0.598
Kartal VT9 1.5 102261.9 94445.4 7.644 7200.0 102261.9 102250.2 0.011 7204.8 3029 60 16708 15622 8.264
Kartal VT10 52.5 86892.1 84750.2 2.465 7200.0 86892.3 86892.1 0.000 60.0 1 585 200 382 2.527
Kartal VTL1 29.3 55568.7 51807.9 6.768 7200.0 55568.7 55563.5 0.009 515.1 143 114 1719 912 10.882
Kartal VTL2 5.1 55870.0 54534.8 2.390 7200.0 55870.0 55865.6 0.008 40.8 5 147 69 105 2.440
Kartal VTL3 4.3 57308.1 54867.7 4.258 7200.0 57309.0 57305.1 0.007 258.7 37 158 540 309 4.442
Kartal VTL4 4.2 45769.0 41953.5 8.336 7200.0 45768.4 45764.6 0.008 1343.4 281 91 3120 1703 9.084
Kartal VTL5 13.9 27559.5 26799.9 2.756 7200.0 27559.5 27559.3 0.001 16.6 1 136 35 98 2.834
Kartal VTL6 3.3 97726.1 94801.9 2.992 7200.0 97726.5 97717.3 0.009 217.8 57 86 412 576 3.075
Kartal VTL7 5.1 46543.1 43833.9 5.821 7200.0 46542.5 46540.7 0.004 822.2 117 81 1115 654 6.175
Kartal VTL8 6.1 53445.4 47922.1 10.334 7200.0 53442.9 53437.8 0.009 419.2 55 117 791 409 11.510
Kartal VTL9 18.3 42008.0 41110.8 2.136 7200.0 42008.0 42007.0 0.002 19.3 1 180 45 132 2.180
Kartal VTL10 25.2 74876.3 72688.0 2.923 7200.0 74871.8 74871.8 0.000 38.9 1 286 56 227 3.004
Average 16.4 3.540 5400.1 0.005 720.3 197 188 1469 1274 3.795
22

| 14 Algorithm |     | components |     | analysis |     |     |     |     |     |
| ------------ | --- | ---------- | --- | -------- | --- | --- | --- | --- | --- |
In this section, we evaluate the impact of various components on our B&P algorithm. The
objective of this analysis is to determine the effects of the enhancements we developed and added
to the traditional B&P algorithm. Specifically, we aim to identify which component has played a
pivotalroleinthesuccessofourmethod. Forthisanalysis, weintroducedthreedistinctvariations
of our B&P algorithm. The first variation is the B&P W/O valid inequalities, where we removed
valid inequalities (37) - (40) from the pricing mathematical model. The second variation is the
B&P W/O GRASP, where we rely solely on the MIP of the pricing problem to find columns with
negative reduced costs. The third variation is the B&P W/O initial routes, where we depend only
on our version of the CW heuristic to generate initial columns and omit the Tabu search that was
| used to enhance | these | initial | columns. |     |     |     |     |     |     |
| --------------- | ----- | ------- | -------- | --- | --- | --- | --- | --- | --- |
Toconducttheanalysis,weutilizedourVanearthquakedataset,specificallyusingallinstances
of types T, VT, and VTL, with 15, 30, and 60 nodes. This selection was made because these
instances represent the most challenging scenarios within the dataset. The time limit is set to
two hours for each experiment. Tables 14.1 and 14.2 aggregate the average performance metrics
across instances of identical type. The evaluated metrics include the optimality gap, the number
ofnodesexploredwithinthebranch-and-boundtree, theaveragenumberofcolumnsateachnode,
and the total computation time. The Full Version refers to our B&P algorithm with all of its
| components, | as described | in  | Section | 4.  |     |     |     |     |     |
| ----------- | ------------ | --- | ------- | --- | --- | --- | --- | --- | --- |
Table 14.1: Experiment results for the Full Version and B&P W/O GRASP
|          |      |       | Full   | Version |        |       | B&P W/O | GRASP   |        |
| -------- | ---- | ----- | ------ | ------- | ------ | ----- | ------- | ------- | ------ |
|          |      |       |        | Avg.    |        |       |         | Avg.    |        |
| Instance | Type | Gap   | # Node |         | Time   | Gap   | # Node  |         | Time   |
|          |      |       |        | columns |        |       |         | columns |        |
| Van15    | T    | 0.000 | 1      | 102     | 14.3   | 0.000 | 1       | 63      | 18.2   |
| Van15    | VT   | 0.007 | 4      | 310     | 54.9   | 0.008 | 5       | 155     | 535.0  |
| Van15    | VTL  | 0.006 | 7      | 245     | 109.3  | 0.006 | 9       | 124     | 251.7  |
| Van30    | T    | 0.004 | 1      | 285     | 305.3  | 0.005 | 1       | 170     | 1271.2 |
| Van30    | VT   | 0.011 | 15     | 912     | 6273.6 | 0.013 | 16      | 250     | 7308.3 |
| Van30    | VTL  | 0.011 | 18     | 455     | 6064.8 | 0.017 | 18      | 206     | 7247.2 |
| Van60    | T    | 0.005 | 1      | 573     | 1195.3 | 0.005 | 1       | 479     | 3044.5 |
| Van60    | TL   | 0.014 | 3      | 4107    | 7229.9 | 0.008 | 3       | 231     | 3384.1 |
| Van60    | VTL  | 0.011 | 10     | 841     | 3709.5 | 0.006 | 1       | 126     | 1703.9 |
| Average  |      | 0.008 | 7      | 870     | 2773.0 | 0.008 | 6       | 200     | 2751.5 |
For Table 14.2, its evident that the removing valid inequalities from pricing model leds to
a significant increase in the number of B&B nodes. This increase in node exploration has, in
turn, resulted in a 9.3% longer runtime for the algorithm. Observing the outcomes for the ‘B&P
W/O initial routes’ variant, there is a noticeable increase in both the optimality gap and runtime
23

Table 14.2: Experiment results for the B&P W/O valid inequalities and B&P W/O initial routes
|     |               | B&P W/O    | valid inequalities |        |       | B&P W/O | initial routes |        |
| --- | ------------- | ---------- | ------------------ | ------ | ----- | ------- | -------------- | ------ |
|     |               |            | Avg.               |        |       |         | Avg.           |        |
|     | Instance Type | Gap # Node |                    | Time   | Gap   | # Node  |                | Time   |
|     |               |            | columns            |        |       |         | columns        |        |
|     | Van15 T       | 0.003      | 1 102              | 16.5   | 0.000 | 1       | 131            | 31.3   |
|     | Van15 VT      | 0.009      | 8 235              | 92.3   | 0.006 | 10      | 335            | 290.3  |
|     | Van15 VTL     | 0.010 48   | 119                | 196.9  | 0.005 | 18      | 250            | 496.6  |
|     | Van30 T       | 0.005      | 1 271              | 495.7  | 0.004 | 10      | 244            | 2460.5 |
|     | Van30 VT      | 0.011 52   | 419                | 7179.6 | 0.226 | 15      | 801            | 7287.5 |
|     | Van30 VTL     | 0.010 57   | 374                | 3163.3 | 0.473 | 22      | 448            | 6372.5 |
|     | Van60 T       | 0.005      | 1 578              | 1693.7 | 0.875 | 13      | 586            | 7120.6 |
|     | Van60 TL      | 0.016      | 3 4465             | 7233.0 | 1.268 | 3       | 3426           | 7248.8 |
|     | Van60 VTL     | 0.013 11   | 1308               | 7211.5 | 1.401 | 9       | 1354           | 7240.9 |
|     | Average       | 0.009 20   | 875                | 3031.4 | 0.473 | 11      | 842            | 4283.2 |
relative to the B&P Full version. This indicates that dedicating effort to identifying a strong
initial solution significantly aids the convergence of the B&P algorithm.
The B&P version without GRASP exhibited a decrease in the number of generated columns,
aligning with expectations since GRASP is capable of generating up to 10 columns with neg-
ative reduced costs during each column generation iteration. As evident in the Table 14.1, for
smaller instances, employing GRASP has resulted in accelerated convergence. However, for larger
instances of types Van60 TL and Van60 VTL, GRASP does not seem to be very effective in iden-
| tifying | beneficial new | columns. |     |     |     |     |     |     |
| ------- | -------------- | -------- | --- | --- | --- | --- | --- | --- |
In summary, our findings lead us to conclude that the implementation of Tabu Search for
enhancing the initial columns, coupled with the incorporation of valid inequalities in the pricing
model, significantly contributes to the superior performance of our B&P algorithm. Furthermore,
employing the GRASP algorithm for column generation has proved to be an effective strategy for
| small | and medium-sized | instances.  |         |      |     |         |         |     |
| ----- | ---------------- | ----------- | ------- | ---- | --- | ------- | ------- | --- |
| 15    | Evaluation       | of solution | quality | with | a   | limited | runtime |     |
This section presents an evaluation of the solutions generated by our B&P algorithm within a
restricted runtime of 600 seconds. For this experiment, we selected 15 instances from the Van and
Kartal datasets, specifically choosing those with original termination times exceeding 600 seconds
| to  | allow for the algorithm’s | premature | termination. |     |     |     |     |     |
| --- | ------------------------- | --------- | ------------ | --- | --- | --- | --- | --- |
Table 15.1 provides the results for each instance. Our findings indicate an average optimality
gap of 0.023% with a 600-second runtime, demonstrating that the algorithm effectively reaches
high-quality solutions early in the search process. This observation suggests that the B&P algo-
rithmallocatesmostofitscomputationtimetoprovingoptimality,abehaviorcommonlyobserved
| in  | branch-and-bound | methods. |     |     |     |     |     |     |
| --- | ---------------- | -------- | --- | --- | --- | --- | --- | --- |
24

|     | Table 15.1: | Experiment | results | for B&P | with | 600 | seconds | time | limit |
| --- | ----------- | ---------- | ------- | ------- | ---- | --- | ------- | ---- | ----- |
Avg.
|     | Instance | UB  | LB  | Gap% | Time |     | # Nodes |     |     |
| --- | -------- | --- | --- | ---- | ---- | --- | ------- | --- | --- |
columns
|          | Van30 VT1   | 170471     | 170434  | 0.021 | 611.0 |     | 3   |     | 684 |
| -------- | ----------- | ---------- | ------- | ----- | ----- | --- | --- | --- | --- |
|          | Van30 VT2   | 166738     | 166703  | 0.021 | 603.3 |     | 3   |     | 853 |
|          | Van30 VTL1  | 160298     | 160251  | 0.029 | 638.3 |     | 3   |     | 586 |
|          | Van30 VTL2  | 158229     | 158180  | 0.031 | 629.9 |     | 3   |     | 541 |
|          | Van60 VT1   | 166054     | 166031  | 0.014 | 623.7 |     | 1   |     | 616 |
|          | Van60 VT2   | 173390     | 173371  | 0.010 | 639.1 |     | 3   |     | 661 |
|          | Van60 VTL1  | 171346     | 171292  | 0.032 | 624.7 |     | 3   |     | 678 |
|          | Van60 VTL2  | 175799     | 175748  | 0.029 | 619.2 |     | 3   |     | 523 |
|          | Kartal A3   | 24929.5    | 24921.3 | 0.033 | 609.3 |     | 105 |     | 55  |
|          | Kartal T4   | 71350.5    | 71335.2 | 0.021 | 604.2 |     | 135 |     | 84  |
|          | Kartal T6   | 97709.5    | 97681.4 | 0.029 | 604.8 |     | 181 |     | 78  |
|          | Kartal VT2  | 58759.3    | 58753.2 | 0.010 | 603.8 |     | 177 |     | 82  |
|          | Kartal VT9  | 102273     | 102239  | 0.033 | 603.4 |     | 161 |     | 87  |
|          | Kartal VTL4 | 45774.7    | 45763.9 | 0.024 | 605.4 |     | 71  |     | 111 |
|          | Kartal VTL7 | 46544.9    | 46540   | 0.011 | 604.8 |     | 117 |     | 81  |
|          | Average     |            |         | 0.023 |       |     |     |     |     |
| 16 Price | of perfect  | efficiency |         |       |       |     |     |     |     |
We also investigated the price of perfect efficiency of a solution considered “efficient” (such as
MinUnDorMinIAAF),expressedsimplybytheGiniindexoftheunsatisfieddemandvaluesacross
individuals. In our test instances, perfect efficiency was associated with Gini indices ranging up
to 0.56, with an average value of 0.19. Fig. 16.1 presents the average Gini index values for each
problem instance type, comparing solutions obtained by using the objectives UnD and IAAF.
0.5
0.48
MinUnD - Gini Index
IAAF - Gini Index
0.4
xednI iniG 0.3
|     |     |          |     | 0.230.23 |     |     | 0.230.230.230.23 |     | 0.24 |
| --- | --- | -------- | --- | -------- | --- | --- | ---------------- | --- | ---- |
|     |     | 0.220.22 |     | 0.220.22 |     |     |                  |     |      |
0.21
| 0.2 | 0.19 |      |           |     |      |      |     |      |           |
| --- | ---- | ---- | --------- | --- | ---- | ---- | --- | ---- | --------- |
|     | 0.13 |      |           |     | 0.12 |      |     | 0.13 | 0.12      |
|     |      | 0.11 | 0.11 0.12 |     |      | 0.12 |     |      | 0.11 0.11 |
0.090.10
| 0.1 |     |     |     |     |     | 0.09 0.09 |     |     |     |
| --- | --- | --- | --- | --- | --- | --------- | --- | --- | --- |
0.07 0.07
0.03 0.03
0.0
Kartal_A Kartal_T Kartal_VT Kartal_VTL Van15_A Van15_T Van15_VT Van15_VTL Van30_A Van30_T Van30_VT Van30_VTL Van60_A Van60_T Van60_VT Van60_VTL
Figure 16.1: Comparing Gini index achieved by models with MinUnD and MinIAAF objectives
25

References
Feillet, D., Dejax, P., and Gendreau, M. (2005). Traveling salesman problems with profits. Transportation
| Science, | 39(2):188–205. |     |     |     |     |     |
| -------- | -------------- | --- | --- | --- | --- | --- |
Fleurbaey, M. et al. (2006). Social welfare, priority to the worst-off and the dimensions of individual
| well-being. | Inequality |     | and Economic |     | Integration, | London: Routledge. |
| ----------- | ---------- | --- | ------------ | --- | ------------ | ------------------ |
Gendreau, M., Hertz, A., and Laporte, G. (1994). A tabu search heuristic for the vehicle routing problem.
| Management |            | Science, | 40(10):1276–1290. |             |             |              |
| ---------- | ---------- | -------- | ----------------- | ----------- | ----------- | ------------ |
| Glover,    | F. (1990). | Tabu     | search:           | A tutorial. | Interfaces, | 20(4):74–94. |
Lin, S. and Kernighan, B. W. (1973). An effective heuristic algorithm for the traveling-salesman problem.
| Operations | Research, | 21(2):498–516. |     |     |     |     |
| ---------- | --------- | -------------- | --- | --- | --- | --- |
Mavrotas, G. and Florios, K. (2013). An improved version of the augmented ε-constraint method (aug-
mecon2) for finding the exact pareto set in multi-objective integer programming problems. Applied
| Mathematics |     | and Computation, |     | 219(18):9652–9669. |     |     |
| ----------- | --- | ---------------- | --- | ------------------ | --- | --- |
Mostajabdaveh, M., Gutjahr, W.J., andSalman, F.S.(2019). Inequity-averseshelterlocationfordisaster
| preparedness. |            | IISE Transactions, |     | 51(8):809–829. |          |            |
| ------------- | ---------- | ------------------ | --- | -------------- | -------- | ---------- |
| Moulin,       | H. (2004). | Fair division      |     | and collective | welfare. | MIT press. |
Noyan,N.,Balcik,B.,andAtakan,S.(2015). Astochasticoptimizationmodelfordesigninglastmilerelief
| networks. | Transportation |     | Science, | 50(3):1092–1113. |     |     |
| --------- | -------------- | --- | -------- | ---------------- | --- | --- |
Osman, I. H. (1993). Metastrategy simulated annealing and tabu search algorithms for the vehicle routing
| problem. | Annals | of Operations |     | Research, | 41(4):421–451. |     |
| -------- | ------ | ------------- | --- | --------- | -------------- | --- |
Toth, P.andVigo, D.(2003). Thegranulartabusearchanditsapplicationtothevehicle-routingproblem.
| Informs | Journal | on Computing, |     | 15(4):333–346. |     |     |
| ------- | ------- | ------------- | --- | -------------- | --- | --- |
Weymark, J. A. (2003). Generalized gini indices of equality of opportunity. The Journal of Economic
| Inequality, | 1(1):5–24. |     |     |     |     |     |
| ----------- | ---------- | --- | --- | --- | --- | --- |
Yu¨cel, E., Salman, F. S., and Arsik, I. (2018). Improving post-disaster road network accessibility by
strengthening links against failures. European Journal of Operational Research, 269(2):406–422.
26