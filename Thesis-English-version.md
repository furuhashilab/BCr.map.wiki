# Efficient Methods for Adding Building Footprints to OpenStreetMap 
## Development of a Cross-Platform Editing Tool Using a Progressive Web App 

Ayame Otsuki  
10th January 2019  



## Abstract

This study focuses on the OpenStreetMap (OSM) platform to analyze the distribution of existing building data, confirming that building data is still lacking in Japan, even within Densely Inhabited Districts (DIDs). Furthermore, as exemplified by crisis mapping, developing countries suffer from a scarcity of such building information, prompting numerous map volunteers to continuously input building data, particularly in Africa and Asia. Focusing on this lack of sufficient building data both in Japan and globally, this research proposes and implements an efficient method for inputting building outlines.  

As of January 2019, existing tools for building entry on OSM included the PC and web browser-based iD Editor, the standalone Java application JOSM, and the iOS app Go Map!!. However, no tool existed that allowed users to quickly input buildings via smartphone during their daily spare time. To address this, we developed "BCr.map," an independent, multi-device, cross-platform building input tool utilizing JavaScript, Leaflet.JS, and Progressive Web App (PWA) technologies, and evaluated its input efficiency by comparing it with major existing editing tools.  

Additionally, we analyzed the proportions of OSM data created by each editing tool to clarify usage trends and changes in user counts. Based on these trends, we proposed a building input tool aimed at achieving a simple, intuitive user interface independent of specific devices like PCs or smartphones. We hypothesized that because BCr.map opens in a web browser, its launch time would be shorter than that of JOSM (a standalone PC application), and it would allow faster building outline input than the iD Editor, which lacks a specialized plugin for building entry.  

To test this hypothesis, an experiment was conducted where subjects mapped building outlines using three editing tools—iD Editor, JOSM, and BCr.map—for three sessions of three minutes (180 seconds) each, and the number of drawn buildings was measured. The experimental results showed that BCr.map was able to input the largest number of building outlines for tasks lasting under two minutes. Although the experiment was conducted on PCs for BCr.map to align with iD Editor and JOSM, the results indicated that BCr.map is the most suitable of the three as a tool for quick and easy building mapping due to its compatibility with smartphones. However, through the experiment, we identified the need for new features in BCr.map and considered specifications that would allow even more efficient building outline input. In conclusion, providing a plugin function for inputting building outlines, combined with optimizing building polygon inputs—represented by the right-angle correction attempted in this implementation—can be considered an efficient approach.  
  


## Introduction

### 1.1 Research Background
What kind of editing tools are needed to encourage the collection of more building data on OpenStreetMap (OSM)? This question first occurred to me at the end of my junior year at university. At that time, I was working on a PC to edit and add more than 10,000 "building" data entries to OSM within a short period, specifically covering the Shimogyo Ward area in Kyoto. Through this experience, I began to wonder whether this map-editing work could be done on smartphones and if there might be a more efficient way to draw building data. Simultaneously, I realized once again that even within densely populated districts, there are still areas where building data remains visibly insufficient on OSM.  
I discovered OSM shortly after entering university and began editing it using the PC-based editing tool iD Editor as early as April of my freshman year. Furthermore, I have had the opportunity to attend State of the Map (SotM) conferences three times, including State of the Map International 2017, State of the Map Asia 2017, and State of the Map Japan 2018. Participating in these conferences allowed me to experience the growth of OSM firsthand and recognize its potential for future development. As I write this graduation thesis, I wish to give form to my gratitude toward OSM—a platform that significantly transformed my university life—and contribute to its community by analyzing it through this research theme.  

### 1.2 Map Licensing Conditions
Why does the name "OpenStreetMap" include the word "open"? It is because the OSM map is legally highly open in terms of its licensing. To provide a comparison of map terms of service, let us examine Google Maps / Google Earth. According to the prohibited conduct listed in the official Google Maps / Google Earth Terms of Service on Google Inc.’s website, users are forbidden from "redistributing or selling any part of Google Maps/Google Earth or creating a new product or service based on Google Maps/Google Earth (except as permitted through the Google Maps/Google Earth APIs in accordance with the terms of service)" and "copying content (except as permitted by the Google Maps, Google Earth, and Street View Permissions page or applicable intellectual property law, including 'fair use')." In short, this prohibits printing Google Maps onto paper without authorization. Similarly, ZENRIN CO., LTD. sells residential maps at 300 yen (tax included) per sheet.
In contrast, geographic data in OSM was originally licensed under CC-BY-SA, but the license was transitioned to the Open Database License (ODbL) 1.0 on September 12, 2012. Under the ODbL, data is distributed under a free license; even when printing maps, users are free to do so as long as they credit OSM as the data source somewhere on the printed material, product, or distributing website. Because commercial use is also permitted, many well-known companies leverage OSM. Making maps—information so closely tied to people's daily lives—open helps bridge the information gap. While maps once held the status of military secrets, they have evolved into something entirely open today. From a licensing perspective, OSM can be considered an exceptionally flexible map service.  

