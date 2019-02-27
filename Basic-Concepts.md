#### Definition 1:   
A point set P is a collection of geolocated points (i.e. crime, disease locations). A point p ∈ P is associated with a pair of coordinates (x, y) representing its spatial location in the study area S.  

#### Definition 2:   
Study area S is the minimum orthogonal bounding rectangle of P in the two dimensional Euclidean space. The area of S is denoted as area<sub>S</sub>.  

#### Definition 3:   
Given center coordinates (x, y), Circle C is the closed curve where any point on its perimeter is equidistant with a radius r to its center. Each C has three parameters: x, y coordinates of its center and its radius r. The area of C is denoted by area<sub>C</sub>.  

#### Definition 4:   
Log Likelihood Ratio (Log LR<sub>C</sub>) is the interest measure that is used as the test statistic for a candidate circle C [15], [18], [19]. The equation can be shown as;

![math1](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/math1.PNG)  

B is the expected and c is the observed number of points in a particular area, |P| is the cardinality of P and I() is
an indicator function. I() = 1 when the candidate hotspot has more points than expected (c > B) and I() = 0 otherwise [11].  
For example, the area of the circle on the right in Figure 3(d) is π ∗ r<sup>2</sup> = 3.14 ∗ 7.71<sup>2</sup> = 186.62 and area(S) = 50 × 50 = 2500. Thus B = 800×186.62/2500 = 59.72. In this circleC, there are c = 199 points. Finally, I = 1 since 199 > 59.72.  
![math2](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/math2.PNG)  

#### Definition 5:   
Monte Carlo Simulation (MCS) is a randomization test which is used to get the distribution of the test statistic (Log LR<sub>C</sub>). MCS is done as follows; first, m random point sets (P<sub>random<sub>1...m</sub></sub> ) are created in the study area S. For each P<sub>random<sub>1...m</sub></sub> , new circles are enumerated and the maximum Log LR<sub>C</sub> of each P<sub>random<sub>1...m</sub></sub> is stored in decreasing order in a list, namely Log ![math3](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/math3.PNG).  

**Hypothesis Test:** In GRHD, the null hypothesis (H<sub>0</sub>) states that the points are distributed randomly according to a homogeneous Poisson process over the study area S. The alternative hypothesis (H<sub>1</sub>) states that the inside of a circle C has a higher number of points than outside [15]. Using the test statistic (Log LR<sub>C</sub>) of a circle C and the distribution of the test statistic (acquired by MCS), the statistical significance of C is
determined. The statistical significance (p-value) of a circle C is computed by finding the position (order) of its Log LRC in the distribution of the test statistic (Log ![math3](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/math3.PNG) ) and dividing that position by m+1. Given a desired significance level (α<sub>p</sub>), if p-value ≤ α<sub>p</sub>, then H<sub>1</sub> can not be rejected.
