---
title: "Annotated Bibliography"
author: "Srijan Basnet, Shiraz Robinson II, Tuyen Le, Mason Dickens, BriAsia Calhoun"
date: "2024-06-19"
output: html_document
---

#### Arias-Rojas, J. S., Jiménez, J. F., & Montoya-Torres, J. R. (2012). *SOLVING OF SCHOOL BUS ROUTING PROBLEM BY ANT COLONY OPTIMIZATION.* Revista EIA, 193–208. http://www.scielo.org.co/scielo.php?script=sci_arttext&pid=S1794-12372012000100015&lng=en&tlng=en

"     In this study, Camacho-Vallejo et al. employed the Ant Colony Optimization (ACO) algorithm to address the school bus routing problem. The ACO algorithm, inspired by the foraging behavior of ants, was adapted to find the most efficient routes for school buses by iteratively building solutions and optimizing based on heuristic information and pheromone trails. The study highlighted the effectiveness of a cluster-first route-second approach, where stops were grouped into clusters and then routed efficiently. Real data from a private school in Bogotá, Colombia, was used, ensuring practical applicability. Sensitivity analysis was performed to fine-tune the ACO parameters, resulting in significantly reduced travel times for students. The study emphasizes the balance between solution quality and computational time, demonstrating a robust method for optimizing school bus routes. The research also delves into the decomposition of the school bus routing problem into clustering (assigning students to specific buses) and routing (determining the order of stops), using heuristic methods to minimize travel distance while respecting capacity constraints. By avoiding traffic-prone avenues and ordering stops geographically, the clustering and routing strategies effectively reduced travel times. Furthermore, a detailed examination of sensitivity analysis applied to the ACO algorithm parameters was provided, adjusting the number of cycles, number of ants, and other parameters to ensure robustness and efficiency, contributing to overall travel time and distance reduction for school buses. Finally, the practical application of the ACO algorithm was explored through a case study using real data from a private school in Bogotá, Colombia, detailing the constraints and objective functions used, including bus capacity, limited number of buses, and maximum travel speed. The results demonstrated that adhering to these constraints and optimizing routes significantly shortened travel time for students compared to manually planned routes. This journal helps by giving us a potential optimization algorithm that could be helpful here. The problem is that due to them having a higher population density they had bus stops rather than stopping at each house individually which makes us have to adjust it to a rural school area."


#### Belcher, J., Britt, D., Granade, S., Powell, L., & Schlessinger, P. (2005). *Bus Routing Algorithms: Application to a Rural School District. No. 27*, 35. https://files.eric.ed.gov/fulltext/ED491045.pdf

This source provides comprehensive insights into the application of graph theory algorithms to enhance bus route efficiency in a rural school district. The study employs Dijkstra’s algorithm, minimal spanning trees, and Prim’s algorithm to optimize bus routing. A spanning tree, defined as a connected graph with no cycles that includes all vertices, is used as the foundation for the express route skeleton, where the vertices represent the elementary, middle, and high schools.

Prim's algorithm, a method for finding the minimal spanning tree of a connected graph, ensures that the total weight of the roads included in the tree is minimized. This results in buses traveling the least weighted combination of roads, thereby optimizing overall travel time. The process begins by selecting the road section with the least weight and its vertices. In subsequent iterations, the algorithm selects adjacent road sections with the least weight, continuing until all vertices are included with  n-1  road sections, where n is the number of vertices. This method effectively identifies the express route skeleton with the minimum combined route weight, ensuring all schools are accessible.

The source includes a geometric illustration of Prim's model, which corroborates the results obtained from Dijkstra’s algorithm, validating the chosen routes. This study demonstrates a practical application of graph theory to improve the efficiency of school bus routes, offering a robust alternative to traditional routing methods.

#### Bennett, B. T., & Gazis, D. C. (1972). School bus routing by computer. *Transportation Research*, 6(4), 317–325. https://doi.org/10.1016/0041-1647(72)90072-X

Traditionally, school districts manually create bus routes once a year, with minor adjustments during the year. However, this process is time-consuming. Computers can significantly reduce the time needed to generate routes. Computerized routing allows testing whether transportation costs can be reduced by adjusting factors like school starting times or student allocation to different schools. Many districts stagger school starting times to maximize bus utilization. Buses start from a central garage and then run routes from school to school. Most research focuses on constructing efficient routes from a single starting point to a single school. However, other scenarios (e.g., buses starting from multiple places) can be addressed with minor modifications. To minimize travel time, allocating routes to origins can be modeled as a classical transportation problem using linear programming techniques. In summary, computerized routing offers efficiency gains, cost reduction, and optimization opportunities for the school bus system.