### 1.3 History of OpenStreetMap
Fundamentally, OpenStreetMap is an open, free map created through the grassroots power of citizens, often referred to as the "Wikipedia of maps." This moniker stems from the fact that OSM is built entirely by volunteer mappers. OSM was founded in 2004 by Steve Coast, initially focusing on mapping the United Kingdom. On August 22, 2006, the OpenStreetMap Foundation was established, and version 1 of JOSM, a major OSM editing tool, was released in the same year. Since 2008, the number of registered users on OSM has grown steadily, as illustrated in the graph below.  
![https://wiki.openstreetmap.org/wiki/File:Osmdbstats1_users.png](https://wiki.openstreetmap.org/w/images/7/79/Osmdbstats1_users.png)  
  　
Although the data is somewhat dated, coming from a 2015 dataset, the graph below illustrates the number of users by country. Among the top 20 countries, Germany, the United States, Russia, France, and the United Kingdom had the largest user bases in that order, while Japan ranked 16th. 
![https://www.openstreetmap.org/user/SimonPoole/diary/40246](https://user-images.githubusercontent.com/13360878/50740154-c33e9e80-122d-11e9-93c3-4ff4bafb8c70.png)  

### 1.4 Data Analysis of OpenStreetMap
### 1.4.1 Data Analysis of OpenStreetMap - Statistics
First, the graph below shows the data statistics for points (Nodes), lines (Ways), and Relations in OSM, revealing an overall upward trend, with Node data in particular increasing year by year. A significant surge in data volume is observable over approximately three months between October 2007 and January 2008, and the cumulative data volume has shown a steady, right-shouldered growth on the graph since 2009.
 　
![https://wiki.openstreetmap.org/wiki/File:Osmdbstats2.png](https://wiki.openstreetmap.org/w/images/e/e3/Osmdbstats2.png)

Additionally, the graph below, which isolates the statistics for lines (Ways) and Relations, clearly illustrates that Way data has increased drastically compared to Relation data. While this trend was difficult to detect in the previous graph due to the overwhelming volume of Node data, the graph below demonstrates that Ways—representing features such as roads—have been steadily increasing on OSM.

![https://wiki.openstreetmap.org/wiki/File:Osmdbstats2Ways.png](https://wiki.openstreetmap.org/w/images/d/dc/Osmdbstats2Ways.png)

### 1.4.2 Data Analysis of OpenStreetMap - Building  

As the next step in our OSM data analysis, we examine "building" data—specifically features tagged with "building" on the platform. As of January 6, 2019, at 00:58 (UTC), there were 329,208,612 building data entries registered on OSM. While this total of approximately 330 million buildings appears vast, let us consider a simple estimate: if we assume a global population of 7.5 billion and a rough ratio of one building for every five people, there would be approximately 1.5 billion buildings in the real world. Of course, this ratio is not based on strict empirical evidence; the number of buildings varies greatly by country and region, and the real world includes a diverse range of structures, such as commercial facilities. However, this estimation serves to illustrate that the roughly 330 million buildings on OSM do not yet fully cover all existing buildings in the world. Because analyzing the data on a global scale involves a massive volume that can only be grasped intuitively, we next conducted a regional analysis.

![https://taginfo.openstreetmap.org/keys/building](https://user-images.githubusercontent.com/13360878/50740668-2bdd4980-1235-11e9-946a-6b17191cd9bd.png)　
　
The graph below represents a global distribution map of building data on OSM.

![https://taginfo.openstreetmap.org/keys/building#map](https://user-images.githubusercontent.com/13360878/50740665-23850e80-1235-11e9-9f56-33aa0a1ab13e.png)


### 1.4.3 Data Analysis of OpenStreetMap - By Region   

When analyzing data on OSM, examining data from a regional perspective is highly critical. This is because areas without human population naturally lack real-world features like buildings and roads, resulting in a lower volume of map data. Regarding the gap in map infrastructure, it is essential to distinguish whether an area simply lacks features to be mapped, or if it is a Densely Inhabited District (DID) that remains unmapped despite containing features.  
The two maps below compare OSM data between the Tokyo area in Japan and a remote mountainous region in Mongolia, both rendered at the same zoom level. While the results clearly demonstrate a stark contrast in data volume, this particular comparison cannot be categorized as an issue of map infrastructure inequality. In this specific mountainous area of Mongolia, there are no residents, leading to the conclusion that detailed maps are likely not required, or that there are simply no physical features to be recorded on the map.  

* Tokyo area 　　  
![Tokyo-https://www.openstreetmap.org/#map=14/35.6842/139.7251](https://user-images.githubusercontent.com/13360878/50740887-3f8aaf00-1239-11e9-8670-c37032752ad0.png)  

* deep in the mountains of Mongolia  
![Mongolia-https://www.openstreetmap.org/#map=14/45.2946/97.2338](https://user-images.githubusercontent.com/13360878/50740889-41547280-1239-11e9-9aee-e3b1c4cb46a2.png)   


Next, excluding uninhabited areas and working under the assumption that where there are people, there are buildings, we analyzed the map infrastructure gap in Densely Inhabited Districts (DIDs) using the OSM Analytics Tool. Developed by the Humanitarian OpenStreetMap Team (HOT), the OSM Analytics Tool is a platform designed to visualize and analyze the progress of mapping activities on OSM.
　
* Global distribution map of OSM data with the "building" tag
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741167-f63c5e80-123c-11e9-9b67-6ec947a7ef08.png)

Looking at the global distribution map, areas with high and low concentrations of building data can be identified at a glance. In China, which has the largest population, the volume of building data is extremely low compared to the European region. Furthermore, in India, which has the second largest population, a Dutch mapping company historically donated old maps of India to OSM, causing a temporary surge in India's OSM data at that time. Even considering this event, the map indicates that the amount of building data on OSM in India cannot be deemed sufficient relative to its population.  

* OSM building density around Europe　　　  
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741049-84174a00-123b-11e9-88c0-6f955d9b0561.png)　　

Particularly High Building Densities in France and Germany As the birthplace of OSM, Europe exhibited a conspicuously larger volume of building data compared to other regions. Within Europe, countries such as France, Germany, the Netherlands, Belgium, the Czech Republic, and Slovakia were particularly dense with building data.  


* OSM building density across the United States
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741057-8b3e5800-123b-11e9-9bb3-99fe0a468d97.png)

 When viewed from this perspective, it becomes clear that the United States has less building data compared to Europe. Even when focusing on regions with high population densities, such as California (along the southwest coast), Texas, and areas along the East Coast, the volume of data remains insufficient. Additionally, it was confirmed that in the US, building data entry has progressed along major transport corridors, such as Interstate 80. Although not strictly building data, it is worth noting that the US historically experienced large-scale imports of road data into OSM on a state-by-state basis.  
　　
* OSM building density in Central Africa 
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741059-8f6a7580-123b-11e9-90ee-ea2eacd53497.png)

In Africa, the data reflects the results of mapping efforts by individuals worldwide who responded to various crises, such as the major Ebola outbreak in 2014. These efforts include commitments from humanitarian organizations, such as the Humanitarian OpenStreetMap Team (HOT), engaged in remote armchair mapping.  


* OSM building density around Japan 
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741062-94c7c000-123b-11e9-8d1e-19c8ce3430c2.png)

While it was clear that building data is abundant in areas with high population densities, such as the Kanto region, a more detailed analysis of the data in Japan is conducted in the following chapter.  

### 1.4.4 Data Analysis of OpenStreetMap - Japan  

For the analysis of OSM building data in Japan, we compared various regions by overlaying the 2015 Densely Inhabited Districts (DIDs) layer (provided by the Statistics Bureau of the Ministry of Internal Affairs and Communications) using the OSM Analytics Tool and the GSI Maps provided by the Geospatial Information Authority of Japan.  

* GSI Map of the Greater Tokyo Area (Densely Inhabited Districts)  
![https://maps.gsi.go.jp/#9/35.639581/139.725258/&base=std&ls=std%7Cdid2015&blend=0&disp=11&lcd=did2015&vs=c1j0h0k0l0u0t0z0r0s0f1&d=vl](https://user-images.githubusercontent.com/13360878/50741067-9beece00-123b-11e9-97c2-70bec58153c5.png)

* OSM building density in the Greater Tokyo Area 
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741070-a27d4580-123b-11e9-810a-d2e3ba697414.png)

Looking at the suburbs of the Greater Tokyo Area, it became clear that the amount of building data was insufficient relative to the population in several regions, such as the southern area of Yokohama City, a few kilometers north of Edogawa Ward, and along the northwestern coast of Chiba Prefecture. Moving north from the Asakusa downtown area along National Route 4, a building data vacuum extended all the way near Kasukabe. Furthermore, a higher-zoom analysis revealed that even in areas that appeared to have comprehensive coverage at first glance, the data distribution was highly uneven and inconsistent.  

* GSI Map of the Nagoya and Osaka Regions (Densely Inhabited Districts)  
![https://maps.gsi.go.jp/#9/34.818903/136.117290/&base=std&ls=std%7Cdid2015&blend=0&disp=11&lcd=did2015&vs=c1j0h0k0l0u0t0z0r0s0f1&d=vl](https://user-images.githubusercontent.com/13360878/50741647-2b4baf80-1243-11e9-9d68-8d9995c87252.png)

* OSM building density around Shizuoka, Nagoya, and Osaka 
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741073-ab6e1700-123b-11e9-9032-46bb8c4654cf.png)

Although the southern area of Nagoya and the southern and eastern sides of Osaka are also designated as Densely Inhabited Districts (DIDs), the volume of building information in these regions was low. In contrast, it was found that a large amount of building data was mapped on OSM in the coastal areas of Shizuoka Prefecture, despite these regions not being classified as Densely Inhabited Districts.  

* GSI Map of the Shikoku and Kyushu Regions (Densely Inhabited Districts)  
![https://maps.gsi.go.jp/#8/32.528452/131.426718/&base=std&ls=std%7Cdid2015&blend=0&disp=11&lcd=did2015&vs=c1j0h0k0l0u0t0z0r0s0f1&d=vl](https://user-images.githubusercontent.com/13360878/50741076-b32dbb80-123b-11e9-9842-77ad5c676b85.png)

* OSM building density around Shikoku and Kyushu  
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741079-baed6000-123b-11e9-8082-07be8b1e00d7.png)

* OSM building density in Kumamoto, 2015 version  
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741080-c0e34100-123b-11e9-8568-400a0670cf2e.png)

* OSM building density in Kumamoto, 2016 version 
![https://osm-analytics.org/#/](https://user-images.githubusercontent.com/13360878/50741081-c17bd780-123b-11e9-8a8e-82875d69abc8.png)

In the Densely Inhabited Districts (DIDs) of the Kyushu and Shikoku regions, it was found that mapping has progressed significantly in the areas of Kumamoto Prefecture that were heavily affected by the earthquake. To verify exactly when this data was input, we examined the timeline using the time-series analysis function of the OSM Analytics Tool. The difference in data volume between 2015 and 2016 is clear at a glance. This is undeniably the direct result of mappers from around the world collaborating to rapidly add building data for the Kumamoto area immediately following the earthquake.  

The insights gained from this analysis of OSM building data indicate that while building data coverage in Europe is exceptionally advanced compared to other regions, there are still significant areas within Japan's Densely Inhabited Districts (DIDs) where OSM building data remains notably insufficient.  


### 1.5 Introduction to OpenStreetMap Editing Tools  

Editing tools used to modify maps within OSM can be broadly categorized into PC-based and smartphone-based applications. This thesis introduces several well-known OSM editing tools: "JOSM," "iD Editor," and "Field Papers" for PCs, and "maps.me," "Mapillary," "OpenStreetCam," "Go Map!!," and "Mapswipe" for smartphones.  

PC-based editing tools include standalone applications that require software installation, as well as browser-based tools that operate directly within a web browser. Among PC-based OSM editing tools, "Potlatch 2" was a standalone application widely used between 2011 and 2014 targeted at intermediate users; however, because this thesis focuses primarily on next-generation editing tools, it is excluded from this study.  
  
### 1.5.1 Introduction to OpenStreetMap Editing Tools - JOSM  
JOSM, which stands for "Java OpenStreetMap Editor," is a PC-based editing tool that is highly efficient for editing large volumes of data at once and allows for offline mapping. However, JOSM requires a Java Runtime Environment (JRE) to be installed on the user's PC, meaning users must install Oracle Java. A key advantage of standalone tools, particularly JOSM, is the ability to edit OSM data offline; users only need a network connection when uploading their modified data to the server.  

Additionally, JOSM features a plugin system that allows users to customize the toolbar to fit their preferences. It also includes specific functions to easily draw building data parallel or perpendicular to existing line features like roads. By adding the specialized "building" plugin to the toolbar, users can map a rectangular building simply by clicking three points along its diagonals. Conversely, a disadvantage of JOSM is the necessity of periodic Java updates. In this regard, browser-based tools save effort since they automatically open the latest version by default every time they are launched.  

The user interface (UI) of JOSM features an editing toolbar aligned in a single column on the left edge, similar to many image editing software packages, making it familiar to experienced software users. On the other hand, for first-time users, determining which specific plugins are necessary for their mapping needs can be challenging. When editing maps in JOSM, users must first download background map data from the OSM server. While the subsequent editing process can be done completely offline until the data is uploaded, this offline nature makes it crucial to avoid editing conflicts with other mappers working in the same area in real time. Therefore, when multiple users are mapping the same region, it is highly recommended to allocate specific task areas in advance. Overall, JOSM is an editing tool exceptionally well-suited for inputting a massive amount of building data within a short period.  

* User interface of JOSM  
![JOSM](https://user-images.githubusercontent.com/13360878/50778177-a1eaba80-12e0-11e9-94b5-9ef2db87d659.png)

### 1.5.2 Introduction to OpenStreetMap Editing Tools - iD Editor  

iD Editor is a PC-based, browser-type OSM editing tool designed with the primary objective of establishing a simple and easy-to-understand mapping platform. Because it is a browser-based application, it fundamentally requires an online environment to be launched and utilized. Since May 2013, iD Editor has been integrated into the official OpenStreetMap.org website, allowing users to edit OSM directly from the homepage. Among PC-based editing tools, iD Editor serves as the most accessible and user-friendly platform for beginners.  

A major advantage of iD Editor is its intuitive and straightforward operation. Additionally, it allows users to easily switch background maps, such as transitioning to satellite imagery. Since iD Editor is browser-based, users do not need to manually update the software version. Conversely, regarding workflow efficiency compared to JOSM, while the copy-and-paste function is convenient for duplicating identical features, it becomes impractical when the structures to be added differ in shape. In such cases, users must manually click every single corner of each building, which reduces efficiency. Furthermore, iD Editor does not apply right-angle correction to building outlines by default, requiring users to perform an extra step to square the corners manually. Users must also manually assign attributes (tags) to each data entry after drawing a building shape. Consequently, iD Editor is better suited for editing small amounts of data rather than rapidly inputting a large volume of building data within a short period.  

* User interface of iD Editor  
![iD Editor](https://user-images.githubusercontent.com/13360878/50778347-0dcd2300-12e1-11e9-95c8-73c3744917c5.png)

### 1.5.3 Introduction to OpenStreetMap Editing Tools - Field Papers  

As implied by its name, Field Papers is an OSM editing tool designed to be printed and used on paper. The workflow involves printing a map onto paper, taking it to the field, and manually writing down information directly onto the printed map on-site. Subsequently, the paper map is scanned or photographed with a high-resolution digital camera and uploaded to the Field Papers website. The uploaded paper map data can then be loaded into JOSM, allowing users to edit OSM by referencing the information handwritten on the paper.  

Mechanically, when a map is printed via Field Papers, a QR code is automatically included at the bottom of the page. This QR code contains the geographic location data of the printed area, enabling JOSM to identify the specific target location when the data is loaded and display it correctly within the editor. This system also allows for an effective division of labor: individuals who are not comfortable with PC-based mapping tasks can simply scan and upload the paper maps they filled out in the field, leaving the digital editing of the surveyed areas to other contributors. From these perspectives, Field Papers can be characterized as an editing tool exceptionally well-suited for field-based geographic surveys.  

* The Field Papers website  
![Field Papers](https://user-images.githubusercontent.com/13360878/50779448-b2e8fb00-12e3-11e9-9613-6a7400c66143.png)

### 1.5.4 Introduction to OpenStreetMap Editing Tools - MAPS.ME  

MAPS.ME is a mobile application primarily designed for viewing maps on smartphones. It utilizes OSM as its base map, and by downloading the background map of a specific area in advance while online, users can view the map offline and display their current location while inside that area.  

Although it is not widely known, MAPS.ME also includes a feature to edit its background OSM data. Specifically, it allows users to add Point of Interest (POI) data as points to OSM, as well as attach specific attributes and detailed information such as addresses to those points. However, editing lines or polygons (areas) is not supported in MAPS.ME. Since the primary purpose of the application is map viewing, this limitation is the result of a deliberate decision by the developers that optimizing the application specifically for extensive editing functions was unnecessary.  

### 1.5.5 Introduction to OpenStreetMap Editing Tools - Mapillary
  
Mapillary is a smartphone application designed for creating street-level imagery, allowing users to both capture and view street views. Just as Google Maps features Street View, OSM also utilizes street-level imagery, which is primarily generated using Mapillary. While OpenStreetCam exists as a smartphone application with similar street view creation features, Mapillary currently holds a significantly larger volume of street view data.  
Images hosted on Mapillary can be easily referenced within the iD Editor when editing OSM, thanks to the "Photo Overlays (Mapillary)" feature integrated into the editor's "Map Data" settings. Similarly, JOSM supports a "JOSM plugin for Mapillary," which enables users to execute map editing tasks while directly referencing Mapillary imagery. Regarding the licensing of Mapillary images, it was officially transitioned from CC-BY-NC to CC-BY-SA (Creative Commons Attribution-ShareAlike 4.0 International License) on April 29, 2014.

### 1.5.6 Introduction to OpenStreetMap Editing Tools - Go Map!!  

Go Map!! is an iOS-exclusive application that allows users to edit existing geographic information as well as create and add new features directly to OSM. Since it is compatible only with iOS, the availability of this editing tool is limited strictly to iPhone smartphones.
Go Map!! enables users to add point data (POIs), lines, and area features (polygons), as well as assign attributes specifying what these features represent, along with detailed information such as elevation. This makes the tool exceptionally convenient for editing OSM using only an iPhone while outdoors without a PC. However, because it is restricted to iPhone smartphones and crams a diverse range of map editing functions into a small mobile screen, the user interface of Go Map!! may feel somewhat difficult and cumbersome to navigate for beginners compared to other editing tools.  

### 1.5.7 Introduction to OpenStreetMap Editing Tools - MapSwipe  

MapSwipe is a mobile application developed to support humanitarian efforts using maps based on satellite imagery. It is compatible with both iOS and Android platforms. In terms of functionality, users swipe through satellite images and tap the screen whenever they spot a building or feature to mark its presence. This process continues until the assigned task is complete, allowing users to operate the tool with a game-like experience focused on discovering buildings.  
MapSwipe incorporates an account level-up mechanism, which strongly enhances its gamified nature. Furthermore, upon completing each task, a "Good job!" message is displayed on the screen, providing a sense of achievement and the satisfaction of contributing to humanitarian aid. However, unlike the editing tools introduced previously, MapSwipe does not allow users to directly edit OSM map data or add street view imagery. Instead, it serves as a tool that contributes to OSM data accumulation indirectly rather than directly. The areas targeted for satellite imagery verification in MapSwipe often consist of tasks corresponding to deployment destinations for organizations such as Doctors Without Borders (Médecins Sans Frontières). The data generated through MapSwipe is ultimately utilized to narrow down target areas within the HOT Tasking Manager, an OSM mapping platform developed by the Humanitarian OpenStreetMap Team.  


### 1.6 OpenStreetMap Editing Tools and Data Analysis  

In this section, we analyze which editing tools are most frequently used to create data on OSM, and examine the shifts in tool usage patterns as well as changes in user counts over time.  

* by number of users (distinct uids) 
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817797-63004780-1368-11e9-896f-9f842ca2d879.png)

The graph above compares the number of registered users for each individual editing tool against the total user base across all editing tools. The data reveals that between 2009 and 2010, over 80% of all users utilized Potlatch 0.x/1.x. From 2011 to 2013, Potlatch 2 maintained a relatively high user base, accounting for more than 50% of the total. Between 2014 and 2018, iD Editor emerged as the most dominant tool, boasting the largest number of users overall. In contrast, JOSM consistently remained at approximately 10% to 20% of the total user base throughout the entire period from 2009 to 2018.  

* by number of changesets  
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817797-63004780-1368-11e9-896f-9f842ca2d879.png)
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817798-64ca0b00-1368-11e9-84b9-8a61112e2125.png)

The graph above compares the number of changesets—the frequency with which edited information was uploaded—for each editing tool against the total number of changesets executed across all editing tools. The graph indicates that until 2013, JOSM and the Potlatch series accounted for the vast majority of the total, whereas from 2014 onward, iD Editor came to represent approximately half of all changesets. Furthermore, between 2016 and 2018, editing records could be observed from mobile map-viewing applications such as MAPS.ME, albeit in small volumes.  

* by number of edits  
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817807-6a275580-1368-11e9-9fdf-3c32b73a4c1d.png)
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817810-6b588280-1368-11e9-808e-8020964ac596.png)
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817811-6bf11900-1368-11e9-9edc-96ed3f4af462.png)

