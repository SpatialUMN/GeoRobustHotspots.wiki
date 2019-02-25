GRHD is important for application domains such as epidemiology, environmental criminology, ecology, medical imaging, biology, etc. where detection of circular hotspots may reveal important information for domain experts. There are three important concepts related to the detection of hotspots in these domains: Elimination of chance hotspots (prevent false positives), ability to detect a hotspot if it exists (geographically robustness), modeling hotspots with respect to diffusion model.  

Elimination of chance hotspots (i.e. false positive) is important since false positive hotspots may result in poor allocation of resources and inefficient management in critical situations (e.g. crime, epidemic). Moreover, chance hotspots may result in stigmatizing as such locations will not be visited by people. Thus in these domains (i.e., epidemiology, environmental criminology, etc.), in order to eliminate chance hotspots, statistical significance test is done.  
![G2](https://github.com/SpatialUMN/GeoRobustHotspots/blob/master/image/G2.PNG)   
Another important concept in hotspot detection is the ability to detect a hotspot if it really exists (geographically robustness). In some application domains, the cost of failing to detect a hotspot although it really exists has important consequences (e.g. unnecessary deaths). Thus a hotspot detection technique should manage to detect all existing hotspots.  

Spread of infectious diseases and crime is tend to be similar to the diffusion model in physics and chemistry. Diffusion
means that molecules or heat will move away from their sources once they are discharged. Similarly, diffusion model
provides a natural way to describe the “circular diffusion” of cases (i.e. diseases, crimes). For example, most infectious
diseases move from their source to physically nearest neighbors and these transmit the disease to their nearest neighbors
and so on, causing hotspots of cases around the sources of diseases [2]. This also gives rise to circular footprints of hotspots in isotropic geographies.   

Next, two example application domains will be introduced to illustrate these three important concepts.   

Epidemiology is the study of distribution and determinants of disease spread across human populations and the applications
to prevent and control the spread of a disease [3]. In epidemiology, infectious disease cases are known to follow diffusion models. For example, malaria transmission tends to be spatially heterogeneous around a radius [4]. The ability to detect (geographically robustness) these hotspots will help officials to take the required precautions to prevent the diffusion of a disease and elimination of chance hotspots (prevent false positives) will prevent waste of resources. For example, Ebola outbreak in 2014 raised concerns about the poor allocation of resources and the late reaction of the officials [5].  

Environmental Criminology is the study of criminal patterns and how crimes are affected by the physical environment
of the criminal [6]. An important theory in environmental criminology namely “Crime Pattern Theory” states that most
of the serial crimes diffuse within a radius around an anchor point of a criminal [6]. The ability to detect (geographically robustness) these hotspots of crimes will help officials to decide where to deploy new units to prevent new crimes and will point out the “anchor point” to determine the criminal’s location [7], [8]. Similarly, elimination of chance hotspots (prevent false positives) will help security officials to focus their efforts to a specific location and will prevent stigmatizing of neighborhoods. For example, a recent study shows that property values are affected by crime hotspots [9].

***

>[1] J. Snow, On the mode of communication of cholera. John Churchill, 1855.  
[2] G. F. Pyle, Applied medical geography. VH Winstond and Sons, 1979.  
[3] R. M. Merrill, Introduction to epidemiology. Jones & Bartlett Publishers, 2013.  
[4] J. F. Mosha et al., “Epidemiology of subpatent plasmodium falciparum infection: implications for detection of hotspots with imperfect diagnostics,” Malar J, vol. 12, no. 221, pp. 10–1186, 2013.  
[5] A. Sifferlin, “The 5 Biggest Mistakes in the Ebola Outbreak,” Time Magazine, http://time.com/3426642/the-5-biggest-mistakes-in-theebola-outbreak-so-far/, Sept 25 2014.  
[6] P. J. Brantingham and P. L. Brantingham, Environmental criminology. Sage Publications Beverly Hills, CA, 1981.  
[7] L. W. Kennedy and D. R. Forde, “Routine activities and crime: An analysis of victimization in canada*,” Criminology, vol. 28, no. 1, pp. 137–152, 1990.  
[8] J. Eck et al., “Mapping crime: Understanding hotspots,” 2005.  
[9] L. N. Boggess, R. T. Greenbaum, and G. E. Tita, “Does crime drive housing sales? evidence from los angeles,” Journal of Crime and Justice, vol. 36, no. 3, pp. 299–318, 2013.