####  Bertsimas, D., Delarue, A., & Martin, S. (2019). Optimizing schools’ start time and bus routes. *Proceedings of the National Academy of Sciences*, 116(13), 5943–5948. https://doi.org/10.1073/pnas.1811462116

Spreading start time allows school districts to reduce transportation costs by reusing buses between schools. However, assigning each school a time involves both estimating the impact on transportation costs and reconciling additional competing objective. These challenges force many school districts to make myopic decisions, leading to an expensive and inequitable status quo.
Ex:  most American teenagers start school before 8:00 AM, despite evidence of significant associated health issues
They propose an algorithm to jointly solve the school bus routing and bell time selection problems. Our application in Boston led to $5 million in yearly savings (maintaining service quality despite a 50-bus fleet reduction) and to the unanimous approval of the first school start time reform in 30 years. [See more details here](https://www.pnas.org/doi/epdf/10.1073/pnas.1811462116)

#### Bhargava, A. Y. (2016). *Grokking algorithms: An illustrated guide for programmers and other curious people *(1st ed.). Manning. https://edu.anarcho-copy.org/Algorithm/grokking-algorithms-illustrated-programmers-curious.pdf

This source provides a detailed explanation of algorithms, focusing on efficiency and the use of Big O notation to analyze their performance. An algorithm is defined as a set of instructions for accomplishing a task, with every piece of code being an algorithm. Choosing the most efficient algorithm, in terms of time or space optimization, is crucial. Big O notation is introduced as a tool to analyze and compare the speed of algorithms, describing the number of operations and establishing the worst-case run time. The entry details five common Big O run times from fastest to slowest: O(log n) for logarithmic time (e.g., binary search), O(n) for linear time (e.g., simple search), O(n log n) for efficient sorting (e.g., quicksort), O(n²) for slower sorting (e.g., selection sort), and O(n!) for factorial time (e.g., the traveling salesperson problem). The latter is highlighted as a computationally intensive problem with no fast known solution, often requiring approximate solutions.

The source also explores graph algorithms, specifically Dijkstra’s algorithm, which finds the shortest path in a weighted graph. The four-step process of Dijkstra’s algorithm is outlined, emphasizing its suitability for directed acyclic graphs (DAGs) with positive weights. It also suggests the Bellman-Ford algorithm for graphs with negative weights. It contrasts Dijkstra’s algorithm with the breadth-first search, used for unweighted graphs. Additionally, the entry discusses the concept of greedy algorithms, which optimize locally to achieve a global optimum, and mentions NP-complete problems like the traveling salesman problem, recommending approximation algorithms for such cases. Overall, this source serves as a comprehensive guide to understanding algorithm efficiency, graph algorithms, and problem-solving strategies in computer science.

#### Chen, D.-S., Kallsen, H. A., & Snider, R. C. (1988). School bus routing and scheduling: An expert system approach. *Computers & Industrial Engineering, 15*(1), 179–183. https://doi.org/10.1016/0360-8352(88)90082-4

The paper addresses the challenge of efficiently routing and scheduling school buses for a rural school system. It focuses on two main components: routing (determining the stop-to-stop route for each bus) and scheduling (determining times at all bus stops). The authors use an expert system programmed in TURBO PROLG, specifically designed for IBM/XT computers. This system aims to optimize bus routes and schedules for rural county school systems in Alabama. The bus routes are designed to satisfy various constraints, including bus capacity, student riding time, school time windows, and road conditions. The goal is to minimize the number of buses required, reduce fleet travel time, and balance bus loads. In summary, the paper proposes an intelligent approach to address the complexities of school bus routing and scheduling, considering both efficiency and practical constraints.

#### Ellegood, W. A., Solomon, S., North, J., & Campbell, J. F. (2020). School bus routing problem: Contemporary trends and research directions. *Omega, 95*, 102056. https://www.sciencedirect.com/science/article/pii/S0305048318305127

This source concentrates on the school bus routing problem (SBRP), which solutions are critical to the function of a safe and dependable school bus system to transport students. The ability to generate a  highly functional SBS (school bus system) is dependent on adopting new research that examines real world problems faced by school bus systems. This problem setting includes issues like mixed loading or students across all grades riding a single bus, and serving multiple schools across a city or county. This source presents an upgraded assessment of literature that  approaches the notion of shifting to metaheuristic solutions to optimize the new real world approach to the intricate problem settings of the SBS. By reviewing publications chosen by potential to present methods that examine an aspect of the SBRP it allows for the contemplation of the problems characteristics and the methods of solution. A classification strategy is implemented to organize each category of  the literature in terms of problem characteristics and the more specific criteria that encompass school bus routes. A major portion of recent publications on the  bus route generation sub-problem, whose main characteristics are: Bus stop selection (BSS), Bus route generation (BRG), Bus route scheduling (BRS) have focused on reducing a single part of the cost; either the number of buses or the distance traveled. Publications on the bus stop selection sub-problem seek to minimize one of three objectives, total student walking distance (SWD), number of bus stops (NS), or shared bus stops (SBS). A number of SBRP publications  present models seeking to improve the equity between trips by minimizing the maximum ride length (MRL) [1,14,75,88]. The ride length of a trip is measured as the time or distance from the first bus stop to the destination school. Therefore, minimizing the MRL seeks to improve the fairness of ride length between trips. Within this bus route literature there are several constraints and within new SBR literature 5 additional constraints have been proposed to adapt to realistic issues with bus routes. Recent research considers the modern complexities of the SBS. A key  trend in solution approaches has been the application of a variety of metaheuristic algorithms, which are a natural fit for the greater model complexity. Among several decades of research there are key components that prove to be vital grounds for future research. 1) solution approaches, 2) analysis of mixed loading, 3) incorporating ridership uncertainty, 4) broader models to incorporate social and cultural factors, and 5) implementation of SBRP solution approaches.
In summary, newly proposed ideas seem to perpetuate the efficient development of modern SBS.

