The proposed approach is evaluated qualitatively by comparing the CGC algorithm output with SaTScan using continuous
Poisson process [11] on a crime dataset shown in Figure 9. The input point set in Figure 9(a) includes 64 unarmed robbery
cases in San Diego between March 2013 - 2014 [23]. The inputs are selected as r<sub>min</sub> = 0.009 degrees, θ = 5 and α<sub>p</sub> = 0.01. Maps were prepared using QGIS’ OLP [24].  

The two algorithms generated quite different results. It appears that SaTScan’s reliance on point centered circles caused it to miss a significant hotspot and its output did not satisfy the thresholds (Figure 9(b)). Also the output of the SaTScan includes small hotspots consists of two/three points which couldn’t be filtered out. CGC algorithm handles this
issue by using r<sub>min</sub> threshold.   

![Fig.9](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/fig9.PNG)  

GRHD with the CGC algorithm discovered a hotspot (Figure 9(c)- shown in green) which satisfies the input thresholds.
Although, domain experts may interpret these better, it can be stated that these crimes occurred along a road and this road surrounds a residential area where the crimes are sparse. This type of crime pattern can be seen in environmental criminology [6]. It should be noted that these crimes’ sources are anonymized (for privacy issues), meaning that we can’t compare the results with ground truth labels.

> [6] P. J. Brantingham and P. L. Brantingham, Environmental criminology. Sage Publications Beverly Hills, CA, 1981.  
[11] M. Kulldorff, “Satscan user guide for version 9.0,” 2011.  
[23] S. D. City, “Robbery (w/o weapon) cases in san diego in 2013,” http://www.sandiego.gov/police/services/ewatch.shtml, Accessed: 2015-03.  
[24] OpenStreetMap, http://www.openstreetmap.org/,Retrieved Jan. 2015.