The graph above compares the cumulative number of edits made by each individual editing tool against the total number of edits executed across all editing tools. The data reveals that from 2010 to 2018, JOSM consistently accounted for around 70% of the total edits. However, between 2017 and 2018, iD Editor came to represent nearly 30% of the overall share, indicating a strong likelihood of continued growth in the future.  

　
* The plot is linear by market share of the major editors in percent and should be more easily comprehensible than logarithmic scales.   
![https://wiki.openstreetmap.org/wiki/Editor_usage_stats](https://user-images.githubusercontent.com/13360878/50817813-6d224600-1368-11e9-947d-6ae19c90af22.png)

As an overall trend, the data indicates that while web browser-based editing tools like iD Editor have recently captured a larger share of the total number of changesets compared to PC standalone applications like JOSM, JOSM remains overwhelmingly dominant in terms of the actual   number of data edits. 

This demonstrates that PC-based standalone editing tools are preferred for heavy workflows involving a large volume of edits within a single changeset. Tracing the history of OSM data modification through these three distinct metrics—user counts, changesets, and the absolute number of edits—has provided unique insights into mapping patterns on the platform.  

### 1.7 Problem Statement  
Thus far, as part of the introduction, various analyses concerning OSM have been conducted. In conclusion, it was revealed that OSM still lacks sufficient building data within Densely Inhabited Districts (DIDs). Furthermore, based on my firsthand experience using various editing tools, I propose a critical question regarding whether a more efficient methodology exists for inputting building data. Operating under the premise that the vast majority of buildings are rectangular in shape, this thesis addresses the challenge of how to map buildings onto a digital layout more efficiently.  

Considering that iD Editor—a PC-based, web browser editing tool—has maintained the largest user base over the past four years and has accounted for more than half of all changesets in recent years, alongside the emergence of smartphone applications that have uploaded data to OSM in small volumes over the past two years, I propose the clear necessity for a new editing tool optimized specifically for building data entry. Although iD Editor is a browser-based tool, it is restricted to PC use. If a browser-based editing tool could operate independently of a device's OS, function on smartphones, and deliver the user interface and responsiveness of a native mobile application, it would enable users to input building data into OSM far more simply, affordably, and even with one hand while on-site. To address this challenge, this research focuses on developing an effective editing tool and investigating efficient methods for building outline input.  



## Methods

### 2.1 Objective  
The primary objective of this thesis is to investigate an efficient methodology for inputting building outlines on OSM. To achieve this, we researched the specifications of an editing tool designed to map building outlines more efficiently. Based on recent trends in OSM editing tool usage, we adopted a web browser-based editing tool that delivers a simple, intuitive user interface independent of specific devices like PCs or smartphones. We named this tool “BCr.map."  

Furthermore, this platform implements Progressive Web Apps (PWA), a methodology for web applications that satisfies the criteria defined by Google. There are four primary reasons for adopting PWA technology:  

Interface Simplification: When launching the editing tool on a smartphone or tablet, PWA technology allows for a simpler design that eliminates redundant information from being displayed on the screen.  
Offline Capabilities: Because PWAs leverage browser APIs (such as Service Workers) to support offline functionality and push notifications, it is possible to build an editing tool capable of operating in offline environments.
Seamless Access: Utilizing PWA technology enables users to add an icon directly to their mobile device's home screen. Users can launch the web application simply by tapping the icon, which aims to minimize user friction during the startup process. Although support varies depending on the PC environment, systems running Apple's macOS allow the application to be installed and displayed as an icon.
Research Novelty: This approach allows us to propose an editing tool with distinct novelty compared to existing OSM mapping tools. No previous academic research related to OSM was found to have utilized PWA technology. Therefore, by adopting this relatively new framework released in 2017, this study aims to pioneer new possibilities for OSM editing tools.  

### 2.2 Implementation  
To enable PWA functionality, GitHub Pages was utilized to secure the website via SSL. The index.html file was configured to reference manifest.json and service-worker.js. Aerial photographs provided by the Geospatial Information Authority of Japan (GSI) were integrated as the background for the editing tool. The developed editing tool features four primary functions:  

Continuous Location Tracking: This function continuously tracks and displays the user's current location, implemented using the Leaflet.Locate plugin for the Leaflet JavaScript library.  
Adding and Deleting Building Outlines: The Leaflet.PM plugin was adopted for this functionality. Unnecessary features outside of adding and deleting building outlines were explicitly disabled by setting their respective functions to false in JavaScript.
Editing Building Outline Geometry: This function enables users to resize (scale), adjust aspect ratios, rotate, and move the drawn rectangular geometries. It utilizes the JSON files from the Leaflet.Path.Transform plugin while precisely defining the polygon editing behavior within script.js.  
GeoJSON Data Export: This function allows users to download the added and edited building outlines in GeoJSON format upon clicking a button. A button element was embedded in index.html, and JavaScript code was written in script.js to extract the building outlines as GeoJSON data and trigger the download upon user interaction.  

* The complete source code for BCr.map is publicly available on GitHub at the following link:  
[https://github.com/furuhashilab/BCr.map](https://github.com/furuhashilab/BCr.map)

* The deployed PWA editing tool can be accessed and launched directly via this link:  
[https://furuhashilab.github.io/BCr.map/](https://furuhashilab.github.io/BCr.map/)

(Caption: User interface of BCr.map when launched on an iPhone 8)  
![GSIversion](https://user-images.githubusercontent.com/13360878/50855241-abe8e800-13ca-11e9-8a1b-b663ea4c9b71.PNG)

### 2.3 Hypothesis  
We hypothesized that the startup time required for BCr.map would be shorter than that of JOSM (a standalone PC application) since BCr.map launches directly within a web browser. Furthermore, regarding the building outline input workflow, we hypothesized that BCr.map would be more efficient than iD Editor because the latter lacks a specialized building input plugin. A conceptual diagram illustrating these hypotheses is shown in the figure below.  

![C_D](https://user-images.githubusercontent.com/13360878/50902659-cff60900-145e-11e9-854f-6a4e46602e03.png)

### 2.4 Experiment  

To validate the hypotheses, an experiment was conducted to measure the number of building outlines mapped within a 3-minute (180 seconds) timeframe. This task was repeated three times across three different editing tools: iD Editor, JOSM, and BCr.map.
The experimental conditions strictly included the initialization time required to launch each editing tool before beginning actual mapping operations. Additionally, the baseline setups for each tool were defined as follows:
JOSM: The application was launched with the software already updated to its latest version and the "building" plugin pre-installed.
iD Editor: The use of copy-and-paste functions to duplicate identical building shapes was prohibited; however, utilizing the shortcut keys for adding an "Area" and applying "Right-angle correction" was permitted.
Data Restriction: The building outlines to be added were strictly limited to rectangular shapes with squared right angles.  
  


## Results

### 3.1 Results  
The experimental results are illustrated in the graph below. Additionally, a video recording of the PC screen captured during the experiment can be viewed via the link provided below.  

![Results3](https://user-images.githubusercontent.com/13360878/50900407-6d9a0a00-1458-11e9-8449-adb0218cbcb3.png)

Fig. 1 Measurement Results of Building Input Task Times Using Three Editing Tools: iD Editor, JOSM, and BCr.map  

* [Experimental video of iD Editor](https://youtu.be/kFLYZT6CSWg)    
* [Experimental video of JOSM](https://youtu.be/bF5IUjpk95Y)  
* [Experimental video of BCr.map](https://youtu.be/Gnta4OQhs-0)  

### 3.2 Evaluation

The evaluation of this experiment confirmed that JOSM takes a substantial amount of time to initialize, making it unsuitable for adding a small number of buildings in a short timeframe. Specifically, the results demonstrated that BCr.map is more efficient for editing sessions lasting under 150 seconds, while iD Editor provides better efficiency for quick tasks around 60 seconds involving a minimal number of buildings. Conversely, for workflows exceeding 3 minutes, JOSM enabled the mapping of a larger volume of building outlines, indicating that JOSM is best suited for tasks lasting 5 minutes or longer.  

However, since this experiment assumed a condition where the geometric shape of each added building varied, the copy-and-paste function of iD Editor was intentionally excluded. Hypothetically, if an experiment were conducted using identical building shapes and leveraging iD Editor's copy-and-paste function, the results would present an entirely different graph, likely outperforming BCr.map in the number of building outlines drawn.  

According to our actual experimental results, BCr.map was able to input the highest number of building outlines for tasks lasting under 2 minutes. Furthermore, while the operations and measurements for BCr.map were conducted on a PC to align with the testing environments of iD Editor and JOSM, BCr.map is fully compatible with smartphones. To be precise, although iD Editor can technically be launched on smartphones or tablets, it requires users to rotate their screens horizontally and imposes severe functional restrictions that render most core editing features unavailable. Because iD Editor can only deliver its native functionality on PCs, it was classified strictly as a PC-only tool in this thesis. In this regard, BCr.map can be concluded as the most suitable tool among the three for quickly and effortlessly mapping building outlines in a short duration.  



## Discussion

### 4.1 Discussion
To achieve the efficient building outline input methodology that forms the core of this thesis within the developed building input tool,  [BCr.map](https://furuhashilab.github.io/BCr.map/) , this section discusses two distinct categories of features: those that could not be fully completed during this development cycle, and additional functionalities required for BCr.map to serve as a practical OSM building data editing tool.  

The experimental results demonstrated that BCr.map could map a larger number of building outlines within a timeframe of under two minutes compared to iD Editor and JOSM. However, for sessions exceeding 150 seconds, JOSM surpassed BCr.map in the cumulative number of buildings drawn. Furthermore, through this experiment, I realized firsthand that the shortcut keys in iD Editor significantly reduce manual effort. Based on these insights, I identified two newly proposed features to be implemented in BCr.map to achieve a more efficient building outline input workflow:  

Shortcut Key Integration for Adding Buildings: While this issue is negligible when operating BCr.map on a smartphone, it becomes a noticeable inefficiency when working on a PC. Moving the cursor to click the "Add Building" button and then returning it to the target location on the map creates unnecessary time loss and physical effort. Implementing a keyboard shortcut would effectively eliminate this cursor travel time.  

Automatic Interpretation of Road Alignment Baselines for Optimizing Building Geometry: The inspiration for this proposed feature stems from a study by （[Geoff Boeing](https://geoffboeing.com/2018/07/city-street-orientations-world/)）, which analyzed the orientations of city streets on OpenStreetMap across 360 degrees and visualized the distribution of road directions using diagrams. By implementing a function that automatically interprets the baseline vectors of road networks within the current display view, the tool could render building outlines pre-optimized to match the angles of adjacent streets. This would significantly reduce the user's need to rotate the generated polygons manually. While JOSM possesses a feature that allows users to draw buildings perpendicular to a single selected road, the proposed functionality would completely eliminate the tedious step of manually selecting that road feature.

Next, I propose two additional features necessary for BCr.map to fully function as an active editing tool for OpenStreetMap building data:
Integration of the OSM Data Layer: Currently, the background of BCr.map is restricted to aerial photography provided by the Geospatial Information Authority of Japan (GSI). There is a critical necessity to overlay the active OpenStreetMap data layer on top of this background. Since the current version of BCr.map cannot display existing OSM data, incorporating a map view of live OSM data is paramount for it to serve as a reliable editing tool.  

Tag Assignment and Direct OSM Data Upload: This function would automatically attach building attributes (tags) used in OSM to the input outlines and allow users to upload the mapped data directly to the OpenStreetMap platform. While the current implementation of BCr.map supports exporting drawn outlines as a GeoJSON file, integrating a direct upload mechanism is indispensable for it to function as a complete standalone editing tool.  

The successful implementation of these features will further advance BCr.map as a highly efficient editing tool for inputting building outlines on OpenStreetMap.  



## Conclusion

### 5.1 Conclusion
Through this study, it was demonstrated that providing a dedicated plugin function for inputting building outlines—combined with the optimization of building polygon inputs, as represented by the right-angle correction attempted in this implementation—serves as a highly efficient methodology for adding building data to OSM. Furthermore, for PC-based editing tools, implementing a shortcut key function for adding buildings proved to be an effective approach, as it significantly eliminated the physical effort of moving the cursor. When considering the design of more user-friendly OSM editing tools, it is also crucial to account for the initialization time required to launch the platform. For instance, updating JOSM to its latest version can occasionally take approximately 20 minutes. Minimizing this startup friction for users was a point of great emphasis in developing this new editing tool. Additionally, diversifying the types of devices and operating systems compatible with editing tools can be a key factor in increasing user acquisition and active participation; this motivated our attempt to develop a cross-platform editing tool leveraging PWA technology.  

In closing, while looking forward to the future evolution of the platform, this thesis proposes four critical tasks to address the remaining challenges of the developed tool, BCr.map:  

Implementation of a Direct Data Upload Function: Enabling seamless data transmission directly to the OSM platform.  
Integration of Background Map Layer Selection: Allowing users to switch and configure different background layers.  
Keyboard Shortcut Integration for Adding Buildings: Minimizing cursor travel time and maximizing input velocity on PCs.  
Automatic Interpretation of Road Alignment Baselines: Automatically analyzing the baseline vectors of road networks within the display view to render building outlines pre-optimized to corresponding angles.  



## References

### 6.1 References

[Websites]
* Geoff Boeing(2018)-[City Street Orientations around the World](https://geoffboeing.com/2018/07/city-street-orientations-world/)
* SimonPoole(2017)-[OpenStreetMap Community Statistics Revisited](https://www.openstreetmap.org/user/SimonPoole/diary/40246)
* OpenStreetMap Japan(2019)-[OpenStreetMap Japan 自由な地図をみんなの手に](https://openstreetmap.jp/)
* OpenStreetMap Wiki(2019)-[OpenStreetMap Wiki Stats](https://wiki.openstreetmap.org/wiki/Stats)
* OpenStreetMap Wiki(2018)-[Editor usage stats](https://wiki.openstreetmap.org/wiki/Editor_usage_stats)
* Humanitarian OpenStreetMap Team(2018)-[OpenStreetMap Analytics](https://osm-analytics.org/#/)
* OpenStreetMap Taginfo(2019)-[Taginfo keys=building](https://taginfo.openstreetmap.org/keys/building#map)
* 国土地理院(2018)-[地理院地図(電子国土Web)](https://maps.gsi.go.jp/#9/35.639581/139.725258/&base=std&ls=std%7Cdid2015&blend=0&disp=11&lcd=did2015&vs=c1j0h0k0l0u0t0z0r0s0f1&d=vl)
* JOSM-developers(2019)-[JOSM Wiki](https://josm.openstreetmap.de/wiki)
* OpenStreetMap Wiki(2017)-[JA:JOSM - OpenStreetMap](https://wiki.openstreetmap.org/wiki/JA:JOSM) 
* Knight Foundation(2019)-[iD Editor](http://ideditor.com/)
* OpenStreetMap Wiki(2018)-[iD - OpenStreetMap](https://wiki.openstreetmap.org/wiki/ID)
* Alan McConchie, Seth Fitzsimmons, sudobangbang(2018)-[Field Papers](http://fieldpapers.org/) 
* MAPS.ME(2019)-[MAPS.ME](https://maps.me/)
* The Mapillary team(2019)-[Mapillary](https://www.mapillary.com/)
* OpenStreetMap Wiki(2018)-[Go Map!!- OpenStreetMap](https://wiki.openstreetmap.org/wiki/Go_Map!!)
* The MapSwipe team(2016)-[Mapswipe](https://mapswipe.org/) 
* Nyle Inc.(2018)-[PWAとは（Progressive Web Appsとは）](https://www.seohacks.net/basic/terms/pwa/)  
* @edwardkenfox(2017)-い[まさら聞けないPWAとAMP - Qiita](https://qiita.com/edwardkenfox/items/4c0b9550ffa48c1f0445)  
* @umamichi(2018)-[PWA 入門 〜iOS SafariでPWAを体験するまで〜 2018年6月版 - Qiita](https://qiita.com/umamichi/items/0e2b4b1c578e7335ba20)
* [Contributors(2019)](https://github.com/domoritz/leaflet-locatecontrol/graphs/contributors)-[domoritz/leaflet-locatecontrol - Github](https://github.com/domoritz/leaflet-locatecontrol) 
* [Contributors(2019)](https://github.com/codeofsumit/leaflet.pm/graphs/contributors)-[codeofsumit/leaflet.pm - Github](https://github.com/codeofsumit/leaflet.pm)
* Wikipedia(2018)-[GeoJSON - Wikipedia](https://ja.wikipedia.org/wiki/GeoJSON)
* [Contributors(2018)](https://github.com/w8r/Leaflet.Path.Transform/graphs/contributors)-[w8r/Leaflet.Path.Transform - Github](https://github.com/w8r/Leaflet.Path.Transform)
 

[Journal Articles]  
* 著者:瀬戸 寿一(2014)-[クラウドソーシングとフィールドワークに基づく農山漁村の地理空間情報の共有](https://www.jstage.jst.go.jp/article/arp/33/1/33_41/_article/-char/ja/) 

[Books]  
* 著者:片岡 義明(2016)-"こんなにスゴイ! 地図作りの現場"


## Acknowledgements

### 7.1 Acknowledgements

In conducting this study, I received invaluable guidance and immense support from numerous individuals, most notably my academic advisors, Professor Taichi Furuhashi and Mr. Narumi Nakashio. I would like to express my deepest and most sincere gratitude to them all.  