#### *Gleason, J., Belcher, J., Savich, P., & Britt, D. (2008). Incorporating a Critical Pedagogy of Place in the Mathematics Classroom: Rural School Bussing. Journal of Teaching and Learning, 5, 23–37.* https://doi.org/10.22329/jtl.v5i2.252

There are unique attributes of rural areas that are different from the urban
lower population density, greater travel distance per route, fewer riders per bus stop, more stops per route, fewer or virtually no one-way streets, more buses staying overnight at drivers’ homes, and fewer alternative roads available for the bus stops remote from the school.
Routes are generated to reduce the number of buses required and the fleet traveling distance.

#### Mandujano, P., Giesen, R., & Ferrer, J.-C. (2012). Model for Optimization of Locations of Schools and Student Transportation in Rural Areas. *Transportation Research Record, 2283*(1), 74–80. https://doi.org/10.3141/2283-08

The methodology used in this study for optimizing rural school locations and student transportation involves defining constraints for school types and classroom allocations, balancing operational needs with student distribution, and considering user and decision-maker preferences. It employs a heuristic model for routing and shift programming, improving transportation efficiency by scheduling routes and integrating pickup and delivery. Applied in Barão de Grajaú, Brazil, the model reduced the number of schools and costs. Future research could refine transportation proxies, analyze demographic changes, and integrate public transportation, enhancing the model’s adaptability and comprehensiveness. This journal helps by giving us a potential optimization algorithm for a place that has a similar problem. A problem with this is the math is rather complicated making it difficult to do ourselves. 

#### Moura Miranda, D., Camargo, R., Vieira Conceicao, S., Porto, M., & Nunes, N. (2021). A metaheuristic for the rural school bus routing problem with bell adjustment. *Expert Systems with Applications, 180*, 115086. https://doi.org/10.1016/j.eswa.2021.115086

Adjusting school working times (bell adjustment) as a solution → Miranda et al (2021) proposes different bell adjustment strategies for a rural setting
Increase managerial flexibility and lower transportation costs
Deal with more complex solution design and greater computational complexity, underlaid by the scarce literature on the theme
Results of statistical analysis show significant cost savings with or without multi-loading
Instances with a lower number of vehicles and a higher number of schools = higher savings 

####  ​​Park, J., & Kim, B.-I. (2010). The school bus routing problem: A review. *European Journal of Operational Research, 202*(2), 311–319. https://doi.org/10.1016/j.ejor.2009.05.017

This paper comprehensively reviews the school bus routing problem (SBRP). SBRP seeks to plan an efficient schedule for school buses where each bus picks up students from various stops (bus stops, in the paper) and delivers them to their designated schools. SBRP contains a class of problems (maximum capacity of a bus, maximum riding time of a student, the time window of a school) and smaller sub-problems.
There are 5 ways to solve a SBRP issue:
data preparation
Location-routing problems (LRPs):
bus stop selection
bus route generation
→ Solutions:
Location-allocation-routing (LAR): determines a set of bus stops for a school and assigns students to these stops → routes are then generated for these stops → tend to generate excessive routes
ARL: students are allocated to clusters, and then bus stops are selected, and a route is generated 

(Demonstration of the 2 strategies)
school bell time adjustment
route scheduling: specifies the exact starting and ending time of each route and forms a chain of routes that can be executed successively by the same bus
**Notes:
→ Although these sub-problems are not independent but are highly interrelated, they are treated separately in most existing approaches
→ The solution approach for SBRP may differ depending on whether the surroundings of the service are urban or rural
→ The problem of routing special-education students is fundamentally different from the problem of routing general students: 
Special-education students are picked up and dropped off directly at their homes and not at their bus stops
 More rigid restrictions on the maximum riding time for a special-education student in a bus than for a general student
Each student should be served differently depending on the severity of his/her particular disability. Since some students need special equipment and help, they should be assigned to a special bus that can serve them ( student-bus eligibility)  

#### Ripplinger, D. (2005). Rural School Vehicle Routing Problem. *Transportation Research Record, 1922*(1), 105–110. https://doi.org/10.1177/0361198105192200114

School bus routing problem traditionally been defined in an urban context → rural areas have unique attributes of the problem (longer ride time and larger attendance areas)
In such cases, investigate what size and mix of vehicles are most efficient, factoring in the need to transport students with special needs
→ Ripplinger (2005) develops a new mathematical model and new heuristic
The new heuristic has 2 parts:
construct the initial route
improve it using a fixed tenure tabu search algorithm
→ Compared to other existing bus routing heuristic, this one provides a set of routes that is: lower ride times, decreased likelihood of injury + cost

#### Russell, R. A., & Morrel, R. B. (1986). Routing Special-Education School Buses. *Interfaces, 16*(5), 56–64. https://doi.org/10.1287/inte.16.5.56

[Russell and Morrel (1986)](https://www.sciencedirect.com/science/article/pii/S037722170900349X#bib63) constructed an initial solution by employing a modified savings algorithm ([Clarke and Wright, 1964](https://www.sciencedirect.com/science/article/pii/S037722170900349X#bib20)) and improved the solution by the 3-opt algorithm and M-TOUR improvement algorithm ([Russell, 1977](https://www.sciencedirect.com/science/article/pii/S037722170900349X#bib61)). 
However, since special-education routes often have several destination schools due to the diversity of students, the number of schools to be visited by a bus tends to be excessive
→ Thus, to reduce the number of school visits for a bus and student riding time, they developed a shuttle system:
the buses pick up the students and then travel to one of the two shuttle locations where the two schools with the most students are heading to. After which, the students belonging to the shuttle schools are unloaded, and the remaining students are reassigned to the buses. In their shuttle system, the number of school visits is limited to two schools. 
→ The shuttle system is effective in generating compact routes and reducing the number of schools visits for some of the routes.
In some real world problems, special-education students and general students could ride the same bus at the same time. However, to the best of our knowledge, no studies have considered this problem.

#### Schittekat, P., Kinable, J., Sorensen, K., Sevaux, M., Spieksma, F., and Johan Springael (2013) A Metaheuristic for the School Bus Routing Problem With Bus Stop Selection. *European Journal of Operational Research 229*(2): 518-528 https://www.sciencedirect.com/science/article/pii/S0377221713001586

*** Effective in urban setting, but not rural → not applicable to Franklin County 
This paper focuses on the joint problem of bus route generation and bus stop selection - 2 important SBRP sub-problem. They propose 3 simultaneous decisions to be made:
Determine the set of stops to visit
Determine for each student which stop they should walk to
Determine routes that lie along the chosen stops, so that the total traveled distance is minimized
→ A MIP model

In this figure, dots represent students, small squares represent potential stops and a big square is a destination


